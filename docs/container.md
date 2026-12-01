# Pair the clock and keep its time synchronized

Use Docker Compose on the Linux host that owns the Bluetooth adapter. The controller
sets the time after connecting and updates it every 30 minutes by default. It sends
the host's time converted to your configured time zone and reconnects using the
existing bond after a disconnect. [Observed Echo behavior](../PROTOCOL.md)

## Set up the controller

### 1. Check the host and find the clock

Use a Linux host with rootful Docker, Docker Compose, BlueZ, and a Bluetooth Classic
adapter at `hci0`. Run the Docker commands from a regular host account that has access
to the Docker daemon. Steps that install host packages or security policy use `sudo`.

```sh
docker compose version
docker info --format '{{.ServerVersion}}'
systemctl is-active docker bluetooth
test -S /run/dbus/system_bus_socket || printf '%s\n' 'Missing host system D-Bus socket' >&2
busctl --system get-property org.bluez /org/bluez/hci0 org.bluez.Adapter1 Powered
timedatectl status
```

Expect both services to be active, the adapter to return `b true`, and the host time to
be correct. If the adapter is off, check `rfkill list bluetooth` and run
`bluetoothctl power on` on the host. Resolve an inactive service or missing socket
before continuing.

If you need the clock's address, hold its button until the center LED flashes amber.
Run `bluetoothctl --timeout 15 scan bredr` and look for `EchoWallClk…` or
`EWCMickeyMouse…`. You can let the pairing window expire after you get the address.

### 2. Configure the service and its log directory

From the repository root, copy [the example environment file](../.env.example).

```sh
test -e .env || cp .env.example .env
```

Edit `.env`. Set `CLOCK_ADDRESS` to the clock's Bluetooth address and `CLOCK_TZ` to
your IANA time zone, such as `America/Chicago`. Set `COMPOSE_FILE` to
`compose.yaml:compose.sync.yaml` for continuous time sync. The default interval is
`CLOCK_SYNC_SECONDS=1800`.

Prepare a new private log directory as the same host user who will run the service.
On Ubuntu and Raspberry Pi OS, install the `acl` package with `sudo apt install acl`
if `setfacl` is missing.

```sh
mkdir -p -m 700 ./logs
setfacl -m 'u:0:rwx,g::---,o::---' ./logs
setfacl -d -m "u::rwx,u:$(id -u):r-x,g::---,o::---" ./logs
```

The controller runs as UID 0 inside the container with all capabilities dropped. The
access ACL lets it write to `./logs`, and the default ACL lets your host account read
the new files. If you reuse a directory, inspect `getfacl ./logs` and check the older
files separately. Logs can contain Bluetooth addresses, serial numbers, and device
tokens. Redact those values before sharing.

### 3. Build the image and probe Bluetooth

```sh
docker compose build controller &&
  docker compose run --rm -T --entrypoint python3 controller - < scripts/probe-bluez.py
```

Continue to pairing when the probe reports `BlueZ hci0 is powered` and
`Encrypted RFCOMM socket is available`. For an AppArmor D-Bus denial, follow
[Enable a dedicated AppArmor profile](#enable-a-dedicated-apparmor-profile) and
rerun the probe. For `Address family not supported` or `Protocol not supported`, check
that the Linux host provides RFCOMM and the container uses host networking. If RFCOMM
is a host kernel module, load it with `sudo modprobe rfcomm`.

### 4. Start the service and pair the clock

```sh
docker compose up -d controller &&
  docker compose logs -f controller
```

When the controller starts trying to connect, hold the clock button until the center
LED flashes amber. A clock already bonded to this host can reconnect without pairing
mode. The clock holds one bond, so pairing it to an Echo will replace its bond to the Pi.

Look for `Connected (paired + encrypted).` followed by `>> timeinfo`. Check that the
hands show the right time. They can take up to two minutes to move and may stay still
if the time is already correct. Press Ctrl-C to leave the log view with the service
running in the background.

## Check and manage synchronization

| Task | Command |
| --- | --- |
| Check service status | `docker compose ps controller` |
| See recent time updates | `docker compose logs --since 1h controller \| grep -F '>> timeinfo'` |
| Apply edits to `.env`, start, or resume | `docker compose up -d controller` |
| Stop the service | `docker compose stop controller` |

A `timeinfo` line shows the local wall-clock time sent to the clock. The clock uses
those digits and ignores the UTC offset. If the hands show the wrong time, check
`CLOCK_TZ` and the host time with `timedatectl status`.

Docker rotates the console logs. The JSON Lines session logs remain under `./logs`
for you to retain or prune.

### Troubleshoot the connection

- If the controller connects and never logs `>> timeinfo`, check the controller log
  for a valid `Discover.Response`. The service reconnects if discovery times out.
- If the clock has been paired to another device, stop the service and remove the
  Pi's old bond to that clock. Replace the example address with the clock's address,
  then return to [step 4](#4-start-the-service-and-pair-the-clock) to pair again.

  ```sh
  docker compose stop controller &&
    bluetoothctl remove '00:11:22:33:44:55'
  ```

## Enable a dedicated AppArmor profile

Use this procedure when the container probe fails with a D-Bus `AccessDenied` error
and the host's kernel journal shows a denial from Docker's default AppArmor profile.
This was observed on Ubuntu. Run the same probe on Debian-based Raspberry Pi OS and
let the result determine whether this procedure applies. [Raspberry Pi OS documentation](https://www.raspberrypi.com/documentation/computers/os.html)

```sh
sudo journalctl -k --since '-10 minutes' \
  --grep 'apparmor="DENIED".*operation="dbus_(method_call|signal)".*label="(docker-default|echo-wall-clock-bluez)(//&[^"]+)?"'
```

A denial from `docker-default` is the reason to add the dedicated profile. If
`echo-wall-clock-bluez` already appears in the denial, review the matching rule in
the installed profile. For `AccessDenied` without an AppArmor denial, check the host
system D-Bus policy and container UID mapping.

### Generate, validate, and review the policy

The helper takes the stock restrictions from the installed Docker Engine template and
adds the system-bus and BlueZ rules for this controller. From the repository root, run
this block to generate the temporary file, check its syntax, and open it for review.

```sh
profile=$(mktemp)
python3 scripts/create-apparmor-profile.py > "$profile" &&
  apparmor_parser -Q -K "$profile" &&
  less "$profile"
```

If generation or validation fails, stop here. If the helper cannot recognize the
installed template, use your Docker Engine version's stock policy as the starting
point and review the BlueZ rules before continuing. [Docker AppArmor documentation](https://docs.docker.com/engine/security/apparmor/)

### Install the policy you approved

After reviewing and approving the generated file, run this separate block in the same
shell. It installs and loads the dedicated profile. Docker's default profile continues
to apply to other containers.

```sh
test -s "${profile:-}" &&
  apparmor_parser -Q -K "$profile" &&
  sudo install -o root -g root -m 0644 "$profile" /etc/apparmor.d/echo-wall-clock-bluez &&
  sudo apparmor_parser -r -K /etc/apparmor.d/echo-wall-clock-bluez &&
  rm -f -- "$profile"
```

### Select the profile and resume setup

Loading the profile makes it available to Docker. To select it for the controller,
replace the `COMPOSE_FILE` line in `.env` with this one.

```dotenv
COMPOSE_FILE=compose.yaml:compose.sync.yaml:compose.apparmor.yaml
```

The configuration check should print `- apparmor=echo-wall-clock-bluez`. If it does,
the next command reruns the Bluetooth probe under that profile.

```sh
docker compose config | grep -F 'apparmor=echo-wall-clock-bluez' &&
  docker compose run --rm -T --entrypoint python3 controller - < scripts/probe-bluez.py
```

Once the probe passes, return to [start the service and pair the clock](#4-start-the-service-and-pair-the-clock).
If it was already running, `docker compose up -d controller` applies the new configuration.

The host's AppArmor service can load the installed policy at boot. After Docker Engine
or AppArmor upgrades, regenerate, review, and reload the dedicated policy.

## Reference

### Compose file selection

On Linux, Compose merges the colon-separated files in `.env`'s `COMPOSE_FILE` from
left to right into one `controller` service. [Docker Compose merge documentation](https://docs.docker.com/compose/how-tos/multiple-compose-files/merge/)

| File | What it contributes |
| --- | --- |
| [`compose.yaml`](../compose.yaml) | Image, host networking, D-Bus and log mounts, and baseline security options. |
| [`compose.sync.yaml`](../compose.sync.yaml) | Clock settings, continuous sync, and a restart policy that starts the service again with Docker unless you stopped it. |
| [`compose.apparmor.yaml`](../compose.apparmor.yaml) | Selects the dedicated host AppArmor profile when needed. |

To see the security options Docker recorded for the running container, use:

```sh
docker inspect --format '{{json .HostConfig.SecurityOpt}}' "$(docker compose ps -q controller)"
```

### Run a released image directly

The controller shares the Linux host network namespace for RFCOMM and binds the host
system-bus socket read-only for BlueZ IPC. The read-only mount still permits D-Bus
messages under host policy. Docker Desktop on macOS and Windows uses a separate
Linux VM. Rootless Docker and alternate UID mappings need separate Bluetooth and
permission validation.

Prepare `./logs` as in step 2 and set `image` to the `ghcr.io/…@sha256:…` reference from
the release. Replace `<clock-address>` and the example time zone with your own values.

```sh
docker run --rm \
  --network host \
  --mount type=bind,src=/run/dbus/system_bus_socket,dst=/run/dbus/system_bus_socket,readonly \
  --mount type=bind,src="$PWD/logs",dst=/opt/echo-wall-clock/logs \
  --cap-drop ALL --security-opt no-new-privileges \
  "$image" --address '<clock-address>' --tz America/Chicago --listen 0 --sync-every 1800
```

If the host needs the dedicated AppArmor profile, add
`--security-opt apparmor=echo-wall-clock-bluez` before the image reference. The direct
command runs in the foreground. Use the Compose service for automatic restarts. The
image uses Debian packages for Python, D-Bus, GI, and time zone data.
