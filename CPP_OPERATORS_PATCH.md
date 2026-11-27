# Apache Thrift 0.22.0 C++ Operators Patch (Ubuntu 26.04 LTS)

- **Branch:** `v0.22.0_patched`
- **Base Commit:** `0414755b6` (matches upstream tag `v0.22.0` for all patched files)
- **Target OS / Toolchain:** Ubuntu 26.04 LTS (Resolute Raccoon), GCC 15, CMake 4.x, system `thrift-compiler` `0.22.0-3ubuntu1`
- **Source Patch:** Derived from commit `379e2b8d5` on `v0.9.3_patched` (`patches/thrift-0.22.0-ubuntu26.04-cpp-operators.patch`)

## Summary of Applied Changes

### 1. C++ Code Generator (`compiler/cpp/src/thrift/generate/t_cpp_generator.cc`)
- **Scoped operator declarations (`bool operators = false` on `generate_struct_declaration`):**
  - `generate_struct_declaration` now takes an optional `bool operators = false` parameter.
  - Only user-defined structs and exceptions (`generate_cpp_struct` passing `!gen_no_default_operators_`) declare `operator==`, `operator!=`, and `operator<` in `*_types.h`.
  - Internal service helper structs (`*_args`, `*_result`, `*_pargs`, `*_presult`) keep `operators = false` so they do not declare unimplemented comparison operators.
- **Out-of-line `operator<` (`generate_less_than_operator`) alongside upstream `generate_equality_operator`:**
  - Upstream `0.22.0` already generates `operator==` out-of-line via `generate_equality_operator`.
  - This patch adds `generate_less_than_operator` to emit `bool <Struct>::operator<(const <Struct>& rhs) const` in `*_types.cpp` (when `!gen_no_default_operators_`), replacing the upstream unimplemented declaration.
  - Emits `(void) rhs;` for empty structs, orders `T_OPTIONAL` fields by `__isset` (unset `<` set), and performs lexicographical `<` / `==` comparisons across struct members.
- **Service helper constructors & assignment operators (guarded by `!gen_no_constructors_`):**
  - In `generate_service_helpers` (for `*_args`) and `generate_function_helpers` (for `*_result`), generates the copy constructor, assignment operator, and (when `gen_moveable_` / `cpp:moveable_types` is enabled) move constructor and move assignment operator definitions in the service `.cpp`, guarded by `if (!gen_no_constructors_)` to respect the `no_constructors` option.

### 2. C++ Server Transport (`lib/cpp/src/thrift/transport/TServerSocket.cpp`)
- **`TServerSocket::listen()` idempotency guard:**
  - Adds an early `if (listening_) { return; }` check at the beginning of `TServerSocket::listen()` so repeated calls on an already-listening socket are safely ignored.

## Legacy `v0.9.3_patched` Changes Already Upstream or Obsolete in `0.22.0`

The following changes from the legacy `v0.9.3_patched` patch (`379e2b8d5`) are no longer needed in `0.22.0`:
- **Out-of-line `operator==`:** already upstream via `generate_equality_operator` in `t_cpp_generator.cc`.
- `TServerSocket.cpp` and `TNonblockingServer.cpp` (`sockaddr_storage` for `getsockname` / IPv6): already upstream.
- `TPipeServer.cpp` (`ERROR_OPERATION_ABORTED` handling): already upstream.
- `TQTcpServer.cpp` (`stdcxx::bind` workaround): superseded upstream (`using std::bind;`).
- `lib/py/setup.py` (`use_2to3 = True` removal): `use_2to3` already removed upstream.
- `build/cmake/*` (`CPackConfig.cmake`, `DefineOptions.cmake`, `FindLibevent.cmake`, `ThriftMacros.cmake` `0.9.3` build/packaging tweaks): obsolete in `0.22.0` CMake builds.

## Building and Installing on Ubuntu 26.04 LTS

> **CMake 4.x Note:** Upstream `CMakeLists.txt` specifies `cmake_minimum_required(VERSION 3.4)`, which CMake 4.x rejects unless `-DCMAKE_POLICY_VERSION_MINIMUM=3.5` is passed.

### Install Build Dependencies
```bash
sudo apt-get update
sudo apt-get install -y \
  build-essential \
  cmake \
  bison \
  flex \
  pkg-config \
  libboost-dev \
  libevent-dev \
  libssl-dev \
  zlib1g-dev
```

### Option A: Build Compiler and C++ Runtime Library
```bash
cmake -S . -B build \
  -DCMAKE_POLICY_VERSION_MINIMUM=3.5 \
  -DCMAKE_BUILD_TYPE=Release \
  -DBUILD_COMPILER=ON \
  -DBUILD_CPP=ON \
  -DBUILD_TESTING=OFF \
  -DBUILD_TUTORIALS=OFF
cmake --build build -j"$(nproc)"
sudo cmake --install build
```

### Option B: Build Thrift Compiler Only
```bash
cmake -S . -B build \
  -DCMAKE_POLICY_VERSION_MINIMUM=3.5 \
  -DCMAKE_BUILD_TYPE=Release \
  -DBUILD_COMPILER=ON \
  -DBUILD_LIBRARIES=OFF \
  -DBUILD_TESTING=OFF \
  -DBUILD_TUTORIALS=OFF
cmake --build build -j"$(nproc)"
sudo cmake --install build
```
