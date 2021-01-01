## AVNET MecroZed とのシリアル通信（Kitの場合）
### Ubuntu 20.10 (PoP!_OS 20.10) の場合
　 [公式の導入](http://zedboard.org/sites/default/files/documentations/QSC-Z7MB-7Z010-G-V1.pdf)に沿って、変更分(___下線部___)を含めて下記に記録する。 Ubuntu で COMポート経由して Zynq に接続した例が[こちら](/https://okchan08.hateblo.jp/entry/2019/01/27/234303)にまとめられている。
1. 公式ではドライバーのインストールが指示されているが、Linux Kernel にすでに該当のドライバーがある（ただし、指定されているドライバーと初期のドライバーは diff すると異なるファイルだったので、問題がある際は、確認をする必要があるかもしれない）。
2. Kit に同封のプリプログラムされた SD カードを差し込む（製品版の場合には、ここでこれ相当の SD カードが必要と思われる）。
3. Kit に同封の USB ケーブルを接続する。電源が入るので、"Green Power Good LED"の点灯、その一秒後の"Blue Done LED"の点灯を確認する。
4. （任意の）デバイスマネージャーを利用して、COMポートを 115200/8/n/1/n に設定する。
