# STM32F103C8T6 RDP Level 1 Setup, Verification, Regression, and Firmware Recovery

This repository records the hardware setup, troubleshooting, and OpenOCD workflow used to configure and verify **Read-Out Protection (RDP) Level 1** on a Blue Pill board labelled **STM32F103C8T6**. A **Raspberry Pi Pico 2 W (RP2350)** running Raspberry Pi Debug Probe firmware was used as the CMSIS-DAP SWD probe.

The protected target is the baseline for a subsequent, authorized hardware fault-injection research project. This repository documents RDP setup and verification; it does not document a voltage-glitching attack or firmware-extraction procedure.

> **Irreversible data-loss warning:** On STM32F1, changing from RDP Level 1 to Level 0 triggers a mass erase of the main Flash. This erases the application firmware. Disabling RDP does not restore the old application. Only continue with the Level 1-to-Level 0 transition when erasing main Flash is intentional and you have a firmware image/source to program afterward.

## Contents

- [Setup](#setup)
  - [Quick architecture and wiring](#quick-architecture-and-wiring)
  - [Hardware and software](#hardware-and-software)
  - [Initial UART bootloader attempt and engineering note](#initial-uart-bootloader-attempt-and-engineering-note)
  - [Configure the Pico 2 W as a CMSIS-DAP probe](#configure-the-pico-2-w-as-a-cmsis-dap-probe)
  - [Target identification before RDP configuration](#target-identification-before-rdp-configuration)
- [RDP Level 1 Lock and Verification](#rdp-level-1-lock-and-verification)
  - [Understand the two states](#understand-the-two-states)
  - [Configure RDP Level 1](#configure-rdp-level-1)
  - [Verify RDP Level 1](#verify-rdp-level-1)
- [Before-and-after verification summary](#before-and-after-verification-summary)
- [RDP Level 0 Regression and Firmware Recovery](#rdp-level-0-regression-and-firmware-recovery)
  - [Return from RDP Level 1 to Level 0 (mass erase)](#return-from-rdp-level-1-to-level-0-mass-erase)
  - [Program the supplied PC13 blink firmware](#program-the-supplied-pc13-blink-firmware)
  - [Re-enable Level 1 after programming](#re-enable-level-1-after-programming)
- [Roadmap, Safety, and Common Mistakes](#roadmap-safety-and-common-mistakes)
  - [Research roadmap](#research-roadmap)
  - [Safety and preservation](#safety-and-preservation)
  - [Common mistakes](#common-mistakes)
- [References](#references)

---

## Setup

### Quick architecture and wiring

```text
+-------------------+         USB          +--------------------------+
|   Host PC         | ===================> | Raspberry Pi Pico 2 W    |
| (Windows +        |   (CMSIS-DAP v2 /    | (RP2350 running          |
|  xPack OpenOCD)   |    VID:PID 2e8a:000c)|  debugprobe_on_pico2.uf2)|
+-------------------+                      +--------------------------+

                                                |    |     |      |
                                           Pin 3|    |Pin 4|Pin 5 |Pin 36
                                           (GND)|    |(GP2)|(GP3) |(3V3_OUT)
                                                |    |     |      |
                                                v    v     v      v
                                           +--------------------------+
                                           | [GND] [CLK] [DIO] [3.3V] |
                                           |   STM32F103 Blue Pill    |
                                           |   (BOOT0=0, BOOT1=0)     |
                                           +--------------------------+
```

**Power arrangement used in this experiment:** the Pico 2 W was powered from the PC over USB. Its `3V3(OUT)` pin (physical pin 36) supplied the Blue Pill's `3.3V` pin through the SWD header wiring. The Blue Pill was **not independently powered** in this setup.

| Blue Pill SWD header | Pico 2 W pin | Pico physical pin | Function |
|---|---|---:|---|
| `GND` | `GND` | 3 | Common ground |
| `SWCLK` | `GP2` | 4 | Serial Wire clock |
| `SWDIO` | `GP3` | 5 | Serial Wire data |
| `3.3V` | `3V3(OUT)` | 36 | Supply to Blue Pill 3.3 V rail |

Do not connect a second supply to the Blue Pill's 3.3 V rail while it is being powered from the Pico. Before reproducing this arrangement, check the target board's current requirements against the Pico 2 W 3.3 V supply capability. Keep the ground connection common.

| SWD Probe Wiring Setup | Standalone Execution Under RDP Level 1 |
| :---: | :---: |
| ![Pico 2 W to Blue Pill SWD Wiring](assets/photos/pico-bluepill-wiring.png) | ![Blue Pill PC13 LED Blinking](assets/photos/bluepill-pc13-blink.png) |

### Hardware and software

#### Hardware

- **Target:** Blue Pill board labelled STM32F103C8T6
- **Debug probe:** Raspberry Pi Pico 2 W (RP2350)
- **SWD interface:** SWCLK, SWDIO, common GND, and 3.3 V supplied from the Pico 2 W as shown above
- **Host:** Windows PC

#### Software

- Windows PowerShell 5.1
- Raspberry Pi `debugprobe_on_pico2.uf2`
- xPack OpenOCD `0.12.0+dev-02228-ge5888bda3-dirty` (build dated 2025-10-04)

<details>
<summary>View OpenOCD version screenshot</summary>

![OpenOCD Version](assets/screenshots/01-openocd-version.png)
</details>


### Initial UART bootloader attempt and engineering note

The first communication attempt used a CP210x USB-to-TTL adapter and custom Pico UART-bridge firmware connected to USART1:

| STM32 pin | USART1 signal | Adapter / bridge connection |
|---|---|---|
| PA9 | TX | RX |
| PA10 | RX | TX |
| GND | Ground | GND |

The serial format was **115200 baud, 8 data bits, even parity, 1 stop bit (8E1)**. STM32CubeProgrammer attempted to send the synchronization byte `0x7F`, but no bootloader acknowledgement (`0x79`) was received. UART bootloader communication was therefore **not established**.

#### Engineering note: what the UART failure does and does not establish

- ST's STM32F10xxx system-memory bootloader documentation lists USART1, with PA10 as RX, PA9 as TX, and 8E1 framing, for the relevant STM32F1 boot configuration. See [AN2606](https://www.st.com/resource/en/application_note/an2606-introduction-to-system-memory-boot-mode-stmicroelectronics.pdf).
- The UART timeout alone does **not** prove that the system-memory bootloader is absent. Boot selection, reset timing, wiring, interface behaviour, and differences between compatible devices remain possible factors.
- The value `0x2BA01477` reported later by OpenOCD is the **ARM Serial Wire Debug Port Identification Register (SW-DP DPIDR)**. It is not the STM32 device ID and is not, by itself, evidence that the silicon is a third-party clone.
- The MCU identification reported separately by OpenOCD was `0x20036410` (`DEV_ID = 0x410`). This is consistent with an STM32F1 medium-density device, but does not independently authenticate the silicon manufacturer or exact commercial part.

**Finding:** the original UART failure's root cause remains undetermined. SWD was adopted as the working debug and option-byte inspection interface.

### Configure the Pico 2 W as a CMSIS-DAP probe

The Pico 2 W was flashed with Raspberry Pi's `debugprobe_on_pico2.uf2` firmware using BOOTSEL mode. It then enumerated as a CMSIS-DAPv2 device.

Recorded OpenOCD output:

```text
Using CMSIS-DAPv2 interface with VID:PID=0x2e8a:0x000c
CMSIS-DAP: SWD supported
CMSIS-DAP: Interface Initialised (SWD)
CMSIS-DAP: Interface ready
```

The SWD connections and 3.3 V power arrangement are shown in [Quick architecture and wiring](#quick-architecture-and-wiring).

#### OpenOCD connection command

Run from PowerShell:

```powershell
openocd -f interface/cmsis-dap.cfg -f target/stm32f1x.cfg
```

Recorded target connection output:

```text
SWD DPIDR 0x2ba01477
[stm32f1x.cpu] Cortex-M3 r2p1 processor detected
[stm32f1x.cpu] Examination succeed
```
<details>
<summary>View SWD target connection screenshot</summary>

![SWD Connection](assets/screenshots/02-swd-connection.png)
</details>


### Target identification before RDP configuration

During the initial inspection, OpenOCD reported:

```text
device id = 0x20036410
flash size = 64 KiB
```

The device ID fields were interpreted as:

- `REV_ID = 0x2003`
- `DEV_ID = 0x410` (STM32F1 medium-density device identifier)

The halted-core context recorded by OpenOCD was:

```text
xPSR: 0x01000000
pc:   0x08000144
msp:  0x20000400
```

The initial reported Flash capacity was **64 KiB**. A later post-protection OpenOCD output reported `43690 KiB`; this is not a valid physical Flash capacity and should not be reported as such (`43690` decimal is `0xAAAA`).

---

<details>
<summary>View baseline RDP Level 0 inspection screenshot</summary>

![RDP Status Off](assets/screenshots/03-rdp-status-off.png)
</details>


## RDP Level 1 Lock and Verification

### Understand the two states

| State | Meaning | Main application Flash |
|---|---|---|
| RDP Level 0 | Read protection disabled | Can be accessed by an allowed debug/programming connection |
| RDP Level 1 | Read protection enabled | Protected against ordinary external debug reads; application can still execute normally |

For the STM32F1 family, the RDP release key is `0xA5`. Do not confuse this with values used by other STM32 families.

### Configure RDP Level 1

Only enable RDP Level 1 after the intended firmware is programmed and has been tested while RDP is Level 0.

The recorded OpenOCD STM32F1 command used was:

```powershell
openocd -f interface/cmsis-dap.cfg -f target/stm32f1x.cfg -c "init; reset halt; stm32f1x lock 0; exit"
```

A separately documented command form for the same lock operation is:

```powershell
openocd -f interface/cmsis-dap.cfg -f target/stm32f1x.cfg -c "init" -c "reset halt" -c "stm32f1x lock 0" -c "shutdown"
```

This invokes OpenOCD's STM32F1 read-protection lock operation. Then power-cycle the target so that the option-byte configuration can be reloaded. In the documented wiring, disconnecting the Pico's USB power also removes power from the Blue Pill because the Pico's `3V3(OUT)` pin supplied it.

Enabling RDP Level 1 preserves the existing main Flash application. It does not require programming the firmware again.

For STM32F1, the RDP release key for returning to the unprotected state is `0xA5`. On STM32F1, regression from RDP Level 1 to Level 0 causes a main-Flash mass erase.

<details>
<summary>View RDP Level 1 lock command screenshot</summary>

![RDP Lock](assets/screenshots/04-rdp-lock.png)
</details>


### Verify RDP Level 1

The following read-only OpenOCD command was used to inspect the active option-byte state. It is also the status query to use when checking the current RDP state later in the recovery workflow:

```powershell
openocd -f interface/cmsis-dap.cfg -f target/stm32f1x.cfg -c "init" -c "reset halt" -c "flash banks" -c "stm32f1x options_read 0" -c "shutdown"
```

From Windows PowerShell, with the Pico running `debugprobe_on_pico2.uf2` and the documented SWD wiring connected, the shorter equivalent status-query form is:

```powershell
openocd -f interface/cmsis-dap.cfg -f target/stm32f1x.cfg -c "init" -c "reset halt" -c "stm32f1x options_read 0" -c "shutdown"
```

Interpret the `read protection` line:

- `read protection: off` — RDP Level 0.
- `read protection: on` — RDP Level 1.

This is a status query. The `0` in `options_read 0` selects OpenOCD Flash bank 0; it does not request RDP Level 0.

#### Recorded verification output

```text
Info : device id = 0x20036410
Info : flash size = 43690 KiB
option byte register = 0x3fffffe
write protection register = 0xffffffff
read protection: on
watchdog: software
stop mode: no reset generated upon entry
standby mode: no reset generated upon entry
user data = 0xffff
```
<details>
<summary>View RDP Level 1 verification screenshot</summary>

![RDP Status On](assets/screenshots/05-rdp-status-on.png)
</details>


**Primary result:** OpenOCD explicitly reported `read protection: on`. This is the primary recorded evidence that RDP protection was active at the time of verification.

For STM32F1, the Flash Option Byte Register (`FLASH_OBR`) is at `0x4002201C`. Its read-protection status bit is bit 1. OpenOCD's `options_read` output reports the state derived from this status. See ST's [PM0075 programming manual](https://www.st.com/resource/en/programming_manual/pm0075-stm32f10xxx-flash-memory-programming-stmicroelectronics.pdf).

#### Post-protection read observations

A 16-byte Flash-read attempt was made with:

```powershell
openocd -f interface/cmsis-dap.cfg -f target/stm32f1x.cfg -c "init; reset halt; dump_image flash_test.bin 0x08000000 16; exit"
Format-Hex flash_test.bin
```

Recorded bytes:

```text
AA AA AA AA AA AA AA AA AA AA AA AA AA AA AA AA
```

A separate read attempt at the option-byte address `0x1FFFF800` returned:

```text
0x1ffff800: aaaaaaaa aaaaaaaa
```

These are supporting observations consistent with protected or masked debug reads. They are **not** the actual programmed RDP option-byte contents and should not be used alone to establish the protection state.

---

## Before-and-after verification summary

This table distinguishes values actually recorded from values that were not captured in the supplied terminal logs.

| Metric / observation | Before RDP configuration | After RDP configuration and power cycle |
|---|---|---|
| OpenOCD target examination | `Examination succeed` | `Examination succeed` |
| Device ID | `0x20036410` | `0x20036410` |
| Reported Flash capacity | `64 KiB` | `43690 KiB` (invalid post-protection report; not the physical capacity) |
| Core halt context | `pc: 0x08000144`, `msp: 0x20000400` recorded | Not used as the RDP verification criterion |
| `options_read 0` status | An explicit pre-lock `read protection: off` line was not included in the captured log | `read protection: on` |
| Raw read at `0x1FFFF800` | No pre-lock raw value retained in the supplied log | `aaaaaaaa aaaaaaaa` |
| 16-byte Flash dump at `0x08000000` | No pre-lock dump bytes retained in the supplied log | Sixteen `AA` bytes |

**Interpretation:** the before/after logs show a transition from an initially inspectable target (including a 64 KiB Flash-capacity report and core halt context) to an explicitly read-protected state reported by `options_read`. The pre-lock option-byte status and pre-lock Flash-dump bytes were not preserved in the supplied log, so they are intentionally not invented in this comparison.

---

## RDP Level 0 Regression and Firmware Recovery

### Return from RDP Level 1 to Level 0 (mass erase)

**This transition erases the main Flash.** The command below is included for completeness and for authorized lab recovery only. Do not run it merely to inspect the protected application or to troubleshoot an LED.

```powershell
openocd -f interface/cmsis-dap.cfg -f target/stm32f1x.cfg -c "init" -c "reset halt" -c "stm32f1x unlock 0" -c "shutdown"
```

After OpenOCD completes, power-cycle the target. Reconnect the probe and run the read-only status command in [Verify RDP Level 1](#verify-rdp-level-1). Confirm `read protection: off`.

Expected consequence: the previous main-Flash application is gone. The MCU may no longer blink an LED or produce the behaviour of the old application until new firmware is programmed.

<details>
<summary>View RDP unlock & post-erase status screenshots</summary>

![RDP Unlock Mass Erase](assets/screenshots/06-rdp-unlock-mass-erase.png)
![RDP Status After Unlock](assets/screenshots/07-rdp-status-after-unlock.png)
</details>


### Program the supplied PC13 blink firmware

The repository includes source and precompiled images under `firmware/pc13-blink/`:

- `bin/BluePill_PC13_Blink.hex` — recommended for OpenOCD programming.
- `bin/BluePill_PC13_Blink.bin` — raw binary; requires an explicit address.
- `bin/BluePill_PC13_Blink.elf` — ELF image with symbols and addresses.
- `src/main.c` and `src/linker.ld` — source and linker layout.

Program only while RDP is Level 0. From the repository root in PowerShell, run:

```powershell
openocd -f interface/cmsis-dap.cfg -f target/stm32f1x.cfg -c "program firmware/pc13-blink/bin/BluePill_PC13_Blink.hex verify reset exit"
```

OpenOCD's `program` helper writes the image, `verify` checks the programmed contents, and `reset` resets the target. A successful verification means the target contents matched the supplied image at the time of programming.

The provided image was observed to blink the onboard PC13 LED on the lab Blue Pill. Board variants can differ; check the board's LED wiring if the result differs.

<details>
<summary>View OpenOCD HEX programming & verification screenshot</summary>

![Program PC13 HEX](assets/screenshots/08-program-pc13-hex.png)
</details>


### Re-enable Level 1 after programming

Once the LED-blink application has been confirmed at Level 0, use the lock procedure in [Configure RDP Level 1](#configure-rdp-level-1). Power-cycle the board and confirm `read protection: on` using the read-only status query in [Verify RDP Level 1](#verify-rdp-level-1).

For a standalone application test, physically disconnect the Pico/debug-probe from the Blue Pill and power the Blue Pill independently through its micro-USB connector. Do not leave the Pico's 3.3 V output connected while also applying a second supply to the same target rail.

The recorded lab result was that PC13 continued blinking in this standalone arrangement with RDP Level 1 enabled.

---

## Roadmap, Safety, and Common Mistakes

### Research roadmap

- Preserve the OpenOCD verification log as the RDP Level 1 baseline.
- Document the exact target board, Pico 2 W debug-probe firmware version, OpenOCD version, and power/wiring arrangement for repeatability.
- Obtain or arrange access to a complete, documented Pico Glitcher hardware platform and suitable laboratory measurement equipment (for example, an oscilloscope and an appropriate bench supply).
- Characterize the glitching platform's trigger, reset, and target-supply monitoring behaviour using an approved, non-sensitive test setup before connecting it to the protected STM32.
- Conduct any subsequent fault-injection work only on authorized lab-owned test hardware, with a documented test plan and non-sensitive test firmware. Record observable reset, timing, and functional outcomes without treating an attempted protected-firmware read as the only success criterion.

### Safety and preservation

Do not remove target decoupling components or connect experimental switching circuitry to the protected target's supply rail without a reviewed circuit design, current-limit plan, and appropriate supervision. Do not run unlock, mass-erase, or RDP-regression commands on this target unless a full erase is explicitly intended and approved. Returning an STM32F1 from RDP Level 1 to Level 0 causes a main-Flash mass erase.

### Common mistakes

- Do not confuse `stm32f1x options_read 0` with an instruction to set RDP Level 0. The `0` selects Flash bank 0.
- Do not run `stm32f1x unlock 0` unless a main-Flash mass erase is intended.
- Do not expect old firmware to return after RDP regression. Keep its source and compiled image separately.
- Do not interpret a halted processor as a failed application. `reset halt` deliberately stops CPU execution; a subsequent `reset run` or a complete power cycle is needed to let it execute.
- Do not power the target's 3.3 V rail from both the Pico and an external supply simultaneously.
- Do not treat a successful option-byte status read as proof of application functionality. Test normal application execution separately with the debug probe disconnected.

---

## References

1. STMicroelectronics, [RM0008 — STM32F101/102/103/105/107 Reference Manual](https://www.st.com/resource/en/reference_manual/rm0008-stm32f103xx-advanced-armbased-32bit-mcus-stmicroelectronics.pdf)
2. STMicroelectronics, [PM0075 — STM32F10xxx Flash Memory Programming Manual](https://www.st.com/resource/en/programming_manual/pm0075-stm32f10xxx-flash-memory-programming-stmicroelectronics.pdf)
3. STMicroelectronics, [AN2606 — STM32 System Memory Boot Mode](https://www.st.com/resource/en/application_note/an2606-introduction-to-system-memory-boot-mode-stmicroelectronics.pdf)
4. Raspberry Pi, [Debug Probe documentation](https://www.raspberrypi.com/documentation/microcontrollers/debug-probe.html)
5. OpenOCD, [Flash commands documentation](https://openocd.org/doc/html/Flash-Commands.html)
6. OpenOCD, [STM32F1 flash driver source](https://github.com/openocd-org/openocd/blob/master/src/flash/nor/stm32f1x.c)
