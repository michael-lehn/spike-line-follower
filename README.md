# SPIKE Line Follower

A line follower for the LEGO SPIKE Prime hub. It runs on the
[Pybricks](https://pybricks.com) firmware and uses a PD (proportional-derivative)
controller on the reflected light of a color sensor.

## Hardware

- LEGO SPIKE Prime hub (or MINDSTORMS Robot Inventor hub)
- 2 motors: right motor on port A, left motor on port B
- 1 color sensor on port C, pointing down at the floor
- A micro-USB (Universal Serial Bus) cable, needed once to install the firmware

The photos in [`construction/`](construction/) show how the robot is built.

## What you need on a Mac

Nothing has to be installed for the standard way:

- **Google Chrome, Microsoft Edge or Chromium.** Pybricks Code
  (<https://code.pybricks.com>) runs in the browser and talks to the hub over
  Bluetooth and USB. Safari and Firefox do not support this.
- Allow the browser to use Bluetooth when macOS asks
  (System Settings → Privacy & Security → Bluetooth).

Optional, for working from the terminal instead of the browser:

- Python 3.10 or newer and [pipx](https://pipx.pypa.io), e.g. with Homebrew:

  ```sh
  brew install pipx
  pipx ensurepath
  pipx install pybricksdev
  ```

## Step 1: install the Pybricks firmware (once)

The hub ships with the LEGO firmware, which cannot run this program. Replace
it with Pybricks:

1. Open <https://code.pybricks.com> in Chrome or Edge.
2. Click the gear icon, then **Install Pybricks Firmware**.
3. Select the SPIKE Prime hub, accept the licenses and give the hub a name.
4. Put the hub into update mode: turn it off, unplug the cable, press and hold
   the Bluetooth button, plug in the USB cable, and keep holding until the
   Bluetooth light flashes in different colors.
5. Pick the hub in the browser popup and wait until the installation is done.

The program was tested with Pybricks v3.6.1. That version is included as
`pybricks-primehub-v3.6.1.zip`; to install exactly it, choose **Advanced** in
step 3 and select the zip file. Otherwise Pybricks Code installs its current
version, which should work as well.

With pybricksdev the same can be done from the terminal (hub in update mode):

```sh
pybricksdev flash pybricks-primehub-v3.6.1.zip
```

To go back to the LEGO firmware later, use **Restore official LEGO firmware**
in the same menu of Pybricks Code.

## Step 2: run the line follower

In the browser:

1. Turn the hub on and, in Pybricks Code, click the Bluetooth button to
   connect to it.
2. Open `linefollower.py` (file menu → import) and click **Run**.
3. The terminal panel shows the sensor value and motor speeds while the robot
   drives.

From the terminal:

```sh
pybricksdev run ble linefollower.py
```

Stop the program with the center button of the hub.

## Tuning

The constants at the top of `linefollower.py`:

| Name    | Meaning                                                       |
|---------|---------------------------------------------------------------|
| `r0`    | Target reflection (percent), halfway between line and floor   |
| `kp`    | Proportional gain                                             |
| `kd`    | Derivative gain                                               |
| `speed` | Speed of the outer wheel in degrees per second                |

Measure the reflection on the line and on the floor (the printed `r` values)
and set `r0` to their mean. The robot follows the edge of the line.
