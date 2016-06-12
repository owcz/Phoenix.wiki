# DRAFT

Built on Ubuntu 16.04

## Dependencies: 
```
sudo apt-get install bison build-essential gperf libasound2-dev libatkmm-1.6-dev libbz2-dev libcap-dev libcups2-dev libdrm-dev libegl1-mesa-dev libfontconfig1-dev libgcrypt11-dev libgstreamer-plugins-base0.10-dev libgstreamer0.10-dev libnss3-dev libpci-dev libpulse-dev libssl-dev libudev-dev libx11-xcb-dev libx11-xcb1 libxcb-glx0-dev libxcb-icccm4 libxcb-icccm4-dev libxcb-image0 libxcb-image0-dev libxcb-keysyms1 libxcb-keysyms1-dev libxcb-randr0-dev libxcb-render-util0 libxcb-render-util0-dev libxcb-shape0-dev libxcb-shm0 libxcb-shm0-dev libxcb-sync0-dev libxcb-xfixes0-dev libxcb-xinerama0-dev libxcb1 libxcb1-dev libxcomposite-dev libxcursor-dev libxdamage-dev libxrandr-dev libxrender-dev libxss-dev libxtst-dev 
```
	
## Source:
```
wget http://download.qt.io/official_releases/qt/5.6/5.6.0/single/qt-everywhere-opensource-src-5.6.0.tar.gz
tar -xf qt-everywhere-opensource-src-5.6.0.tar.gz
```	
## Configure:
```
./configure -prefix $PWD/../prefix/ -release -opensource -confirm-license -static -qt-zlib -qt-libpng -qt-libjpeg -qt-freetype -nomake examples -nomake tests
```
	
## Build:
```
./build.sh
```