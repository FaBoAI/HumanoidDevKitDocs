# QDD

## 必要な部材

![](./img/qdd_parts.jpg)

|パーツ名|用途|
|:--|:--|
|Makita 40V Battery|電源|
|Makita 40V Batteryアダプタ|XT60に変換|
|XT60ケーブル|BatteryとCAN,電源セパレーターに接続|
|XT30/QDD Cable|CAN,電源セパレーターとQDDを接続|
|CAN,電源セパレーター|XT60, XT30, Canを接続|
|USB2Can|CAN,電源セパレーターに接続, USBはPCと接続|


## 配線

![](./img/line.jpg)


USB2CanをUSB Type-C CableでPCと接続する。

![](./img/usb_pc.jpg)


## 電源のOnOff

![](./img/onoff.jpg)

## IDの割り振り

<a href="https://rs.fabo.io" target="new">https://rs.fabo.io</a>を使って各QDDにIDを事前に割り振る。

![](./img/rs001.jpg)

![](./img/rs002.jpg)

![](./img/rs003.jpg)

![](./img/rs004.jpg)


## 左腕

|型番|ID|部位|
|:--|:--|:--|
|RS05|0x01|ハンド|
|RS05|0x02|手首|
|RS05|0x03|手首|
|RS05|0x04|下肘|
|RS00|0x05|上肘|
|RS00|0x06|上肘|
|RS06|0x07|肩|
|RS02|0x08|肩|

## 右腕

|型番|ID|部位|
|:--|:--|:--|
|RS05|0x11|ハンド|
|RS05|0x12|手首|
|RS05|0x13|手首|
|RS05|0x14|下肘|
|RS00|0x15|上肘|
|RS00|0x16|上肘|
|RS06|0x17|肩|
|RS02|0x18|肩|


