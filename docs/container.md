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
- Use rootful Docker with container UID 0 mapped to host UID 0. BlueZ's default D-Bus policy
  grants root access needed by the controller's agent and profile. The run command drops all
  Linux capabilities and enables `no-new-privileges`.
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
sudo systemctl is-active dbus
sudo systemctl is-active bluetooth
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

Run the controller with a persistent log directory. Replace the example address with your clock's
Bluetooth address. For an initial pairing, put the clock in pairing mode by holding its button
until the LED flashes amber. Add `--fresh` only when you intend to remove an existing pairing.

```bash
mkdir -p -m 700 "$PWD/logs"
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

From the repository root on the Linux host, create the logs directory and build the image with
the included [`compose.yaml`](../compose.yaml). Compose stops if either the host system bus socket
or `./logs` is missing. Run without arguments to display the controller's help.

```bash
mkdir -p -m 700 ./logs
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
