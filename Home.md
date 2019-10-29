Welcome to the LrE-6 wiki!
(sorry partly in japanese.)

## What’s this?
LrE-6 is USB MIDI controller associated with Adobe Lightroom & MIDI2LR.
![LrE-6 photo](https://github.com/jenoki/LrE-6/blob/master/LrE-6_photo.png)
## How this work?
LrE-6はLightroomとMIDI2LRと一緒に使用してRAW画像の現像と調整を行う為に設計されたMIDIコントローラです。LrE-6 has 10 buttons and 6 rotator dial, once LrE-6 connects to PC/Mac, then push button / rotate dial, LrE-6は操作したボタンやダイヤルに応じたMIDIイベントをPC/Macに送ります。

## How to define keys?
At This moment, Keyboard definitions are in program source code. 
Details are described on “keycode.c”
In future releases, definitions are set by PC/Mac.(でもたぶんやらない)

## How to build?
LrE-6 has made from 2 elements.
### 1. Print Circuit Board(PCB)
LrE-6 is embedded hardware project, that needs Micro-controller on board.
Repository contains PCB board gerber files and panel dimensions, 
You can order PCB/Acril panel on manufacturing service(such as elecrow/seeed fusion etc.), using this gerber files and schematics
And solder other electric components. 
Bills of Materials on same folder with Gerber.
### 2. Microcontroller firmware.
Firmware works on micro-controller, Watching whether buttons dials are pushed and moved, Sending MIDI events to PC/Mac via USB...

## What Equipments is needed?
### 1. ST micro 'ST-Link/V2' programmer debugger.
Used for programming STM32 chip.(key definitions also)
It's enough with chap ST-V2 clone.
### 2. PC/Mac (development platform)
LrE-6 uses ST micro [STM32CubeIDE](http://www.openstm32.org/)
Download and install. もちろんLightroomが動いているマシンでもOKです。
### 3. Micro-B USB cable
USB type A/C - Micro B cable
あなたのPCに合った物をお使い下さい。
### 4. PC that installed Lightroom and MIDI2LR
LrE-6が送ったMIDIイベントはMIDI2LRがLighroomの操作や調整に変換して画像に反映されます。
