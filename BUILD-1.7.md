# Building for Skyrim SE/AE 1.7.x

Skyrim 1.7.x (e.g. 1.7.104) uses a new Address Library v5 format. Rebuilding **Dual Wield Parrying SKSE**
against **CommonLibSSE-NG 13.1.0** adds native 1.7.x (SKSE 2.3.x) compatibility.

Changes on this branch:

- `CMakeLists.txt`: optional `DWP_COMMONLIB_ROOT` to build against a CommonLibSSE-NG 13.1.0 source
  checkout, move generated `version.rc` after `source_group` for out-of-tree builds, and skip unused
  `ryml`/`articuno` template lookups when `DWP_COMMONLIB_ROOT` is set (default vcpkg flow unchanged
  when unset).
- `src/Main.cpp` & `src/InputEventHandler.cpp`: pass `false` to `Init(skse, false)` to preserve
  the custom spdlog sink, and read `keyboard->GetRuntimeData().curState` inline instead of calling
  out-of-line `BSWin32KeyboardDevice::IsPressed` so `lld-link` does not pull unimplemented vftable
  symbols under `clang-cl`.
- `cmake/cross/directxtkConfig.cmake`: header-only stand-in for `Microsoft::DirectXTK`.

## Cross-compiling on macOS/Linux (clang-cl + xwin), as used for the release DLL

```bash
TC=$PWD/CommonLibSSE-NG/cmake/toolchain-linux-clangcl.cmake
cmake -S DualWieldParryingSKSE -B dwp-build -G Ninja -DCMAKE_BUILD_TYPE=Release \
      -DCMAKE_TOOLCHAIN_FILE=$TC -DXWIN_SYSROOT=$PWD/xwin-out \
      -DCMAKE_MSVC_RUNTIME_LIBRARY=MultiThreadedDLL \
      -DBUILD_TESTS=OFF -DENABLE_SKYRIM_VR=OFF \
      -DDWP_COMMONLIB_ROOT=$PWD/CommonLibSSE-NG \
      -DSIMPLEINI_INCLUDE_DIRS=$PWD/simpleini \
      -Dspdlog_DIR=$PWD/deps-install/lib/cmake/spdlog \
      -Ddirectxtk_DIR=$PWD/DualWieldParryingSKSE/cmake/cross \
      -DDIRECTXTK_INCLUDE_DIR=$PWD/DirectXTK/Inc \
      -DRAPIDCSV_INCLUDE_DIRS=$PWD/rapidcsv/src \
      "-DCMAKE_CXX_FLAGS=-I$PWD/xbyak"
cmake --build dwp-build
# -> dwp-build/DualWieldParryingSKSE.dll
```

Tested live on Skyrim 1.7.104 with SKSE 2.3.1: loads (`loaded correctly`), reads INI settings, and
registers the input event sink cleanly.
