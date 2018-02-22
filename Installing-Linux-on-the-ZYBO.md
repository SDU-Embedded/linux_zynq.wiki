The following guide will help you install Linux on the ZYBO board from Digilent.

It is based upon the workflow of [Xilinx Linux getting started guide](http://www.wiki.xilinx.com/Getting+Started).

***
# Building the Boot Files
### 1. Prerequisites
- Working installation of Xilinx Vivado and SDK.
- ZYBO board files installed: [Installation guide](https://reference.digilentinc.com/reference/software/vivado/board-files?redirect=1)

### 2. Fetching Sources
Start by creating a directory for all the files that will be used.
Then fetch the relevant sources:

- U-Boot: [SDU-Embedded/u-boot-xlnx](https://github.com/SDU-Embedded/u-boot-xlnx)
- Xilinx Linux Kernel 4.10 release (download .zip or .tar.gz): [zynmp-dt-fixes-for-4.10](https://github.com/SDU-Embedded/linux-xlnx/releases/tag/zynmp-dt-fixes-for-4.10)
- Device Tree generator plugin for SDK: [SDU-Embedded/device-tree-xlnx](https://github.com/SDU-Embedded/device-tree-xlnx)

### 3. Install and Setup of Tools
In the process of installing Linux on the ZYBO board on a fresh installation of Ubuntu 16.04, it was found necessary to install the following packages:

```bash
apt install libncurses5-dev libncursesw5-dev u-boot-tools device-tree-compiler flex libssl-dev 
```

To be able to cross compile for the ZYBO the `CROSS_COMPILE` variable has to be set for the Zynq-7000 (CodeSourcery - soft float), as shown below.  The `$PATH` environment variable also has to be set correctly by exporting the Xilinx `settings64.sh` file.

```bash
export CROSS_COMPILE=arm-xilinx-linux-gnueabi-
source <Xilinx installation directory>/Vivado/<version>/settings64.sh
```
* Note that arm-xilinx-linux-gnueabi- is deprecated and from SDK 2017.2 was removed. Use instead arm-linux-gnueabihf- 

### 4. Device Tree Compiler
#### Check if Device Tree Compiler is installed

Most systems have the `DTC` (Device Tree Compiler) installed.
Check if your system has it by running: 

```bash
dtc -v
```

If the shell responds with a version number you can skip the next step.

#### Build Device Tree Compiler
Download `DTC` [here](https://git.kernel.org/pub/scm/utils/dtc/dtc.git).

Navigate to the DTC source directory, then build by running `make`:

```bash
make
```
Xilinx recommends adding this directory to the `$PATH` variable:

```bash
export PATH=`pwd`:$PATH
```

### 5. Build U-Boot
Navigate to the U-Boot source directory `u-boot-xlnx`.
To build U-Boot for the ZYBO run the following commands:
```bash
make zynq_zybo_config
make
```
When completed a u-boot file is created in the source directory and the `mkimage` utility is created in the `tools` directory.
The `mkimage` needs to be available when building the kernel and therefore the `tools`  directory needs to be added to the `$PATH` variable:
```bash
cd tools
export PATH=`pwd`:$PATH
```
Later the u-boot file needs to be used in Xilinx SDK and because SDK only lists files with an extension, we need to give it one.
Navigate one directory up and rename:
```bash
cd ..
mv u-boot u-boot.elf
```

### 6. Build Linux Kernel
Navigate to the Linux kernel source directory `linux-xlnx-zynmp-dt-fixes-for-4.10`.

Start by downloading the configuration file  `xilinx_zynq_defconfig`  [here](https://github.com/SDU-Embedded/linux_zynq/blob/master/linux_zybo/xilinx_zynq_defconfig).
Then copy the file to `arch/arm/configs/`.

To build the Linux kernel correctly for the ZYBO it needs to be configured by running the following commands from the source directory:

```bash
make ARCH=arm xilinx_zynq_defconfig
make ARCH=arm menuconfig
```
No changes are required in the kernel configuration menu. Exit the menu unless you want to configure the kernel further.

To build the kernel image run:
```bash
make ARCH=arm UIMAGE_LOADADDR=0x8000 uImage
```
At this point you may want to fetch a cup of coffee as it may take a couple of minutes to complete.
In the process of making the `uImage` file, the U-Boot header will be added to the file.
When the process is finished the kernel is compiled into the `uImage` that is located at `arch/arm/boot/`

To build the kernel modules run:
```bash
make ARCH=arm modules
```

The modules need to be installed into the file system (the second partition of the SD card). The easiest way is to mount the partition and install the modules directly into it, but it is also possible to use a local folder and move the modules later.
To install the modules into the mounted file system run:
```bash
sudo make ARCH=arm INSTALL_MOD_PATH=mnt/ modules_install
```

### 7. Create FSBL and Boot Image
Launch Vivado and create a new project. Choose the ZYBO as the board.

Create a new block design, add the `ZYNQ7 Processing System` and let Vivado do `Run block automation`.
Double click the `ZYNQ7 Processing System` and verify that `ENET 0` is set to `MIO 16 .. MIO 27` and `MDIO` is set to `MIO 52 .. MIO 53` as shown below.

![alt text]( https://github.com/SDU-Embedded/linux_zynq/raw/master/graphics/mio_config.png "MIO Configuration")

Now add the `Processor System Reset`. Do not press `Run Connection Automation`.
Connect the two IP cores as shown below. Hereafter you can add all the IP cores you need.

![alt text]( https://github.com/SDU-Embedded/linux_zynq/raw/master/graphics/zybo_fsbl.png "ZYBO block design")

Create HDL wrapper and generate bitstream.
Export hardware including bitstream and launch SDK.
Create a new application project, name it `fsbl`, click `next`. Choose `Zynq FSBL` and click `Finish`.
In the project explorer pane right-click on the project folder named `fsbl` and choose `Create Boot Image`. In the Boot image partitions section click `Add`, navigate to the U-Boot source directory and click on the `u-boot.elf` file.

The window should now look similar to the one shown below:
![alt text](https://github.com/SDU-Embedded/linux_zynq/raw/master/graphics/boot_image_window.png "Create Boot Image window")

Click Create Image and after a short wait the `BOOT.bin` file is created at the specified output path.

### 8. Build Device Tree Blob
#### Creating Device Tree Source files
Building the device tree blob can be done with the same hardware as defined in the previous section. It needs to be done in SDK with hardware and bitstream exported.

Start by downloading the `devicetree.dts` file [here](https://github.com/SDU-Embedded/linux_zynq/blob/master/linux_zybo/devicetree.dts).

In SDK click on `Xilinx Tools` -> `Repositories`. In the Local Repositories area click `New`, navigate to the `device-tree-xlnx` directory and press `OK`.
This makes the device tree generator directory available for SDK. 

Now click on `File` -> `New` -> `Board Support Package`. In the `Board Support Package OS` area click on `device_tree`, then `Finish`. A `Board Support Package Settings` window will appear, just click `OK`.

In the project explorer pane right-click on the project directory `device_tree_bsp_0` and click on `Import`. Click `General`->`File system`, navigate to the directory of the downloaded `devicetree.dts`, click `OK`, tick the file and press `Finish`.

The `devicetree.dts` imports the Xilinx generated `system-top.dts` and sets the correct boot arguments.

#### Compiling a Device Tree Blob file
Now device tree compiler `dtc` needs to be used to compile a device tree blob file, `.dtb`.

Navigate to the following directory:
```bash
<project>/<project>.sdk/device_tree_bsp_0/ 
```
Compile the `devicetree.dtb` file using the `dtc` utility by running the following command:
```bash
dtc -I dts -O dtb -o devicetree.dtb devicetree.dts
```
# Creating a Bootable SD card
### 9. Formatting the SD card
A SD card can be formatted using different tools. The command line utility [fdisk](https://wiki.archlinux.org/index.php/Fdisk) or the GUI [GParted](http://gparted.org/) are the most popular.

The SD card needs to be formatted to:
- First 4 MB unallocated
- fat16 or fat32 formatted area of at least 16 MBs, labeled BOOT
- ext4 formatted area of at least 1 GB, preferably a lot more, labeled ROOT_FS

Using GParted the SD cards partitions should look like below:
![alt text]( https://github.com/SDU-Embedded/linux_zynq/raw/master/graphics/gparted.png "GParted window")

### 10. Writing the SD card
The following files should be placed in the `BOOT` partition of the SD card:
- BOOT.bin
- devicetree.dtb
- uImage

The `ROOT_FS` partition needs to contain a Linux user space. Linaro can be used. The 17.02 version can be found here: [linaro 17.02](http://releases.linaro.org/debian/images/developer-armhf/17.02/).
Download the `.tar.gz` file and decompress it to the `ROOT_FS` partition:
```bash
sudo tar xf linaro-jessie-developer-20161117-32.tar.gz --strip-components=1 -C <path>/ROOT_FS/
```
It is important to transfer the files correctly to maintain the file permissions.

# Booting the ZYBO
Put the SD card in the ZYBO, be sure to set the Programming Mode jumper to SD, connect the ZYBO to your computer with a USB cable and start a serial port communications program such as `minicom` or `socat`.
Now you can view the output of the boot process on the ZYBO.

***
Maintainers: 

Thomas Søndergaard Christensen <thsc@mmmi.sdu.dk> 