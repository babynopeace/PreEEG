# Third-Party Open-Source Notices (PreEEG)

PreEEG incorporates or dynamically links against the following unmodified open-source libraries in its Windows portable distribution (`_internal/`). Each component remains the property of its respective copyright holders and is governed by its own license terms.

Verbatim license texts are bundled in the [`licenses/`](licenses/) directory alongside this file.

---

## 1. Bundled Runtime Libraries

| Component | Version | License | License Text | Upstream / Source Code |
| :--- | :---: | :--- | :--- | :--- |
| **PySide6-Essentials** | `6.12.1` | LGPL-3.0-only (used under LGPLv3; dual/multi-licensed upstream) | [LGPL-3.0.txt](licenses/LGPL-3.0.txt), [GPL-3.0.txt](licenses/GPL-3.0.txt) | https://code.qt.io/cgit/pyside/pyside-setup.git/ · https://pyside.org |
| **shiboken6** | `6.12.1` | LGPL-3.0-only (used under LGPLv3) | [LGPL-3.0.txt](licenses/LGPL-3.0.txt), [GPL-3.0.txt](licenses/GPL-3.0.txt) | https://code.qt.io/cgit/pyside/pyside-setup.git/ |
| **Qt 6** (`QtCore`, `QtGui`, `QtWidgets`, `QtNetwork` runtime) | `6.12.1` | LGPL-3.0-only | [LGPL-3.0.txt](licenses/LGPL-3.0.txt), [GPL-3.0.txt](licenses/GPL-3.0.txt) | https://download.qt.io/official_releases/qt/ · https://code.qt.io/cgit/qt/ |
| **Python** | `3.12` | PSF License Agreement | [python-PSF.txt](licenses/python-PSF.txt) | https://www.python.org/downloads/source/ |
| **pyqtgraph** | `0.14.0` | MIT License (CET colormaps CC-BY per upstream) | [pyqtgraph-MIT.txt](licenses/pyqtgraph-MIT.txt) | https://github.com/pyqtgraph/pyqtgraph |
| **NumPy** | `2.5.5` | BSD-3-Clause (with bundled 0BSD/MIT/Zlib/CC0 components) | [numpy-BSD-3-Clause.txt](licenses/numpy-BSD-3-Clause.txt) | https://github.com/numpy/numpy |
| **SciPy** | `1.18.1` | BSD-3-Clause | [scipy-BSD-3-Clause.txt](licenses/scipy-BSD-3-Clause.txt) | https://github.com/scipy/scipy |
| **h5py** | `3.16.0` | BSD-3-Clause | [h5py-BSD-3-Clause.txt](licenses/h5py-BSD-3-Clause.txt) | https://github.com/h5py/h5py |
| **HDF5** (bundled with h5py) | bundled | BSD-style HDF5 License | [hdf5-BSD.txt](licenses/hdf5-BSD.txt) | https://github.com/HDFGroup/hdf5 |

> **PySide6 / Qt Module Audit**: PreEEG imports exclusively LGPLv3-licensed Qt modules (`PySide6.QtCore`, `PySide6.QtGui`, `PySide6.QtWidgets`). No GPLv3-only Qt add-on modules (such as Qt Charts, Qt Data Visualization, or Qt Quick 3D) are imported or used by PreEEG.

---

## 2. LGPLv3 Notice & Dynamic Library Replacement Instructions

PreEEG is distributed in **open-directory (`--onedir`)** format specifically so that the unmodified dynamically linked LGPLv3 libraries (**PySide6**, **shiboken6**, and **Qt 6**) remain replaceable by the end user in accordance with the GNU Lesser General Public License v3.0 (LGPL-3.0).

- **Corresponding Source Code**: PreEEG uses unmodified official binaries of PySide6-Essentials, shiboken6, and Qt 6 distributed via PyPI and Qt Group. You may obtain the exact corresponding source code from:
  - PySide6 / shiboken6: https://code.qt.io/cgit/pyside/pyside-setup.git/
  - Qt 6: https://download.qt.io/official_releases/qt/ and https://code.qt.io/cgit/qt/
- **How to Replace LGPLv3 Libraries**:
  1. Close PreEEG completely.
  2. Navigate to the extracted PreEEG installation directory (the folder containing `PreEEG.exe`).
  3. Locate the dynamically linked libraries inside:
     - `_internal\PySide6\` (Qt 6 DLLs, plugins, and PySide6 extension modules `.pyd`)
     - `_internal\shiboken6\` (shiboken6 DLLs and extension modules `.pyd`)
  4. Replace the target `.dll` / `.pyd` files with ABI-compatible builds compiled from your modified LGPL-3.0 source code (Windows x64, Python 3.12 ABI, matching MSVC runtime).
  5. Restart `PreEEG.exe`. The proprietary executable loads the shared libraries dynamically at runtime from those directories.
- **No Anti-Tivoization / Reverse-Engineering Restriction**: As expressly stated in Section 5 of [`LICENSE`](LICENSE), PreEEG's proprietary license restrictions do **not** restrict modification, replacement, or reverse engineering strictly for debugging modifications to the LGPLv3-covered libraries.

---

## 3. External User-Installed Software (NOT Bundled)

PreEEG does **not** bundle, modify, or redistribute the following external tools; users must install and license them separately:

- **MathWorks MATLAB** — proprietary commercial software (https://www.mathworks.com/).
- **EEGLAB** (SCCN / UC San Diego) — BSD 2-Clause (https://github.com/sccn/eeglab).
- **EEGLAB Plugins** (e.g., `biosig`, `firfilt`, `clean_rawdata`, `ICLabel`, `bva-io`, `neuroscanio`, `xdfimport`) — each plugin is governed strictly by its own upstream license and copyright notices. In particular, note that portions of `clean_rawdata` (e.g., `asr_calibrate.m` / `asr_process.m`) state non-commercial use notices from The Regents of the University of California and include GPLv3 components; users and commercial licensees must comply with upstream terms directly.

---

## 4. Bundled Example Datasets & Electrode Coordinate Templates

Public example EEG datasets located in `examples/` and standard electrode montage files located in `channel_locs/` remain governed by their respective upstream licenses and academic citations as listed in [`README.md`](README.md).
