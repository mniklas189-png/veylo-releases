# Veylo

A light, power-efficient web browser with a liquid-glass look and a built-in
ad & tracker blocker. It uses the web engine of your system: Edge WebView2 on
Windows, WebKitGTK on Linux.

This repository only holds the finished programs. Get the newest one under
[Releases](https://github.com/mniklas189-png/veylo-releases/releases/latest).

## Install

**Windows 10 and 11:** download `Veylo.exe` and start it. It installs itself
for your user (no admin rights) and shows up in the Start menu and under
Settings > Apps.

**Ubuntu, Debian, Mint, Pop!_OS** (64-bit, Ubuntu 24.04 / Debian 13 or newer):
download `veylo_<version>_amd64.deb`, then

    sudo apt install ./veylo_*_amd64.deb

**Other Linux:** download `veylo-linux-x64.tar.gz`, unpack it and run
`sh install.sh` in the folder. It installs what is missing and puts Veylo in
your app menu.

## Updates

From version 0.2.0 on, Veylo looks for a new release once a day and asks
before it installs it. Older versions have to be replaced by hand once.
