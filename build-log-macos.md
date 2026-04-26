# Monado macOS Build Log — 2026-04-25

## Outcome: blocked — IPC server requires Linux epoll

Monado's IPC server (`src/xrt/ipc/server/`) uses `sys/epoll.h` which is
Linux-only. The server explicitly guards with `#error "Need port"` on
non-Linux platforms. Without the IPC server, Monado cannot act as an OpenXR
runtime that Godot (or any app) can connect to.

## What was tried

### Dependencies installed (Homebrew)

```sh
brew install molten-vk vulkan-headers vulkan-loader eigen glfw glslang
```

### CMake configure — success

```sh
cmake -S /tmp/monado -B /tmp/monado-build \
  -G Ninja \
  -DCMAKE_BUILD_TYPE=Release \
  -DXRT_FEATURE_OPENXR=ON \
  -DXRT_DRIVER_SIMULATED=ON \
  -DXRT_HAVE_WAYLAND=OFF -DXRT_HAVE_XLIB=OFF -DXRT_HAVE_XCB=OFF \
  -DXRT_HAVE_OPENCV=OFF -DXRT_HAVE_LIBUVC=OFF -DXRT_HAVE_LIBUSB=OFF \
  -DXRT_HAVE_REALSENSE=OFF -DXRT_HAVE_SLAM=OFF \
  -DCMAKE_PREFIX_PATH="<brew prefixes>"
```

Configure completed successfully.

### Build errors

1. **`wait` symbol conflict** — `ipc_client_future.c` declares a static
   `wait()` that conflicts with POSIX `wait()` on macOS.
   Patched by renaming to `ipc_future_wait`.

2. **epoll — fatal**
   ```
   src/xrt/ipc/server/ipc_server.h:327:2: error: "Need port"
   src/xrt/ipc/server/ipc_server_per_client_thread.c:29:10:
     fatal error: 'sys/epoll.h' file not found
   ```
   The IPC server is Linux-only. No macOS port exists in Monado upstream.
   This cannot be patched trivially — epoll is deeply wired into the server
   threading and event model.

## Conclusion

Monado is not usable as an OpenXR runtime on macOS without a major IPC server
port. **Meta XR Simulator is the practical path for macOS Quest 3 testing.**
See [multiplayer-fabric-meta](https://github.com/V-Sekai-fire/multiplayer-fabric-meta).

## If this is revisited

Watch https://gitlab.freedesktop.org/monado/monado/-/issues for macOS IPC
port progress. The client library (`libopenxr_monado.so`) builds fine; only
the server/daemon is blocked.
