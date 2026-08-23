# Vym Keyboard Project

The **Vym Keyboard** (`vym`) is a custom ergonomic mechanical keyboard project optimized for software development and Vim navigation, bringing essential control keys into comfortable reach without sacrificing typing efficiency.

## 📂 Repository Structure

This repository is organized into dedicated modules for hardware engineering, CAD models, firmware, layout configurations, and documentation:

```
vym/
├── hardware/
│   ├── pcb/               # KiCad 8.0 project files (vym.kicad_pro, schematics, PCB layout, footprints)
│   └── production/        # [New] Fabrication outputs (Gerbers, Drill files, BOM, Pick & Place CPL)
├── cad/
│   ├── keycaps/           # Custom 3.75U spacebar & Cherry profile models (FreeCAD FCStd, STEP, references)
│   └── chassis/           # [New] Top plate and enclosure CAD models (STEP/DXF)
├── firmware/
│   └── qmk/               # [New] QMK firmware configuration & keymap source for STM32F103 MCU
└── docs/
    ├── images/            # Board & keycap renders (main.png)
    └── layouts/           # Keyboard Layout Editor (KLE) layout definitions
        ├── vym_keyboard_layout.json      # Active layout specification
        └── vym_keyboard_layout_old.json  # Legacy reference layout
```

---

## 🚀 Quick Navigation

### 1. Hardware Engineering (`hardware/`)
- **`hardware/pcb/vym.kicad_pcb`**: 2-layer PCB layout featuring STM32F103 MCU integration, hotswap switch sockets, per-key diodes, and USB-C connectivity.
- **`hardware/pcb/vym.kicad_sch`**: Decoupled, functional block schematic diagram aligned to a standard 50-mil grid.
- **`hardware/pcb/vym.kicad_pro`** & **`vym.kicad_prl`**: KiCad 8.0 project and display configuration files.
- **`hardware/pcb/fp-lib-table` & `keyboard.kicad_sym`**: Footprint library table and custom symbol library.
- **`hardware/pcb/stm32_def.txt`**: MCU pin definition reference.
- **`hardware/production/`**: Target directory for production Gerber files, drill files, BOM, and SMT assembly packages.

### 2. Custom 3.75U Spacebar 3D CAD (`cad/keycaps/`)
- **`cad/keycaps/STEP/cherry_3_75U_spacebar.step`**: Custom 3.75U ergonomic spacebar STEP 3D CAD model (2.0mm wall thickness, 130° convex outward profile, MX stem & stabilizer mounts).
- **`cad/keycaps/STEP/cherry_3_75U_spacebar.FCStd`**: FreeCAD native parametric source model.
- **`cad/keycaps/ref_dimensions/`**: Dimensional profile diagrams for Cherry MX keycaps across R1–R4.

### 3. Firmware (`firmware/`)
- **`firmware/qmk/`**: QMK source files and MCU pin mappings.

### 4. Visual Assets & Layout Documentation (`docs/`)
- **`docs/images/main.png`**: Project overview rendering.
- **`docs/layouts/vym_keyboard_layout.json`**: Active Keyboard Layout Editor (KLE) layout definition for Vym.
- **`docs/layouts/vym_keyboard_layout_old.json`**: Legacy layout reference configuration.

---

## 📜 License

Distributed under the [MIT License](LICENSE).

