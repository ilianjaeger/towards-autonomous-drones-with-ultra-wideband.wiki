# openOCD connection error
When first trying to debug with openOCD, the following connection error occured.
```
Error: init mode failed (unable to connect to the target)
in procedure 'init' 
in procedure 'ocd_bouncer'
```
This problem can easily be solved by pressing the reset button of the flight controller while plugging it into your pc. This causes the board to enter DFU mode. I don't know why it is necessary to enter DFU mode in order to debug, but it works.


# Target identification problem due to openOCD software obsoletion (auto probe error)
When debugging the MATEKF722SE target with the latest software release of openOCD (version 0.10.0), I encountered the problem that the target wasn't recognized by openOCD. The corresponding error message looks something like this:
```
Warn : Cannot identify target as a STM32 family.
Error: auto_probe failed
Error: Connect failed. Consider setting up a gdb-attach event for the target to prepare target for GDB connect, or use 'gdb_memory_map disable'.
Error: attempted 'gdb' connection rejected
```
In order to solve this issue, I had to download the dev-version of openOCD from [source forge] which is newer than the latest release, which was released in January 2017.
Download and installation instructions can be found here soon.

Once openOCD-dev is installed, adjust the path to the new openOCD executable in the Debug Configurations: In the "OpenOCD Setup" section change the "Executable:" to the path where the new openOCD is installed, e.g. ```/home/user/.../openocd-code/src/openocd```.

Then, also in this section, change "Config options:" to
```
-s /home/user/.../openocd-code/tcl -f interface/stlink.cfg -c "transport select hla_swd" -f target/stm32f7x.cfg
```

# GDB connection failure due to wrong standard path to GDB executable
A further error message I encountered when trying to connect to the GDB server was the following:
```
Warn : Prefer GDB command "target extended-remote 3333" instead of "target remote 3333"
Info : dropped 'gdb' connection
shutdown command invoked
```
This issue was solved by specifying the path to the GDB executable specifically instead of using the default paht. The paht can be changed under Debug Configurations in the Debugger tab. In the "GDB Client Setup" section change the "Executable:" option from ```${cross_prefix}gdb${cross_suffix}``` to the explicit paht, e.g. ```/home/user/.../betaflight/tools/gcc-arm-none-eabi-9-2019-q4-major/bin/arm-none-eabi-gdb```.

# Target not halted error due to missing Reset Pin
The next error that ocurred looked something like this:
```
Error: timed out while waiting for target halted
TARGET: stm32f7x.cpu - Not halted
target halted due to debug-request, current mode: Thread 
xPSR: 0x01000000 pc: 0x1ff00824 msp: 0x20003068
semihosting is enabled

Info : Unable to match requested speed 2000 kHz, using 1800 kHz
Info : Unable to match requested speed 2000 kHz, using 1800 kHz
Error: timed out while waiting for target halted
Error executing event gdb-flash-erase-start on target stm32f7x.cpu:
TARGET: stm32f7x.cpu - Not halted
Error: Target not halted
Error: failed erasing sectors 0 to 0
Error: flash_erase returned -304
Info : dropped 'gdb' connection
shutdown command invoked
```
This error occurs because the the chip cannot be halted using hardware, as on the MATEK f722-se board there no is reset pad (or at least I didn't find it). To solve this problem, configure openOCD to use software reset. This can be done in the openOCD target config file which is located somwhere here: ```/home/user/.../openocd-code/tcl/target/stm32f7x.cfg```. There, somewhere on line 79, change 
```
reset_config srst_only srst_nogate
```
to
```
reset_config none
```

# Linker error due to flash overflow
Building the code as debug release by setting the ```DEBUG=GDB``` flag increases the size of the binary so much, that it doesn't fit on the flash:
```bash
Linking MATEKF722SE 
Memory region         Used Size  Region Size  %age Used
        ITCM_RAM:       12064 B        16 KB     73.63%
      ITCM_FLASH:          0 GB        16 KB      0.00%
ITCM_FLASH_CONFIG:          0 GB        16 KB      0.00%
     ITCM_FLASH1:          0 GB       480 KB      0.00%
      AXIM_FLASH:        9897 B        10 KB     96.65%
AXIM_FLASH_CUSTOM_DEFAULTS:           8 B         6 KB      0.13%
AXIM_FLASH_CONFIG:          0 GB        16 KB      0.00%
     AXIM_FLASH1:      511248 B       480 KB    104.01%
AXIM_FLASH_CUSTOM_DEFAULTS_EXTENDED:          0 GB         0 GB      -nan%
        DTCM_RAM:       29280 B        64 KB     44.68%
           SRAM1:       60528 B       176 KB     33.58%
           SRAM2:          0 GB        16 KB      0.00%
       MEMORY_B1:          0 GB         0 GB      -nan%
/home/user/.../tools/gcc-arm-none-eabi-9-2019-q4-major/bin/../lib/gcc/arm-none-eabi/9.2.1/../../../../arm-none-eabi/bin/ld: obj/main/betaflight_MATEKF722SE.elf section `.text' will not fit in region `AXIM_FLASH1'
/home/user/.../betaflight/tools/gcc-arm-none-eabi-9-2019-q4-major/bin/../lib/gcc/arm-none-eabi/9.2.1/../../../../arm-none-eabi/bin/ld: region `AXIM_FLASH1' overflowed by 19728 bytes
collect2: error: ld returned 1 exit status
make[1]: *** [Makefile:398: obj/main/betaflight_MATEKF722SE.elf] Error 1
make[1]: Leaving directory '/home/user/.../betaflight'
make: *** [Makefile:561: hex] Error 2

```
**There are two workarounds to this problem:**

1. The "touch" workaround [proposed in the betaflight docs] \
In their docs, the betaflight developers propose you to build the code as release build, then modify only those files you want to debug, and then build the project again as debug build by setting the ```DEBUG=GDB``` flag.
This can easiest be done by "touching" those files:
```bash
touch src/main/main.c
touch src/main/fc/init.c
touch src/main/fc/tasks.c
...
```
By procedure adds the debug symbols only to the touched files, which results in a much less memory consuming binary, compared to before.

2. The "feature cut" workaround \
The second option is to cut off all the features that aren't needed before building the code as debug build. This can be done by adding the flag ```FEATURE_CUT_LEVEL=``` with levels one to twelve. What features will be cut at what level can be seen in the ```src/main/target/common_pre.h``` file. However, in my case, even with cutting all the features, the binary is still 19728 bytes too large. Thus, I just removed all the features that would be added to targets with flash size bigger than 256 (by commenting out lines 361-404 in the common\_pre.h file), as defined in ```make/mcu/STM32F7.mk```.
With these measures I end up using about 89% of the ```AMIX_FLASH1```, where the [.text section of the code] is written to. \

**INAV** \
In INAV, there is no feature cut option, but as the whole code is much lighter, this problem doesn't arise even when building the whole code as debug build.

# Communication failure due to LED initialization
As the LED pins are already used for the SWCLK and SWIO connections, it sould be made sure that the LEDs don't get initialized.
The function call of ```ledInit()``` caused the following GDB error during debugging:
```
Info : Previous state query failed, trying to reconnect
Error: jtag status contains invalid mode value - communication failure
Polling target stm32f7x.cpu failed, trying to reexamine
Examination failed, GDB will be halted. Polling again in 6300ms
```
I avoided this issue by defining the ```USE_FAKE_LED``` macro. I did this in the target specific ```target.h``` file.
In INAV this macro doesn't exist, so I just commented out line 243 ```ledInit(false);```.


# Further things that might help
- Make sure your [st-link has the newest firmware on it].
- Pay attention not to set more breakpoints than the debugger hardware can handle (probably eight).
 
 
 [//]: <> (reference links)
 
 [proposed in the betaflight docs]: <https://github.com/betaflight/betaflight/blob/master/docs/development/Hardware%20Debugging.md>
 [.text section of the code]: <https://electronics.stackexchange.com/a/523439/268507>
 [source forge]: <https://sourceforge.net/projects/openocd/files/openocd/0.10.0-rc1/>
 [st-link has the newest firmware on it]: <https://freeelectron.ro/installing-st-link-v2-to-flash-stm32-targets-on-linux/>
 
 