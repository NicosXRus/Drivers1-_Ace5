## v3.1 new

### NakanoVFS (New Mount Engine)
- Added **NakanoVFS** (`02_vfs`) — a kernel-level VFS redirection mode (`nakanovfs.ko`, built for `6.1` / `6.12` kernels) that replaces legacy `03_overlaydata`.
- Packs ODM files (including `upperdir` changes) into a compressed EROFS image (`odm.img`), mounts it in a hidden directory, and redirects `/odm` access without mounting OverlayFS over `/odm`.
- Hides mount points and loop devices, applies SELinux rules in kernel space, and supports rebootless **Hot Apply** from WebUI.
- Includes **Safe Mode** fallback (`module.prop`), `pstore` kernel panic detection, and orphaned loop cleanup.

### Drivers & Build
- Updated ODM driver base from `17.0.0.105` to **17.0.1.200**.
- Removed manual OS selection: auto-detects **OxygenOS** (`< 17`) and **ColorOS** (`17+`).
- Main hero card displays the 3-part ODM version on `17+` (e.g. `17.0.1`, keeping `17` for `17.0.0.xxx`), while Updater displays the base `num` (`17`).
- Unified runtime structure under `ext/`, added `uninstall.sh`, and modular build flags (`-modes`, `-webui`, `-banner`, `-theme`).

### WebUI & QuintFluid Engine
- Added **QuintFluid Engine** (`.qfluid` import/export, theme carousel, custom wallpapers with cropper, live layout editor, and **Monet** extraction).
- Added **MD3 Expressive** (NoMount-style segmented UI) and **COUI 17** styles, light mode, seasonal New Year theme (Dec 6 – Jan 14), and `2.8` card / `3.0` fullscreen updater styles.
- **OxygenOS 15/16**: default red Monet (`#E5141F`), red `1` digit + `OxygenOS` text branding, and physics-based `Never Settle` easter egg (plus JS/CSS fireworks for OOS 17).
- Added **Setup Wizard**, `odm.img` size reporting in Home info, Monet-tinted boot splash, lazy loading for faster startup, and fixed Theme Editor horizontal chip scrolling.

### Extras
- Added **Games Hub** (Chess, Domino, Battleship, Snake, Checkers, Hearts, Minesweeper), **Achievements**, and built-in **Docs**.
