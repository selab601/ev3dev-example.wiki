# Hello world

ev3devでHello worldを動かす

## 大まか流れ

1. sshでログイン
2. プログラムを書く
3. 実行

## 詳細

1. sshでログイン

   BluetoothもしくはUSBを使ってPCとev3devをネットワーク接続する
   
   1. Bluetoothでネットワーク接続

      (ev3devの操作)
      
      /[Wireless and Networks]/[Bluetooth]/[Powered]を選択する。

      /[Wireless and Networks]/[Tethering]/[Bluetooth]を選択する。

      画面左上にIPアドレスが表示されているのを確認する(例. 192.168.0.1)。


   2. USBでネットワーク接続

      (ev3devの操作)

       /[Wireless and Networks]/[Tethering]/[Gadget]を選択する。
       *注意* 一度ONにしてからOFFすると、再度ONには出来なくなるバグがある。
       この場合はev3devの再起動が必要。

       PCとUSBで接続する。

   3. PCからev3devにssh接続

      sshクライアント (例. teraterm) を開き、接続先を以下の通りに指定する。

      接続先ホスト: robot

      接続先ユーザ名: ev3

      パスワード: robot

2. プログラムを書く

   接続できたら、次のエディタ(nano)を開いてHello worldプログラムを書く

