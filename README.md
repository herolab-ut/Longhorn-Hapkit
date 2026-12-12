![Overview](_DOCS/overview.png)

# The Longhorn Hapkit

### A Complete Haptic Robotics Education Ecosystem

*Written by Ross Neuman and Connor McKelvey for the Human Enabled Robotics Lab at UT Austin under Professor Ann Majewicz Fey.*

---

> **A note to the reader:** The Longhorn Hapkit aims to provide a complete toolset enabling anyone to learn robotics through the interdisciplinary and universal sense of touch. These low-cost devices help students learn mechanical design, electronics, and software engineering. Hopefully the provided documents supply an ample jumping-off point for educators and ambitious students alike to explore robotics and build their own projects and improvements to the ecosystem.

## This Project Includes

- **1-DOF Longhorn Hapkit**
  - A simple first haptic device to build and explore haptics—render your first artificial wall, spring, damper, bump/valley, or texture.
- **2-DOF Longhorn Hapkit**
  - Once you've mastered 1-DOF environments, combine two axes into our 2-DOF design to unlock planar haptic environments, multi-axis games, and more complex simulations.
- **Haplink Python Interfacing**
  - High-speed serial communication between your Hapkit firmware and Python applications using [Haplink](https://github.com/ConnormMcKelvey/Haplink).
- **Hardware & Documentation**
  - Ready-to-print STL files ([`cad/`](cad/)), assembly slides, wiring diagrams, and a bill of materials ([`_DOCS/`](_DOCS/)).

---

## Repository Structure

```text
Longhorn-Hapkit/
├── _DOCS/                  # Assembly instructions (.pptx), BOM (.xlsx), wiring diagrams, and media
├── cad/                    # 3D-printable STL files for 1-DOF and 2-DOF hardware
│   ├── 1DOF/
│   └── 2DOF/
├── firmware/               # Microcontroller code (numbered to match python/ scripts)
│   ├── 1DOF/
│   ├── 2DOF/
│   └── includes/           # Shared header files (e.g., haptic_objects_2d.h)
├── python/                 # Host-side Python scripts and utilities
│   ├── 1DOF/
│   ├── 2DOF/
│   └── tools/              # Helper scripts (hapkit_port_finder.py, serial_inspector.py)
├── platformio.ini          # PlatformIO configuration and library dependencies
└── README.md
```

---

## Hardware & Documentation

| Resource | 1-DOF | 2-DOF |
| :--- | :--- | :--- |
| **Assembly Instructions** | [1DOF Assembly Slides](_DOCS/1DOF-Assembly-Instructions.pptx) | [2DOF Assembly Slides](_DOCS/2DOF-Assembly-Instructions.pptx) |
| **Wiring Diagram** | [1DOF Wire Diagram](_DOCS/1DOF_wire_diagram.png) | [2DOF Wire Diagram](_DOCS/2DOF_wire_diagram.png) |
| **3D Printable Parts** | [`cad/1DOF/`](cad/1DOF/) | [`cad/2DOF/`](cad/2DOF/) |
| **Bill of Materials** | [bill_of_materials.xlsx](_DOCS/bill_of_materials.xlsx) | [bill_of_materials.xlsx](_DOCS/bill_of_materials.xlsx) |

---

## Environment Setup

You can build and upload firmware using either **Arduino IDE** or **PlatformIO** (recommended if you plan to run the Python/Haplink examples).

<table>
  <tr>
    <th width="50%" align="left">Arduino IDE Setup</th>
    <th width="50%" align="left">PlatformIO Setup (Recommended)</th>
  </tr>
  <tr>
    <td valign="top">
      <ol>
        <li>Download and install the <b>Arduino IDE</b>.</li>
        <li>Open the <b>Library Manager</b> from the left sidebar.</li>
        <li>Install <b>Encoder</b> (by Paul Stoffregen) and <b>Haplink</b> (by Connor McKelvey, v1.0.3+).</li>
        <li>Select <b>Arduino Uno</b> as your board.</li>
        <li>Copy the contents of <code>firmware/1DOF/1_basic.cpp</code> into your sketch and click <b>Upload</b>.</li>
        <li>Experiment with modes over the Serial Monitor (<code>115200</code> baud) or write your own haptic environments!</li>
      </ol>
      <p><i>Note: You will need a separate Python environment to run the <code>python/</code> scripts.</i></p>
    </td>
    <td valign="top">
      <ol>
        <li>Download and install <b>VS Code</b> with the <b>PlatformIO IDE</b> extension.</li>
        <li>Open this repository folder in VS Code—<code>platformio.ini</code> will automatically pull all required libraries (including <b>Haplink</b>).</li>
        <li>Copy the firmware file you want to run (e.g., <code>firmware/1DOF/1_basic.cpp</code>) into your project's <code>src/</code> folder (or configure <code>src_dir</code>).</li>
        <li>Run <b>PlatformIO: Upload</b> to flash your Arduino Uno.</li>
        <li>When you're ready to interface with Python, follow the setup steps below or see <a href="https://github.com/ConnormMcKelvey/Haplink">github.com/ConnormMcKelvey/Haplink</a>.</li>
      </ol>
    </td>
  </tr>
</table>

---

## 1-DOF Longhorn Hapkit

<p align="center">
  <img src="_DOCS/1DOF_picture.png" width="55%" alt="1-DOF Longhorn Hapkit">
</p>

The 1-Degree-of-Freedom design uses a single capstan drive and optical encoder to render high-bandwidth virtual forces at the end-effector handle.

- **`firmware/1DOF/1_basic.cpp`**: Standalone haptic environments (Zero, Spring, Damper, Spring-Damper, Wall, Bump/Valley, and Texture), switchable via Serial Monitor (`0`–`6`).
- **`firmware/1DOF/2_basic_haplink.cpp`**: Connects the 1-DOF Hapkit to Python via Haplink.
- **`firmware/1DOF/3_car_game.cpp`**: Firmware for the interactive 1-DOF haptic steering game.

> **Hardware Note:** For the 1-DOF sketches (`1_basic.cpp`, `2_basic_haplink.cpp`, `3_car_game.cpp`), verify your `PWMout` wire is connected to **pin 9** (Timer1 16-bit PWM), as noted at the top of each file.

---

## 2-DOF Longhorn Hapkit Expansion

<p align="center">
  <img src="_DOCS/2DOF_picture.png" width="55%" alt="2-DOF Longhorn Hapkit">
</p>

The 2-DOF expansion links two 1-DOF modules into a 5-bar planar linkage (kinematics based on Campion et al., 2006), enabling 2D force feedback across a planar workspace.

- **`firmware/2DOF/4_basic.cpp`**: Standalone 2-DOF environments (Zero, Joystick, Grid, Circles, Harp, Damper, Wall, and Damped Joystick).
- **`firmware/2DOF/5_basic_haplink.cpp`**: Connects the 2-DOF Hapkit to Python via Haplink.

---

## Python Interfacing with Haplink

<p align="center">
  <img src="_DOCS/car_game_video.gif" width="55%" alt="1-DOF Hapkit Car Steering Game Demo">
</p>

The scripts in [`python/`](python/) pair with the numbered firmware files of the same prefix to send parameters and stream real-time state between your PC and the Hapkit at `115200` baud.

### 1. Install Python Dependencies

```bash
pip install haplink pyserial pygame
```

*(Note: `pygame` is only required for `python/1DOF/3_car_game.py`.)*

### 2. Find Your Serial Port (Optional)

If you need to check which port your Hapkit is connected to:

```bash
python python/tools/hapkit_port_finder.py
```

For debugging raw binary Haplink packets, you can also run:

```bash
python python/tools/serial_inspector.py
```

### 3. Run an Example

1. Flash the matching firmware to your Arduino Uno (for example, `firmware/1DOF/3_car_game.cpp`).
2. Run the corresponding Python script:
   ```bash
   python python/1DOF/3_car_game.py
   ```
   - **`python/1DOF/2_basic_haplink.py`** / **`python/2DOF/5_basic_haplink.py`**: Interactive CLI to switch haptic modes on the fly via Haplink. *(Check the serial port string in `2_basic_haplink.py` if it isn't `COM8`.)*
   - **`python/1DOF/3_car_game.py`**: Out Run-style steering game with power-steering centering, curve-anticipation cues, rumble strips, off-road drag, and collision jolts. Also supports arrow-key steering if no Hapkit is connected.
