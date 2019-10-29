Welcome to the LrE-6 wiki!
Please see
[Github LrLite Wiki ](https://github.com/jenoki/LrLite/wiki)
At this moment, Almost things are same.

## What’s this?
LrE-6 is USB MIDI controller associated with Adobe Lightroom & MIDI2LR.
![LrE-6 photo](https://github.com/jenoki/LrE-6/blob/master/LrE-6_photo.png)
## How this work?
LrLite has 10 buttons and 6 rotator dial, once LrLite connects to PC/Mac, then push button / rotate dial, LrLite predefined code to PC/Mac, that act as PC/Mac keyboard strokes.

## How to define keys?
At This moment, Keyboard definitions are in program source code. 
In future releases, definitions are set by PC/Mac.
Key define can set with Shift/Ctrl/Alt/(Windows/Apple) key combinations ,useful for key combination.

## How to build?
LrLite has made from 2 elements.
### 1. Print Circuit Board(PCB)
LrE-6 is embedded hardware project, that needs Micro-controller on board.
Repository contains PCB board gerber files and panel dimensions, 
You can order PCB/Acril on manufacturing service(such as elecrow/seeed fusion etc.), using this gerber files and schematics
And solder other electric components. 
Bills of Materials on same folder with Gerber.
### 2. Microcontroller firmware.
Firmware works on micro-controller, Watching whether buttons are pushed , Sending MIDI events to PC/Mac via USB...blah,blah,blah.

## What Equipments is needed?
### 1. ST micro 'ST-Link/V2' programmer debugger.
Used for programming STM32 chip.(key definitions also)
It's enough with chap ST-V2 clone.
### 2. PC/Mac (development platform)
LrE-6 uses ST micro [STM32CubeIDE](http://www.openstm32.org/)
Download and install.
### 3. Micro-B USB cable
USB type A/C - Micro B cable