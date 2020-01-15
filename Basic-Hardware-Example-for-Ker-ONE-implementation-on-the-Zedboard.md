![HW1](https://user-images.githubusercontent.com/2922836/72065277-3023c300-32de-11ea-9018-ae1eeb411629.png)

![HW2](https://user-images.githubusercontent.com/2922836/72065278-3023c300-32de-11ea-8eec-b88e5b102f75.png)

Select the Zedboard Zynq Evaluation and Development Kit in the Boards menu

![HW3](https://user-images.githubusercontent.com/2922836/72065279-3023c300-32de-11ea-8cd3-163f19ed7b22.png)

Now that you have configured your project with the new project wizard, you now are presented with the default view of Vivado.  You will see the Flow Navigator on the left side of the window.  The Flow Navigator is where you will be launching the various steps of your design process, including creating a new Block Design with IPI.  Find the IP Integrator tree item, expand it, and select 'Create Block Design'.

![HW4](https://user-images.githubusercontent.com/2922836/72065281-3023c300-32de-11ea-998a-554aab8fad77.png)
A small pop up will show up asking you to name your design.  We will only have one block design in this project, so I have named mine 'design_1'.  Name your project and click OK.

![HW5](https://user-images.githubusercontent.com/2922836/72065282-30bc5980-32de-11ea-855d-73cd72c08b87.png)

The IPI block design is now open, and you can see a "Diagram" tab now appears within the Block Design view on the right side of the Vivado window.  Locate the small green advisory bar on the top of the Diagram tab.  We want to add the Zynq Processing System (PS) to our design, so we will click the 'Add IP' link within the advisory.

![HW6](https://user-images.githubusercontent.com/2922836/72065283-30bc5980-32de-11ea-956d-bd270d27ab73.png)

When we click the Add IP link, we are presented with a list of available IP to be added to the design.  There are a large number, but we are only interested in one: "ZYNQ7 Processing System".  Find the Zynq PS within the list (it's in alphabetical order) and double click to add it to your design.

Awesome.  We now have the PS within the IPI block.  You can double click to view all of the settings you are used to seeing within XPS.  Since we selected the Zedboard as our target, and Vivado is 'Board Aware', we do not need to change any of the configuration.  Here is what the window looks like though for your reference.  You can poke around and just click Cancel when you are done (as to not save any changes).

Once you click the 'Run Block Automation' link, you will see that two busses have been defined on the top right of the PS block: DDR and FIZED_IO.  The DDR bus is, rather explicitly, the DDR bus.  The FIXED_IO bus is the MIO configuration for the Zedboard (since that was the board we targeted when creating the project).  A pop-up will show asking if you want to 'auto connect' the two busses.  Select OK to continue.


![HW7](https://user-images.githubusercontent.com/2922836/72065284-30bc5980-32de-11ea-9ca5-9e0978314668.png)

![HW8](https://user-images.githubusercontent.com/2922836/72065285-30bc5980-32de-11ea-9ff3-960ca8a331f0.png)

Now that we have the external IO connected, there is just a single other connection that we need to make.  (Note: there is a few different ways we can do this, but for simplicity I am doing it this way, more on AXI busses and connections in a later blog post).  We have a single AXI bus coming out of the PS (there are others, but we only have one configured here - a result of the 'board aware' configuration of the Zedboard), and we need to clock it with one of the four clocks that are produced via the PS.  On the right side of the PS IPI block you can see the 'FCLK_CLK0' signal - this is one of the four output clocks from the PS.  On the left side of the block you can see a 'M_AXI_GP0_ACLK' signal - this is the input clock for the single configured AXI bus on the PS.  There are a number of other signals/busses present, however we won't be using any of those for our base Zynq design.

To connect signals we need to select a output signal (right side of a block) and then select a input signal (left side of a block).  Move your mouse and select the FCLK_CLK0 signal, and then click the M_AXI_GP0_ACLK signal.  You will notice after you select the output, the inputs on the left side of the block will highlight with green check markers (these will only show up if you hover over a block).

Note: if the 'line tool' stays engaged after you make the connection, you can hit 'ESC' on your keyboard to get out of the draw tool.


![HW9](https://user-images.githubusercontent.com/2922836/72065286-3154f000-32de-11ea-9e5d-ada24a838498.png)

In the Block Design sources, right click on design_1.bd and select Create HDL Wrapper, then Let Vivado manage wrapper and auto-update

Setup a UART output. Most board will have this configured by default in the "Peripheral I/O Pins" section. 

![HW10](https://user-images.githubusercontent.com/2922836/72065287-3154f000-32de-11ea-8a26-0415e3379c96.png)

Setup a 100Mhz clock from the PS to the PL. This is usually the default setup in the "Clock Configuration" section. 

![HW11](https://user-images.githubusercontent.com/2922836/72065288-3154f000-32de-11ea-80ab-ada87974b501.png)

Enable the FPGA to PS interrupt lines in the "Interrupts" section. This will enable routing up to 16 individual interrupts from the FPGA to the Cortex-A9 interrupt controller. 

![HW12](https://user-images.githubusercontent.com/2922836/72065289-3154f000-32de-11ea-9b46-3e4f442cf954.png)

Click OK in the "Re-customize IP" dialog.

# Add Soft Peripherals

Now that the Zynq block is properly configured it's time to add the soft timers. these timers will then be connected to the Zynq master port via an AXI interconnect and mapped into the main ARM interconnect address space.

Add two AXI Timer to the block design. This can be done in a similar fashion as the Zynq block by right clicking in the canvas and then select Add IP. From the Add IP dialog search for "AXI Timer" and add it to the design. Repeat once for the second timer. 

![HW13](https://user-images.githubusercontent.com/2922836/72065290-31ed8680-32de-11ea-8167-f2a0db33e97b.png)

Connection automation, available from the highlighted green bar, can be used to connect the timers automatically. 

![HW14](https://user-images.githubusercontent.com/2922836/72065291-31ed8680-32de-11ea-94bb-b86849bdce4c.png)

The timers should now be connected to the Zynq block via a new AXI Interconnect automatically added by the connection automation design assistance. You may notice that a reset processing system is also part of the design now. 


![HW15](https://user-images.githubusercontent.com/2922836/72065292-31ed8680-32de-11ea-9488-0af6f6ec5fe1.png)

Connection automation also automatically assigns address ranges to the peripheral being connected. You can consult the resulting address map in the "Address Editor" pane of the block diagram editor.

![HW16](https://user-images.githubusercontent.com/2922836/72065293-31ed8680-32de-11ea-89ff-bf4c06878c30.png)

Add a single "Concat" block instance from the "Add IP" dialog. This block can be used to aggregate the interrupt signals routed to the PS. The output of this block should be connected to the IRQ_F2P[0:0] port of the Zynq block. Then the interrupt line of axi_timer_0 connected to pin 0 of the Concat block. The same should be done to axi_timer_1 and connected to pin 1 of the Concat block. The final schematic should look like 


![HW17](https://user-images.githubusercontent.com/2922836/72065295-32861d00-32de-11ea-901b-94c52807d26c.png)

The design can be checked for errors by clicking the "Validate Design" button.

# Generate HDL Design Files

In the Sources tree right click the block design file and select "Generate Output products". 

Right click again and select "Create HDL Wrapper" this time. When prompted select "Let Vivado Manage Created Wrappers".

# Synthesis, Implement and Generate Bitstream

To perform the synthesis, implementation and bitstream generation all at once click "Generate Bitstream" in the "Program and Debug" section of the Flow Navigator. When prompted to run the synthesis and implementation step prior to generation click yes. 

To export the design select the "Export Hardware" option in the File menu. Make sure to select "Include Bitstream". 

Launch the SDK by selecting the "Launch SDK" option, again in the File menu.

This concludes the hardware design portion of this tutorial.