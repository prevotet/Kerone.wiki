 The purpose of this tutorial is to implement a simple hardware example capable of managing two HW IPS (i.e   an adder and a subtracter) located in the same position in the FPGA PL part.

The following describes the different steps that need to be followed to obtain the bistream files to be downloaded in the FPGA.


If you don't want to follow all the steps, you can run the following script that performs the full tutorial automatically. 
[pr.zip](https://github.com/prevotet/Kerone/files/4091740/pr.zip)

In order to do that, uncompress the archive, set the Project Name, Project Path, and IP_PATH corresponding to your configuration and type 
`` source pr.tcl`` in the vivado TCl shell window.

you can also follow these steps:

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

[add_int.zip](https://github.com/prevotet/Kerone/files/4260399/add_int.zip)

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

![PR21](https://user-images.githubusercontent.com/2922836/72068023-65331400-32e4-11ea-81c1-36f88c287476.png)

Click the 'Run Block Automation' link, check all of them, and select OK to continue:

![PR22](https://user-images.githubusercontent.com/2922836/72068024-65331400-32e4-11ea-960c-81b06e4fd9d4.png)

Do the same thing:

![PR23](https://user-images.githubusercontent.com/2922836/72068025-65331400-32e4-11ea-9563-535fe865003a.png)

Now the final schematic should look like:

![PR24](https://user-images.githubusercontent.com/2922836/72068026-65331400-32e4-11ea-93b4-a927884be2b3.png)

The design can be checked for errors by clicking the "Validate Design" button:

![PR25](https://user-images.githubusercontent.com/2922836/72068027-65331400-32e4-11ea-9b2d-68623c1439ab.png)

# Generate HDL Design Files

In the Sources tree right click the block design file and select "Generate Output products".

Right click again and select "Create HDL Wrapper" this time. When prompted select "Let Vivado Manage Created Wrappers":

![PR26](https://user-images.githubusercontent.com/2922836/72068029-65331400-32e4-11ea-968a-c3ec35b6425c.png)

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

![PR26_2](https://user-images.githubusercontent.com/2922836/72069846-61a18c00-32e8-11ea-8bd6-80e158296b8a.png)


To configure one reconfigurable partition with two reconfigurable modules:

Delete the first module(the adder IP), and do the same thing to add the second module(sub IP).

The module is provided in the following zip file and the same previous steps (those for the adder) need to be performed again.

Then synthezising the whole design with the second module inserted(sub IP).

[sub_int.zip](https://github.com/prevotet/Kerone/files/4260407/sub_int.zip)


![PR27](https://user-images.githubusercontent.com/2922836/72068031-65cbaa80-32e4-11ea-855e-acdca51648c7.png)

Open Synthesized Design — Reload

![PR28](https://user-images.githubusercontent.com/2922836/72068032-65cbaa80-32e4-11ea-8ba5-c1886e0f032c.png)


Note: there are only two modules(add/sub) here. If there are more than two modules, repeat the above two steps.

open synthesized design and save checkpoint for the module using command: 

(write_checkpoint -cell  <path_to_cell>  <path_to_file> )

In the Tcl Console:

write_checkpoint sub_full.dcp 

write_checkpoint -cell design_1_i/sub_0 sub.dcp 

![PR28_2](https://user-images.githubusercontent.com/2922836/72069847-623a2280-32e8-11ea-9c69-d0ef62c61583.png)



Mark partition as reconfigurable using command: 

(set_property HD.RECONFIGURABLE 1 [get_cells \<path_to_cell\>])

In the Tcl Console:

set_property HD.RECONFIGURABLE 1 [get_cells design_1_i/sub_0] 

![PR29](https://user-images.githubusercontent.com/2922836/72068033-65cbaa80-32e4-11ea-92b6-051ebd33a459.png)

Observe whether “don't touch” property is set for the cell

![PR30](https://user-images.githubusercontent.com/2922836/72068034-66644100-32e4-11ea-801f-e4ab576f1fda.png)


Now we are going to draw a pblock for the partition: we first create a floorplan to define the regions that will be partially reconfigured.

Select the sub_0 instance in the Netlist pane. Right click and select Floorplanning > Draw Pblock and draw a tall narrow box on theclock region. The exact size and shape do not matter at this point, but keep the box within the clock region.

The General tab of the Pblock Properties pane can be used to add these if needed. The Statistics tab shows the resource requirements of the currently loaded Reconfigurable Module.

In the pblock Properties pane, select the checkbox for RESET_AFTER_RECONFIG. And enable snapping_mode to select on( automatically adjusts edges to align with legal boundaries).

![PR31](https://user-images.githubusercontent.com/2922836/72068041-6bc18b80-32e4-11ea-9109-afbb217002be.png)


Run DRC check for reconfigurable partitions (since 2017.1 enable reconfiguration in the tools section and click convert) 

Tools > Report > Report DRC. Uncheck All Rules and then check Partial Reconfiguration to focus this report strictly on PR DRCs.

![PR32](https://user-images.githubusercontent.com/2922836/72068043-6bc18b80-32e4-11ea-91c8-0a9a85dcced3.png)

![PR33](https://user-images.githubusercontent.com/2922836/72068044-6c5a2200-32e4-11ea-9622-01b043d9edf1.png)


Optimize, place, and route the design by issuing the following commands (a):

In the Tcl Console:

opt_design

place_design

route_design

![PR34](https://user-images.githubusercontent.com/2922836/72068045-6c5a2200-32e4-11ea-921f-3ccf255e5fa8.png)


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

![PR35](https://user-images.githubusercontent.com/2922836/72068046-6cf2b880-32e4-11ea-83f7-e16196d1fe8b.png)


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

![PR36](https://user-images.githubusercontent.com/2922836/72068047-6cf2b880-32e4-11ea-948f-cbef20f3d687.png)


place_design

![PR37](https://user-images.githubusercontent.com/2922836/72068048-6d8b4f00-32e4-11ea-95c1-711547ec2fe4.png)

route_design 

![PR38](https://user-images.githubusercontent.com/2922836/72068049-6d8b4f00-32e4-11ea-9755-2d9e40dedf09.png)



write_checkpoint add_pblock.dcp 

using PR-Verifying tool to verify the compatibility of the different checkpoints:

pr_verify -initial <path_to_file> -additional {<path_to_file> <path_to_file>} 

In the Tcl Console:

``pr_verify -initial sub_pblock.dcp -additional {add_pblock.dcp}``

![PR39](https://user-images.githubusercontent.com/2922836/72068050-6d8b4f00-32e4-11ea-8d46-f0ce7f67782a.png)




Generate bitstreams:

In the Tcl Console:

```
open_checkpoint sub_pblock.dcp 
write_bitstream -file sub.bit
```

Then, two bitstream files will be generated:  a full bitstream file and a partial bitstream file. Do the same to the adder IP. 

```
add_pblock.dcp 
write_bitstream -file add.bit
```

Since PCAP will be used for partial reconfiguration later, you will need a bin file, do the following:

``write_cfgmem -format BIN -interface SMAPx32 -disablebitswap -loadbit "up 0x0 add_pblock_0_partial.bit" -file add_pblock_0_partial``

![PR40](https://user-images.githubusercontent.com/2922836/72068051-6e23e580-32e4-11ea-817e-54ab2e5516e3.png)

``write_cfgmem -format BIN -interface SMAPx32 -disablebitswap -loadbit "up 0x0 sub_pblock_0_partial.bit" -file sub_pblock_0_partial``

![PR41](https://user-images.githubusercontent.com/2922836/72068052-6e23e580-32e4-11ea-87eb-874d0e5f06a1.png)


To export the design select the "Export Hardware" option in the File menu. 

Make sure to uncheck "Include Bitstream".

Launch the SDK by selecting the "Lauch SDK" option, again in the File menu.

This concludes the hardware design portion of this tutorial.

