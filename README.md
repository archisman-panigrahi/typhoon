

# <img src="typhoon/io.github.archisman_panigrahi.typhoon.svg" align="left" width="100" height="100">  <br> Typhoon

> Stylish weather application, powered by [Open-Meteo](https://open-meteo.com/), [OpenStreetMap](https://www.openstreetmap.org/) and [ipapi](https://ipapi.co/).

<img src="./assets/screenshots/typhoon.png" align="left" width="240" height="400"> <br>
<img src="./assets/screenshots/typhoon_animation.gif" align="center" width="180" height="300">
<img src="./assets/screenshots/typhoon-left-right.gif" align="center" width="180" height="300">

Typhoon is a beautiful weather application that provides real-time weather updates and forecasts in a highly configurable and colorful widget inspired by the Metro interface in Windows 8.

Originally based on [Stormcloud](http://github.com/consindo/stormcloud/) 1.1 by [Jono Cooper](http://github.com/consindo), Typhoon is powered by Open-Meteo, OpenStreetMap and ipapi.

### Features

- Real-time weather updates and forecasts for up to four days
- Interactive 24-hour forecast with chart and list views for hourly rain probability and temperature
- Customizable units of measurement
- Displays current temperature as launcher count
- Displays precipitation warning within app
- Displays system notifications for rain, snow or thunderstorm
- Configurable widget opacity and color
- Chameleonic background color based on wallpaper or accent color
- Temperature-based background color
- Supports customizable background color
- Powered by Open-Meteo, OpenStreetMap and ipapi
- Supports IP address-based location detection
- Supports multiple locations

## Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=archisman-panigrahi/typhoon&type=date&legend=top-left)](https://www.star-history.com/#archisman-panigrahi/typhoon&type=date&legend=top-left)

[![Stargazers repo roster for @archisman-panigrahi/typhoon](https://reporoster.com/stars/archisman-panigrahi/typhoon)](https://github.com/archisman-panigrahi/typhoon/stargazers)

## Climacons

Thanks to [Adam Whitcroft](https://adamwhitcroft.com/) for [Climacons](https://web.archive.org/web/20160531215708/http://adamwhitcroft.com/climacons/).

## Installation
On **Ubuntu** you can use the official [PPA](https://launchpad.net/~apandada1/+archive/ubuntu/typhoon).
<a href="https://repology.org/project/typhoon/versions">
    <img src="https://repology.org/badge/vertical-allrepos/typhoon.svg" alt="Packaging status" align="right">
</a>

```
sudo add-apt-repository ppa:apandada1/typhoon
sudo apt update
sudo apt install typhoon
```
On **Debian**, you can install the prebuild **.deb** package on [GitHub releases](https://github.com/archisman-panigrahi/typhoon/releases).

For **Arch** based distros Typhoon is available on the [AUR](https://aur.archlinux.org/packages/typhoon),
```
yay -S typhoon
```

On **Fedora**, you can use our official [COPR](https://copr.fedorainfracloud.org/coprs/apandada1/typhoon/).
```
sudo dnf copr enable apandada1/typhoon
sudo dnf install typhoon
```
You can also install the prebuild **.rpm** package on [GitHub releases](https://github.com/archisman-panigrahi/typhoon/releases).

**Distro agnostic** packages: 
Typhoon is available on [Flathub](https://flathub.org) and the [Snap Store](https://snapcraft.io/typhoon) (thanks to @soumyaDghosh).

<a href='https://flathub.org/apps/io.github.archisman_panigrahi.typhoon'>
    <img height='55' alt='Get it on Flathub' src='https://flathub.org/api/badge?locale=en'/>
  </a>
<a href="https://snapcraft.io/typhoon">
    <img height='55' alt="Get it from the Snap Store" src=https://snapcraft.io/en/dark/install.svg />
</a>

*Note that the wallpaper based chameleonic background does not work in the flatpak and snap packages due to confinement. They fall back to the accent color instead. To use wallpaper based chameleonic background feature, use the native packages instead.*

On **Windows**, download the prebuilt installers from [GitHub releases](https://github.com/archisman-panigrahi/typhoon/releases).

Linux-specific integrations (`dbus-python`, `python-gobject`, `libportal`) are optional on Windows.


## Blur

<img src="./assets/screenshots/blur_kde_screenshot.png" align="center" alt="Typhoon with KDE blur effect">

By default, Typhoon supports transparency in nearly all desktop environments. However, thanks to Qt, you can also make the background blur with the following methods:
- GNOME: Use [Blur my Shell](https://extensions.gnome.org/extension/3193/blur-my-shell/) extension.
- KDE Plasma: Install KVantum and enable blur option for transparent windows in KVantum settings. Alternatively use [kde-blur](https://github.com/can1357/kde-blur) effect for KWin if you don't want to install KVantum.
- Cinnamon: Install the [Blur Cinnamon](https://cinnamon-spices.linuxmint.com/extensions/view/104) extension.


## Build System
This project uses the Meson build system for configuration and installation.

### Build Instructions
1. Ensure you have Meson and Ninja installed on your system.
2. Install the dependencies:
   - Common: `PyQt6`, `PyQt6-WebEngine`
   - Linux extras: `dbus-python`, `python-gobject`, `libportal`
3. Navigate to the project directory.
4. Run the following commands to build and install the application:

```bash
meson setup builddir --prefix=/usr
sudo ninja -C builddir install
```

To uninstall, run

```bash
sudo ninja -C builddir uninstall
```

### Running the Application
After installation, you can run the application using:

```bash
typhoon
```

## License
This project is licensed under the GPL-3. See the [LICENSE file](https://github.com/archisman-panigrahi/typhoon/blob/master/COPYING) for more details.
