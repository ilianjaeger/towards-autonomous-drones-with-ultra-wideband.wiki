# Building in Eclipse: Official manuals
In order to build betaflight in Eclipse, I followed the following docs:
- [Official Betaflight maual](https://github.com/betaflight/betaflight/blob/master/docs/development/Building%20in%20Ubuntu.md)
- [Official INAV manual](https://github.com/iNavFlight/inav/blob/master/docs/development/Building%20in%20Linux.md)

Here are some comments to certain steps.
- Step 8 (install QEMU): didn't do that.
- Step 10 (install GNU ARM features): do that under ```Help```>```Install new software```, select ```GNU ARM Eclipse Plug-ins - http://gnuarmeclipse.sourceforge.net/updates```, install everything.

# Debugger Drone
For debugging an extra flight controller was prepared with all the required connections. It is equipped with a sensor board, a radio receiver and it can be connected to the UWB board as well. It can be connected to the RC on channel 2.

# Debugging in Eclipse: Official manuals
For debugging, also follow the official manuals:
- [Official Betaflight manual](https://github.com/betaflight/betaflight/blob/master/docs/development/Hardware%20Debugging%20in%20Eclipse.md)
- [Official INAV manual](https://github.com/iNavFlight/inav/blob/master/docs/development/Hardware%20Debugging%20in%20Eclipse.md)

The troubles I encountered and the solutions I found are listed in a separate file of this wiki. In any case, make sure not to download the latest release of openOCD, but the dev-version. Refer to the wiki entry "Debugger Troubleshooting".

# openOCD Settings

<img src="/images/openocd_dev_debugger_settings.png" width="1000"> 

# Run openOCD and GDB in the command line
Here is a nice [blog entry](https://stackoverflow.com/questions/38033130/how-to-use-the-gdb-gnu-debugger-and-openocd-for-microcontroller-debugging-fr) on how to use GDB and openOCD in the Terminal.

Most important commands:
- Open a openOCD session with this command:\
```sudo openocd -f interface/stlink-v2.cfg -f target/stm32f7x.cfg -s /usr/share/openocd/scripts/```
- Access it via Telnet:
```telnet localhost 4444```
- Access it via GDB:
   - Start GDB ```~/git/betaflight/tools/gcc-arm-none-eabi-9-2019-q4-major/bin/arm-none-eabi-gdb```
   - Access openOCD: ```target remote localhost:3333```
   - Quit GDB: ```quit```

# Make \& Flash Commands
- Betaflight
   - make: ```make TARGET=MATEKF722SE DEBUG=GDB```
- INAV
   - make: ```make MATEKF722SE DEBUG=GDB```
   - clean: ```make clean_MATEKF722SE```
   - flash: use configurator for that
- Parham Version
   - make: ```make all GCC_PATH=/home/user/git/inav/tools/gcc-arm-none-eabi-9-2019-q4-major/bin/```
   - flash: ```make flash```

# Useful Notes on debugging INAV
Here are some tips that can make your life easier while debugging.
- For some reasons, the SFR window doesn't display the registers of the CPU. In order to monitor the register contents I use the Expressions window.
The USART registers of the SMT32F722 can be displayed as follows:\
``` *(uint32_t*)0x40004C00```\
This command would now show the CR1 register of an F7 chip. The according addresses of all the registers can be found in the reference manual.
- Pay attention if you monitor USART Data Registers like this. If you read newly received messages in the RDR, the RXNE flag gets reset, and no interrupt will be triggered. In other words, your debugging changes how the code behaves. See [this](https://community.st.com/s/question/0D53W000006GpOX/stm32f2-rxne-flag-from-sr-register-clear-without-reason) forum entry.
- If two devices connected to each other over USART start up, the one starting up faster will receive a null byte of the other one, see [here](https://stackoverflow.com/questions/26243260/stm32-uart-sending-null-bytes-when-starting). It saves a lot of time knowing this beforehand.
