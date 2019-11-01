Welcome to the LrE-6 wiki!  
(sorry partly in japanese.)

## What’s this?
LrE-6 is USB MIDI controller associated with Adobe Lightroom & [MIDI2LR](https://github.com/rsjaffe/MIDI2LR)
![LrE-6 photo](https://github.com/jenoki/LrE-6/blob/master/LrE-6_photo.png)  
## How this work?
LrE-6 act as MIDI controller in Lightroom system. 
LrE-6 has 10 buttons and 6 rotator dial, Once LrE-6 connects to PC/Mac, Then push button / rotate dial, 
LrE-6 sends MIDI event assigned with buttons/dials.

## How to define function assignments?
At This moment, MIDI channel definitions are in program source code. 
Details are described on “key_code.c”.  
In future releases, definitions are set by PC/Mac.  
(でもたぶんやらない)

## How to build?
LrE-6 has made from 2 elements.  
### 1. Print Circuit Board(PCB)
LrE-6 is embedded hardware project, that needs STM32 Micro-controller on board.  
Repository contains PCB board gerber files and panel dimensions,   
You can order PCB/Acril panel on manufacturing service(such as elecrow/seeed fusion etc.), using this gerber files and schematics
And solder other electric components. 
Bills of Materials is placed on same folder with Gerber.
### 2. Microcontroller firmware.
Firmware works on STM32 micro-controller, Watching whether buttons/dials are pushed and moved, Sending MIDI events to PC/Mac via USB...

## What Equipments is needed?
### 1. ST micro 'ST-Link/V2' programmer debugger.
Used for programming STM32 chip.(key definitions also)
It's enough with chap ST-V2 clone.
### 2. PC/Mac (development platform)
LrE-6 uses ST micro [STM32CubeIDE](https://www.st.com/en/development-tools/stm32cubeide.html)  
Download and install.   
Of course Usable with PC/Mac running Lightroom.
### 3. Micro-B USB cable
USB type A/C - Micro B cable  
あなたのPCに合った物をお使い下さい。
### 4. PC/Mac installed Lightroom and MIDI2LR
MIDI events are sent by LrE-6,converted into Lightroom edits/adjustments by MIDI2LR.
## Building firmware from source
ファームウェアには２つのビルドモードがあります。MIDIモードとHIDモードです、
MIDIモードはMIDIコントローラーとして動きます。HIDモードではUSBキーボードとして動きます。  
二つのモードはビルド時に決定します。動作中には変えられません。
ビルド時にシンボル MIDI が定義されているとMIDIモードでビルドされます。  
シンボル MIDI が定義されてない状態ではHIDモードでビルドされます。
## About BOM
Almost of parts in BOM can buy at [AliExpress](https://aliexpress.com) .
But LCD character module ‘AQM0802A-FLW-GBW’ is hard to obtain outside of Japan.  
Japan most famous electronic pats retailer “秋月電子” [AkizukiDenshi](http://akizukidenshi.com/catalog/g/gP-09422/) sells in Japan,  
But Not found compatible item in foreign online shops.  
もし、これが入手できないようなら、未実装でもMIDIコントローラ/HIDキーボードとしての動作には支障はないです。  
基板上にはESP-WROOM-02Dのパターンがありますが、現在ファームウェアでは何も操作してません。(将来的に大きな液晶付けたくなったら外します。)  
## Licence
いろんなところからの寄せ集めなのでライセンスが複数あります。
### CureMIDIから貰ったソース
CC BY
### ST Micro CubeIDEが出力したソース
BSD三項ライセンス
###
その他 私が書いたもの
GPLv3

## Links
### STM32CubeIDE
[https://www.st.com/en/development-tools/stm32cubeide.html](https://www.st.com/en/development-tools/stm32cubeide.html)
### USB Device Class Definition for MIDI Devices
[https://usb.org/sites/default/files/midi10.pdf](https://usb.org/sites/default/files/midi10.pdf)
## Special Thanks
5ちゃんねる デジカメ板 Lighroomスレのみなさん

