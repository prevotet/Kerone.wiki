Description for one reconfigurable partition and two reconfigurable modules:

![PR1](https://user-images.githubusercontent.com/2922836/72067912-3d43b080-32e4-11ea-83b4-bd7777f0ca2f.png)

![PR2](https://user-images.githubusercontent.com/2922836/72067913-3d43b080-32e4-11ea-9f07-10409508702b.png)

Select the Zedboard Zynq Evaluation and Development Kit in the Boards menu

![PR3](https://user-images.githubusercontent.com/2922836/72067915-3d43b080-32e4-11ea-98ec-fac0e40058d4.png)

Select 'Create Block Design' and Name your project and click OK.

![PR4](https://user-images.githubusercontent.com/2922836/72067917-3d43b080-32e4-11ea-804d-3a1f33115632.png)

Press the '+' button to add IP:

![PR5](https://user-images.githubusercontent.com/2922836/72067918-3ddc4700-32e4-11ea-8345-b07a03aa90e4.png)

Select "ZYNQ7 Processing System" and double click to add it to your design:

![PR6](https://user-images.githubusercontent.com/2922836/72067919-3ddc4700-32e4-11ea-9a95-f90fb040e1be.png)

Click the 'Run Block Automation' link. A pop-up will show and  select OK to continue:

![PR7](https://user-images.githubusercontent.com/2922836/72067920-3ddc4700-32e4-11ea-9d1a-1abe848c377d.png)

![PR8](https://user-images.githubusercontent.com/2922836/72067922-3e74dd80-32e4-11ea-9d5d-7375256b12d8.png)

Because we will connect AXI-DMA and Zynq through the HP interface, we have to change some configurations. Double click to view all of the settings within Zynq. Select the 'PS-PL Configuration' from the Page Navigator. Find the 'HP Slave AXI Interface' tree item, expand it, and check 'S AXI HP0 interface'. Click OK in the "Re-customize IP" dialog:

![PR9](https://user-images.githubusercontent.com/2922836/72067923-3e74dd80-32e4-11ea-8857-48a0f5b07375.png)
![PR10](https://user-images.githubusercontent.com/2922836/72067924-3e74dd80-32e4-11ea-8041-a68ddcdae533.png)

# Add AXI-DMA

Now that the Zynq block is properly configured it's time to add the AXI-DMA. The AXI DMA IP core provides high-bandwidth direct memory access between the AXI4 memory mapped and AXI4-Stream IP interfaces.

Add three AXI-DMA to the block design. From the Add IP dialog search for "AXI DMA", select 'AXI Direct Memory Access' and add it to the design:

![PR11](https://user-images.githubusercontent.com/2922836/72067935-43399180-32e4-11ea-98b6-1298ec318dac.png)

Double click to view all of the settings within AXI-DMA:

![PR12](https://user-images.githubusercontent.com/2922836/72068000-5cdad900-32e4-11ea-9fba-032e469f88f6.png)

Uncheck the 'Enable Scatter Gather Engine' and 'Enable Write Channel'. The AXI4 memory-mapped to stream (MM2S) channel supports an AXI Control stream for sending user application data to the target IP.

![PR13](https://user-images.githubusercontent.com/2922836/72068002-5d736f80-32e4-11ea-9fae-3f01ce3f9286.png)

In Block Properties change its name to dma_in1:

![PR14](https://user-images.githubusercontent.com/2922836/72068004-5d736f80-32e4-11ea-9882-f19f395355a5.png)


Do the same thing for another AXI_DMA and change its name to dma_in2:

![PR15](https://user-images.githubusercontent.com/2922836/72068005-5d736f80-32e4-11ea-86d4-938d636a4bef.png)
Add a new AXI DMA named dma_in3 according to the following parameters. For the AXI stream to memory-mapped (S2MM)  channel, an AXI Status stream is provided for receiving user application data from the target IP.

![PR16](https://user-images.githubusercontent.com/2922836/72068006-5d736f80-32e4-11ea-8aa9-c66cacbefed5.png)

Click OK in the "Re-customize IP" dialog:

![PR17](https://user-images.githubusercontent.com/2922836/72068007-5e0c0600-32e4-11ea-94f4-147e259482c0.png)

# Add an Adder IP

Now that the AXI-DMAs are properly configured, it's time to add an adder IP. If you are not familiar with VHDL to compile an adder IP, do not worry, we will provide you with one.

[add_int.zip](/uploads/e19a7bbe8e72c18f3cd209dc88640ce7/add_int.zip)

Now that you can add the adder to your design. You will see Settings item in the Flow Navigator on the left side of the window. A pop-up will show and find the IP tree item, expand it, and select 'Respository':


![PR18](https://user-images.githubusercontent.com/2922836/72068008-5e0c0600-32e4-11ea-8458-7bffe44da195.png)
Press the '+' button to add respository and find the 'solution1' and click OK:

![PR18_2](https://user-images.githubusercontent.com/2922836/72068009-5e0c0600-32e4-11ea-8e5c-fc231d9a23a5.png)

Add the adder IP to the block design. From the Add IP dialog search for "add", you will see the adder IP you just added, then select 'Add' and add it to the design:

![PR19](https://user-images.githubusercontent.com/2922836/72068010-5ea49c80-32e4-11ea-8e3b-76b46e1d97c7.png)

![PR20](https://user-images.githubusercontent.com/2922836/72068011-5ea49c80-32e4-11ea-8d7e-d9944fc772d4.png)




# Connect AXI DMA and the Adder IP

Now that the design is properly configured it's time to connect all of them. As we said before, dma_in1 and dma_in2 will be connected to the input of the adder and dma_in3 will be connected to the output of the adder. Here we choose the stream interface. Move your mouse and select the M_AXIS_MM2S' of the dma_in1 , and then click the in1 of the adder. Do the same thing for dma_in2, dma_in3 and the adder.
You will notice after you select the output, the inputs on the left side of the block will highlight with green check markers.

Note: if the 'line tool' stays engaged after you make the connection, you can hit 'ESC' on your keyboard to get out of the draw tool.

![image](/uploads/11dfa3e8c6022611f6c1a5f7150e18dc/image.png)

Click the 'Run Block Automation' link, check all of them, and select OK to continue:

![image](/uploads/cfaec3f19acee362185dc8fd6b1cff80/image.png)

Do the same thing:

![image](/uploads/b0275a978dad06c8123c2b82cf4eeecc/image.png)

Now the final schematic should look like:

![image](/uploads/5f1c1872182033be49d1b54e57db6589/image.png)

The design can be checked for errors by clicking the "Validate Design" button:

![image](/uploads/ad29f65c87aa3de4c5c2082b81224f03/image.png)

# Generate HDL Design Files

In the Sources tree right click the block design file and select "Generate Output products".

Right click again and select "Create HDL Wrapper" this time. When prompted select "Let Vivado Manage Created Wrappers":

![image](/uploads/3b5d508bb3aed1bd4c7ba6eeecc834cd/image.png)

# Synthesis

To perform the synthesis at once click "Run Synthesis" in the "Synthesis" section of the Flow Navigator.

Congratulations! Now you can take a break because this process takes  a little time!

# Partial Reconfiguration

Open Synthesized Design: open synthesized design and save checkpoint(*.dcp) for the adder IP using command: 

(write_checkpoint -cell  \<path_to_cell>  \<path_to_file>)

In the Tcl Console: 

cd D:/vivado_2017.1/DPR/PR_add_sub_t/

mkdir checkpoints

cd checkpoints

write_checkpoint add_full.dcp 

write_checkpoint -cell design_1_i/add_0 add.dcp  

![image](/uploads/5ccea40dbb14e528192127cb02ca7330/image.png)

To configure one reconfigurable partition with two reconfigurable modules:

Delete the first module(the adder IP), and do the same thing to add the second module(sub IP).

The module is provided in the following zip file and the same previous steps (those for the adder) need to be performed again.

Then synthezising the whole design with the second module inserted(sub IP).

[sub_int.zip](/uploads/16de570270ac79d3e221faf7a7002fcd/sub_int.zip)

![image](/uploads/7f7495b02b50f160457dd7284aded328/image.png)

Open Synthesized Design — Reload

![image](/uploads/cd2a832bbd99023f47ee705d53a91128/image.png)

Note: there are only two modules(add/sub) here. If there are more than two modules, repeat the above two steps.

open synthesized design and save checkpoint for the module using command: 

(write_checkpoint -cell  <path_to_cell>  <path_to_file> )

In the Tcl Console:

write_checkpoint sub_full.dcp 

write_checkpoint -cell design_1_i/sub_0 sub.dcp 

![image](/uploads/1e6d1d2755492d1aeda5298cef14586c/image.png)

Mark partition as reconfigurable using command: 

(set_property HD.RECONFIGURABLE 1 [get_cells \<path_to_cell\>])

In the Tcl Console:

set_property HD.RECONFIGURABLE 1 [get_cells design_1_i/sub_0] 

![image](/uploads/e05bd03f7ea5fa199dc2c07daf8f5d70/image.png)

Observe whether “don't touch” property is set for the cell

![image](/uploads/5603e59337c64a49468baf31d0389310/image.png)

Now we are going to draw a pblock for the partition: we first create a floorplan to define the regions that will be partially reconfigured.

Select the sub_0 instance in the Netlist pane. Right click and select Floorplanning > Draw Pblock and draw a tall narrow box on theclock region. The exact size and shape do not matter at this point, but keep the box within the clock region.

The General tab of the Pblock Properties pane can be used to add these if needed. The Statistics tab shows the resource requirements of the currently loaded Reconfigurable Module.

In the pblock Properties pane, select the checkbox for RESET_AFTER_RECONFIG. And enable snapping_mode to select on( automatically adjusts edges to align with legal boundaries).

![image](/uploads/edee748b8a7a475cb63eefd272c2239b/image.png)

Run DRC check for reconfigurable partitions (since 2017.1 enable reconfiguration in the tools section and click convert) 

Tools > Report > Report DRC. Uncheck All Rules and then check Partial Reconfiguration to focus this report strictly on PR DRCs.

![image](/uploads/cc0979d291c0a1a9bbd4016cdeda5e0c/image.png)

![image](/uploads/88175c64b54da416d4b7cf0f57abd4fb/image.png)

Optimize, place, and route the design by issuing the following commands (a):

In the Tcl Console:

opt_design

place_design

route_design

![image](/uploads/d6a416f077a0be63b17f14a23dae1308/image.png)

Save checkpoint for the current module inserted using command (write_checkpoint  \<path_to_file>)

In the Tcl Console:

write_checkpoint sub_pblock.dcp 

Clear reconfigurable partition by using command: 

(update_design -cells \<path_to_cells> -black_box)

In the Tcl Console:

update_design -cells design_1_i/sub_0 –black_box

Lock the design by :

In the Tcl Console:

lock_design -level routing

![image](/uploads/b295e391e38477b1accebfc3bb976f1e/image.png)

Save new checkpoint:

In the Tcl Console:

write_checkpoint blackbox_locked.dcp 

For all other reconfigurable modules (here one more) do the following loop: 

a.read the checkpoint for the module not taken care of :

read_checkpoint -cell  \<path_to_cell>  \<path_to_file> 

b.redo step (a) and (b)

It means, in the Tcl Console write :

a. read_checkpoint -cell design_1_i/sub_0 add.dcp 

(read in post-synthesis checkpoints for the other Reconfigurable Modules)

b. 
opt_design 

![image](/uploads/6e95d7996c0e604d1cc8cad8671740cc/image.png)

place_design

![image](/uploads/8b0b411889ec627f9687f3e12bdef8e8/image.png)

route_design 
 
![image](/uploads/c599bda1948b5a04a6814541df8cae35/image.png)

write_checkpoint add_pblock.dcp 

using PR-Verifying tool to verify the compatibility of the different checkpoints:

pr_verify -initial <path_to_file> -additional {<path_to_file> <path_to_file>} 

In the Tcl Console:

pr_verify -initial sub_pblock.dcp -additional {add_pblock.dcp}

![image](/uploads/68f2c138f0d0c5271ae1b5697f109f94/image.png) 

Generate bitstreams:

In the Tcl Console:

open_checkpoint sub_pblock.dcp 

write_bitstream -file sub.bit

Then, two bitstream files will be generated:  a full bitstream file and a partial bitstream file. Do the same to the adder IP. 

open_checkpoint add_pblock.dcp 

write_bitstream -file add.bit

Since PCAP will be used for partial reconfiguration later, you will need a bin file, do the following:

write_cfgmem -format BIN -interface SMAPx32 -disablebitswap -loadbit "up 0x0 add_pblock_0_partial.bit" -file add_pblock_0_partial 

![image](/uploads/c2c4484b264856bcd1099cdbf5eef1bc/image.png)

write_cfgmem -format BIN -interface SMAPx32 -disablebitswap -loadbit "up 0x0 sub_pblock_0_partial.bit" -file sub_pblock_0_partial 

![image](/uploads/1436969051c3b0feafd29ab3d8097ca0/image.png)


To export the design select the "Export Hardware" option in the File menu. 

Make sure to uncheck "Include Bitstream".

Launch the SDK by selecting the "Lauch SDK" option, again in the File menu.

This concludes the hardware design portion of this tutorial.

