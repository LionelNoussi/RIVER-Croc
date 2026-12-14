# RIVER-Croc — RISC-V SoC with DMA and SPI

RIVER-Croc is an extension of the open-source [Croc RISC-V SoC](https://github.com/pulp-platform/croc), developed by Lionel Noussi and Lars Kröger for the VLSI 2 course at ETH Zurich in Spring 2025.

We extended Croc with a custom direct memory access (DMA) controller, an SPI peripheral and their bare-metal software interfaces. The project covered RTL design, firmware development, system integration, verification and physical implementation. Our design was selected as one of the top five course projects for fabrication and has since been fabricated.

<p align="center">
  <img src="docs/images/river-chip.jpg" alt="Fabricated RIVER-Croc die with bond wires" width="720" />
  <br />
  <em>Photograph of the fabricated RIVER-Croc chip.</em>
</p>

## Architecture

<p align="center">
  <img src="docs/images/river-architecture.png" alt="RIVER-Croc system architecture showing the DMA controller, OBI interconnect and SPI peripheral" width="850" />
  <br />
  <em>Modified Croc architecture with the added DMA controller and SPI peripheral.</em>
</p>

The system retains Croc's CVE2 RISC-V core, SRAM banks, JTAG debug interface, UART, GPIO and timer. The DMA controller connects to the OBI crossbar through separate read and write manager interfaces and exposes a memory-mapped configuration interface. The SPI peripheral is integrated into the peripheral bus.

The DMA controller can access memory and peripheral registers through the interconnect, allowing data movement without the processor handling each individual transfer.

## Contributions

- **Lionel Noussi:** DMA controller in SystemVerilog, DMA register interface and bare-metal C driver library.
- **Lars Kröger:** SPI peripheral.
- **Joint work:** SoC integration, verification and physical implementation.

### DMA controller

The DMA controller was designed to handle both memory operations and peripheral transfers through a common programmable interface.

- Independent receive and transmit state machines with intermediate FIFO buffering.
- Byte and word accesses with configurable address increments.
- Conditional transfers based on peripheral status registers, supporting UART and SPI communication.
- Programmable source and destination addresses and register offsets.
- Interrupt generation, transfer cancellation and status reporting.
- Memory-to-memory, memory-to-peripheral and peripheral-to-memory transfers.

### Bare-metal software

The accompanying C library provides an abstraction over the DMA controller's memory-mapped registers. It supports DMA configuration, UART and SPI transfers, DMA-assisted memory copy and fill operations, interrupt configuration and transfer monitoring.

The software environment was also adapted to the extended SoC's memory map and interrupt interfaces.

## Source code

| Component | Location |
| --- | --- |
| DMA RTL | [`rtl/dma/`](rtl/dma/) |
| DMA controller | [`dma.sv`](rtl/dma/dma.sv) |
| DMA configuration | [`dma_pkg.sv`](rtl/dma/dma_pkg.sv) |
| FIFO | [`dma_fifo_buffer.sv`](rtl/dma/dma_fifo_buffer.sv) |
| Interrupt handling | [`dma_interrupt_handler.sv`](rtl/dma/dma_interrupt_handler.sv) |
| DMA C driver | [`dma.c`](sw/lib/src/dma.c) |
| DMA API and register definitions | [`dma.h`](sw/lib/inc/dma.h) |
| SPI RTL | [`rtl/spi/`](rtl/spi/) |
| SoC configuration and address map | [`croc_pkg.sv`](rtl/croc_pkg.sv) |
| Software build system | [`sw/Makefile`](sw/Makefile) |
| Dependency configuration | [`Bender.yml`](Bender.yml) |

## Memory map

The following addresses are defined in this repository's `rtl/croc_pkg.sv`. In particular, the SPI and DMA ranges are additions to the original Croc address map.

| Region | Base address | Size |
| --- | --- | --- |
| Debug | `0x00000000` | 256 KiB |
| SoC control | `0x03000000` | 4 KiB |
| UART | `0x03002000` | 4 KiB |
| GPIO | `0x03005000` | 4 KiB |
| Timer | `0x0300A000` | 4 KiB |
| **SPI** | `0x0300C000` | 4 KiB |
| SRAM | `0x10000000` | 4 KiB |
| User domain | `0x20000000` | 768 MiB |
| **DMA** | `0x50000000` | 4 KiB |

## Verification and physical implementation

We used SystemVerilog testbenches, Verilator simulation and bare-metal C test programs to exercise the hardware and software together. The design was taken through synthesis, floorplanning, placement, routing and DRC/LVS checks before tape-out.

The photograph above shows the fabricated device; it is not a simulation or a layout rendering. No post-silicon performance or functional measurement results are presented in this repository's README.

## Building and simulating

The repository inherits the Croc tool flow targeting IHP's 130 nm technology. See the [upstream Croc documentation](https://github.com/pulp-platform/croc) and the [IIC-OSIC-TOOLS project](https://github.com/iic-jku/IIC-OSIC-TOOLS) for environment setup and tool dependencies.

Clone the repository:

```sh
git clone https://github.com/LionelNoussi/RIVER-Croc.git
cd RIVER-Croc
```

On Linux with Docker configured, the included environment launcher is:

```sh
./start_linux.sh
```

On ETH Zurich systems, the included environment setup is:

```sh
icdesign ihp13 -nogui
source ethz.env
```

After setting up the toolchain, the inherited Makefile provides the following targets for dependency checkout and simulation:

```sh
make checkout
make verilator
```

For QuestaSim/ModelSim, use `make vsim` instead of `make verilator`.

The synthesis and physical implementation targets are:

```sh
make yosys
make openroad
make klayout
```

Use `make help` to inspect available targets. Dependency versions are recorded in [`Bender.lock`](Bender.lock). These commands describe the inherited project flow; the current public checkout has not been independently revalidated in a clean environment for this README.

## Acknowledgements and license

RIVER-Croc builds on [Croc](https://github.com/pulp-platform/croc), developed within the [PULP Platform](https://pulp-platform.org/) collaboration between ETH Zurich and the University of Bologna. The original Croc developers and contributors retain credit for the underlying SoC, IP and tool flow. The architecture illustration above is adapted from Croc's architecture diagram to show our extensions.

This README has been rewritten for the RIVER-Croc project. For the original architecture, toolchain setup and dependency-management documentation, refer to the upstream repository.

Unless a source file states otherwise, hardware and tool scripts are distributed under the [Solderpad Hardware License v0.51](LICENSE.md), and software under [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0). Existing source-file copyright and license notices apply.
