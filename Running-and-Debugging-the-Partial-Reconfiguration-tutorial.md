# Pre-Requirements (Installing and Compiling u-boot)

Before to use u-boot, you need to download the Xilinx u-boot and compile it for the zedboard as described [here](installing-sofware-tools-for-zynq). 

This step can be skipped since the u-boot.elf file is already available in the repository under Tools/u-boot

In the following, we assume that our working directory is the d:\PR_Tutorial.

In the Xilinx SDK tool, select a workspace. In this example, the workspace is located in d:\PR_tutorial\workspace

![PR_soft2](https://user-images.githubusercontent.com/2922836/72534284-d8093580-3876-11ea-8eaa-e91b2da395dd.png)

Create a new project by selecting File->new->Other->Xilinx->hardware Platform Specification

Select HW_Zedboard as a project name and provide the link to the .hdf file that has been obtained in Vivado. If you don't have it you can use the one located in the repository under the doc/TutorialFiles/PartialReconfiguration/HW folder.



![PR_soft3](https://user-images.githubusercontent.com/2922836/72534285-d8093580-3876-11ea-9b5d-82fafff9e66f.png)
![PR_soft4](https://user-images.githubusercontent.com/2922836/72534288-d8a1cc00-3876-11ea-9167-fbaf9801b0d8.png)
![PR_soft5](https://user-images.githubusercontent.com/2922836/72534289-d8a1cc00-3876-11ea-9f49-ecb1e27f9696.png)
![PR_soft6](https://user-images.githubusercontent.com/2922836/72534290-d8a1cc00-3876-11ea-8947-6eb36d731b7c.png)
![PR_soft1](https://user-images.githubusercontent.com/2922836/72534291-d8a1cc00-3876-11ea-8f5e-fc9c6ec7f434.png)



















# Running u-boot

In order to run u-boot from SDK, go to Debug Configuration and create a new System Debugger Application as on the next figure:

![running1](https://user-images.githubusercontent.com/2922836/72137093-7afb1480-338a-11ea-92e3-28f8e59a9b89.png)

In the application tab, select the first core in the summary panel.

Provide the name of your project : u-boot

In the Application field, give the path your u-boot.elf file that you have generated during the step [here](installing-sofware-tools-for-zynq).

![running2](https://user-images.githubusercontent.com/2922836/72137094-7afb1480-338a-11ea-81b6-30ff7a19092c.png)

In the Symbol Files Tab, add the symbol file path for debug purposes. The inclusion of the kerone.elf file makes it possible to access the source C + ASM code of the kernel for debug purposes. It is also possible to add the user.elf file if the user part of the kernel is to be debugged too.

![running3](https://user-images.githubusercontent.com/2922836/72137095-7afb1480-338a-11ea-8dd9-23b1f9e05afb.png)
Click Apply and close

# Launching the Ker-one 
 
Before launching Ker-one and debug through the jtag interface, make sure that the jumpers of the zedboard are set to the right configurations. The picture below shows the settings.

![running4](https://user-images.githubusercontent.com/2922836/72137096-7afb1480-338a-11ea-8513-1518d74c22ab.jpg)

1.  Launch the TERA TERM tool to display messages coming from the serial port. (New Connection -> Serial -> Port COMx)

2.  Click on Debug-Configuration and select u-boot. 

3. Click on Debug

Once u-boot is launched from SDK, the following messages should be displayed in the tera-term window:

![running5](https://user-images.githubusercontent.com/2922836/72137097-7b93ab00-338a-11ea-9149-92168c19888d.png)

# Launching Ker-one from SD CARD

In this part, we will download the kernel directly in u-boot and execute it (and debug it) from the command line.

In order to download the kernel from SD CARD, make sure that the kerone.elf file is stored on the SD card.  


at the u-boot prompt, type:

```
mmcinfo
fatload mmc 0 0x0 kerone.elf
dcache off
icache off
bootelf -p 0x0 
```
To download the `user.elf` file to Ker-one, add the following command: 
```fatload mmc 0 0x180B000 user.elf```


# Launching the Ker-one kernel from the Network via tftp

1. Prepare a tftp server that will run as a server on your host (For example tfpd64)

http://tftpd32.jounin.net/tftpd32_download.html

2. After u-boot prompt type

```
tftpboot 0 kerone.elf
tftpboot 180B000 user.elf
dcache off
icache off
bootelf -p 0
```

