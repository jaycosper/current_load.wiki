# FPGA Classic Arcade Tester
Copyright 2023, Fred Cawthorne
***
Initial Draft 7/19/20 1.0 BETA software

Updated to support new version hardware: 10/11/22

Added comments about Z80 2/12/23
***
# Disclaimer
This hardware and software is provided "as-is". Although it has been tested with several arcade boards,
use of this hardware and software may cause damage to the device under test and the user assumes all
risk in using the hardware and software. This project is currently in the beta phase, so please expect
some issues and bugs.
High-frequency digital signals are present on the arcade board under test and on the interconnections
between the tester and the arcade board. It is likely that RF interference will be produced during the
testing process and it is the user's responsibility to comply with all applicable regulations.
Permission is granted to use the software in association with the accompanying FPGA tester hardware.
The software may also be used to generate and view configuration files and other associated testing
information as long as any testing functions are conducted through the provided FPGA tester hardware.
You may install the software on multiple computers but you may not redistribute the software without
the permission of the author.

DISCLAIMER OF WARRANTY -- This software and its associated hardware
are provided 'AS IS'. There are no expressed or implied warranties,
including, but not limited to, implied warranties of
merchantability, of satisfactory quality, non-infringement of
third party rights, and fitness for a particular purpose or use.
The Licensor makes no representation that the provided hardware or
software does not or will not infringe any patent, copyright, trade secret
or other proprietary right. The entire risk as to the use, quality, and
performance of any software and hardware shall be with You and not
the Licensor. This disclaimer of warranty is an essential part
of this License and a condition for the grant of any rights
granted under this License.

EXCLUSION AND LIMITATION OF LIABILITY -- The Licensor shall, to
the maximum extent permitted by law, have no liability for
direct, indirect, special, incidental, consequential, exemplary,
punitive or other damages of any character including, without
limitation, procurement of substitute goods or services, loss of
use, data or profits, or business interruption, however caused
and on any theory of contract, warranty, tort (including
negligence), product liability or otherwise, arising in any way
in relation to the licensed software and/or hardware, even if advised of
the possibility of such damages, and You shall hold the
Licensor(s) free and harmless from any liability, costs,
damages, fees and expenses, including claims by third parties,
in relation to such use.

# Resources:
Google Drive containing up to date software and logic as well as the latest version of this manual:
FPGA-CAT Shared - Google Drive
The github repository where we keep the most up to date config files is
here: https://github.com/Beta-testers/FPGACAT
My youtube video playlist is
here: https://youtube.com/playlist?list=PLDe31EDCUSj19TSReRufoCrQVGdv7IZWS
The youtube videos are "unlisted" since I'm trying to focus on groups like KLOV instead of having to
answer a bunch of random questions from facebook or youtube etc.. But if you have that link to the
playlist you should be able to see all of my videos.
Douglasgb and Rotormoshun’s training videos playlist is here:
https://www.youtube.com/playlist?list=PLVD-zkkSvyEVWdcKeYNyCHcRgGxiabkLg
Signature analyzer connections (not included with the Tester):
We originally used low-cost oscilloscope probes for the SA connections and these are still useful but we
have had a few situations like the Battlezone mathbox tests where the capacitance of the probe would
cause an issue for the signals. The current approach is to make up some cables using “BNC Baluns” that
go from BNC to screw terminals. They are not really “baluns” since they don’t have internal
transformers but they can be purchased from amazon for less than 50 cents each:
https://www.amazon.com/gp/product/B091BPZ7WZ/ref=ppx_yo_dt_b_search_asin_title?ie=UTF8&psc
=1
For the data probe I’m using about 24” of an old test lead, plus a short pigtail with a “dupont” connector
that I can use to plug in the pull-up resistor used in the battlezone and tempest mathbox tests. You can
find “bare” test probes and other nice grabbers and hooks at e-z-hook.com
For the clock and start probes I’m using about 24” of 22 gauge wire that is twisted together as shown in
the picture below. I soldered on mini grabbers to the end of the wires and I sometimes use a short
Tektronix logic analyzer grabber (often available on ebay) for grabbing onto IC pins without shorting
them. An alternative to the Tektronix grabber that seems to work well is the E-Z-Hook XKM series
https://www.digikey.com/en/products/detail/e-z-hook/XKMGRY/528232
There is also a knockoff of the Tektronix grabbers that seems to work OK:
https://www.amazon.com/Goupchn-Grabber-Analyzer-Electronic-
Testing/dp/B09TPBS7YF/ref=sr_1_18?keywords=SMD+grabber&qid=1676252550&sr=8-18
This is what I originally used:
I sometimes use two oscilloscope probes (one for clk and one for data) and two BNC to mini-grabber
cables. I did my testing with the very inexpensive ones below from Amazon shown in the links below.
The oscilloscope probes are sold under different names but all seem to say “P6100” on them. I took out
the little switch caps on mine to keep them in 1X mode because the covers can shift around and switch
the probes into 10X. You can try your own oscilloscope probes if you want, but be aware that some that
I tried (specifically some from Rigol) had a lot more capacitance than the P6100 ones so they loaded
down the signals more. Because the TTL outputs have a low drive strength going high and are often
fanned out on the arcade boards, driving the probes can cause a phase shift in the signal and cause the
signature analyzer to not catch the right logic level when the clock transitions (or shift the clock itself if
that’s what you are connecting to the probe).
https://www.amazon.com/gp/product/B00XJH2M02/ref=ppx_yo_dt_b_asin_title_o04_s01?ie=UTF8&ps
c=1
https://www.amazon.com/gp/product/B077WTTMYT/ref=ppx_yo_dt_b_search_asin_title?ie=UTF8&psc
=1
Here is a set that comes with two oscilloscope probes and one BNC to mini grabber cable in case you
want an extra of those:
https://www.amazon.com/gp/product/B07Q88852L/ref=ppx_yo_dt_b_search_asin_title?ie=UTF8&psc=
1
You will also likely need smaller grabber clips to grab on to IC pins – I like the ones that are used with
Tektronix logic analyzers that are made for SMD testing (Search Ebay for Tektronix 40V grabber). There
are some SMD grabbers on Amazon that are OK but they don’t grab as well as the Tektronix (the Tek
ones hold on amazingly well). There are also some clones of the Tektronix ones on Amazon but I have
not tried them. I have several short wires that plug in to an SMD grabber on one end and have a pin on
the other end that you can grab with the big BNC grabbers.
Other accessories:
A ZIF socket plugged in to a dual-wipe socket (which destroys the dual-wipe socket for any other use)
can then be plugged in to the arcade board CPU socket if you are going to be switching back and forth
between CPU and tester. You can also make a test fixture with some protoboard that uses the smaller
round headers like the adapters use to make a zif socket with smaller pins on the bottom. Some users
have also used 40 pin component carriers for this purpose. Mainly you want a way to plug a zif socket
into the arcade board without damaging the socket on the board. I had to bend the arm of the ZIF
socket to fit the 6502 adapter (I’ll eventually redesign it to be narrower). The 6502 adapter doesn’t have
traces on the side of the lever so you can use some snips to make a notch where the ZIF arm goes if you
want to do it that way.
Software Setup Instructions
The software is available here:
https://drive.google.com/drive/folders/1oD4RSbiz7HLmX2tRbbnRT28lvkPk-RYp?usp=sharing
You need to install ni-visa runtime 18.5 (or higher) and the LabVIEW runtime engine 2018-SP1 32 bit.
Links are provided below but they may change. Be sure you are downloading the “runtime” versions of
both VISA and LabVIEW (not the full development versions).
https://www.ni.com/en-us/support/downloads/drivers/download/unpackaged.ni-visa.306119.html
https://www.ni.com/en-us/support/downloads/software-
products/download/unpackaged.labview.309627.html
Extract the fpgacat software to a folder of your choice. This zip file contains a folder with the latest
config files up until the point when the software was released. It is recommended that you keep your
ROMs folder and the configurations separate so that is easy to share your configurations without
sending ROMs. The most up to date board configurations are available on github:
https://github.com/Beta-testers/FPGACAT. The board configurations contain checksums but not the
actual ROM files. Once you have tested the ROMs on the board against the checksums, you can use the
tester to read the ROMs from a board and create your own ROM files as a backup or as a way to
compare against another board.
If you run fpgacat.exe, you should get a license window that you can read and accept, and then you will
be at the “setup” tab in the software. In order to connect to the tester, you will need to specify the com
port that is created when the tester is plugged in through USB. Since the tester USB port is isolated
from the tester logic and powered by the computer, the tester does not need to be powered to show up
as a USB com port on the computer. You can go to “device manager” on the computer to see which
com port is assigned to the tester, or you can select “refresh” in the pull down “COM port” menu and
the largest number will probably be the tester unless you plugged in another usb serial device after
plugging in the tester. The software will automatically save the com port you select so you should only
need to do this once. In case you have any issues with the USB driver, the usb chip that is used is from
FTDI and you can download drivers from https://www.ftdichip.com/FTDrivers.htm
Original version hardware: If you power up the tester using the included power supply and switch it on
while it is plugged in to the USB port on the computer, you should see the “comm OK” LED lit up , and
the “phase2 clock” LED will be blinking unless you have connected the tester to an arcade board. If you
click “open” in the software, it should report the tester logic and hardware versions and the “port
opened” light should illuminate in the software.
New version hardware: Once you click Open in the software, the tester will power on and boot up after
a few seconds. You should then see the “comm OK” LED lit up , and the “phase2 clock” LED will be
blinking unless you have connected the tester to an arcade board. No external power supply and switch
are needed because the new version hardware is powered by an internal DC-DC converter which gets
power from the USB port while maintaining isolation between the computer and the tester. Closing the
connection will turn off the tester power.
Now that you have established communication to the tester, you can switch off the tester power and
connect it to an arcade board to run tests.
General Guidelines:
1. Power: Original hardware: Please use the provided 5V power supply to power the tester. It can
also be powered from your arcade board test setup if you rig something up but the 5V power
input goes right to the 5V logic chips driving some of the bus so you can damage the board with
over-voltage. It is also not protected very well against applying power backwards. There is a
5.6V zener diode on the board power to prevent overvoltage from the input protection on the
signature analyzer, so there is some level of protection but it is safest to use the provided power
supply. In addition, the board only draws 100-120mA total and the included power supply is
rated at around 500mA max which will prevent large currents in the event of a failure
somewhere. (The new hardware is powered by the USB port so you don’t need to worry about
this section if you have the new version)
2. Grounding: Note that the tester is floating and is grounded through the arcade board to avoid
ground loops especially with the computer’s USB connection. The best practice is to connect
one of the signature analyzer probe’s ground (the BNC grabber black wire or the oscilloscope
probe ground) to the arcade board ground before plugging in the tester. All of the “barrels” of
the BNC connector are connected to the tester’s ground plane. You can also just use an
alligator clip jumper between a BNC outer shell and the arcade board. This additional
grounding can also give a better ground connection when using the CPU adapter since the
ground in that case is just passed through one or two pins on the cpu socket.
3. You should hit “close” on the setup tab and then power down the tester before plugging it into
an arcade board or unplugging it. (On the newer boards closing the connection also powers off
the board) Make sure that it is plugged in to the arcade board properly before powering it on.
Once they are connected together, you should be able to power up the tester and arcade board
in any order because the tester will drive all outputs to zero within a few microseconds if it does
not detect a clock from the arcade board. If the board has a 6502 and you are using the edge
connector, be sure to remove the CPU before connecting the tester to the edge connector. A
6809 can stay in the socket because it will be disabled by the tester edge connector.
4. The simplest way to use the tester is to just use the CPU adapter rather than the edge connector
if you are testing Atari boards. The bottom line is that if you use the CPU adapter, you do not
have to jumper phase0 and phase 2 or otherwise provide a clock as described in the Atari
manuals. Details follow: The test procedures in the Atari manuals have some way of supplying a
phase2 clock on the 6502-based boards. (this does not apply to the 6809E) Most of the time
there are two test points that you can use to jumper phase2 and phase0. (but be careful – on
boards like Battlezone the phase2 test point is an output and can’t be connected to phase0!) I
have found that in some cases the phase0 clock doesn’t drive the clock network and tester
ribbon cable very well so you could run in to problems doing it this way. To address this issue,
the 6502 adapter board that comes with the tester has a buffer between phase0 and phase2
(just like the 6502 has internally). So when you use the cpu socket adapter, do not jumper
phase0 and phase2 on the arcade board. If you use the edge connector, the preferred way to
run the tester is using the adapter board in the CPU socket instead of jumpering the clocks: just
leave the adapter’s 50 pin connector open and plug in the edge connector. This has the
advantage of not having to figure out what to jumper on the arcade board and you can just use
the same method each time. Jumpering the clocks per the arcade manuals works the vast
majority of the time so you could try that and switch over to the adapter if you get any errors.
Just beware of this issue because the error you are getting might be caused by the clock loading,
especially if you are having trouble accessing the vector generator.
5. When doing signature analysis with a clock signal connected to phase2, it is best to just let the
tester make the connection internally using the button in the software. This prevents the
additional loading of the phase2 clock signal caused by the capacitance of the oscilloscope
probe. I have seen a few examples of ringing on the clock line when it was connected this way
so just go the “easy way” and let the software and logic do it unless you suspect a problem with
a signature (every sig. I have checked has been OK with the internal phase2 connection, but it
does shift the timing a little). The same goes for “start” and “stop”. Most setups have start and
stop connected together, so the logic and software lets you just use “start” and make the
connection internally. This prevents the loading on the signals by two cables since you can just
use one instead. Finally you can connect start and stop to A15 internally which is used for many
address decoder tests and is sometimes hard to get to on the arcade board. This means that for
some tests, you just need the data probe and you can leave the other three probes
disconnected. You should still connect the ground of one or more other BNC connectors to the
arcade board especially if you are using the data probe ungrounded. I typically leave the data
probe ungrounded so I don’t have to constantly plug in the ground clip when moving it around –
then if I get an incorrect or unstable signature I might try to ground it to see if that was causing
an issue.
6. At the time of this writing, the configuration files are not complete with all ROM versions, etc. I
would appreciate any efforts to clean things up and suggestions for file naming, etc. I’m sure
that there are other bugs and issues so I appreciate your willingness to help out in this early
beta phase of the project!
7. The Z80 adapter requires power, clock, and a WAIT signal (on the Z80 cpu socket) that is not
stuck active (it is not stuck low) in order for the tester to communicate with the adapter and get
the version when opening the port. If you get an error when opening the connection to the Z80,
be sure to check that you have clock and wait is not stuck low. In the case when there is no
clock or WAIT is stuck low, the clock LED on the tester will flash and clock detected will not light
up when opening the connection.
