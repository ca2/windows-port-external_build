# External Build

Standalone CMake projects for building external dependencies independently of
`windows-build-all`. The parent repository can supply settings and connect their
outputs to its application dependencies.

- [FFmpeg external build](ffmpeg/README.md): Windows XP/ReactOS and recent Windows
  profiles, separate Debug/Release presets, installation options, and parent
  dependency integration.
- [OpenSSL external build](openssl/README.md): OpenSSL 3.0 for XP/ReactOS and
  3.5 LTS for recent Windows, MinGW/MSVC, and automatic SDK/runtime staging.
- [CEF redistributable](cefclient/README.md): deploys the pinned prebuilt SDK,
  runtime resources, headers, and C++ wrapper.

## Shared Windows headers

After installation, the OpenSSL and FFmpeg build targets merge their installed
SDK headers into
`../operating_system/storage-windows/<architecture>/<configuration>/include`
relative to the checkout containing `port/external_build`, including when the
build helper generates its CMake driver elsewhere. For example, x64 Debug builds
share `storage-windows/x64/Debug/include`, with headers under directories such
as `openssl/` and `libavcodec/`.

`build_external` checks and builds both Release and Debug for MSVC x64.
Pass `--preset windows-release` or `--preset windows-debug` to select a single
configuration. Pass a formula name to limit the build to that formula, as in
`build_external openssl`. The XP/ReactOS presets are `xp-release` and
`xp-debug` (MinGW Win32).

Set `EXTERNAL_BUILD_HEADER_STORAGE_ROOT` to an absolute path to override
`storage-windows`. Each formula keeps its own SDK install prefix. New formulas
can register the same post-install step with
`external_build_stage_headers(<build-target> "<sdk-install-directory>")`
from `stage-headers.cmake`.

## Build parallelism

External builds should try to use the build machine's available logical processors
for independent compilation work, while respecting upstream dependencies and any
explicit job limit. This is a compilation job limit, not a promise that every
configure, link, test, and install step can occupy every core.

| Formula / toolchain | Current inner-build parallelism |
| --- | --- |
| FFmpeg, MSVC or MinGW | GNU make `-j${FFMPEG_JOBS}` |
| OpenSSL, MinGW | GNU make `-j${OPENSSL_JOBS}` |
| OpenSSL, MSVC | NMake; currently serial |

Both job settings default to CMake's `ProcessorCount` result, with a fallback of
four when detection fails. They are positive-integer CMake cache settings, so an
existing build directory can retain an older or manually selected count. Set
`FFMPEG_JOBS` or `OPENSSL_JOBS` in the formula's CMake cache to adjust the count.
`OPENSSL_JOBS` only affects the GNU make path.

`application_build_helper --build-external` currently processes formulas and
Release/Debug configurations sequentially. Inner GNU make commands can still
use the detected processor count. The outer CMake/Ninja job limit, including
`CMAKE_BUILD_PARALLEL_LEVEL`, does not replace the formula's inner job setting
and cannot make the MSVC OpenSSL NMake command parallel.

New formulas should pass the chosen count to their actual build tool and expose
an override. If formulas are later scheduled concurrently, divide the machine's
job budget among them to avoid oversubscription. Preserve serial stages where
upstream requires them, and document any serial compiler/toolchain path.
