This instruction is heavily based on Raspberry PI Kernel building specs - https://www.raspberrypi.org/documentation/linux/kernel/building.md


The resulting kernel is avalable at http://51.68.155.40/rt-rpi-4.14.tgz .


The build was made on a Debian stretch server.

First of all you need to prepare environment for building kernel ...

```
apt-get install git build-essential libncurses5-dev
```

Now download all needed code and tools - i decided to do it in directory /root/work/projects/rt-rpi/

```
mkdir -p /root/work/projects/rt-rpi/
cd /root/work/projects/rt-rpi/
git clone --depth=1 https://github.com/raspberrypi/linux -b rpi-4.14.y-rt
git clone https://github.com/raspberrypi/tools tools
echo PATH=\$PATH:/root/work/projects/rt-rpi/tools/arm-bcm2708/gcc-linaro-arm-linux-gnueabihf-raspbian-x64/bin >> ~/.bashrc
source ~/.bashrc
```

Start the build to local directories ... they should later be copied over to SD card. It will take 10-20 minutes to complete.

```
export KERNEL=kernel7 
make ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf- bcm2709_defconfig
make ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf- zImage modules dtbs -j 8
mkdir -p mnt/fat32/overlays
cp arch/arm/boot/zImage mnt/fat32/$KERNEL.img
cp arch/arm/boot/dts/*.dtb mnt/fat32/
cp arch/arm/boot/dts/overlays/*.dtb* mnt/fat32/overlays/
cp arch/arm/boot/dts/overlays/README mnt/fat32/overlays/
mkdir mnt/ext4
make ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf- INSTALL_MOD_PATH=mnt/ext4 modules_install
```

If you want to access built files, you can compress it and make available via HTTP server (e.g. apache2).

```
tar cfz /var/www/html/rt-rpi-4.14.tgz mnt
```


**Once you log onto your Raspberry PI**, download new kernel, make backups and copy kernel files ... I download it from my server (51.68.155.40)
```
wget http://51.68.155.40/rt-rpi-4.14.tgz
tar xfz rt-rpi-4.14.tgz
mkdir /backup
cp -R /boot/ /backup/
cp -R mnt/fat32/* /boot/
cp -R mnt/ext4/lib/modules/4.14.81-rt47-v7+/ /lib/modules/
```

After reboot your Raspberry should run Real-Time kernel ... Execute 
```
uname -r
```
The result should be: "4.14.81-rt47-v7+"


