# multiplayer-fabric-monado

Monado OpenXR runtime configuration for the multiplayer-fabric Quest 3 smoke test.

## macOS status: blocked

Monado's IPC server uses `sys/epoll.h` (Linux-only) and has not been ported
to macOS. The build fails at the server layer; without the server, Monado
cannot register as an OpenXR runtime that Godot can connect to.

See [build-log-macos.md](build-log-macos.md) for the full attempt and errors.

**For macOS Quest 3 smoke testing, use Meta XR Simulator instead:**
[multiplayer-fabric-meta](https://github.com/V-Sekai-fire/multiplayer-fabric-meta)

## Goal

Minimum smoke test pass condition: Godot player scene initialises an OpenXR
session via Monado, connects to the zone server, and sends one CH_PLAYER
datagram (server ACKs).

## What is Monado

[Monado](https://monado.freedesktop.org/) is an open-source OpenXR runtime.
Its `simulated` driver creates a virtual HMD and controllers with fake tracking
— no headset required.

## Setup on Linux

Monado works on Linux. Install and configure:

```sh
# Ubuntu/Debian
sudo apt install monado-service monado-dev

# Or build from source
git clone https://gitlab.freedesktop.org/monado/monado.git
cd monado
cmake -B build -DCMAKE_BUILD_TYPE=Release \
  -DXRT_FEATURE_OPENXR=ON -DXRT_DRIVER_SIMULATED=ON
cmake --build build -j$(nproc)

# Point the OpenXR loader at Monado
export XR_RUNTIME_JSON=/usr/share/openxr/1/openxr_monado.json
# or from source build:
export XR_RUNTIME_JSON=/path/to/monado/build/openxr_monado-dev.json
```

### Run the Godot player scene

```sh
XR_RUNTIME_JSON=... /path/to/multiplayer-fabric-godot/bin/godot.linuxbsd.editor.dev.x86_64 \
  --path /path/to/multiplayer-fabric-abyssal \
  --scene scenes/observer.tscn
```

Confirm in the Godot console:

- `OpenXR: Monado` appears in the XR server list
- `XRServer.find_interface("OpenXR")` returns non-null
- `send_player_input()` fires and the zone server ACKs

## Zone server

Start the zone server before running the player scene:

```sh
godot --headless --path /path/to/multiplayer-fabric-abyssal \
  scenes/zone_server.tscn
```

Default: `127.0.0.1:7443` (WebTransport / UDP).

## References

- [build-log-macos.md](build-log-macos.md) — macOS build attempt and blockers
- [multiplayer-fabric-meta](https://github.com/V-Sekai-fire/multiplayer-fabric-meta) — Meta XR Simulator (macOS path)
- [20260425-godot-player.md](https://github.com/V-Sekai-fire/multiplayer-fabric/blob/main/manuals/decisions/20260425-godot-player.md) — player design
- [SOMEDAY.md](https://github.com/V-Sekai-fire/multiplayer-fabric/blob/main/SOMEDAY.md) — smoke test pass condition
- Monado docs: <https://monado.freedesktop.org/>
