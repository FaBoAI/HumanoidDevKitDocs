# IDを割り振る

## Dynamixel Wizard

[Dynamixel Wizard 2.0](https://docs.robotis.com/docs/software/dynamixel_wizard_2_0/introduction/)をインストールします。

## 配線

![](./img/connect.jpg)

XL330-M288-TとU202 Power Hub Board, U2D2を接続します。12VのACアダプターで接続してください。

## Dynamixel Winzardの操作

Dynamixel Winzardを起動します。

![](./img/wizard001.jpg)

U2D2の認識デバイス名を選びます。

![](./img/wizard002.jpg)

Baud Rateを選びます。最初は、広範囲に指定しておくと見つかります。

![](./img/wizard003.jpg)

Scanして発見したデバイスIDを指定の番号に、Buan Rateを1Mに設定し、Saveします。

![](./img/wizard004.jpg)

## 構成

各腕に DYNAMIXEL XL330 を 8 個、左右で合計 16 個使います。

| 位置（肩側から） | 部品 | 左腕 ID | 右腕 ID |
|---|---|---|---|
| 肩ベース（パイプ上） | DOF8 base / case | 1 | 11 |
| 肩 | DOF7 | 2 | 12 |
| 上腕（上側） | DOF5 | 3 | 13 |
| 上腕（下側） | DOF5 | 4 | 14 |
| 前腕 | DOF4 | 5 | 15 |
| 手首 1 | DOF3 | 6 | 16 |
| 手首 2 | DOF2 | 7 | 17 |
| グリップ | DOF1 | 8 | 18 |