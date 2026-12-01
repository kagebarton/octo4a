# Plan: Klipper host app (replacing OctoPrint)

This branch turns the app from an OctoPrint host into a Klipper host. It runs Klipper, Moonraker,
and Mainsail or Fluidd, and keeps what makes octo4a useful: the proot Linux environment, USB
serial passthrough without root, and the phone camera as a webcam over WebRTC and MJPEG.

**Decisions so far**

- OctoPrint is replaced outright. There is no OctoPrint/Klipper abstraction layer.
- The app installs alongside an existing octo4a (OctoPrint) install on the same phone. The two
  never run at the same time. Switching between them also means reflashing the printer (§6.6).
- The target printer is a Voxelab Aquila with a GD32F103RET6 board (§1). A working, tuned Marlin
  build for it lives in a separate repo (`kagebarton/Marlin`, branch `KT-Oct-2026`). It is the
  source for the Klipper config and the rollback firmware.
- Klipper firmware is always built from source, from the same commit as the host. Prebuilt
  binaries are never used (§6.6).
- The printer's DWIN screen stays on its existing cable. It is driven by our own Klipper fork: an
  MCU-side UART passthrough adapted from DGUS-reloaded, plus a new host-side DWIN module (§9).
  No extra wiring.

## 1. Target printer

Facts taken from the Marlin build (`Marlin/Configuration.h`, `Configuration_adv.h`,
`pins/stm32f1/pins_CREALITY_V4.h`), which prints correctly on this machine:

| Item | Value |
|---|---|
| Board | Voxelab Aquila (`BOARD_VOXELAB_AQUILA`, FFP0173 1.0.1 pinout) |
| MCU | GD32F103RET6. The `STM32F103RE_creality` env builds and runs on it. |
| Bootloader | Creality-style, 28 KiB offset, flashes `*.bin` from the SD card |
| Host serial | USART1 (`PA9`/`PA10`) through the board's CH340-type USB chip, 250000 baud. 500000 garbles on Linux. |
| Drivers | TMC2208 ×4 in UART mode, after a hardware mod: single-wire UART on X `PC6`, Y `PC9`, Z `PA13`, E `PA15`. StealthChop on XY and Z. |
| Probe | BLTouch (control `PB0`, sensor `PB1`), high-speed mode, offset `{4.5, 26.5, -2.77}` |
| Bed / Z | 235 × 235, Z max 250 |
| Screen | DWIN Ender-3 V2-class screen, driven by ProUI (`DWIN_LCD_PROUI`) on USART3 (`PB10`/`PB11`) at 115200. Uses MRiscoC's DWIN_SET (`9.ICO`). |
| Encoder / beeper | MCU pins on the EXP3 header: ENC `PB14`, EN1 `PB15`, EN2 `PB12`, beeper `PB13` |
| Other | Runout sensor `PA4`, part fan `PA0` (soft PWM), hotend `PA1`/`PC5`, bed `PA2`/`PC4` |

### 1.1 printer.cfg from the Marlin config

Start from upstream `config/printer-voxelab-aquila-2021.cfg` for the pins. Take the values from the
Marlin build, not the example, where they differ. This printer isn't stock.

| Marlin | Klipper |
|---|---|
| steps/mm 80 / 80 / 400 / 702 at 1/16 microstepping | `rotation_distance` 40 / 40 / 8 / ~4.558. The example's 34.406 is the stock extruder. |
| `INVERT_Z_DIR true` | `!` on the Z `dir_pin` (as the example) |
| `TEMP_SENSOR_0 11`, `TEMP_SENSOR_BED 1` | hotend `Generic 3950`, bed `EPCOS 100K B57560G104F`. The example's hotend sensor is wrong for this printer. |
| TMC currents 900 / 1000 / 700 / 800 mA RMS | `[tmc2208 stepper_*] uart_pin:` as in §1, `run_current` 0.9 / 1.0 / 0.7 / 0.8 |
| BLTouch, offset `{4.5, 26.5, -2.77}` | `[bltouch]` `x_offset` 4.5, `y_offset` 26.5, `z_offset` 2.77 (Klipper's sign is the opposite). Z endstop `probe:z_virtual_endstop`. |
| `INPUT_SHAPING` X 48.4 Hz ζ 0.20, Y 44.4 Hz ζ 0.10 | `[input_shaper]` `shaper_type: zv` with the same frequencies and damping. Re-measure once an accelerometer is available (§7). |
| `ADVANCE_K 0.22` | `pressure_advance` starting near 0.22, then re-tune |
| Runout on `PA4`, `M600` | `[filament_switch_sensor]` with a pause macro |
| UBL | `[bed_mesh]` |
| `MPCTEMP` | **Mainline Klipper has no MPC.** Use `control: pid` and run `PID_CALIBRATE` for the hotend. |

`PA13` is a debug pin. On the GD32 clone it only becomes usable as a normal pin with the "Disable
SWD at startup" firmware option (§6.6). Without it, the Z driver's UART won't respond.

## 2. What already exists

- **WebRTC signaling already speaks camera-streamer's protocol.**
  `camera/MJpegServer.kt` `/webrtc` accepts both the client-offers flow and the
  `request` → server offer → `answer` flow. Mainsail's and Fluidd's "WebRTC (camera-streamer)"
  webcam type uses this protocol, so the camera needs no code changes.
- **The serial bridge already handles what pyserial does.** `cpp/ioctl-hook.c` intercepts the
  `TCGETS2`/`TCSETS2` custom-baud ioctls and `TIOCMBIS`. See §6.3 for how 250000 baud actually
  gets through, and for a hook filename mismatch that affects extensions.
- **`scripts/setup-klipper-moonraker.sh`** installs Klipper, Moonraker, Mainsail, and nginx as an
  extension. It is the starting point for the spike and for the rootfs build.

## 3. What stays, changes, and goes

| Area | Keep | Change | Remove |
|---|---|---|---|
| proot Alpine rootfs, `BootstrapRepository.runCommand` | ✔ | Ship a rootfs with the Klipper stack prebuilt | |
| Serial bridge (`vsp-pty`, `VirtualSerialDriver`, ioctl hook) | ✔ | Pass DTR clear through; survive USB re-enumeration; explicit baud handling (§6.3) | |
| Camera service, WebRTC, MJPEG, snapshot | ✔ | Nothing | |
| Foreground service, wakelock, boot receiver, SSH, extensions, FIFO event pipe | ✔ | Rename the OctoPrint-specific parts | |
| `OctoPrintHandlerRepository` | | Becomes `PrinterStackRepository` (supervisord, Moonraker status) | |
| OctoPrint `config.yaml` writing, `comm-fix.py`, plugin extras, log scraping for "Listening on" | | | ✔ |
| `PrinterProber` (identifies Marlin-style firmware) | | Only used to detect that the board still runs Marlin, so the app can say "flash Klipper firmware" instead of klippy timing out (§6.6) | |

## 4. Runtime architecture

```
┌──────────────────────────── Android app (Kotlin) ────────────────────────────┐
│ PrinterStackService (foreground)                                             │
│   ├─ PrinterStackRepository ── starts/stops supervisord, polls Moonraker API │
│   ├─ VirtualSerialDriver ◄── USB OTG (usb-serial-for-android)                │
│   ├─ CameraService ── NanoHTTPD :5001  /webrtc /mjpeg /snapshot              │
│   └─ FIFOEventRepository ◄── /eventPipe (restart/shutdown/DTR/baud events)   │
└───────────────┬───────────────────────────────▲──────────────────────────────┘
                │ proot                          │ pty  /dev/ttyOcto4a
┌───────────────▼───────────────────────────────┴──────────────────────────────┐
│ Alpine rootfs                                                                │
│   supervisord                                                                │
│    ├─ klippy.py  (LD_PRELOAD ioctl-hook) ──serial──► /dev/ttyOcto4a          │
│    │      └─ klippy.sock (UDS)                                               │
│    ├─ moonraker.py :7125 ──► klippy.sock                                     │
│    └─ nginx :<web port>                                                      │
│          /            → mainsail/ or fluidd/ (static)                        │
│          /websocket, /printer, /server, /machine, /access, /api → :7125      │
│          /webcam/     → 127.0.0.1:5001 (app camera server)                   │
│  printer_data/ is bind-mounted from external storage (/mnt/external)         │
└──────────────────────────────────────────────────────────────────────────────┘
```

The screen needs nothing here. Its traffic rides inside Klipper's own protocol on the same serial
link (§9).

## 5. Installing alongside octo4a

Android needs a different `applicationId` for two apps to share a phone. Changing that one line is
not enough.

- **Hardcoded `/data/data/com.octo4a/files` paths.** These appear in `BootstrapRepository`,
  `FIFOEventRepository`, `OctoPrintService`, `InitialActivity`, `OctoPrintHandlerRepository`, and
  the native `vsp-pty.cpp` (the serialpipe symlink and the eventPipe fifo). Derive them all from
  `context.filesDir`, and pass the base path to the native code over JNI. Keep the Kotlin package
  and `namespace` as `com.octo4a`, because the JNI symbol names depend on them, not on
  `applicationId`.
- **The package name may be baked into rootfs binaries.** `bootstrap-builder/replace_paths.go`
  patches `com.termux` → `com.octo4a` byte-for-byte, so the replacement must be the same length.
  Pick a 10-character id (for example `com.klip4a`), and make the target package a build parameter.
- **The printer's firmware is shared too.** The OctoPrint app needs Marlin on the board and this
  app needs Klipper. Switching apps means an SD-card reflash. Keep a known-good Marlin `.bin` with
  the Klipper one.
- **Resources shared even when the apps run at different times**

  | Resource | Handling |
  |---|---|
  | Start on boot | Off by default in this app, so a reboot doesn't start both apps |
  | USB "always open with" prompt | Users should not tick "always" for either app |
  | Web port | Different from OctoPrint's 5000. Frontend settings and service-worker caches are per host:port |
  | SSH port | Different default. Each install has its own host keys |
  | Camera port 5001 | Can be shared, since only one app holds the camera |
  | Storage | `getExternalFilesDir` is already per package. Rename the `/sdcard/OctoPrint` link |
  | App name, icon, update-check repo | Distinct |

## 6. Components

### 6.1 Prebuilt rootfs

Building on the phone is slow and fragile: Klipper's `chelper` needs gcc, and Moonraker
dependencies such as `streaming-form-data`, `lmdb`, and `libnacl` are C extensions. Instead, a CI
job (GitHub Actions with `qemu-user-static`) builds a rootfs zip per architecture, aarch64 first,
and publishes it as a GitHub release. The existing `GithubRepository` / `BootstrapItem` install
flow downloads it.

Build inputs:

- target Android package name (§5)
- **Klipper repo and ref.** This starts as mainline. Later it becomes our fork with the DWIN
  screen support (§9).
- Moonraker ref, plus Mainsail and Fluidd release versions, pinned together

Contents:

- `~/klipper` with `chelper/c_helper.so` prebuilt, and `~/klippy-env`
- `~/moonraker` and `~/moonraker-env`
- `nginx`, `supervisor`, `git`, `dropbear`, `ttyd`
- `~/mainsail` and `~/fluidd`
- `ioctl-hook.so`
- default configs for Moonraker, nginx, and supervisord
- `gcc-arm-none-eabi` for building MCU firmware on the phone later (§6.6). This could be a
  separate download.

The same CI run also builds the printer firmware (§6.6), so each release's rootfs and `.bin` come
from one Klipper commit.

The setup script stays as a development fallback.

### 6.2 Process supervision

`supervisord` runs inside proot and supervises klippy, Moonraker, and nginx. It restarts crashes
and writes per-service logs to `printer_data/logs`.

- Moonraker uses `[machine] provider: supervisord_cli` and `validate_service: False`, so the
  frontends' "restart Klipper/Moonraker" buttons work without systemd.
- The app only starts and stops supervisord. It reads service state from `supervisorctl` or the
  XML-RPC socket.
- `shutdown`/`reboot` shims on the rootfs `PATH` write `restartServer`/`stopServer` events to
  `/eventPipe`. The existing FIFO handler then restarts or stops the stack, so the frontends'
  host power buttons work.
- `update_manager` covers the frontends and our Klipper fork. Python dependency changes ship as a
  new rootfs, not as pip upgrades on the phone. An `update_manager` update of the Klipper fork
  also needs new MCU firmware (§6.6), so it is pinned rather than auto-updated.

### 6.3 Serial passthrough

`/dev/ttyOcto4a` is Klipper's `[mcu] serial:`, with `baud: 250000`.

1. **Baud rate, as it works today.** 250000 isn't a standard termios rate, so pyserial sets it
   with `TCSETS2`. The hook swallows that call and posts a `customBaud` event, which nothing
   handles. The USB side still gets 250000 only because `getBaudrate()` in `vsp-pty.cpp` maps any
   unknown speed to 250000 in its `default:` case. That's right for this printer by accident. Any
   other custom rate would silently become 250000. Pass the real rate from the `TCSETS2` argument
   instead.
2. **Hook filename mismatch.** OctoPrint is started with
   `LD_PRELOAD=/home/octoprint/ioctl-hook.so`, but `ExtensionsRepository` preloads
   `/home/octoprint/ioctlHook.so`. The spike runs Klipper through the setup script as an
   extension. On the phone, check which file exists. If only one does, extensions run without the
   hook, and klippy's `flock` and modem-control ioctls hit the pty unpatched.
3. **DTR/RTS.** Hook `TIOCMBIC` as well as `TIOCMBIS`, and pass the real levels to
   `port.dtr`/`port.rts` instead of always setting them. The Aquila's USART bridge doesn't reset
   the MCU on DTR, so this printer uses `restart_method: command`. Other boards need DTR for
   `restart_method: arduino`.
4. **USB re-enumeration.** `FIRMWARE_RESTART` on native-USB MCUs makes the device detach and
   reattach. The Aquila doesn't do this, because the CH340 stays enumerated. Keep the pty open
   while the USB side reconnects anyway, so klippy sees a stall, not a vanished device. Add a
   `USB_DEVICE_ATTACHED` filter that includes Klipper's `1d50:614e`, so Android re-grants
   permission without a dialog.
5. **Latency and jitter.** Measure bridge round-trip times against a PC on the same board
   (Klipper's `srtt` and `bytes_retransmit` stats). Screen traffic shares this link (§9).
6. **Later: multiple MCUs.** Use N ptys, ideally named like `/dev/serial/by-id/usb-Klipper_*` so
   configs from a Pi work unchanged. This covers toolhead boards, USB accelerometer boards, and
   USB-CAN bridges in usb2can mode. The screen no longer depends on this (§9).

### 6.4 Camera

No code change. nginx proxies `/webcam/` to the app's camera server, and the default
`moonraker.conf` registers it:

```ini
[webcam phone]
service: webrtc-camerastreamer
stream_url: /webcam/webrtc
snapshot_url: /webcam/snapshot
```

The URLs are relative, so there is no hardcoded IP and no CORS, and they still work when the
phone's IP changes. Timelapse can use `/webcam/snapshot`.

### 6.5 Frontend

Ship both Mainsail (the default) and Fluidd. Switching rewrites nginx's `root` and runs
`nginx -s reload`. Ports below 1024 aren't available without root (see §5 for choosing the port).
`WebinterfaceActivity` loads `http://localhost:<port>`.

### 6.6 Printer firmware

Previous attempts with prebuilt Klipper binaries never got a connection. The likely causes are
all things a prebuilt can get wrong for this board without any visible error:

- a build for a different Aquila MCU (N32G452, or the HC32F460 boards)
- the wrong bootloader offset, or USB instead of USART1 as the interface
- a baud rate that doesn't match `printer.cfg`
- a flash that silently didn't take, so the board still runs Marlin and answers klippy with text
- firmware from a different Klipper version than the host

So the firmware is always built from source, from the same commit as the host, with a config
committed to this repo.

**Build config** (`firmware/aquila-gd32f103.config`, applied with `make olddefconfig`):

| menuconfig option | Value |
|---|---|
| Micro-controller architecture | STMicroelectronics STM32 |
| Processor model | STM32F103 |
| Enable extra low-level configuration options | yes |
| Disable SWD at startup (for GigaDevice stm32f103 clones) | **yes.** Frees `PA13` for the Z driver's UART (§1.1). |
| Bootloader offset | 28KiB bootloader |
| Clock reference | 8 MHz crystal |
| Communication interface | Serial (on USART1 PA10/PA9) |
| Baud rate | 250000 |
| Screen UART (fork only, §9) | USART3 (`PB10`/`PB11`), 115200 |

**Where it's built.** The rootfs CI job (§6.1) runs `make` with that config and publishes
`klipper-<commit>.bin` in the same release. Every build gets a unique filename, like the Marlin
builds already do, so the SD bootloader doesn't skip it as already flashed. Later, the app can
build it on the phone with `gcc-arm-none-eabi` from the rootfs's own checkout, and offer the `.bin`
for download.

**Flashing.** Copy the `.bin` to the SD card and power-cycle, as with Marlin. Flashing over the
serial bridge isn't possible, because the bootloader only reads the SD card.

**Proving the connection, one layer at a time.** Don't test the firmware through the phone first.

1. On a PC, with the printer on USB: `klippy/console.py -b 250000
   /dev/serial/by-id/usb-1a86_USB_Serial-if00-port0`. If it connects and prints the MCU's
   identify data, the firmware, bootloader offset, interface, and baud are all right.
2. On the PC: full klippy with the §1.1 `printer.cfg`. Home, heat, check the TMC drivers with
   `DUMP_TMC`.
3. On the phone, through the bridge. Only bridge problems are left at this point.

**Detecting Marlin.** If klippy can't identify the MCU, the app sends `M115` through the bridge.
If Marlin answers, the app says so and offers the Klipper `.bin` instead of showing a timeout.

**Rollback.** Keep the last print-verified Marlin `.bin` from the Marlin repo with the Klipper
one. Reflashing it and opening the OctoPrint app restores the old setup.

### 6.7 Android app layer

- `PrinterStackRepository` exposes a `StateFlow` with the state of supervisord, klippy, Moonraker,
  and nginx, plus Klipper's state (`ready`/`startup`/`error`/`shutdown`). It gets these from
  Moonraker's `/server/info` and `/printer/info`, or its websocket, not from logs.
- `OctoPrintService` becomes `PrinterStackService`. The wakelock, notification, and FIFO handling
  stay.
- `ServerFragment` shows Klipper's state and error message.
- First run: install the rootfs, pick a frontend, then write a starter `printer.cfg`. For the
  Aquila, ship the §1.1 config as a profile. Otherwise write a minimal config with
  `[mcu] serial: /dev/ttyOcto4a`, `[virtual_sdcard]`, `[display_status]`, `[pause_resume]`, and
  the frontend's macro include.

### 6.8 Storage

`printer_data/{config,gcodes,logs,database}` lives in the app's external files directory,
bind-mounted at `/mnt/external`, so it survives a rootfs reinstall and file managers can reach it.
`comms/` (the `klippy.sock` socket) stays inside the rootfs, because sockets may not work on
external storage.

## 7. Risks

1. **A timing-sensitive host on Android.** klippy shuts down ("Timer too close", "Lost
   communication with MCU") if the host stalls for a few hundred ms. Doze, background throttling,
   and scheduling on little cores are worse than on a Pi. Mitigations: the foreground service, the
   wakelock, a battery-optimization exemption, and long soak prints that watch `srtt`/retransmits.
   **This decides whether the project works, and the spike tests it first.**
2. **Serial bridge latency** (§6.3). Screen traffic adds load on the same link (§9).
3. **Moonraker without systemd or dbus** inside proot. Pin known-good commits.
4. **Input shaping.** A phone has no SPI, so measuring needs an accelerometer on its own USB MCU,
   which needs multi-MCU support. Until then, the frequencies already measured for Marlin (§1.1)
   are enough.
5. **Features Marlin has and Klipper lacks.** MPC hotend control (PID instead), and the screen until
   §9 is done. The printer works without the screen, but it is dark.
6. **Maintaining the fork** (§9). Every upstream Klipper update needs a rebase, a new firmware
   build, and a reflash.

## 8. Phases

0. **Coexistence.** New applicationId. Runtime-derived paths in Kotlin and C++. A rootfs built for
   the new package.
1. **Spike.** Build the firmware from source (§6.6) and prove it on a PC first. Then run mainline
   Klipper through the existing setup script on the phone, after fixing the hook filename (§6.3).
   Measure timing, run a multi-hour print, and check re-enumeration handling. Go or no-go.
2. **Make it the main stack.** A rootfs with a configurable Klipper source, supervisord, nginx with
   the camera proxy, a Moonraker webcam entry, a frontend picker, the firmware built in the same
   CI run, and the OctoPrint code removed.
3. **Hardening.** Explicit baud handling, DTR clear, reconnecting across re-enumeration, the USB
   device filter, Marlin detection, status from Moonraker, autostart off by default, and the
   battery-optimization prompt.
4. **DWIN screen** (§9). The MCU passthrough first, then the host-side UI. In-app firmware builds.
5. **Later.** Multiple MCUs with by-id names, an accelerometer, timelapse.

## 9. The DWIN screen on Klipper

### 9.1 Why DGUS-reloaded doesn't fit as is

[DGUS-reloaded-Klipper](https://github.com/Desuuuu/DGUS-reloaded-Klipper) targets T5UID1 "DGUS II"
screens such as the CR-10S Pro's. Those screens run a UI defined in their own firmware, and the
host reads and writes variables in them. The Aquila's screen is the Ender-3 V2-class DWIN that
Marlin's ProUI drives with drawing commands (§1). Its UI lives entirely in the printer firmware,
so DGUS-reloaded's pages, variables, and routines don't apply.

### 9.2 What carries over from Desuuuu's fork

The [Klipper fork](https://github.com/Desuuuu/klipper) (`dgus-reloaded` branch, archived, last
upstream merge Aug 2022) has two separate parts:

1. **An MCU-side UART passthrough** (`src/generic/t5uid1/serial_irq.c`, `src/stm32/t5uid1/`,
   about 250 lines). It configures a second UART and adds `config_t5uid1`, `t5uid1_write` (host to
   screen) and `t5uid1_received` (screen to host). It also has a watchdog: if the host stops
   sending `t5uid1_ping`, the MCU sends a preset frame to the screen by itself. It knows nothing
   about the UI. Only its framing is DGUS-specific: `5A A5 len cmd …` on send, and the receive
   parser.
2. **A host-side DGUS UI** (`klippy/extras/t5uid1/`, `dgus_reloaded/*.cfg`). This doesn't carry
   over.

So the work is a new display module built on part 1's transport, not a port of DGUS-reloaded.

### 9.3 Why this screen suits that design

From Marlin's `lcd/dwin/common/dwin_api.cpp` and the pins file:

- **The screen only receives drawing commands.** Each frame is `AA <cmd> <args> CC 33 C3 3C` at
  115200 baud. The only thing read back is a startup handshake. The MCU side needs a raw-byte send
  and a trivial receive, which is simpler than DGUS.
- **The knob isn't on the UART.** The encoder and beeper are MCU pins on the EXP3 header (§1).
  Klipper's `buttons.py` already decodes rotary encoders from MCU pins, so the host module uses it
  unchanged.
- **The screen stays on USART3 on its existing cable.** Klipper's host link stays on USART1, so
  nothing is shared.
- **The icons and fonts are already on the screen**, in MRiscoC's DWIN_SET (`9.ICO`), the same set
  ProUI uses. A Klipper UI draws the same icons by ID, with no screen reflash.

### 9.4 Work

| Piece | Size | Source |
|---|---|---|
| MCU: rebase the UART passthrough onto current Klipper and add `AA … CC 33 C3 3C` raw framing. Kconfig for USART3 on STM32F103. | small | Desuuuu's `src/` + Marlin `dwin_api.cpp` |
| MCU: buffer frames split across messages. A text-draw frame can be about 100 bytes, but a Klipper message holds at most 64, so the MCU collects chunks until the tail arrives. | small | new |
| MCU watchdog: on host loss, draw a "Klipper disconnected" screen | small | Desuuuu's timeout mechanism |
| Host: Python port of the drawing primitives (text, icons, rectangles, lines, area copy) | ~540 lines of C++, mechanical | `dwin_api.cpp` |
| Host: the UI (status screen, menus, print/temperature/move, mesh view), driven by Klipper's printer objects | **the bulk of the work** | ProUI's `dwin.cpp` is 4,800 lines tied to Marlin internals. Use it for layout and icon IDs, not as code to port. |

Community projects already run E3V2 screens with Klipper using a Python port of Marlin's DWIN
drawing code. They talk to the screen over a separate host serial port, which needs extra wiring.
Swapping their transport for the MCU passthrough could save most of the UI work. Check their state
and licences before depending on one.

### 9.5 Order and risks

1. **Proof first.** Rebase only the MCU passthrough, flash it, and have a few lines of klippy code
   complete the handshake and draw one string and one icon. Do this on the PC (§6.6 step 2), then
   through the phone.
2. **Bandwidth.** Screen traffic shares the 250000-baud host link, and the phone bridge, with step
   commands. Status updates are small, but a full menu redraw is a few KB. Rate-limit redraws, and
   watch `bytes_retransmit` during a print with the screen active.
3. Once the fork boots on the printer, the rootfs build (§6.1) points its Klipper source at it, the
   firmware build (§6.6) uses the same checkout, and `update_manager` tracks it.
