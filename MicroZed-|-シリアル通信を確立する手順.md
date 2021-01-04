## AVNET MicroZed の Kit でのシリアル通信の確立
### Ubuntu 20.10 (PoP!_OS 20.10) をホストにする場合
　 [公式の導入](http://zedboard.org/sites/default/files/documentations/QSC-Z7MB-7Z010-G-V1.pdf)に沿って、差分・変更分(**太字部**)を反映して下記に記録する。 Ubuntu で COMポート経由して Zynq に接続した例が[こちら](https://okchan08.hateblo.jp/entry/2019/01/27/234303 )にまとめられている。
1. 公式では USB ポートからのシリアル通信のドライバー cp210x のインストールが指示されているが、Linux Kernel にすでに該当のドライバーが含まいるので、追加のインストールは不要（バージョン違いもまず問題にならないと想定される）。
2. Kit に同封のプリプログラムされた SD カードを差し込む（製品版の場合には、ここでこれ相当の SD カードが必要と思われる）。
3. Kit に同封の USB ケーブルを接続する。
4. 電源が入るので、"Green Power Good LED"の点灯、その一秒後の"Blue Done LED"の点灯を確認する。
5. デバイスマネージャー`Gtkterm` （または任意のデバイスマネージャー）を**Rootの権限で**起動し、次のようにCOMポートの設定をする(オーナーが root:dialout なので、ユーザを dialout グループに追加するほうが sudo を省略できるのではやい)。
  1.  MicroZedデバイス名を確認し、接続するUSBポートを指定する。該当のUSBポートは例えば `/dev/ttyUSB*` などで認識されてる。（該当のデバイス名が正しいかは、例えば次のコマンドを順に実行して確認できる：
      `sudo modprobe -r cp210x`
      `ls -l /dev/ttyUSB*`
      `sudo modprobe cp210x`
      `ls -l /dev/ttyUSB*`）
   2. その他の通信の設定を 115200/8/none/1/none にする(※初期設定と一致していることがある)。**
6. COMポートの設定の変更がある場合、"RST button (SW2)"を押してリセットする。COMポートの設定を変更していない場合は不要。
7. 再起動するとターミナルが、Wind Rivver Pulsar Linux をブートする。**初回起動時は [Wind River Pulsar Linux Quick Start Guide ](https://www.avnet.com/opasdata/d120001/medias/docus/178/QSC-WRPL-AZSOM-G-V1.pdf) を参照のこと。**
8.   When you are done with Pulsar Linux, enter “poweroff” and allow the shutdown to complete before removing power.
9.   For QSPI boot, please go to www.microzed.org and download “MicroZed Getting Started Guide”.