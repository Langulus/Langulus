# Langulus

Langulus is a C++26 framework and SDK for building reflection-driven,
cross-platform applications. It provides the core framework, reusable
components, testing support, and optional modules for graphics, I/O,
networking, physics, assets, and more.

## Requirements

- A compiler with C++26 mode
- CMake 3.30 or newer
- Git, with submodule support
- Clang 21, or GCC 15+
- On Windows: Visual Studio 2022+ with ClangCL 21 (Clang 22 has regressions and should be avoided for now)
- On Linux: the C/C++ development toolchain and platform development packages

Langulus is tested primarily with Clang 21 and GCC 15. GCC 14 and older
versions are not supported for building the current codebase. Native MSVC
(v143/v145) is not supported; use ClangCL on Windows.

CI also tests ARM, x86, x64, SSE2 through AVX2, and Emscripten builds. AVX-512 is
also supported, through the use of [SIMDe](https://github.com/simd-everywhere/simde).

## Get the source

```sh
git clone https://github.com/Langulus/Langulus.git
cd Langulus
```

CMake should automatically initialize missing submodules during configuration.
Some dependencies require manual installation - read on.


## Build Langulus

Recommended: use Visual Studio Code with the available presets in [CMakePresets.json](CMakePresets.json).

If you have to do it manually, choose the preset that matches your compiler, platform, build type, architecture,
and SIMD level:

```sh
cmake --preset linux-clang-x64-release-safe-AVX2
cmake --build out/build/linux-clang-x64-release-safe-AVX2 --parallel
ctest --test-dir out/build/linux-clang-x64-release-safe-AVX2 --output-on-failure
```

On Windows, an example Clang-cl preset is:

```powershell
cmake --preset windows-clang-cl-x64-release-safe-AVX2
cmake --build out/build/windows-clang-cl-x64-release-safe-AVX2 --parallel
ctest --test-dir out/build/windows-clang-cl-x64-release-safe-AVX2 --output-on-failure
```

Preset files in `cmake/` can be edited or extended for a custom compiler,
architecture, build type, or feature set. Keep each preset within the supported
requirements: C++26 mode, CMake 3.30 or newer, and Clang 21 or GCC 15 or newer.

Build products are placed in the preset's `out/build/<preset-name>` directory,
typically under `bin` and `lib`.

## CMake options

Important top-level options:

- `LANGULUS_OPTION_TESTING` - build tests. Disabled by default.
- `LANGULUS_OPTION_IPO` - enable IPO for Langulus libraries and their static
  dependencies in Release and RelWithDebInfo builds. Disabled by default;
  enabled by release presets except sanitizer presets.
- `LANGULUS_OPTION_SHARED_LIBRARIES` - build shared libraries in addition
  to the static targets. Enabled by default. Shared libraries bundle their
  declared Langulus component archives; other dependencies may remain external.
  Avoid loading shared bundles that embed the same component. Static targets
  are available with a `Static` suffix, for example `LangulusLoggerStatic`.
  Core and CT remain header-only; the testing utility remains static because
  it supplies the executable entry point.
- `LANGULUS_TOASTER_MODE` - exclude modules that require large graphics and
  desktop dependencies. Enabled by default.
  Disabling this requires X11 development packages on Linux and the Vulkan SDK
  to build properly.

Feature options include managed memory and reflection, safe mode, profiling,
stack traces, Unicode, logging, compression, encryption, memory statistics,
and forced type erasure. These are declared in
`framework/Core/CMakeLists.txt` and are available while configuring the SDK.

## Additional dependencies

Most dependencies, including doctest, fmt, simdutf, FTXUI, PhysFS, PNG, SDL,
and zlib, are fetched automatically during configuration. However, X11 and
Vulkan development packages are too large; install them manually for now.

## Linking Langulus

The SDK exposes CMake targets for the combined framework and for individual
components. The normal target for an application is `Langulus`, which combines
the framework components into one binary and provides the required include
directories and compile settings.

```cmake
include(FetchContent)

FetchContent_Declare(
    Langulus
    GIT_REPOSITORY https://github.com/Langulus/Langulus.git
    GIT_TAG        main
)
FetchContent_MakeAvailable(Langulus)

add_executable(MyLangulusApp main.cpp)
target_link_libraries(MyLangulusApp PRIVATE Langulus)
```

A source file can include framework headers with the `Langulus/` include
prefix:

```cpp
#include <Langulus/Thing.hpp>

int main() {
    // Use Langulus types and modules here.
}
```

Check [here for the available C++ API and examples](framework/Things/include/Langulus/CppAPI/README.md).

## License

Langulus is distributed under the GNU General Public License v3.0. See
[LICENSE](LICENSE) for details.
