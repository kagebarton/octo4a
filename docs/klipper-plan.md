# Plan: Klipper host app (replacing OctoPrint)

This branch turns the app from an OctoPrint host into a Klipper host. It runs Klipper, Moonraker,
and Mainsail or Fluidd, and keeps what makes octo4a useful: the proot Linux environment, USB
serial passthrough without root, and the phone camera as a webcam over WebRTC and MJPEG.

**Decisions so far**

- OctoPrint is replaced outright. There is no OctoPrint/Klipper abstraction layer.
- The app installs alongside an existing octo4a (OctoPrint) install on the same phone. The two
  never run at the same time.
- Later, the printer's DWIN touchscreen will be driven through DGUS-reloaded. The plan is to rebase
  its Klipper fork onto current upstream Klipper (see §8).

## 1. What already exists

- **WebRTC signaling already speaks camera-streamer's protocol.**
  `camera/MJpegServer.kt` `/webrtc` accepts both the client-offers flow and the
  `request` → server offer → `answer` flow. Mainsail's and Fluidd's "WebRTC (camera-streamer)"
  webcam type uses this protocol, so the camera needs no code changes.
- **The serial bridge already handles what pyserial does.** `cpp/ioctl-hook.c` intercepts the
  `TCGETS2`/`TCSETS2` custom-baud ioctls and `TIOCMBIS`.
- **`scripts/setup-klipper-moonraker.sh`** installs Klipper, Moonraker, Mainsail, and nginx as an
  extension. It is the starting point for the spike and for the rootfs build.

## 2. What stays, changes, and goes

| Area | Keep | Change | Remove |
|---|---|---|---|
| proot Alpine rootfs, `BootstrapRepository.runCommand` | ✔ | Ship a rootfs with the Klipper stack prebuilt | |
| Serial bridge (`vsp-pty`, `VirtualSerialDriver`, ioctl hook) | ✔ | Pass DTR clear through; survive USB re-enumeration; multiple ports later | |
| Camera service, WebRTC, MJPEG, snapshot | ✔ | Nothing | |
| Foreground service, wakelock, boot receiver, SSH, extensions, FIFO event pipe | ✔ | Rename the OctoPrint-specific parts | |
| `OctoPrintHandlerRepository` | | Becomes `PrinterStackRepository` (supervisord, Moonraker status) | |
| OctoPrint `config.yaml` writing, `comm-fix.py`, plugin extras, log scraping for "Listening on" | | | ✔ |
| `PrinterProber` (identifies Marlin-style firmware) | | | ✔ (a Klipper MCU doesn't answer those probes) |

## 3. Runtime architecture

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

## 4. Installing alongside octo4a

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

## 5. Components

### 5.1 Prebuilt rootfs

Building on the phone is slow and fragile: Klipper's `chelper` needs gcc, and Moonraker
dependencies such as `streaming-form-data`, `lmdb`, and `libnacl` are C extensions. Instead, a CI
job (GitHub Actions with `qemu-user-static`) builds a rootfs zip per architecture, aarch64 first,
and publishes it as a GitHub release. The existing `GithubRepository` / `BootstrapItem` install
flow downloads it.

Build inputs:

- target Android package name (§4)
- **Klipper repo and ref.** This starts as mainline. Later it becomes our rebased DGUS fork (§8).
- Moonraker ref, plus Mainsail and Fluidd release versions, pinned together

Contents:

- `~/klipper` with `chelper/c_helper.so` prebuilt, and `~/klippy-env`
- `~/moonraker` and `~/moonraker-env`
- `nginx`, `supervisor`, `git`, `dropbear`, `ttyd`
- `~/mainsail` and `~/fluidd`
- `ioctl-hook.so`
- default configs for Moonraker, nginx, and supervisord
- `gcc-arm-none-eabi` for building MCU firmware (§5.6). This could be a separate download.

The setup script stays as a development fallback.

### 5.2 Process supervision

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
  new rootfs, not as pip upgrades on the phone.

### 5.3 Serial passthrough

`/dev/ttyOcto4a` is Klipper's `[mcu] serial:`.

1. **DTR/RTS.** Hook `TIOCMBIC` as well as `TIOCMBIS`, and pass the real levels to
   `port.dtr`/`port.rts` instead of always setting them. This is needed for
   `restart_method: arduino`.
2. **USB re-enumeration.** `FIRMWARE_RESTART` on native-USB MCUs makes the device detach and
   reattach. Keep the pty open while the USB side reconnects, so klippy sees a stall, not a vanished
   device. Add a `USB_DEVICE_ATTACHED` filter that includes Klipper's `1d50:614e`, so Android
   re-grants permission without a dialog.
3. **Latency and jitter.** Measure bridge round-trip times against a Raspberry Pi on the same board
   (Klipper's `srtt` and `bytes_retransmit` stats).
4. **Later: multiple MCUs.** Use N ptys, ideally named like `/dev/serial/by-id/usb-Klipper_*` so
   configs from a Pi work unchanged. This covers toolhead boards, USB accelerometer boards, and
   USB-CAN bridges in usb2can mode.

### 5.4 Camera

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

### 5.5 Frontend

Ship both Mainsail (the default) and Fluidd. Switching rewrites nginx's `root` and runs
`nginx -s reload`. Ports below 1024 aren't available without root (see §4 for choosing the port).
`WebinterfaceActivity` loads `http://localhost:<port>`.

### 5.6 Android app layer

- `PrinterStackRepository` exposes a `StateFlow` with the state of supervisord, klippy, Moonraker,
  and nginx, plus Klipper's state (`ready`/`startup`/`error`/`shutdown`). It gets these from
  Moonraker's `/server/info` and `/printer/info`, or its websocket, not from logs.
- `OctoPrintService` becomes `PrinterStackService`. The wakelock, notification, and FIFO handling
  stay.
- `ServerFragment` shows Klipper's state and error message.
- First run: install the rootfs, pick a frontend, then write a starter `printer.cfg` with
  `[mcu] serial: /dev/ttyOcto4a`, `[virtual_sdcard]`, `[display_status]`, `[pause_resume]`, and the
  frontend's macro include.
- **Firmware.** Flashing over the serial bridge isn't practical, because DFU and bootloaders need
  raw USB. At first, flash from a PC. Later, build firmware in the rootfs (`make menuconfig` and
  `make` from the same Klipper checkout as the host), and offer the `.bin` for download or for an
  SD card. Host and MCU must come from the same commit, and §8 depends on this.

### 5.7 Storage

`printer_data/{config,gcodes,logs,database}` lives in the app's external files directory,
bind-mounted at `/mnt/external`, so it survives a rootfs reinstall and file managers can reach it.
`comms/` (the `klippy.sock` socket) stays inside the rootfs, because sockets may not work on
external storage.

## 6. Risks

1. **A timing-sensitive host on Android.** klippy shuts down ("Timer too close", "Lost
   communication with MCU") if the host stalls for a few hundred ms. Doze, background throttling,
   and scheduling on little cores are worse than on a Pi. Mitigations: the foreground service, the
   wakelock, a battery-optimization exemption, and long soak prints that watch `srtt`/retransmits.
   **This decides whether the project works, and the spike tests it first.**
2. **Serial bridge latency** (§5.3).
3. **Moonraker without systemd or dbus** inside proot. Pin known-good commits.
4. **Input shaping.** A phone has no SPI, so only accelerometers on their own USB MCU work, which
   needs multi-MCU support.
5. **Maintaining the DGUS fork** (§8). Every upstream Klipper update needs a rebase.

## 7. Phases

0. **Coexistence.** New applicationId. Runtime-derived paths in Kotlin and C++. A rootfs built for
   the new package.
1. **Spike.** Mainline Klipper through the existing setup script on a real phone and board. Measure
   timing, run a multi-hour print, and check DTR and re-enumeration. Go or no-go.
2. **Make it the main stack.** A rootfs with a configurable Klipper source, supervisord, nginx with
   the camera proxy, a Moonraker webcam entry, a frontend picker, and the OctoPrint code removed.
3. **Hardening.** DTR clear, reconnecting across re-enumeration, the USB device filter, status from
   Moonraker, autostart off by default, and the battery-optimization prompt.
4. **DGUS display** (§8). Firmware builds in the app, then the rebased fork.
5. **Later.** Multiple MCUs with by-id names, timelapse.

## 8. DGUS display (DGUS-reloaded on current Klipper)

[DGUS-reloaded-Klipper](https://github.com/Desuuuu/DGUS-reloaded-Klipper) has two parts:

- display firmware, flashed from an SD card
- a [Klipper fork](https://github.com/Desuuuu/klipper) (`dgus-reloaded` branch) that adds a
  `[t5uid1]` host module and MCU-side support for driving the display

The display hangs off a UART on the printer mainboard, set up in the fork's `menuconfig`. The host
config takes no serial port:

```ini
[t5uid1]
firmware: dgus_reloaded
```

So the display needs no host-side serial port, and the bridge design in §5.3 is unchanged.

Both repos are archived. The fork last merged upstream in Aug 2022, and its last commit was in
May 2023 ("t5uid1: Improve Python 3 compatibility"). The repo also links an unreviewed discussion
(#74) about a newer test version.

**Approach: keep our own rebased fork**

- Fork Klipper3d/klipper and add a `dgus-reloaded` branch. Rebase Desuuuu's t5uid1 commits onto
  current `master`, keeping them a small, separate patch set that is easy to rebase again.
- Expect conflicts in the MCU serial code, which changed upstream after 2022 (STM32, and HC32F460
  support added since), and in klippy's module and API conventions. Check discussion #74 first, in
  case it already contains a newer port.
- Once the rebased fork boots on the target printer, the rootfs build (§5.1) points its Klipper
  source at the fork, the in-app firmware build uses the same checkout, and `update_manager`
  tracks the fork.
- Then current Moonraker, Mainsail, and Fluidd work without pinning to 2022-era versions.

**Check before starting**

- **Is the Aquila's screen a T5UID1 (DGUS II)?** DGUS-reloaded lists only the CR-10S Pro as tested.
  Ender-3 V2-class screens are often a different DWIN model with an incompatible protocol. Check
  the part number on the back of the screen.
- **Which MCU is on the mainboard** (GD32F303, STM32F103, or HC32F460), and does the fork's MCU-side
  display code support it after the rebase?
- If the screen isn't DGUS-compatible, the fallback is a host-side driver over a USB-to-UART adapter
  and an OTG hub. That makes multi-port serial (§5.3 item 4) a requirement.
