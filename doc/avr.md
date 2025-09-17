AVR (Arduino, ATmega128, etc.)
===============================

Install the JTAG serial driver:

	http://www.wch.cn/download/CH341SER_MAC_ZIP.html 

Install the SDK from Arduino:

	https://www.arduino.cc/en/Main/Software
	echo 'PATH="/Applications/Arduino.app//Contents/Java/hardware/tools/avr/bin/:$PATH"' >> ~/.profile

Using GDB:

	(avr-gdb) target remote :4242

In another terminal, run:

	rizin -a avr -d gdb://localhost:4242

NOTE: The AVR debugger is currently quite broken; memory and register reads result in incorrect data.

