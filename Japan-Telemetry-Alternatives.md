# 国内で使えるテレメトリー無線の比較 (E220-900T22S(JP) の代替案)

[E220-900T22S(JP) を ArduPilot のテレメトリーとして使う](E220-900T22S-JP-Telemetry) の代わりになりそうな無線機を、性能と価格で比べたメモ。

- 価格は **2026-11 時点の Web 検索で確認した販売価格**。在庫や価格は変わるので、購入する前に販売ページで確認すること。
- 性能はメーカーや販売店の公称値で、実機での比較はしていない。
- 「MAVLink」の列は、FC の TELEM ポートに直結して MAVLink をそのまま流せるかどうか。

## 前提: 日本で使える無線の条件

- 海外で定番の SiK 無線 (3DR / Holybro の 433/915MHz)、RFD900x、FrSky などは、**技適が無いので国内では使えない**。
- 免許も登録も要らずにドローンに載せられる帯域は、主に次の 2 つ。
  - **920MHz 帯の特定小電力無線局** (20mW 以下)
  - **2.4GHz 帯の小電力データ通信システム** (10mW/MHz 以下)

  総務省の資料では、920MHz 帯は「伝送速度は最大 1Mbps 程度、通信距離は 500m 程度」と整理されている。
- 5.7GHz 帯 (無人移動体画像伝送システム) や携帯電話 (LTE) の上空利用は、距離や速度の面で有利。ただし、無線局の免許・登録や専用の契約が必要になる。

## 比較表

| 製品 | 帯域 / 区分 | 出力 | 速度 (公称) | 距離 (公称) | MAVLink | 価格 (税込) |
|---|---|---|---|---|---|---|
| **E220-900T22S(JP)R2** (クレアリンク) | 920MHz 特小 | 13dBm | LoRa 1.7〜62.5kbps (連続送信の実効値は最大約 15kbps) | 理想条件で 5km 以上 | ◎ トランスペアレントモードで直結できる | **¥1,540〜1,793/個** (Switch Science)。2 台と、USB-UART 変換器・アンテナが必要 |
| M5Stack Unit LoRaE220-JP | 920MHz 特小 (中身は E220-900T22S(JP)) | 13dBm | 同上 | 同上 | ◎ 同上。Grove 接続 | ¥6,633〜6,710/個 (Switch Science)。アンテナ込みで技適取得済み |
| E220-900T22L(JP) (クレアリンク) | 920MHz **陸上移動局 (登録局)** | 22dBm | 同上 | 22S より長い | ◎ (22S と同じ操作) | 未確認。**飛ぶ機体には使えない**。Rover 向けで、登録と電波利用料が必要 |
| ES920LR3 (EASEL) | 920MHz 特小 | (技適取得済み) | LoRa に加え、FSK で最大 150kbps (販売元の紹介) | LoRa で約 10km 以上 (見通し) | △ コマンド形式のモジュール。素通しできるかは要確認 | Conta 互換基板 ¥6,600、M5 ユニット ¥6,820、USB モジュール ¥6,930、USB ドングル ¥9,790 (Switch Science) |
| IM920sL (インタープラン) | 920MHz 特小 | 10mW 送信時 27mA | 高速モード 100kbps / 中距離 12.5kbps / 長距離 2.5kbps | 高速 2.4〜3.4km、長距離 7〜9km | △ コマンド形式 (要確認)。中継用のマイコンが要る可能性が高い | 約 $31 (Metoree の掲載値、税抜)。国内の円価格は未確認 |
| BODUK LSTM01 | 920MHz 20mW (ARIB STD-T108) | 20mW | 未記載 (UART は 115200bps) | 8km 以上 (表記の条件は不明) | ◎ ArduPilot の MAVLink 対応をうたう完成品 | 機体側 ¥107,800、地上側 ¥162,800、セット ¥270,600 |
| ESP32 + DroneBridge | 2.4GHz Wi-Fi / ESP-NOW | (技適取得済みのモジュールを使う) | Wi-Fi なので数 Mbps 級 | 最大 1km 程度 (ArduPilot の公式ドキュメント。ESP-NOW LR モード) | ◎ ArduPilot の公式ドキュメントに手順がある | ESP32-DevKitC-32E が 1 個 約 $10〜15 (Mouser / Future Electronics) |
| Herelink (CubePilot) | 2.4GHz | — | 映像、テレメトリー、RC を 1 台でまかなう | 公称 20km (海外仕様) | ◎ | ¥107,714 (RobotShop JP、販売終了の表示)。日本向けの技適版は JapanDrones が扱っていた (2021 年の ArduPilot フォーラム) |
| Doodle Labs Mesh Rider | 5.7GHz ロボット用帯域 (日本認証は RM-5700-2LMX) | — | Mbps 級のメッシュ IP 無線 | 数 km 以上 | ◎ (IP 経由) | 2.4GHz 版の RM-2450 で $1,300〜1,600 程度 (代理店の価格)。5.7GHz は**免許と無線従事者資格が必要** |

## 用途別のおすすめ

- **安く作りたい、近〜中距離で、状態の監視が中心**: **E220-900T22S(JP)R2**。1 対で数千円とずば抜けて安く、トランスペアレントモードのおかげで FC に直結できる。ただし実効速度は SiK の 1/5〜1/10 程度なので、ストリームレートを絞る前提になる。
- **作業を減らしたい / アンテナ込みの認証品で済ませたい**: **M5Stack Unit LoRaE220-JP**。中身は同じモジュール。GCS 側を M5Stack などで作ると楽。
- **見通しのよい近距離で速度が欲しい (ミッション転送、パラメータ調整)**: **ESP32 + DroneBridge** (2.4GHz)。安くて速いが、距離は短い。E220 (遠距離、低速) と組み合わせて 2 系統にするのも手。
- **業務用途で、距離と信頼性を最優先**: BODUK LSTM01 (920MHz の完成品)、または Herelink や Mesh Rider (2.4GHz / 5.7GHz)。価格は 10 万〜数十万円で、桁が違う。
- **ES920LR3 / IM920sL**: 920MHz FSK の高速モードは E220 より速い可能性がある。ただし、どちらも UART のコマンド形式のモジュールで、MAVLink の素通しには一手間かかる見込み (未検証)。E220 で速度が足りないときに検討する。

## 出典

- [Switch Science: E220-900T22S(JP)R2](https://www.switch-science.com/products/10453) / [E220-900T22S(JP) (無印)](https://www.switch-science.com/products/8671)
- [E220-900T22S/L(JP) データシート firmware ver.2.0 (PDF)](https://dragon-torch.tech/wp-content/uploads/2024/09/DS240912JA_E220-900T22Xv2_Rev.1.0.1.pdf)
- [Switch Science: M5Stack LoRaE220-JP Unit](https://www.switch-science.com/products/9278)
- [Switch Science: ES920LR3 USB モジュール](https://www.switch-science.com/products/9212) / [ES920LR3 Conta 互換基板](https://www.switch-science.com/products/8516) / [ES920LR3 の紹介 (ipros)](https://mono.ipros.com/product/detail/2001511401)
- [IM920sL リーフレット (PDF)](https://akizukidenshi.com/goodsaffix/IM920sL_leaflet.pdf) / [Metoree: IM920sL](https://us.metoree.com/p/100000658/)
- [BODUK: LSTM01 セット](https://boduk.shop-pro.jp/?pid=147535445)
- [ArduPilot: DroneBridge for ESP32](https://ardupilot.org/rover/docs/common-esp32-telemetry.html)
- [ArduPilot Discourse: Japan MIC compliant RC and telemetry datalink hardware (2021)](https://discuss.ardupilot.org/t/japan-mic-compliant-rc-and-telemerty-datalink-hardware/77852)
- [RobotShop JP: Herelink](https://jp.robotshop.com/products/cubepilot-herelink-hd-video-transmission-system)
- [Doodle Labs: Japan robotics band certification](https://doodlelabs.com/blog/japan-robotics-band-certification/) / [Dasenic: RM-2450-12M3](https://dasenic.com/product/doodle-labs-rm-2450-12m3-8186357)
- [総務省: ドローン等に用いられる無線設備 (PDF)](https://www.soumu.go.jp/main_content/000552907.pdf)
