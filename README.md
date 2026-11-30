# crypto-benchmark-rp2350 (deprecated)

> [!WARNING]
> **Deprecated: this repository is no longer maintained; do not use it for new results.**
>
> crypto-benchmark now runs on the Raspberry Pi Pico 2, on
> both its Cortex-M33 and its Hazard3 RISC-V cores, as a [lean-bsp](https://github.com/sebastien-riou/lean-bsp)
> application: [crypto-benchmark](https://github.com/sebastien-riou/crypto-benchmark)'s board glue built with
> [lean-bsp-pico2](https://github.com/sebastien-riou/lean-bsp-pico2), a board support package shared by every
> lean-bsp application. Follow crypto-benchmark's README, section
> ["Benchmarking on a board"](https://github.com/sebastien-riou/crypto-benchmark#benchmarking-on-a-board).
>
> Compared with this project, that build runs the same machine code for every benchmarked function, with the same
> outputs, stack, heap and footprint; average cycle counts moved by less than 1 %, from where the code sits relative
> to the XIP cache. The two-core sets (`2xcortex-m33`, `2xrv32imcb`) run there too, on lean-bsp's helper cores,
> since 2026-11-30. This repository stays as it was, for reference.

Integration of [crypto-benchmark](https://github.com/sebastien-riou/crypto-benchmark) on [Raspberry Pi pico2](https://www.raspberrypi.com/products/raspberry-pi-pico-2/) board.

## Instead: the lean-bsp build

With `lean-bsp`, `lean-bsp-pico2` (and its pico-sdk) and [lean-hwbridge](https://github.com/sebastien-riou/lean-hwbridge)
set up as crypto-benchmark's README describes, from the `crypto-benchmark` directory, for example:

````
pipenv run python benchmark.py --hw-platform pico2 --cores cortex-m33 --lib pqm4 --algo mldsa --pset 87
pipenv run python benchmark.py --hw-platform pico2 --cores rv32imcb --lib pqrv --algo mldsa --pset 87
````

The results carry the board's name in lean-bsp followed by the core, `pico2-cortex-m33` and `pico2-rv32imcb`, where
this repository's carried `rp2350-cortex-m33` and `rp2350-rv32imcb`. Since lean-benchmark v0.0.12 the Cortex-M33
build clears the XIP cache before each timed operation, as this repository's `LBMK_clear_caches` meant to but never
did there (link-time optimisation dropped it; the RISC-V build did clear it), so Cortex-M33 cycle counts are higher
than this repository's.

## Deprecated: this repository's own instructions

> [!CAUTION]
> Kept as they were, for reference only. Current crypto-benchmark no longer sets up or runs this repository: the
> last release that does is crypto-benchmark v0.0.19, with this repository at its tag `crypto-benchmark-0.0.18`.

### Dependencies

#### Cmake
````
sudo apt-get install cmake
````

#### ARM & RISC-V Toolchains
The toolchains `arm-none-eabi-gcc` and `riscv-none-elf-gcc` are needed in the `PATH`.

This projected as been tested on Ubuntu 24.04 with: 
- https://github.com/xpack-dev-tools/arm-none-eabi-gcc-xpack/releases/tag/v14.2.1-1.1 
- https://github.com/xpack-dev-tools/riscv-none-elf-gcc-xpack/releases/tag/v15.2.0-1

The `buildit` script will download them if they are not found on the path (it searches for any `arm-none-eabi-gcc` and any `riscv-none-elf-gcc`).

#### Other repositories
This repo is set up as an add-on of [crypto-benchmark](https://github.com/sebastien-riou/crypto-benchmark)'s
`initial-setup`, which clones+builds it (and `pico-sdk`, via `./setup-pico-sdk`)
along with `crypto-benchmark`'s own library for its targets:
````
cd ../crypto-benchmark
./initial-setup --level=custom --addons=crypto-benchmark-rp2350
````

#### picotool
`./flash` and `./run` need `picotool` with USB support in `picotool/`. `./buildit` builds it on its
first run with `./setup-picotool`, which needs the libusb development files:
````
sudo apt install libusb-1.0-0-dev pkg-config
````
Otherwise pico-sdk would build its own `picotool` there, without USB support: it can neither load
nor reset a board.

### How to build
Choose which one to build.

#### Build for RISC-V RV32IMC AKA Hazard3
Build benchmark lib, for example:
````
cd ../crypto-benchmark
python link_ext.py --goal=small
./buildit on/rv32imcb mldsa 44
cd ../crypto-benchmark-rp2350 
````

Then build the test firmware:
````
./buildit rv32imcb
````

#### Build for ARM Cortex-M33
Build benchmark lib, for example:
````
cd ../crypto-benchmark
python link_ext.py --goal=small
./buildit on/cortex-m33 mldsa 44
cd ../crypto-benchmark-rp2350 
````

Then build the test firmware:
````
./buildit cortex-m33
````

### Flash the board
The flash the latest firmware you built
````
./flash
````

### How to run the benchmark
Print the USB serial device to connect to (the CDC interface the RP2350 itself serves):

````
./find-usb
````

`./find-usb` resolves a `/dev/serial/by-id` entry, whose name embeds the board's flash unique ID and
is therefore stable across reboots and enumeration order, so nothing has to hardcode `/dev/ttyACM0`.
With more than one board attached, pin the one you want by passing that serial number, for example
`./find-usb E6614C775B532F35` -- it is the same serial `picotool --ser` filters on. `RP2350_USB`
overrides the result entirely.

The RP2350 serves the CDC itself, so the device node only exists while the firmware is running and
servicing USB: run `./find-usb` after `./run`, not while the board is in BOOTSEL mode.

To launch the benchmark and get results:

````
./run
DEV=$(./find-usb)
(cd ../crypto-benchmark && ./get-results "$DEV")
````

Be patient, the benchmark takes about one minute to execute.
