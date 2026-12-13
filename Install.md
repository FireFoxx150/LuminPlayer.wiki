# Install

Download `lumin-player-native-<version>-Linux.deb` from the
[releases page](https://github.com/FireFoxx150/LuminPlayer/releases), then run:

```bash
sudo apt install ./lumin-player-native-0.1.1-Linux.deb
```

The package installs `lumin-player-native`, which can sit alongside the Electron build.

## Build from source

```bash
sudo apt install cmake pkg-config qt6-base-dev libmpv-dev
cmake -B build
cmake --build build -j
./build/lumin-player-native [files...]
```

Video is drawn through mpv's `wid` option, so the player targets X11. Wayland is not supported.
