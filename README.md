# Custom_Rpi3_Image

<div>
<img src="assets/Screenshot%20from%202026-07-20%2022-28-08.png" width="300" alt="bootfs format">
<img src="assets/Screenshot from 2026-07-20 22-28-58.png" width="300" alt="bootfs format">
<div>

## Toolchain
### Download crosstool-NG source
```
cd ~
git clone https://github.com/crosstool-ng/crosstool-ng
cd crosstool-ng/

# Switch to the latest release
git checkout crosstool-ng-1.28.0 -b 1.28.0
```
### Build and Install crosstool-NG
```
./bootstrap
./configure --prefix=${PWD}
make
make install
export PATH="${PWD}/bin:${PATH}"
```
## Kernel
### Download the Kernel Source
```
cd ~
git clone --depth=1 -b rpi-6.16.y https://github.com/raspberrypi/linux.git
cd linux
```
### Config and Build the Kernel
Use the default config for the RPI3 model B [here.](https://www.raspberrypi.com/documentation/computers/linux_kernel.html#native-build-configuration)
```
PATH=$PATH:~/x-tools/aarch64-rpi3-linux-gnu/bin
make ARCH=arm64 CROSS_COMPILE=aarch64-rpi3-linux-gnu- bcm2711_defconfig
make -j$(nproc) ARCH=arm64 CROSS_COMPILE=aarch64-rpi4-linux-gnu-
```
### Root filesystem