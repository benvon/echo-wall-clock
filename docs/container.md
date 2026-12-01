# Pair the clock and keep its time synchronized

Use Docker Compose on a Linux host with a Bluetooth Classic adapter. The controller sets
the time when it connects, then sends the host's local time every 30 minutes, matching the
[observed Echo behavior](../PROTOCOL.md). Docker restarts the controller after a disconnect
and it tries to reconnect using the existing bond.

Run the setup from a regular account with access to the rootful Docker daemon. The controller
runs as UID 0 inside the container for the host BlueZ policy, with all capabilities dropped
and `no-new-privileges` enabled. Rootless Docker and alternate container UID mappings need
separate Bluetooth and permission validation.

## 1. Check the host and find the clock address

Run these checks on the Pi or other Linux host that owns the Bluetooth adapter.

```sh
systemctl is-active docker bluetooth
test -S /run/dbus/system_bus_socket
busctl --system get-property org.bluez /org/bluez/hci0 org.bluez.Adapter1 Powered
timedatectl status
```

Expect both services to be active and the adapter check to return `b true`. If Bluetooth is
off, check `rfkill list bluetooth` and run `bluetoothctl power on` on the host. The controller
uses `hci0`. Keep the host's time synchronized, since it is what the controller sends to the
clock.

If you need the clock's address, hold its button until the center LED flashes amber and
run `bluetoothctl --timeout 15 scan bredr`. Look for `EchoWallClk…` or `EWCMickeyMouse…`.
Once you have the address, you can let that pairing window expire.

## 2. Configure the clock and prepare private logs

From the repository root, copy [the example configuration](../.env.example) if you do not
already have a `.env` file. Set `CLOCK_ADDRESS` to the clock's address and `CLOCK_TZ` to
your IANA time zone, such as `America/Chicago`. Leave `CLOCK_SYNC_SECONDS` at 1800 for a
30-minute interval.

```sh
test -e .env || cp .env.example .env
```

### How Compose assembles the service

Compose reads `COMPOSE_FILE` from `.env` and merges the colon-separated files from left to
right on Linux. Each file configures the same `controller` service. The example selects
the first two files. Add the third only after [loading the dedicated AppArmor profile](#enable-a-dedicated-apparmor-profile).
[Docker Compose merge documentation](https://docs.docker.com/compose/how-tos/multiple-compose-files/merge/)

| File | What it contributes |
| --- | --- |
| [`compose.yaml`](../compose.yaml) | Base image, host networking, D-Bus and log mounts, and container security options. |
| [`compose.sync.yaml`](../compose.sync.yaml) | Clock address, time zone, sync interval, and restart policy for continuous operation. |
| [`compose.apparmor.yaml`](../compose.apparmor.yaml) | Adds `apparmor=echo-wall-clock-bluez` to `security_opt` to select the profile already loaded on the host. |

If you kept an existing `.env`, set this line to enable continuous synchronization with the
host's default Docker security profile.

```dotenv
COMPOSE_FILE=compose.yaml:compose.sync.yaml
```

Create a private log directory as the same regular account that will run Docker and read
the logs. Install `acl` with `sudo apt install acl` on Ubuntu or Raspberry Pi OS if
`setfacl` is unavailable.

```sh
mkdir -p -m 700 ./logs
setfacl -m 'u:0:rwx,g::---,o::---' ./logs
setfacl -d -m "u::rwx,u:$(id -u):r-x,g::---,o::---" ./logs
```

The access ACL lets container UID 0 write to the directory with capabilities dropped.
The default ACL lets your host account read new root-owned files. If you reuse an existing
directory, check `getfacl ./logs` for named entries and review older file permissions
separately. Logs can contain Bluetooth addresses, the clock's serial number, and device
tokens. Redact those values before sharing.

## 3. Build the image and check Bluetooth from inside it

```sh
docker compose build controller
docker compose run --rm -T --entrypoint python3 controller - < scripts/probe-bluez.py
```

Expect `BlueZ hci0 is powered` and `Encrypted RFCOMM socket is available`. The probe reads
adapter properties and opens a socket without pairing. For an AppArmor `AccessDenied`
error, follow [Enable a dedicated AppArmor profile](#enable-a-dedicated-apparmor-profile)
and rerun the probe. If the socket reports `Address family not supported` or
`Protocol not supported`, check that Docker is running directly on the Linux host with
host networking and that the host kernel provides RFCOMM. On hosts that provide RFCOMM as
a module, load it with `sudo modprobe rfcomm`.

## 4. Start the service and pair the clock

```sh
docker compose up -d controller
docker compose logs -f controller
```

When the controller starts attempting the RFCOMM connection, hold the clock's button
until the center LED flashes amber. If the clock is already bonded to this Pi, let the
controller reconnect without putting it into pairing mode. The clock can keep a bond
with one partner, so pairing it to an Echo again takes it away from the Pi.

Look for `Connected (paired + encrypted).` and a `>> timeinfo` line, then check the hands.
They can take up to two minutes to move to the correct time. If the hands were already
correct, they may stay in place. Press Ctrl-C to leave the log view while the service
continues running.

## Check and manage synchronization

```sh
docker compose ps controller
docker compose logs --since 1h controller | grep -F '>> timeinfo'
```

A `timeinfo` line shows the local wall-clock time sent to the clock. The clock uses the
wall-clock digits and ignores the UTC offset. If the displayed time is wrong, check
`CLOCK_TZ` and `timedatectl status`. After editing `.env`, run
`docker compose up -d controller` to apply the settings and sync again.

The service keeps the bond and retries after a disconnect. It starts again when Docker
starts unless you deliberately stop it. Use `docker compose stop controller` to stop it
and `docker compose up -d controller` to bring it back. Docker rotates the service's
console logs. The bind-mounted JSON Lines session logs remain under `./logs` for you to
retain or prune.

If the clock has been paired to another device since setup, stop the service and use
`bluetoothctl remove <clock-address>` on the host to remove the Pi's old bond to that
clock. Start the service and put the clock into pairing mode again.

## Enable a dedicated AppArmor profile

This applies when the Linux host's Docker profile mediates the system D-Bus socket.
On Ubuntu, an AppArmor denial can occur before BlueZ sees the request. Check the kernel
journal after a failed container probe.

```sh
sudo journalctl -k --since '-10 minutes' \
  --grep 'apparmor="DENIED".*operation="dbus_method_call".*label="docker-default(//&[^"]+)?"'
```

If it reports a D-Bus denial such as a blocked `Hello` call, generate the controller profile from
the installed Docker Engine's default profile template. The helper preserves the stock
restrictions and adds the bus and BlueZ rules used by this controller. Review the
generated policy before installing it.

```sh
(
  set -e
  profile=$(mktemp)
  trap 'rm -f "$profile"' EXIT
  python3 scripts/create-apparmor-profile.py > "$profile"
  apparmor_parser -Q -K "$profile"
  less "$profile"
  sudo install -o root -g root -m 0644 "$profile" /etc/apparmor.d/echo-wall-clock-bluez
  sudo apparmor_parser -r -K /etc/apparmor.d/echo-wall-clock-bluez
)
```

**Loading the policy makes it available to Docker. Selecting it in Compose applies it to the
controller.** After loading the policy, replace the `COMPOSE_FILE` line in `.env` with the
three-file version.

```dotenv
COMPOSE_FILE=compose.yaml:compose.sync.yaml:compose.apparmor.yaml
```

Check the merged configuration before rerunning the container probe in step 3.

```sh
docker compose config | grep -F 'apparmor=echo-wall-clock-bluez'
```

Expect `- apparmor=echo-wall-clock-bluez`. If the controller is already running, apply the
new configuration with `docker compose up -d controller`. To check the profile on the
running container, inspect its security options.

```sh
docker inspect --format '{{json .HostConfig.SecurityOpt}}' "$(docker compose ps -q controller)"
```

The host's AppArmor service can load the installed policy at boot. Docker's default
profile still applies to other containers. Regenerate, review, and reload the dedicated
profile after Docker Engine or AppArmor upgrades. If the helper cannot recognize the
installed template, use that Engine version's stock profile as the starting point for
a dedicated policy. Remove stale bonds from the host with `bluetoothctl`; the dedicated
profile covers normal pairing, reconnection, and sync.
[Docker AppArmor profile documentation](https://docs.docker.com/engine/security/apparmor/)

Host policy determines whether this step is needed. The live container test used Ubuntu
on a Pi 5. Run the same probe on Debian-based Raspberry Pi OS to determine which policy
applies there. [Raspberry Pi OS documentation](https://www.raspberrypi.com/documentation/computers/os.html)

## Runtime details

The controller uses the host network namespace for direct RFCOMM sockets and mounts the
host's system D-Bus socket read-only for BlueZ IPC. The bind mount still permits D-Bus
messages under the host's policy. Docker Desktop on macOS or Windows runs the container
in a Linux VM with its own Bluetooth and system-bus context. Use the Linux machine that
owns the adapter for this setup.

For a manual run with an image reference from a GitHub Release, prepare `./logs` as above
and set `image` to the released `ghcr.io/…@sha256:…` reference.

```sh
docker run --rm \
  --network host \
  --mount type=bind,src=/run/dbus/system_bus_socket,dst=/run/dbus/system_bus_socket,readonly \
  --mount type=bind,src="$PWD/logs",dst=/opt/echo-wall-clock/logs \
  --cap-drop ALL --security-opt no-new-privileges \
  "$image" --address CC:9E:A2:xx:xx:xx --tz America/Chicago --listen 0 --sync-every 1800
```

On a host that needs the dedicated profile, add
`--security-opt apparmor=echo-wall-clock-bluez` before the image reference. Use Compose
for automatic restarts. The image uses Debian packages for Python, D-Bus, GI, and time
zone data.
