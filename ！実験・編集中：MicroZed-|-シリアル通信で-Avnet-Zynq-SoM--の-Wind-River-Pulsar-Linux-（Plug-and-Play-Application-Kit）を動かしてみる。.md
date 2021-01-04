前提として、MicroZed をシリアル通信などで操作できる必要があります（[この wiki](https://github.com/zeroidea-jp/axiom-ja/wiki/MicroZed-%7C-%E3%82%B7%E3%83%AA%E3%82%A2%E3%83%AB%E9%80%9A%E4%BF%A1%E3%82%92%E7%A2%BA%E7%AB%8B%E3%81%99%E3%82%8B%E6%89%8B%E9%A0%86) などを参考にしてください）。
下記は AVNET MicroZed Evaluation Kit に記載のある [Wind River Pulsar LinuxGet Started Guide](http://zedboard.org/sites/default/files/documentations/QSC-Z7MB-7Z010-G-V1.pdf) の案内を、実施内容に基づき改変したものです。
1.   Insert the SD card into the device.
2.   Provide Internet access by connecting a modem and Ethernet cable to the device.
3.   Configure, connect, and power your board as described in the hardware quick start card included with this kit.
4.   When the board is powered, various LEDs will illuminate immediately. Shortly afterward, the blue DONE LED will illuminate to indicate that the programmable logic on the Zynq device has been configured. Output to the console will then start to appear.
5.   Wait for the device to boot up Pulsar.
6.   At the login prompt, use the credentials root:incendia to log in to the system. You may change the password after the first login.
7.     Test the network. For example, in the console window, enter: ping www.avnet.com.