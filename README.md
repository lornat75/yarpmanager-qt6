# yarpmanager (Qt6)

Qt6 port of the `yarpmanager` GUI (YARP's `src/guis/yarpmanager`), with the same
functionalities as the Qt5 version.

This folder is a self-contained CMake project and it is **not** part of the
YARP build: it is configured on its own, against an already installed YARP,
and it can be moved or copied anywhere.

## Requirements

Build dependencies:

| Dependency | Version | Notes |
|---|---|---|
| CMake | >= 3.19 | |
| C++ compiler | C++20 | e.g. GCC >= 10, Clang >= 10, MSVC 2019 16.11 |
| YARP | >= 4.0, `master` at commit `6af0790c3` (PR #3413) or later | built or installed, with `YARP_manager` and `YARP_profiler`; older versions lack `Application::usesAppParameters()` and the build fails |
| YCM | >= 0.18 | required by YARP's package files |
| Qt6 | >= 6.2 | `Core`, `Gui`, `Widgets` and `Svg` |

Runtime dependencies:

* the YARP and Qt6 libraries above
* the Qt6 SVG plugins (`imageformats/libqsvg`, `iconengines/libqsvgicon`):
  almost all the icons are SVG, without them the GUI shows no icons

Not needed:

* Eigen: if YARP was built with Eigen, `YARP_math` is linked (YARP_manager
  uses it), but Eigen itself is used only to build YARP
* TinyXML: YARP bundles its own copy; only if YARP was built against the system
  TinyXML, its library must be installed

On Ubuntu/Debian (24.04), with YARP and YCM built from source:

```sh
sudo apt install cmake build-essential qt6-base-dev qt6-svg-dev libqt6svg6
```

The folder bundles everything else it needs:

* `icons/`: copies of the icons from YARP's `data/icons` used by `res.qrc`
* `images/`: background images and the YARP logo (from YARP's `doc/images`)
* `extern/dirent/`: `dirent.h` (MIT, Toni Ronkko), used only with MSVC

## Build

```sh
cmake -S yarpmanager-qt6 -B build-yarpmanager-qt6 \
      -DYARP_DIR=<yarp build dir, or yarp install prefix/lib/cmake/YARP> \
      -DCMAKE_PREFIX_PATH=<qt6 install prefix>
cmake --build build-yarpmanager-qt6
cmake --install build-yarpmanager-qt6 --prefix <prefix>
```

The executable is called `yarpmanager-qt6`, so that it does not clash with the
Qt5 `yarpmanager` installed by YARP. Use `-DYARPMANAGER_QT6_OUTPUT_NAME=yarpmanager`
to change it. On macOS, `-DYARPMANAGER_QT6_MACOS_BUNDLE=ON` builds an app bundle.

## Changes with respect to the Qt5 version

* `QSignalMapper::mapped(QWidget*)` (removed in Qt6) replaced by `mappedObject`.
* `QComboBox::activated(QString)` (removed in Qt6) replaced by `textActivated`.
* `QLayout::setMargin()` (removed in Qt6) replaced by `setContentsMargins()`.
* `QVariant` cannot be built from `char*` anymore: strings are wrapped in `QString`.
* Removed the unused `QtOpenGL/QGLWidget` include and the `QT_VERSION` checks.
* Added missing `#include <QFile>`.
* `.ui` files: the Qt Designer resource hints now point to the local `res.qrc`
  instead of the ones of `yarplogger` and `yarpdataplayer` (no runtime change).

## Known issues

These were found while porting and were left unchanged, so that the behaviour
stays the same as the Qt5 version. Each one is marked in the code with
`FIXME(yarpmanager-qt6)` (`grep -rn 'FIXME(yarpmanager-qt6)' .`).

In this GUI (all inherited from the Qt5 version):

1. **Builder grid never drawn** (`src-builder/builderwindow.cpp`): the
   background is loaded from `:/images/background2.png`, but `res.qrc`
   registers it as `:/background2.png`, so "Show grid" has no visible effect.
2. **Missing slot** (`src-manager/applicationviewwidget.cpp`): the builder dock
   `topLevelChanged(bool)` signal is connected to
   `ApplicationViewWidget::onBuilderFloatChanged(bool)`, which does not exist;
   at startup Qt prints `QObject::connect: No such slot ...`.
3. **Save log errors ignored** (`src-manager/logwidget.cpp`): the result of
   `QFile::open()` is not checked, so a cancelled dialog or an unwritable file
   silently saves nothing.
4. **C++20 warnings**: arithmetic between `QGraphicsItem::UserType` and
   `ItemType` (in `src-builder/`) triggers
   `-Wdeprecated-enum-enum-conversion`; harmless, but noisy.

In YARP (to be fixed there):

5. **Incomplete package files** (`CMakeLists.txt`): the `YARP_manager` and
   `YARP_profiler` package files do not find `YARP_sig`, `YARP_companion` and
   (when YARP is built with Eigen) `YARP_math`, which their static libraries
   link to; this project works around it by requesting those components first
   (`math` as optional: it is not used by the GUI, and does not require Eigen
   to build this project).
6. **Configure failure**: configuring YARP with
   `-DYARP_COMPILE_PORTMONITOR_PLUGINS=OFF` fails with
   `file COPY cannot find ".../_target_yarp_ini_files-NOTFOUND"` (from
   `cmake/YarpInstallationHelpers.cmake`).
