# Hyperion Cam setup

This guide sets up hyperion-cam from scratch: hardware, OS, build, HyperHDR, the camera picture, and the colour calibration that makes the LEDs match the TV.

![Camera, hyperion-cam, HyperHDR and the LED strip](images/overview.png)

## Hardware

### Raspberry Pi
The app is tested on a Raspberry Pi 4B 4GB. 1GB RAM should also be enough, but it is not tested.
It should also work on an RPi 5 and probably an RPi 3B.

### Camera module
The app is tested with the RPi Camera Module 3 (imx708). A camera with good sensitivity (low noise) and 60 FPS capability is recommended. The colour calibration (section 6) is tested with the Camera Module 3 on an RPi 4.

### LED strip
Any LED strip that HyperHDR can drive, for example WS2812 or SK6812 on the Pi's SPI. The camera must see a part of the wall that the LEDs light (see 5.1).

## 1) Install Raspberry Pi OS Lite
Use the Lite OS, because no GUI is needed and it leaves more resources for the app.

1. Flash Raspberry Pi OS Lite 64-bit (Trixie or newer) to the SD card.
2. Boot the Pi and log in.
3. Update packages:
   ```bash
   sudo apt update
   sudo apt full-upgrade -y
   ```

> **Hint:** The colour calibration needs Boost 1.75 or newer (Boost.JSON). Raspberry Pi OS Trixie ships 1.83.

## 2) Performance optimizations

### 2.1 CPU governor: performance (systemd service)
By default, the RPi uses the ondemand governor, which lowers the CPU clock aggressively and can cause lags.

1. Create the service file:
   ```bash
   sudo nano /etc/systemd/system/set-perf-governor.service
   ```
2. Paste:
   ```ini
   [Unit]
   Description=Set CPU governor to performance
   After=sys-fs-fuse.DEVICE-SERVICES.target

   [Service]
   Type=oneshot
   ExecStart=/bin/bash -c 'for c in /sys/devices/system/cpu/cpu*/cpufreq/scaling_governor; do [ -w "$c" ] && echo performance > "$c"; done'
   RemainAfterExit=true

   [Install]
   WantedBy=multi-user.target
   ```
3. Enable it:
   ```bash
   sudo systemctl daemon-reload
   sudo systemctl enable --now set-perf-governor.service
   ```

### 2.2 Boot configuration tweaks
Disable features that are not needed.

Edit:
```bash
sudo nano /boot/firmware/config.txt
```
Add or set:
```ini
# Disable BT
dtoverlay=disable-bt
# Force maximum CPU frequency all the time (similar to performance governor)
force_turbo=1
core_freq_fixed=1
```
Recommended additional settings (if you are not using these features):
- Disable audio
- Disable display detection
- Set max framebuffers to 0
- Disable UART

> **Hint:** Keep the GPU driver (`dtoverlay=vc4-kms-v3d`) enabled. The GPU transform, the shading map and the colour LUT run on it. If HyperHDR drives the LEDs over SPI (e.g. `ws2812spi`), keep `dtparam=spi=on`.

### 2.3 Disable background services
```bash
# disable auto-updates
sudo systemctl mask apt-daily-upgrade
sudo systemctl mask apt-daily
sudo systemctl disable apt-daily-upgrade.timer
sudo systemctl disable apt-daily.timer
# disable BT
sudo systemctl disable bluetooth.service
sudo systemctl disable hciuart.service
# disable Modem Manager
sudo systemctl disable ModemManager
```

## 3) Build hyperion-cam

### 3.1 Install dependencies
```bash
sudo apt update
sudo apt install -y \
  build-essential cmake pkg-config git \
  libcamera-dev libevent-dev libboost-program-options-dev libopencv-dev \
  libegl1-mesa-dev libgles2-mesa-dev
```

The EGL/GLES packages enable the GPU transform. Without them the app builds with the CPU transform only, and the shading map and the colour LUT are not available.

### 3.2 Clone and build
```bash
git clone https://github.com/Benik3/hyperion-cam.git
cd hyperion-cam
mkdir -p Release
cd Release
cmake ..
make -j$(nproc)
```

Executable file:
```
/home/pi/hyperion-cam/Release/hyperion-cam
```
(`pi` is the user name used in the examples. Replace it with yours.)

All commands below are run from `~/hyperion-cam/Release`.

## 4) Install HyperHDR

HyperHDR is recommended over Hyperion because of better performance and features:
https://github.com/awawa-dev/HyperHDR

hyperion-cam sends frames to HyperHDR, so install and start HyperHDR first. The colour calibration is tested with HyperHDR v22.

HyperHDR is available in the official APT sources. You can also download the latest release package for your architecture (ARM64 or ARMHF) from the HyperHDR GitHub Releases page.

Set up the LED device and the LED layout in HyperHDR as usual. hyperion-cam connects to HyperHDR's flatbuffer server: over TCP on port 19400 by default, or through the local Unix socket `/tmp/hyperhdr-domain` with `-c /tmp/hyperhdr-domain` (recommended).

## 5) Picture setup

These steps define which part of the camera picture is the TV. Check the result in the HyperHDR live preview after each step.

### 5.1 Placement
- Mount the camera in front of the TV, aimed at the TV picture. The mount must be fixed: the calibration below is only valid while the camera does not move.
- Besides the TV, the camera must see a part of the wall that the LEDs light (for the colour calibration). It doesn't have to be inside the crop.
- Run hyperion-cam without any arguments. The camera picture appears in the HyperHDR live preview.
  ```bash
  ./hyperion-cam
  ```

### 5.2 Focus
- Show a high-contrast test pattern on the TV (e.g. `imgs/1_focus.jpg` from the repository).
- Run autofocus once:
  ```bash
  ./hyperion-cam --autofocus-once
  ```
- Use the printed value from now on:
  ```bash
  ./hyperion-cam --focus 0.93
  ```

### 5.3 Resolution and crop (sensor level)
The output resolution is set with `-w` and `-h`. A 16:9 resolution such as `-w 768 -h 432` matches a 16:9 TV. The width must be a multiple of 4 for the fastest GPU path.

`--crop` selects the part of the sensor that the camera reads, in sensor pixel coordinates.

![Sensor crop](images/crop.png)

1. Take a crop-helper picture at your resolution. It shows the full sensor and draws a red rectangle around the area the camera uses at that resolution:
   ```bash
   ./hyperion-cam --focus 0.93 -w 768 -h 432 --imgout-crophelp /tmp/crop.png
   ```
2. Open `/tmp/crop.png`. The picture is at full sensor resolution, so pixel positions in it are `--crop` coordinates. Pick a rectangle around the TV picture with a small margin, inside the red rectangle.
3. Check it:
   ```bash
   ./hyperion-cam --focus 0.93 -w 768 -h 432 --crop 1686,1014,1173,751
   ```

### 5.4 Transform (perspective correction)
`-t` (`--transform`) maps the four corners of the TV picture to the corners of the output image.

![Perspective transform](images/transform.png)

1. Take a picture with the focus, resolution and crop from above:
   ```bash
   ./hyperion-cam --focus 0.93 -w 768 -h 432 --crop 1686,1014,1173,751 --imgout /tmp/transform.png
   ```
2. Read the four corners of the TV picture in `/tmp/transform.png`, in the order top-left, top-right, bottom-left, bottom-right.
3. Run with the transform:
   ```bash
   ./hyperion-cam --focus 0.93 -w 768 -h 432 --crop 1686,1014,1173,751 -t 0,22:765,0:0,403:768,432
   ```

### 5.5 Exposure (shutter)
`-s` sets the exposure time in µs. It also sets the frame rate: `-s 13600` gives about 73 FPS, `-s 16666` about 60 FPS. The analogue gain stays at its minimum, so `-s` is the brightness control. The colour calibration reports if the TV white is too bright for this exposure (step 2).

Keep `-s` the same in every calibration step and in production.

## 6) Colour calibration

The colour calibration makes the LEDs show the same colour and brightness as the TV picture, from black to white. It measures how the camera sees the TV colours and how it sees the LED light on the wall, and builds a colour table (3D LUT) from both. The whole run takes about 2 to 2.5 hours, most of it unattended.

It produces three files that the service uses:
- `tuning.json`: a fixed camera setup (no automatic contrast or lens-shading changes, a colour matrix fitted to your TV).
- `shading.csv` (optional): corrects uneven brightness across the TV picture.
- `lut.cube`: the colour table.

![Calibration steps](images/calib-flow.png)

A quick alternative without the LED calibration is described in 6.8. It sets white balance and saturation only, and the LEDs match the TV less exactly.

### 6.1 What you need
- A PC or laptop connected to the TV over HDMI, on the same TV input and picture mode you use for watching. The calibration patches are shown by a web page in its browser (Firefox or Chrome).
- A dark room. Turn off the TV's energy saving, automatic dimming and screensaver.
- The camera in its final position, with the picture setup from section 5.
- HyperHDR running, with hyperion-cam as the only source.

> **Hint:** A TV's built-in browser usually turns the screen off during the long steps. Use a PC browser.

> **Hint:** A PC that sends "limited" RGB range over HDMI is fine, as long as the TV shows black and white correctly.

### 6.2 HyperHDR settings
Set these in HyperHDR before step 0. The LUT is built for these settings: if they change later, calibrate again.

| HyperHDR setting | Value |
|---|---|
| Gamma | **2.2** |
| Temperature / white balance | set by eye in step 0 |
| Luminance gain, saturation gain, scale output, power limit | 1 |
| Backlight threshold | 0 |
| Colour calibration (primaries) | default (identity) |
| Flatbuffer HDR tone mapping | off |
| LED smoothing | **off** during the calibration, on again afterwards |

> **Hint:** Gamma 2.2 makes HyperHDR send the LEDs a drive value proportional to the light: an LED area that is half black and half white gets half the light.

> **Hint:** Don't use HyperHDR's colour picker to compare colours. It skips this processing, so it doesn't show what the LEDs get from the camera.

### 6.3 Prepare
Stop the service while calibrating:
```bash
sudo systemctl stop hypercam
```

The commands below use shell variables for your settings. Set them once in the terminal, with your own values (the ROIs come from step 0b):
```bash
CAL=~/calib                                  # output folder (use a new one for every calibration)
mkdir -p $CAL
HC="-c /tmp/hyperhdr-domain"                 # connection to HyperHDR
RES="-w 768 -h 432"                          # resolution (5.3)
CROP="--crop 1686,1014,1173,751"             # sensor crop (5.3)
TR="-t 0,22:765,0:0,403:768,432"             # transform (5.4)
GEO="$RES $CROP $TR"
FULL="-w 1024 -h 576"                        # full frame, for the steps that measure the LED wall
CAM="-b 1,1 -s 13600 --focus 0.93"           # exposure (5.5) and focus (5.2); -b 1,1 always
TI="--tuning $CAL/tuning-interim.json --saturation 1"   # step 1 only
T="--tuning $CAL/tuning.json --saturation 1"            # from step 2 on
TVROI="--calib-tv-roi 278,165,214,104"       # step 0b
LEDROI="--calib-led-roi 705,265,20,106"      # step 0b
SHADE="--shading-map $CAL/shading.csv"       # step 3; set SHADE="" if you skip shading
```

> **Hint:** The variables exist only in this terminal. To reuse them in a new terminal (the calibration takes a few hours), save the lines to a file, e.g. `~/calib.env`, and load it with `source ~/calib.env`.

> **Hint:** `-b 1,1` means no camera colour gains. The tuning file from step 2 contains the colour correction instead, and `--saturation` must be 1 with it.

### 6.4 The calibration web page
Every step that uses the page (`--calib-tv-web`) starts a small web server on port 8080. Open `http://<pi-ip>:8080/` in the PC browser on the TV. The page shows a start screen:

![Start screen of the calibration page](images/web-start.png)

Click the page to begin. It goes fullscreen, waits 5 seconds (so the browser's fullscreen notice disappears) and then shows the patches that the camera measures. The bottom-left corner shows the progress. Keep the page open in one tab only. Each step ends by itself; then start the next command and reload the page.

`./hyperion-cam --ledcalib-web-dryrun` shows the page with demo patches, without the camera. Use it to test the browser.

### 6.5 Calibration steps

#### Step 0: LED white balance (by eye)
This step sets the HyperHDR white balance so that the LED light on the wall looks like the TV's gray.
```bash
./hyperion-cam $HC --calib-tv-web --ledcalib white --ledcalib-white-level 127
```
Click *begin*. The TV shows gray 127 and the LEDs get the same level. Adjust the HyperHDR white balance (temperature) until the LED glow on the wall matches the TV gray by eye. Press *Accept* (or Enter) to finish.

> **Hint:** Set gamma 2.2 before this step. A different gamma needs a different white balance.

#### Step 0b: Measurement areas (ROIs)
The calibration measures two small areas: one on the TV picture and one on the wall lit by the LEDs.

![TV ROI and LED ROI](images/rois.png)

**TV ROI** (`--calib-tv-roi x,y,w,h`), in the cropped picture **without** the transform:
1. Show the start page: in a second terminal run `./hyperion-cam --ledcalib-web-dryrun`, open the page, and don't click it. The red rectangle marks where the patches will be.
2. In the first terminal, take a picture with the resolution and crop, but without `-t`:
   ```bash
   ./hyperion-cam $CAM $RES $CROP --imgout /tmp/aim.png
   ```
3. Pick a rectangle inside the red rectangle in `/tmp/aim.png`, away from its border. Stop the dry run with Ctrl-C.

**LED ROI** (`--calib-led-roi x,y,w,h`), in the full frame:
1. Light the LEDs white (for example with HyperHDR's colour picker; that's fine for this).
2. Take a full-frame picture:
   ```bash
   ./hyperion-cam $CAM $FULL --imgout /tmp/wall.png
   ```
3. Pick a rectangle on evenly lit wall next to the TV in `/tmp/wall.png`, not on the TV picture. Then clear the colour in HyperHDR.

Put both ROIs into `TVROI` and `LEDROI` (6.3).

#### Step 1: TV RAW probe (~2 min)
First create an interim tuning file, then measure the TV colours on the camera's raw sensor data:
```bash
./hyperion-cam --make-tuning $CAL/tuning-interim.json
./hyperion-cam $HC $GEO $CAM $TI --calib-tv-web $TVROI --calib-out $CAL --ledcalib tv-raw
```
Click *begin*. Output: `tv_raw.csv`.

#### Step 2: Frozen tuning file (offline, seconds)
```bash
./hyperion-cam --make-tuning $CAL/tuning.json --from-calib $CAL
```
It writes `tuning.json` and prints the arguments to use with it (`-b 1,1 --saturation 1`). There must be no `WARNING` lines.

> **Hint:** If it warns that the peak-white window clips the sensor, the exposure is too long. Use a shorter `-s` in `CAM` and repeat step 1.

#### Step 3: Shading (optional, ~2 min)
Measures how evenly the camera sees the TV picture, with the TV showing one gray level.
```bash
./hyperion-cam $HC $GEO $CAM $T --calib-tv-web --calib-out $CAL --ledcalib shading
```
Click *begin*. Output: `shading.csv`. It prints `max colour (R/G,B/G) drift center->edge: X%`. If X is below about 2%, shading is not needed: set `SHADE=""` and don't use `--shading-map`.

> **Hint:** The transform corners must lie on the TV picture. If a corner is on the dark bezel, the map gets too dark and the tool prints a warning.

#### Step 3b: Pre-flight check (optional, ~20 min)
Ramps every level on the TV, then on the LEDs, and reports whether the camera clips (too bright) or loses the dark end. It catches a wrong exposure before the long steps.
```bash
./hyperion-cam $HC $GEO $CAM $T $SHADE --calib-tv-web $TVROI --calib-out $CAL --ledcalib gamma
./hyperion-cam $HC $FULL $CAM $T --calib-tv-web $LEDROI --calib-out $CAL --ledcalib gamma_leds
```
How to read the warnings:
- `CLIPS above N` on the TV side: the exposure is too long. Use a shorter `-s` and start again from step 1.
- `CLIPS above N` on the LED side only near 250: fine.
- `CRUSHES below N` on the TV side with N up to about 16: normal (very dark TV levels give very little light).
- `CRUSHES below N` on the LED side: normal. LED strips give no light for the lowest drive values, and with gamma 2.2 that covers a larger part of the input range. The LUT build measures this and handles it.

#### Step 4: Camera response (~1 min)
Measures the camera's tone curve with a steady LED white at different exposure times. Keep the room still.
```bash
./hyperion-cam $HC $FULL $CAM $T --calib-tv-web $LEDROI --calib-out $CAL --ledcalib response
```
Click *begin*. Output: `camera_response.csv`. It must print `consistent single curve: the ISP behaves as frozen`. If it prints `NOT one consistent curve`, check that `$T` is in the command and that nothing moved, then repeat.

#### Step 5: TV sweep (~1 h)
Shows 16 × 16 × 16 colour patches on the TV and measures each one.
```bash
./hyperion-cam $HC $GEO $CAM $T $SHADE --calib-tv-web $TVROI --calib-out $CAL --calib-tv-grid 16 --ledcalib tv
```
Click *begin*. Output: `tv_sweep.csv`.

> **Hint:** A smaller grid (for example `--calib-tv-grid 8`) is faster but less exact. The grid of 16 is the tested setting.

#### Step 6: LED sweep (~45 min)
The TV stays black and the LEDs go through a colour sweep, followed by every low level per channel. Keep the room dark and be careful that even a person in the room can reflect the LED light.
```bash
./hyperion-cam $HC $FULL $CAM $T --calib-tv-web $LEDROI --calib-out $CAL --ledcalib-led-grid 16 --ledcalib led
```
Click *begin*. Output: `led_sweep.csv`.

#### Step 7: Build the LUT (offline, ~1 min)
```bash
./hyperion-cam --ledcalib-fit --calib-out $CAL --lut-out $CAL/lut.cube
```
Check the output for:
- `Camera response: measured curve from camera_response.csv`
- `LED sweep on RAW: ... relative RMS` below about 5%
- `LED staircase r/g/b: first light at code ...` for all three channels (for LED strips also `uneven LED PWM - measured, handled`, which is expected)
- `Round-off-aware dark end: on`
- no `WARNING` about clipping

`fit_report.json` in the output folder holds the details.

> **Hint:** `Round-off-aware dark end: off (staircase not resolved)` means the low LED levels could not be measured. Check that the room was dark and that the LED ROI is on lit wall, then repeat step 6.

#### Step 8: Eye check
Runs the normal pipeline with the new LUT and a test page:
```bash
./hyperion-cam $HC --nv12 $GEO $CAM $T $SHADE --lut $CAL/lut.cube --eyecheck-web
```
Open `http://<pi-ip>:8080/` fullscreen on the TV PC.

![Eye check page](images/eyecheck.png)

- **gray** mode: move the brightness from 0 to 255 and compare the LED glow with the TV at each level: darks, mid-tones and brights. Arrow keys step ±1 (left/right) and ±16 (up/down).
- **colour** mode: hue and saturation at the selected brightness.
- The panel hides after 4 seconds. Moving the mouse brings it back.

If the LEDs match the TV across the range, the calibration is done. Stop it with Ctrl-C.

#### Step 9: Apply
Add the calibration files to the service command line (section 8), then:
```bash
sudo systemctl daemon-reload
sudo systemctl start hypercam
```
Turn HyperHDR's LED smoothing back on (if you want it).

The LUT is valid only together with the tuning file, `-b`, `-s`, `--saturation` and the HyperHDR settings it was measured with. Use them together.

### 6.6 When to calibrate again
- The camera moved.
- The TV picture mode or picture settings changed.
- HyperHDR gamma, white balance or other colour settings changed.
- The LED strip or the LED device settings changed.

A libcamera update does not require a new calibration, because the tuning file keeps the camera setup fixed.

### 6.7 Troubleshooting
| Symptom | Cause / fix |
|---|---|
| Page shows `disconnected — is the grabber running?` | Start the command first, then reload the page. |
| Page shows `replaced — the page was opened elsewhere` | The page is open in another tab or device. Use only one. |
| The TV screen turns off during a step | Use a PC browser, and turn off the TV's screensaver and energy saving. |
| Step 2 warns that the peak-white window clips | Shorter `-s`, then repeat from step 1. |
| Step 4 prints `NOT one consistent curve` | `$T` missing, or the camera or the light changed during the step. Repeat. |
| Step 7 prints `staircase not resolved` | The room was not dark, or the LED ROI is not on lit wall. Repeat step 6. |

More details on every step: `doc/calibration-guide.md` in the repository. The design is described in `doc/led-lut-calibration.md`.

### 6.8 Quick alternative: one-shot white balance, gain and saturation
This sets the camera's white balance, gain and saturation from one gray and one colour target. It uses the camera's standard processing (no tuning file, no LUT), so the LEDs match the TV well at one gray level but less exactly elsewhere. Run each command with your focus, crop and transform (omitted in the examples for clarity).

- White balance and gain, with a neutral gray on the TV (`imgs/2_grey.png`, gray 127):
  ```bash
  ./hyperion-cam --autocalib        # or --autowb / --autogain separately
  ```
  Use the reported values, e.g. `-b 2.632,1.626 -g 1.2`.
- Saturation, with a washed-out red on the TV (`imgs/3_red_saturation.png`, 230,50,50):
  ```bash
  ./hyperion-cam --autosat
  ```
  Use the reported value, e.g. `--saturation 0.8`.

See the [usage page](Usage-and-settings) for the options of these modes.

## 7) Performance tweaking
- Use `--nv12` and the Unix socket (`-c /tmp/hyperhdr-domain`). This is the fastest path.
- A higher frame rate lowers the latency but needs more resources. 60 to 73 FPS is a good range.
- The shading map and the LUT run on the GPU and add about 1 ms.
- `--latency-stats` prints the camera-to-HyperHDR latency (p50/p95/p99) once per second.

## 8) Run as a service

Create:
```bash
sudo nano /etc/systemd/system/hypercam.service
```

Example service (with the colour calibration from section 6):
```ini
[Unit]
Description=Hyperion camera
After=multi-user.target

[Service]
Type=simple
Restart=always
RestartSec=3
# Allow real-time (SCHED_FIFO) scheduling for lowest jitter.
AmbientCapabilities=CAP_SYS_NICE
LimitRTPRIO=99
ExecStart=/home/pi/hyperion-cam/Release/hyperion-cam -c /tmp/hyperhdr-domain --nv12 -w 768 -h 432 --crop 1686,1014,1173,751 -t 0,22:765,0:0,403:768,432 -b 1,1 -s 13600 --focus 0.93 --tuning /home/pi/calib/tuning.json --saturation 1 --shading-map /home/pi/calib/shading.csv --lut /home/pi/calib/lut.cube

[Install]
WantedBy=multi-user.target
```

Use absolute paths in the service: it runs as root, where `~` is a different folder. Without the colour calibration, leave out `--tuning`, `--shading-map` and `--lut`, and use the `-b`, `-g` and `--saturation` values from 6.8.

> **Real-time scheduling:** hyperion-cam pins its capture/worker threads to dedicated cores and runs them at `SCHED_FIFO` by default for the lowest possible jitter. This requires `CAP_SYS_NICE`. The `AmbientCapabilities=CAP_SYS_NICE` and `LimitRTPRIO=99` lines above grant it (root has it anyway). Without it the app prints one warning and keeps running at normal priority. Use `--no-realtime` to opt out, or `--rt-priority N` to change the priority.

> **Latency-first defaults:** in-flight transform/send work is capped at 1 (`--max-pending-process 1 --max-pending-send 1`), so under momentary load a frame is dropped rather than delaying the next one. The send is fused onto the worker thread and bounded by `--send-timeout-ms` (100 ms). Pass `--max-pending-process 0 --max-pending-send 0` to restore unbounded queueing. See the [usage page](Usage-and-settings) for details.

Enable and start:
```bash
sudo systemctl daemon-reload
sudo systemctl enable --now hypercam.service
```
