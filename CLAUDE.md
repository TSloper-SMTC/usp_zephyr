# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

USP for Zephyr (v1.1.1) is an out-of-tree Zephyr RTOS module integrating Semtech's Unified Software Platform (USP) for fourth-generation LoRa technology with multi-protocol radio support. It operates as a Zephyr module using the west manifest system.

## Build Commands

All builds must run from the **workspace root** (one level up: `zephyr-workspaces/usp-zephyr-workspace/`), not from within `usp_zephyr/`.

```bash
# Build a sample (from workspace root)
west build --pristine --board <board> --shield <shield> usp_zephyr/samples/usp/<category>/<sample>

# Example: periodical_uplink on Xiao nRF54L15 + WIO-LR2021
west build --pristine --board xiao_nrf54l15/nrf54l15/cpuapp --shield semtech_wio_lr2021 usp_zephyr/samples/usp/lbm/periodical_uplink

# Flash
west flash --runner pyocd

# Pass extra CMake flags
west build --pristine --board <board> --shield <shield> <sample_path> -- -DEXTRA_CFLAGS="-DSOME_FLAG=VALUE"
```

### Common Board Identifiers

| Board | `--board` value |
|-------|----------------|
| Xiao nRF54L15 | `xiao_nrf54l15/nrf54l15/cpuapp` |
| Xiao ESP32S3 | `xiao_esp32s3/esp32s3/procpu` |
| Nucleo-L476RG | `nucleo_l476rg/stm32l476xx` |
| Nucleo-U575ZI-Q | `nucleo_u575zi_q/stm32u575xx` |
| nRF52840 DK | `nrf52840dk/nrf52840` |
| nRF54L15 DK | `nrf54l15dk/nrf54l15/cpuapp` |

### Common Shield Identifiers

| Shield | `--shield` value |
|--------|-----------------|
| WIO-LR2021 | `semtech_wio_lr2021` |
| WIO-LR2022 | `semtech_wio_lr2022` |
| LR1110 | `semtech_lr1110mb1xxs` |
| LR1120 | `semtech_lr1120mb1xxs` |
| SX1261 | `semtech_sx1261mb2bas` |
| LoRa Plus Expansion Board | `semtech_loraplus_expansion_board` |

Some boards require stacking multiple shields (e.g., Nucleo boards need `--shield semtech_mbed_wio_interface --shield semtech_wio_lr2021`).

## Architecture

### Module Structure

This is a Zephyr module (registered via `zephyr/module.yml`). The `west.yml` manifest pins Zephyr v4.3.0 and pulls the USP library as a submodule at `modules/lib/usp`.

### Key Directories

- **`drivers/usp/`** - Radio HAL drivers for three transceiver families: LR11xx, LR20xx, SX126x. Each has `*_board.c` (init), `*_hal.c` (SPI/GPIO), `*_ral_bsp.c` (radio abstraction layer).
- **`subsys/usp/`** - USP subsystem: thread management (`zephyr_usp_thread.c`), initialization (`zephyr_usp_initialization.c`), platform helpers. The USP/RAC thread is the core execution context.
- **`subsys/lbm/`** - LoRa Basics Modem feature configuration (Kconfig only, sources are in the USP submodule).
- **`modules/`** - CMake integration for external libraries: `lora_basics_modem/` (extensive build config in `common.cmake`), `usp/` (RAC library + per-driver cmake), `smtc_modem_hal/` (modem HAL), `usp_drivers/` (per-driver build files).
- **`boards/shields/`** - Shield definitions with DTS overlays and Kconfig for each radio board variant.
- **`dts/bindings/usp/`** - Device tree bindings (YAML) for all supported radio transceivers. These define SPI config, GPIO pins, RF calibration tables, TX power config.
- **`include/zephyr/usp/`** - Public API headers. `smtc_zephyr_usp_api.h` is the main entry point.
- **`samples/usp/`** - Three categories: `lbm/` (LoRaWAN), `rac/` (low-level radio), `sdk/` (radio testing/certification).

### Threading Model

USP uses a dedicated RAC (Radio Access Controller) thread for all radio operations. Applications interact via message queues (default) or mutexes (`CONFIG_USP_THREADS_MUTEXES`). The threading model is configurable between cooperative (default) and preemptive modes via `prj.conf`. See `doc/THREAD_MANAGEMENT.md` for details.

### Configuration System

Configuration flows through three layers:
1. **Kconfig** (`prj.conf`) - Feature flags, thread config, regional params, LBM services
2. **Device Tree** (`.overlay` files in `boards/` per sample) - Hardware pin mapping, RF calibration, transceiver properties
3. **CMake** (`modules/lora_basics_modem/common.cmake`) - Compile definitions via `lbm_compile_definitions` INTERFACE library. Samples link against this.

### Sample Structure Pattern

Every sample follows: `CMakeLists.txt` + `prj.conf` + `src/main.c` + `boards/<board>.overlay`. The CMakeLists.txt is minimal (typically links `lbm_compile_definitions`). Board-specific DTS overlays live alongside each sample.

### Driver Selection

Drivers are auto-selected based on device tree: e.g., `DT_HAS_SEMTECH_LR1110_ENABLED` triggers LR11xx driver compilation. The shield overlay defines which transceiver is present.

## Key Kconfig Options

- `CONFIG_LORA_BASICS_MODEM_DRIVERS` - Enable radio drivers
- `CONFIG_USP` - Enable USP subsystem
- `CONFIG_USP_MAIN_THREAD` - Run USP/RAC in its own thread
- `CONFIG_USP_LORA_BASICS_MODEM` - Include LoRa Basics Modem over USP/RAC
- `CONFIG_USP_MAIN_THREAD_STACK_SIZE` - Default 4096
- `CONFIG_USP_MAIN_THREAD_PRIORITY` - Default 2

## Serial Output

Default: 115200 baud, 8N1, no flow control. Logs use Zephyr's logging API with ANSI color (disable via `CONFIG_LOG_BACKEND_SHOW_COLOR=n`).

## No CI/CD or Test Framework

There is no automated test infrastructure (no twister, no pytest, no CI pipeline). Validation is manual against physical hardware.
