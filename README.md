# BATONS MK.19 Tri-Leg Wheelie(構想中)

三脚 × ホイールレッグ。足を曲げて車高・階段・たたみに対応する次世代機の構想。

## コンセプト

- 120°間隔の3本脚+中央下に収納式の4本目(安定用)
- 脚の先はブレーキ付きハブモーター、股関節と膝はサーボ
- 電池は胴体の低い位置。カメラ/マイクを搭載

## 4つのモード

| モード | 内容 |
|---|---|
| 走行 | 足を伸ばして三脚ローバー。膝で車高を変える |
| たたみ | 足を畳んでコンパクトに持ち運び/充電 |
| 階段 | トライスター式: 足が回ってタイヤが段を乗り越える |
| よちよち歩き | BDX風の見せ用。4本目の足で3点接地 |

## 機能アイデア

- 格納庫: レーザー / 小型アーム / ライト
- パーツ記憶: AprilTag + カメラ
- 音の言葉: R2風ビープ
- 半田サポート: 拡大カメラ + 排煙
- 消火: まず熱検知 + 通知のみ
- 自己復帰: 4本目の足で起き上がる
- 呼び出し: WristMateのボタン
- 追従 + 地図: LiDAR (LD06)

## 階段の移動方式の比較(一次メモ)

目安の階段: 蹴上180mm / 踏面240mm

| 方式 | 特徴 |
|---|---|
| A トライスター | 腕120mm・車輪φ60。構造が単純で速いが、幅約300mmで小型化しにくい |
| B ホイールレッグ | 脚80+80mm・車輪φ50。本体120×40程度まで小型化。サーボが多く制御が難しい |
| C クローラー+フリッパー | フリッパー170mm・約65°。安定、幅は小さいが全長約300mm |
| D 尺取り虫(2連結) | ブロック100×60mmと最小。遅いが段の途中でも安定 |

- 小ささ: D < B < C < A
- 速さ: A > C > B > D
- 制御の簡単さ: A > C > D > B

## 作る順番

1. 手動操作(Wi-Fi)
2. 追従
3. 地図 / 回避
4. パーツ探し / 運搬
5. 先回り行動

最初の試作: 膝+車輪つきの足1本でトルク確認。次は小さい順の D・B を1/1で試作。

## BATONSシリーズ

[MK.1](https://github.com/Hinata-344/BATONS_MK.1_FOS) / [MK.2](https://github.com/Hinata-344/BATONS_MK.2) / [MK.3](https://github.com/Hinata-344/BATONS_MK.3_MAICR) / [MK.4](https://github.com/Hinata-344/BATONS_MK.4_QWPR) / [MK.5](https://github.com/Hinata-344/BATONS_MK.5_Tricycle) / [MK.6](https://github.com/Hinata-344/BATONS_MK.6_QuickBlast) / [MK.7](https://github.com/Hinata-344/BATONS_MK.7_RhinoBike) / [MK.8](https://github.com/Hinata-344/BATONS_MK.8_BigLion) / [MK.9](https://github.com/Hinata-344/BATONS_MK.9_TankGun) / [MK.10](https://github.com/Hinata-344/BATONS_MK.10_WildRush) / [MK.11](https://github.com/Hinata-344/BATONS_MK.11_Diablo) / [MK.12](https://github.com/Hinata-344/BATONS_MK.12_Advance) / [MK.13](https://github.com/Hinata-344/BATONS_MK.13_TinyCompanion) / [MK.14](https://github.com/Hinata-344/BATONS_MK.14_Tony2) / [MK.15](https://github.com/Hinata-344/BATONS_MK.15_RollingShell) / [MK.16](https://github.com/Hinata-344/BATONS_MK.16_SparkleChaser) / [MK.17](https://github.com/Hinata-344/BATONS_MK.17_Beak) / [MK.18](https://github.com/Hinata-344/BATONS_MK.18_Gobbler) / **MK.19**
