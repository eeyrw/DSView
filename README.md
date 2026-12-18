![DreamSourceLab Logo](DSView/icons/dsl_logo.svg)


# DSView 
DSView is a GUI program for supporting various instruments from [DreamSourceLab](http://www.dreamsourcelab.com), including logic analyzers, oscilloscopes, etc. DSView is based on the [sigrok project](https://sigrok.org).

The sigrok project aims at creating a portable, cross-platform, Free/Libre/Open-Source signal analysis software suite that supports various device types (such as logic analyzers, oscilloscopes, multimeters, and more).

# Status

The DSView software is in a usable state and has official tarball releases. However, it is still a work in progress. Some basic functionality is available and working, but other things are always on the TODO list.

# Useful links

- [dreamsourcelab.com](https://www.dreamsourcelab.com)
- [kickstarter.com](https://www.kickstarter.com/projects/dreamsourcelab/dslogic-multifunction-instruments-for-everyone)
- [sigrok.org](https://sigrok.org)

# Building and installing

See [INSTALL](INSTALL) for the complete list of dependencies and platform
specific packages. With Qt 6 installed in a custom prefix:

```sh
cmake -S . -B build -DCMAKE_PREFIX_PATH=/opt/Qt/6.12.0/gcc_64
cmake --build build -j$(nproc)
sudo cmake --install build --prefix /usr
sudo udevadm control --reload-rules
sudo udevadm trigger --subsystem-match=usb
```

For development, the executable can also be run directly from the source
tree (`build.dir/DSView`); runtime resources, translations and protocol
decoders are located automatically.

# Linux Wayland and HiDPI

This branch includes Linux desktop improvements for modern compositors:

- Native Wayland window management uses compositor-driven move/resize
  (`QWindow::startSystemMove()` / `startSystemResize()`), transient parent
  dialogs and `xdg_popup` positioning.
- HiDPI and fractional Wayland scaling are supported. Waveform rendering
  uses device-pixel-aware min/max decimation so high-DPI acquisition stays
  responsive.
- Window screenshots fall back to widget rendering on Wayland, where
  `QScreen::grabWindow()` is restricted.
- High-resolution wheel and touchpad events are normalized and accumulated
  so waveform zoom, left-panel channel dials and numeric inputs are not
  overly sensitive or unresponsive.
- Desktop integration sets `StartupWMClass` and the Wayland app ID to match
  the installed `dsview.desktop` entry.

# Copyright and license

DSView software is licensed under the terms of the GNU General Public License
(GPL), version 3 or later.

While some individual source code files are licensed under the GPLv2+, and
some files are licensed under the GPLv3+, this doesn't change the fact that
the program as a whole is licensed under the terms of the GPLv3+ (e.g. also
due to the fact that it links against GPLv3+ libraries).

Please see the individual source files for the full list of copyright holders.
