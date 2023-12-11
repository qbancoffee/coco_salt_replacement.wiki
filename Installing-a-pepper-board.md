# Installing a pepper board in a CoCo 3

Removing a SALT chip and installing a pepper board requires some level of skill so I'm going to make some assumptions about your skill level for the following instructions. Below are the broad stroke steps for identifying the SALT chip, removing the SALT chip, and installing the pepper board.
Since there are many versions of the CoCo that use the SALT chip, I'm going to use a CoCo 3 for these instructions because its design seems to be more uniform. For these instructions, the reference on the silkscreen for the SALT chip is IC8 but this can be different for your board so adapt the instructions accordingly.

Here are the steps.

- [Locate the SALT chip.](#Locate-the-SALT-chip)
- [Remove the SALT chip.](#Remove-the-SALT-chip)
- [Install a DIP socket.](#Install-a-DIP-socket)
- [Install the pepper board](#Install-the-pepper-board)



## Locate the SALT chip
The SALT chip is used in the CoCo 2 and the CoCo 3 and it's location and component-reference change with the different model CoCo's.
However, the SALT chip isn't hard to locate and it generally lives in the lower left hand corner of the board when the cartridge port is oriented towards the right. See below.
<br> 
<img src="https://github.com/qbancoffee/coco_salt_replacement/blob/master/images/coco3_motherboard_top.jpg" width="450">
<br>
Below is a close up image of the SALT chip in  a CoCo 3, make note of the divot on the chip. This divot marks the "top" of the chip and is used as a reference when numbering the pins and to orient the chip for installation. The part number for the SALT chip is "SC77527P".
<br>
<img src="https://github.com/qbancoffee/coco_salt_replacement/blob/master/images/salt_zoomed_in.jpg" width="450">
## Remove the SALT chip
If the SALT chip in your CoCo is mounted in a socket, then removal will be pretty easy. If your SALT chip isn't mounted in a socket then you'll have to de-solder the SALT chip and install a 16 pin DIP socket. De-soldering a chip is beyond the scope of this write up but there are many online tutorials that you can use to learn to do it yourself or you can hire someone to do it for you. Below is an image of what the board will look like when the SALT chip is removed.
<br>
<img src="https://github.com/qbancoffee/coco_salt_replacement/blob/master/images/salt_socket_removed.jpg" width="450">

## Install a DIP socket
Once the SALT chip is removed and the solder cleaned out, you can either directly place and solder the pepper board or you can place and solder a DIP socket. I highly recommend installing a DIP socket because it makes servicing much easier but to each his own. On a CoCo 3, the footprints for the pepper board and the heat sink physically overlap so installing the pepper board in a CoCo 3 requires that the heat sink be removed. Since the pepper board doesn't use transistor Q1, which in this image has part number "D880", it doesn't generate any heat making it safe to remove the heat sink. Transistor Q1 is completely bypassed by the pepper board and it has no influence on the power regulation or on the power consumption so you can either leave it in place or you can remove it. Below is an image of a DIP socket installed in place of a SALT chip with the heat sink removed from under transistor Q1.
<br>
<img src="https://github.com/qbancoffee/coco_salt_replacement/blob/master/images/removing_heat_sink.jpg" width="450">

## Install the pepper board
Once a DIP socket is soldered in place, installing the pepper board is relatively easy, it's simply a matter of plugging it into the DIP socket.
Since the footprint of the pepper board is larger than the footprint of a 16 pin DIP package, you will not be able to see the the pins if you install the pepper board while looking at it from above. Move your head around the CoCo or tilt your CoCo so that you can make sure the pepper board pins are properly aligned when installing it. Once installed, make sure the pepper board is in the correct orientation, make sure there are no bent pins, and especially make sure that the board was not installed with the pins offset. The pepper board can be damaged if improperly installed.
The top part of the pepper board has a footprint for a 16 pin DIP socket on the silkscreen to mark its orientation, note that the divot matches the divot on the SALT chip. See the image below.
<br>
<img src="https://github.com/qbancoffee/coco_salt_replacement/blob/master/images/pepper_installed_zoomed_in.jpg" width="450">
<br>
The pepper board is laid out so that the small heat sink is beyond the top edge of the CoCo's keyboard. Below is an image of the pepper board installed and the keyboard in place.
<br>
<br>
<img src="https://github.com/qbancoffee/coco_salt_replacement/blob/master/images/pepper_installed_with_keyboard.jpg" width="450">
<br>
<br>
At this point the pepper board should be properly installed and all that is left is for you turn your CoCo on and have fun, enjoy!
