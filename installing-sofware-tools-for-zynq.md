# Installing and compiling U-BOOT

To download u-boot
```
git clone https://github.com/Xilinx/u-boot-xlnx.git
```

# Preparing the Compilation
In the u-boot-xlnx/include/configs folder, modify the zynq-common.h file, add 
#define CONFIG_CMD_ELF


```
export CROSS_COMPILE=arm-xilinx-linux-gnueabi-

export ARCH=arm
```

`make zynq_zed_config`

`make`

To check if the u-boot executable file has been generated correctly

`arm-xilinx-linux-gnueabi-readelf -h u-boot`

cp u-boot u-boot.elf