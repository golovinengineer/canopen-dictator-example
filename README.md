# canopen-dictator-example

The reference setup for using [Dictator](https://github.com/golovinengineer/canopen-dictator)
from CMake in CI: a minimal host "firmware" whose CANopen object dictionary
is generated from `device.objdict` at build time, for the
[co_stack](https://github.com/RoboticsHardwareSolutions/co_stack) CanFestival
stack. The same project also generates C for current upstream
[CanFestival](https://github.com/beremiz/canfestival) (`od_upstream`) and for
[CANopenNode](https://github.com/CANopenNode/CANopenNode) v4
(`od_canopennode`, compiled with CANopenNode's `CANopen.c`), to show one
dictionary serving several stacks.

[`.github/workflows/build.yml`](.github/workflows/build.yml) installs Dictator
with its GitHub Action, runs `dictator check device.objdict --strict`,
checks that the committed [object dictionary docs](docs/device.md) and the
block below are up to date, builds the firmware and the other two stacks'
object dictionaries, and uploads the generated EDS, DCF (CiA 306) and
Markdown. A second job checks that `dictator check` fails on
[`broken/`](broken/device.objdict).
It also runs weekly and on a `dictator-release` repository dispatch.

To copy it, take `CMakeLists.txt` and the `build` job, and put your own
project file and sources in place of `device.objdict` and `main.c`.
`main.c` is only compiled, not linked: the object dictionary refers to the
stack's functions, which a real firmware builds and this example doesn't.
See [Using with CMake](https://github.com/golovinengineer/canopen-dictator#using-with-cmake)
for the options.

Locally, with `dictator` installed:

```sh
dictator cmake install
cmake -S . -B build
cmake --build build
cmake --build build --target od_docs          # build/device.eds, .dcf, .md
cmake --build build --target od_update_docs   # docs/device.md and the block below
```

After changing `device.objdict`, run `od_update_docs` (or
`dictator export device.objdict --md docs/device.md --readme README.md`) and
commit the result; CI fails while they are out of date.

<!-- dictator:begin device.objdict -->
## Object dictionary

**ExampleDevice**: 58 objects. See [docs/device.md](docs/device.md).
<!-- dictator:end device.objdict -->

## Licence

Licensed under either of [Apache License 2.0](LICENSE-APACHE) or
[MIT](LICENSE-MIT), at your option.
