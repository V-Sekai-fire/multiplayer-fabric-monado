# multiplayer-fabric-monado

Monado OpenXR runtime configuration for the multiplayer-fabric Quest 3 macOS smoke test.

## Goal

Minimum smoke test pass condition: Godot player scene initialises an OpenXR
session via Monado on macOS, connects to the zone server, and sends one
CH_PLAYER datagram (server ACKs).

## What is Monado

[Monado](https://monado.freedesktop.org/) is an open-source OpenXR runtime.
Its `simulated` driver creates a virtual HMD and controllers with fake tracking
— no headset required. On macOS, set `XR_RUNTIME_JSON` to point the OpenXR
loader at Monado instead of any system runtime.

## Setup on macOS

### Install

```sh
brew install monado
```

Or build from source:

```sh
git clone https://gitlab.freedesktop.org/monado/monado.git
cd monado
cmake -B build -DCMAKE_BUILD_TYPE=Release -DXRT_FEATURE_OPENXR=ON
cmake --build build -j$(sysctl -n hw.logicalcpu)
```

### Point the OpenXR loader at Monado

```sh
export XR_RUNTIME_JSON=$(brew --prefix monado)/share/openxr/1/openxr_monado.json
# or if built from source:
export XR_RUNTIME_JSON=/path/to/monado/build/openxr_monado-dev.json
```

### Run the Godot player scene

```sh
XR_RUNTIME_JSON=... godot --path /path/to/multiplayer-fabric-godot \
  --scene scenes/observer.tscn
```

Confirm in the Godot console:

- `OpenXR: Monado` appears in the XR server list
- `XRServer.find_interface("OpenXR")` returns non-null
- `send_player_input()` fires and the zone server ACKs

## Zone server

Start the zone server before running the player scene:

```sh
godot --headless --path /path/to/multiplayer-fabric-godot \
  scenes/zone_server.tscn
```

Default: `127.0.0.1:7443` (WebTransport / UDP).

## References

- [20260425-godot-player.md](https://github.com/V-Sekai-fire/multiplayer-fabric/blob/main/manuals/decisions/20260425-godot-player.md) — player design
- [SOMEDAY.md](https://github.com/V-Sekai-fire/multiplayer-fabric/blob/main/SOMEDAY.md) — smoke test pass condition
- Monado docs: <https://monado.freedesktop.org/>
