# Formula Student Korea Coursekeeper

Autonomous cone layout rover system for Formula Student Korea dynamic event courses.

![](.github/assets/rover.jpg)

## Features

* RTK GPS autonomous rover that drives to each cone position and marks it with diluted poster paint from a peristaltic pump
* Handheld RTK GPS unit for capturing cone positions
* [Web console](https://luftaquila.github.io/fsk-coursekeeper/) to design and manage courses on satellite imagery

## Usage

### Course design

1. Choose or create a course at the top left of the `Design` tab.
2. At each cone position, choose a side with `L`, `C`, or `R` and click the capture button.
   * It captures the GPS unit's position, or the rover's without a GPS unit.
   * To add cones manually, select `Add cones` and click the map.

![](.github/assets/course.jpeg)

To export a course, click its download button in the course menu.\
The ZIP includes an Assetto Corsa track, the course data JSON, and a preview image.

> [!IMPORTANT]
> Courses are saved in browser storage.\
> If a storage warning appears, export your courses before closing the page.

### Rover operation

1. Turn on the rover and wait for it to connect.
2. Go to the `Operate` tab.
3. Click `Plan a mission`, pick the cones in order, and click `Check and run`.
4. Review the preflight check and click `Run`.

<details>
<summary>Status light colors</summary>

| MCU status light | Rover |
| --- | --- |
| Green | Idle |
| Blue | Driving |
| Amber | Low battery |
| Orange, blinking | Mission paused, or stopped by an error |
| Magenta | Battery undervoltage |
| Red, blinking | E-stop |
| Off | No link to the Raspberry Pi |

</details>

> [!CAUTION]
> `Emergency stop` or the E-stop button on the rover stops the rover at any time.


## Do It Yourself!

### 1. Build hardware

<details>
<summary>Bill of materials</summary>

> The following items are hard to find or significantly more expensive outside [Taobao](https://www.taobao.com/), a Chinese marketplace that requires login.
>
> ![](.github/assets/taobao.jpeg)

| Qty | Part | Link |
| ---: | --- | ---- |
| 1x | Wheeltec R5 Series Ackermann chassis (GMR encoder) | [Taobao ($195)](https://item.taobao.com/item.htm?id=693484386348&skuId=6163515942074)<br>[AliExpress](https://aliexpress.com/item/1005007628698507.html) |
| 1x | u-blox ZED-F9P-04B RTK GNSS receiver and antenna | [Taobao ($80)](https://item.taobao.com/item.htm?id=750526999308&skuId=5552563464028)<br>[AliExpress](https://aliexpress.com/item/1005012705079731.html) |
| 1x | 8–32 V to 5 V 25 W DC-DC converter | [Taobao ($3)](https://item.taobao.com/item.htm?id=743397332505&skuId=5126424588444) |
| 1x | Cytron MDD10A motor driver | [Cytron ($26)](https://www.cytron.io/p-10amp-5v-30v-dc-motor-driver-2-channels) |
| 1x | Raspberry Pi 5 (4 GB+) | [DigiKey ($110+)](https://www.digikey.com/en/products/base-product/raspberry-pi/1690/Raspberry-PI-5/725738) |
| 1x | Waveshare RP2040-Zero | [Waveshare ($4)](https://www.waveshare.com/product/rp2040-zero.htm)<br>[AliExpress](https://aliexpress.com/item/1005010706978212.html) |
| 1x | 25.6 V (8S) 6.6 Ah LiFePO4 battery (XT60) | [Powercraft ($125)](https://www.devicemall.co.kr/goods/goods_view.php?goodsNo=1365) |
| 1x | Rover PCB (see below) | JLCPCB ($10) |
| 1x | Peristaltic pump | [AliExpress ($7)](https://aliexpress.com/item/1005008401167362.html) |
| 1x | Silicone tube (2.5 mm ID × 4.5 mm OD) | [AliExpress ($5)](https://aliexpress.com/item/1005006310050156.html) |
| 1x | Silicone tube connector (3.9 mm) | [AliExpress ($1)](https://aliexpress.com/item/1005003830290785.html) |
| 1x | 10 V 3,300 µF electrolytic capacitor | [AliExpress ($1)](https://aliexpress.com/item/1005005558643765.html) |
| 1x | 5 V MP1584EN converter module | [AliExpress ($1)](https://aliexpress.com/item/1005007136976280.html) |
| 1x | SMA male to SMA female RG316 cable (15–20 cm) | [AliExpress ($1)](https://aliexpress.com/item/1005006690951428.html) |
| 1x | XT60H housing pair | [AliExpress ($3)](https://aliexpress.com/item/1005012077225635.html) |
| 1x | Emergency stop button | [AliExpress ($2)](https://aliexpress.com/item/1005008709463862.html) |
| 1x | XH-2.54 connector kit | [AliExpress ($3)](https://aliexpress.com/item/1005011819451450.html) |
| 1x | IRLZ44N MOSFET (for peristaltic pump) | |
| 1x | 1N4007 diode (for peristaltic pump) | |
|  | A lot of M2, M2.5, and M3 bolts and nuts | |
| 2x | NeoPixel Stick (8× WS2812) | Optional |

</details>

1. Order the PCB from JLCPCB with [`GERBER-pcb.zip`](rover/pcb/jlcpcb/production_files/GERBER-pcb.zip).
2. Solder the RP2040-Zero, MP1584EN, XH-2.54 connectors, `R1`-`R5`, `C1`-`C2`, and `Q1`.
3. Wire the PCB (refer to [pcb.kicad_sch](rover/pcb/pcb.kicad_sch) and [pcb.kicad_pcb](rover/pcb/pcb.kicad_pcb)):

   <details>
   <summary>PCB connector wiring</summary>

   | Connector | Wire to |
   | --- | --- |
   | BATT | Battery |
   | DRIVER | MDD10A |
   | ENC(L), ENC(R) | Left and right encoders |
   | STEER | Steering servo |
   | DUMP | Pump MOSFET |
   | E-STOP | E-stop button |
   | TSAL | NeoPixel Sticks (optional) |
   | NAV | Navigation lights (optional) |

   </details>

4. Power the MDD10A and the DC-DC converter from the battery.
5. Connect the RP2040-Zero and the ZED-F9P to the Raspberry Pi over USB.
6. 3D-print the files in [rover/3d](rover/3d) and assemble everything (sorry for the lack of a detailed assembly guide).

### 2. Install software

1. Write Raspberry Pi OS Lite (64-bit) with Raspberry Pi Imager.
   * Set the hostname (e.g., `fsk-coursekeeper-rover-mk1`), user, SSH key, and Wi-Fi.
2. Enable MagicDNS and HTTPS certificates in the Tailscale admin console.
3. Run the following command on the rover over SSH:

   ```sh
   curl -fsSL https://github.com/luftaquila/fsk-coursekeeper/releases/latest/download/install-rover.sh | sudo bash
   ```

   * Open the printed link and log in to your tailnet.
   * Reboot if the installer asks you to.
4. Hold `BOOT` and press `RESET` on the RP2040-Zero, then flash the MCU firmware:

   ```sh
   curl -fsSLO https://github.com/luftaquila/fsk-coursekeeper/releases/latest/download/fsk-coursekeeper-rover-mcu.uf2
   sudo flash-mcu fsk-coursekeeper-rover-mcu.uf2
   ```

5. Open the [web console](https://luftaquila.github.io/fsk-coursekeeper/).
6. Save the rover's tailnet address with `+ Rover` in `Settings`.
7. Turn on the rover and wait for it to connect.
8. Click the `Rover` badge, enter your NGII account email in `Rover NGII login`, and click `Save`.
   * For a new account, sign up at the [NGII GNSS Data Center](https://www.gnssdata.or.kr/main/getMainView.do).

9. Take the rover outdoors and run the calibrations under `Calibration` (antenna and wheels).
   * `Antenna` needs 5 m of space on every side, and `Wheels` needs 12 m ahead.

### 3. Build and install the GPS unit

<details>
<summary>Bill of materials</summary>

| Qty | Part | Link |
| ---: | --- | ---- |
| 1x | Raspberry Pi Zero 2 W | [DigiKey ($15)](https://www.digikey.com/en/products/detail/raspberry-pi/SC1176/15298147) |
| 1x | u-blox ZED-F9P-04B RTK GNSS receiver and antenna | [Taobao ($80)](https://item.taobao.com/item.htm?id=750526999308&skuId=5552563464028)<br>[AliExpress](https://aliexpress.com/item/1005012705079731.html) |
| 1x | SMA male to SMA female RG316 cable (15–20 cm) | [AliExpress ($1)](https://aliexpress.com/item/1005006690951428.html) |
| 1x | Selfie stick (73 cm) | [AliExpress ($7)](https://aliexpress.com/item/1005007161173378.html) |
| 1x | Mini ball head (1/4" screw) | [AliExpress ($1.5)](https://aliexpress.com/item/1005006952622352.html) |

</details>

1. 3D-print [`gps_housing.scad`](rover/3d/gps_housing.scad) and connect the ZED-F9P to the Raspberry Pi over USB.
2. Write Raspberry Pi OS Lite (64-bit) as for the rover, with a hostname such as `fsk-coursekeeper-gps-mk1`.
3. Run the following command on the GPS unit over SSH:

   ```sh
   curl -fsSL https://github.com/luftaquila/fsk-coursekeeper/releases/latest/download/install-gps.sh | sudo bash
   ```

   * Open the printed link and log in to your tailnet.
4. Use `+ GPS unit` in `Settings` to add the address the installer printed, and click `Save`.
5. Click the `GPS unit` badge, enter your NGII account email in `NGII login`, and click `Save`.


## Development

<details>
<summary>Click to expand</summary>

### Course package and web console

* Requires: Node.js 22, Corepack

  ```sh
  corepack pnpm install
  corepack pnpm test
  corepack pnpm --filter fsk-coursekeeper-console dev    # development server
  corepack pnpm --filter fsk-coursekeeper-console build  # standalone/dist
  corepack pnpm test:e2e                                 # requires Chrome and Python 3
  ```

### Rover pilot

* Requires: Python 3.12

  ```sh
  cd rover/pilot
  python3 -m pip install -r requirements.txt pytest
  python3 -m pytest test/
  ```

### GPS unit

* Requires: Python 3.12

  ```sh
  cd rover/gps
  python3 -m pip install -r requirements.txt pytest
  python3 -m pytest test/
  ```

### MCU firmware

* Requires: CMake, Arm GNU Toolchain (`arm-none-eabi-gcc`, newlib), Pico SDK 2.1.1

  ```sh
  PICO_SDK_PATH=<pico-sdk> cmake -S rover/mcu -B rover/mcu/build
  cmake --build rover/mcu/build
  ```

### PCB

* Requires: KiCad 10+
* Open [pcb.kicad_pro](rover/pcb/pcb.kicad_pro)

### 3D models

* Requires: OpenSCAD
* Open the models in [rover/3d](rover/3d)

</details>

## License

For non-commercial use only:

```
"THE BEERWARE LICENSE" (Revision 42):
LUFT-AQUILA wrote this project. As long as you retain this notice,
you can do whatever you want with this stuff. If we meet someday,
and you think this stuff is worth it, you can buy me a beer in return.
```

이 저장소의 모든 내용은 비상업적 용도로 자유롭게 사용할 수 있습니다.\
이 프로젝트가 마음에 든다면, 언젠가 우리가 만나게 되었을 때 맥주 한 잔 사 주세요.
