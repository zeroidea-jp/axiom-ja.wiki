## AVNET MecroZed の Kit でのシリアル通信の確立
### Ubuntu 20.10 (PoP!_OS 20.10) をホストにする場合
　 [公式の導入](http://zedboard.org/sites/default/files/documentations/QSC-Z7MB-7Z010-G-V1.pdf)に沿って、差分・変更分(**太字部**)を反映して下記に記録する。 Ubuntu で COMポート経由して Zynq に接続した例が[こちら](https://okchan08.hateblo.jp/entry/2019/01/27/234303 )にまとめられている。
1. **公式ではドライバーのインストールが指示されているが、Linux Kernel にすでに該当のドライバーがある（ただし、指定されているドライバーと初期のドライバーは diff すると異なるファイルだったので、問題がある際は、確認をする必要があるかもしれない）**。
2. Kit に同封のプリプログラムされた SD カードを差し込む（製品版の場合には、ここでこれ相当の SD カードが必要と思われる）。
3. Kit に同封の USB ケーブルを接続する。
4. 電源が入るので、"Green Power Good LED"の点灯、その一秒後の"Blue Done LED"の点灯を確認する。
5. （任意の）デバイスマネージャーを**スーパーユーザーの権限で**利用して、COMポートの設定を デバイス名は /dev/ttyUSB0(変わる可能性あり)  115200/8/n/1/n にする。**このとき GTKTerm などのソフトが利用できる。また、COMポートは初期設定で指定の番号に一致していた。**
6. COMポートの設定の変更がある場合、"RST button (SW2)"を押してリセットする。COMポートの設定を変更していない場合は不要。
7. 再起動するとターミナルが、Wind Rivver Pulsar Linux をブートする。**初回起動時は [Wind River Pulsar Linux Quick Start Guide ](https://www.avnet.com/opasdata/d120001/medias/docus/178/QSC-WRPL-AZSOM-G-V1.pdf) を参照のこと。**
8.   When you are done with Pulsar Linux, enter “poweroff” and allow the shutdown to complete before removing power.
9.   For QSPI boot, please go to www.microzed.org and download “MicroZed Getting Started Guide”.