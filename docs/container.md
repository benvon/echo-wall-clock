# Linux container controller

The container packages the Linux `pi_echo.py` controller. Bluetooth must still be provided by
the Linux host: BlueZ owns the adapter and pairing database, while this program talks to the host
system D-Bus and opens an RFCOMM socket through the host kernel.

This is a one-shot controller image. It does not run an HTTP service or expose ports. The image
uses the official [Debian Trixie slim image](https://hub.docker.com/layers/library/debian/trixie-20261123-slim/images/sha256-8aa5a7bf5a1955bddbe7d74fcdd0b91ab30e74362a8b73af672b0481b35b44a0)
pinned by its multi-platform manifest digest. Python, D-Bus, GI, and timezone data come from
Debian packages installed at image build time; no Python packages are installed from PyPI.

## Requirements and limits

- Use a Linux host with BlueZ running and a powered-on Bluetooth Classic adapter named `hci0`.
- Run Docker commands as a regular host user with access to the rootful Docker daemon. In the
  tested configuration, the controller runs as container UID 0 mapped to host UID 0, with all
  Linux capabilities dropped and `no-new-privileges` enabled. The host's BlueZ policy authorizes
  that identity for the controller's agent and profile.
- Rootless Docker or an alternate UID mapping changes the host identity seen by D-Bus and file
  permissions. Validate host networking and BlueZ policy separately for those configurations.
- Docker Desktop on macOS/Windows does not expose the host's Linux BlueZ system bus or Bluetooth
  kernel socket. Run directly on a Linux host or Raspberry Pi instead.
- The container uses host networking because Linux rejects direct `AF_BLUETOOTH`/RFCOMM socket
  access from a non-initial network namespace. It does not need `--device` or `--privileged`.
- A read-only bind mount prevents filesystem writes through the mounted socket path, but still
  grants the container IPC access to the host system bus. Review host D-Bus/BlueZ policy before
  running it.

## Preflight the host

Install/enable BlueZ on the Linux host, then check that its system bus and adapter are ready:

```bash
systemctl is-active dbus
systemctl is-active bluetooth
bluetoothctl show
```

The output should show a powered controller. Check the system bus socket and the adapter path
used by the controller:

```bash
test -S /run/dbus/system_bus_socket
busctl --system get-property org.bluez /org/bluez/hci0 org.bluez.Adapter1 Powered
```

Expect `b true`. If the adapter is off, check `rfkill list bluetooth` and use
`bluetoothctl power on` on the host. The controller currently requires `hci0`.

### AppArmor on Ubuntu

On a Raspberry Pi 5 running Ubuntu 26.04.1 LTS with Docker Engine 29.10.1 and BlueZ 5.85, the
stock Docker `docker-default` AppArmor profile denied the system-bus `Hello` call. A separate,
enforcing profile that retained the default restrictions and added scoped D-Bus and BlueZ
permissions passed the container probe and the live timer test. AppArmor policy comes from the
host. On Debian-based Raspberry Pi OS, run the same probe and check the host's policy if it fails.
The live container test covered Ubuntu.
[Raspberry Pi OS documentation](https://www.raspberrypi.com/documentation/computers/os.html)

For a D-Bus `AccessDenied` error, check whether the kernel recorded an AppArmor denial.

```sh
journalctl -k --since '-10 minutes' \
  --grep 'apparmor="DENIED".*operation="dbus_method_call".*label="docker-default"'
```

If `docker-default` denied the request, have the host administrator load a separate enforcing
profile that preserves Docker's restrictions and permits the system-bus handshake, BlueZ adapter
property access, agent and profile registration, and callbacks. If you use `--fresh`, the profile
also needs to permit `org.bluez.Adapter1.RemoveDevice` on the adapter. Keep using Docker's default
profile for other containers. [Docker AppArmor profile documentation](https://docs.docker.com/engine/security/apparmor/#load-and-unload-profiles)

Use the exact name of the loaded profile in place of `echo-wall-clock-bluez` below. With Docker,
add `--security-opt apparmor=echo-wall-clock-bluez` to both the container probe and the controller
command. With Compose, create a local `compose.apparmor.yaml` override.

```yaml
services:
  controller:
    security_opt:
      - apparmor=echo-wall-clock-bluez
```

Compose keeps `no-new-privileges:true` from the base file. Select the override when running the
service.

```bash
docker compose -f compose.yaml -f compose.apparmor.yaml run --rm controller \
  --address CC:9E:A2:xx:xx:xx --timer 3 --listen 200
```

## Run with Docker

Build locally from the repository root:

```bash
docker build -t echo-wall-clock:local .
image=echo-wall-clock:local
```

To use a published image, set `image` to the `ghcr.io/…@sha256:…` reference in that repository's
GitHub Release notes.

First, verify that the entrypoint and its options work without opening Bluetooth:

```bash
docker run --rm "$image" --help
```

From the Linux host, check that the container can read the adapter's BlueZ properties and open
an RFCOMM socket. This probe leaves adapter settings and pairings alone.

```bash
docker run --rm -i \
  --network host \
  --mount type=bind,src=/run/dbus/system_bus_socket,dst=/run/dbus/system_bus_socket,readonly \
  --cap-drop ALL --security-opt no-new-privileges \
  --entrypoint python3 "$image" - <<'PY'
import socket
import struct

import dbus

from rfcomm import BT_SECURITY, BT_SECURITY_MEDIUM, SOL_BLUETOOTH

bus = dbus.SystemBus()
adapter = bus.get_object("org.bluez", "/org/bluez/hci0")
props = dbus.Interface(adapter, "org.freedesktop.DBus.Properties")
if not props.Get("org.bluez.Adapter1", "Powered"):
    raise SystemExit("BlueZ adapter hci0 is off")
print("BlueZ hci0 is powered")
with socket.socket(socket.AF_BLUETOOTH, socket.SOCK_STREAM, socket.BTPROTO_RFCOMM) as sock:
    sock.setsockopt(SOL_BLUETOOTH, BT_SECURITY, struct.pack("BB", BT_SECURITY_MEDIUM, 0))
print("RFCOMM socket is available")
PY
```

For `AccessDenied`, check the host D-Bus policy and the container's UID mapping. If the socket
shows `Address family not supported` or `Protocol not supported`, check host networking and the
host kernel's Bluetooth/RFCOMM support. On hosts that ship RFCOMM as a module, run
`sudo modprobe rfcomm` on the host.

### Private logs for a non-root host user

With capabilities dropped, container UID 0 needs write permission on a directory owned by the
regular host user. Use these commands for a new `./logs` directory owned by the account that
will read the logs. On Ubuntu and Raspberry Pi OS, the `acl` package provides `setfacl` and
`getfacl`. An administrator can install it once with `sudo apt install acl`.

```bash
HOST_UID="$(id -u)"
mkdir -p -m 700 ./logs
setfacl -m 'u:0:rwx,g::---,o::---' ./logs
setfacl -d -m "u::rwx,u:${HOST_UID}:r-x,g::---,o::---" ./logs
getfacl ./logs
```

The access ACL lets container UID 0 write to the directory. The default ACL gives the host
account read access to new root-owned log files. On an existing directory, inspect `getfacl`
for any other named entries before using it and check older log files separately. On the Ubuntu
Pi, a container with all capabilities dropped wrote a log, the non-root operator read it, and
an unrelated UID was denied.

Run the controller with a persistent log directory. Replace the example address with your clock's
Bluetooth address. For an initial pairing, put the clock in pairing mode by holding its button
until the LED flashes amber. Add `--fresh` only when you intend to remove an existing pairing.

```bash
docker run --rm -it \
  --network host \
  --mount type=bind,src=/run/dbus/system_bus_socket,dst=/run/dbus/system_bus_socket,readonly \
  --mount type=bind,src="$PWD/logs",dst=/opt/echo-wall-clock/logs \
  --cap-drop ALL \
  --security-opt no-new-privileges \
  "$image" \
  --address CC:9E:A2:xx:xx:xx --timer 3 --listen 200
```

## Run with Docker Compose

From the repository root on the Linux host, [set up private logs](#private-logs-for-a-non-root-host-user),
then build the image with the included [`compose.yaml`](../compose.yaml). Compose stops if either
the host system bus socket or `./logs` is missing. Run without arguments to display the
controller's help.

```bash
docker compose build controller
docker compose run --rm controller
```

For a timer session, pass the clock address and timer options to the same service.

```bash
docker compose run --rm controller \
  --address CC:9E:A2:xx:xx:xx --timer 3 --listen 200
```

Logs are JSON Lines files under the mounted `logs/` directory. They include Bluetooth addresses,
raw protocol frames, and the clock's `Discover.Response`, which can contain its serial number and
device token. Restrict access to that directory and redact sensitive values before sharing logs.

For `--control FIFO` interactive sessions, create and manage the FIFO on the host and mount its
directory into the container as an additional bind mount. The capture scripts in `scripts/` are
host tooling and are not included in this controller image.
