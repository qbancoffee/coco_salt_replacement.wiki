# Installing a pepper board in a CoCo 3

- [Locate the SALT chip.](#Locate-the-SALT-chip)
- [Remove the SALT chip.](#Remove-the-SALT-chip)
- [Install a DIP socket.](#Install-a-DIP-socket)
- [Install the pepper board](#Install-the-pepper-board)



## Locate the SALT chip
The SALT chip is used in the CoCo 2 and the CoCo 3 and it's location and component reference changes with the different model CoCo's.
However, it isn't hard to find and it generally lives in the lower left hand corner of the board if you orient the cartridge port to the right. See below.
<br> 
<img src="https://github.com/qbancoffee/coco_salt_replacement/blob/master/images/coco3_motherboard_top.jpg" width="450">
<br>
Below is a close up image of the SALT chip in  a CoCo 3, make note of the divot on the chip. This divot marks the "top" of the chip and is used as a reference when numbering the pins and to orient the chip for installation. The part number for the SALT chip is "SC77527P".
<br>
<img src="https://github.com/qbancoffee/coco_salt_replacement/blob/master/images/salt_zoomed_in.jpg" width="450">
## Remove the SALT chip
If the SALT chip in your CoCo is mounted in a socket, then removal will be pretty easy. If your SALT chip isn't mounted in a socket then you'll have to de-solder the SALT chip and install a 16 pin DIP socket. De-soldering a chip is beyond the scope of this write up but there are many tutorials that can be used or you can contract someone to do it for you. Below is an image of what the board will look like when the SALT chip is removed.
<br>
<img src="https://github.com/qbancoffee/coco_salt_replacement/blob/master/images/salt_socket_removed.jpg" width="450">

## Install a DIP socket
Once the SALT chip is removed and the solder cleaned out, you can either directly install and solder the pepper board or you can install and solder a DIP socket. I highly recommend installing a DIP socket because it makes servicing things in the future much easier but to each his own. On a CoCo 3 the pepper board and the heat sink physically overlap so installing the pepper board in a CoCo 3 requires that the heat sink be removed. Since the pepper doesn't use the Q1 transistor which in this image has part number "D880" no heat is generated from it so it is safe to remove the heat sink. The Q1 transistor is completely bypassed and it has no influence in the power regulation or consumption so you can either leave it in place or you can remove it. Below is an image of a DIP socket installed in place of a SALT chip and the heat sink removed.
<br>
<img src="https://github.com/qbancoffee/coco_salt_replacement/blob/master/images/removing_heat_sink.jpg" width="450">

## Install the pepper board