# E220-900T22S(JP)R2 の帯域に収めるテレメトリー設計

[E220-900T22S(JP) を ArduPilot のテレメトリーとして使う](E220-900T22S-JP-Telemetry) の続き。用途を「**遠隔での状態監視と、簡単な指示 (モード変更、ARM、ミッション開始、目標地点の指示)**」に絞り、狭い LoRa の帯域に収めるための設計とパラメータの調整方法をまとめる。

- ArduPilot の挙動は、ArduPilot master (2026-10) と Rover-4.6.0 のソースで確認した。ここで使う機能 (メッセージ間隔ファイル、HIGH_LATENCY2、Lua のバインディング) は、どちらのバージョンにもある。Pixhawk1 用の Rover ファームウェアに入っていることも、シンボルで確認した。
- バイト数は MAVLink2 のペイロード最大長に 12 byte (ヘッダー 10 + CRC 2) を足した**上限値**。実際には、末尾のゼロが削られて (トランケーション) これより小さくなる。
- **実機ではまだ測っていない。** 運用を始める前に、「7. 確認手順」で実測すること。

## 1. なぜ帯域が足りないのか

### ArduPilot の既定値だけであふれる

Rover の既定のストリームレートは、ほぼすべての項目が 1Hz (`libraries/GCS_MAVLink/GCS_MAVLink_Parameters.cpp`)。それぞれの中身と量は次のとおり。

| ストリーム | 中身 (主なもの) | 1 秒あたり |
|---|---|---|
| RAW_SENS | RAW_IMU、SCALED_IMU2、SCALED_PRESSURE | 約 105 byte |
| EXT_STAT | SYS_STATUS、POWER_STATUS、MEMINFO、MISSION_CURRENT、GPS_RAW_INT、NAV_CONTROLLER_OUTPUT、POSITION_TARGET_GLOBAL_INT | 約 175〜280 byte |
| POSITION | GLOBAL_POSITION_INT、LOCAL_POSITION_NED | 約 80 byte |
| RC_CHAN | SERVO_OUTPUT_RAW、RC_CHANNELS | 約 103 byte |
| EXTRA1 | ATTITUDE、AHRS2 (ホイールエンコーダーがあると WHEEL_DISTANCE の 149 byte が増える) | 約 76 byte〜 |
| EXTRA2 | VFR_HUD | 約 32 byte |
| EXTRA3 | AHRS、SYSTEM_TIME、BATTERY_STATUS、EKF_STATUS_REPORT、VIBRATION (距離センサーなどがあると増える) | 約 212 byte〜 |
| (常に送る) | HEARTBEAT | 21 byte |
| **合計** | | **約 800〜1,000 byte/s** |

これは UART 9600bps の上限 (960 byte/s) にほぼ等しい。無線側の容量は SF7/BW500 で約 8.8kbps (約 1,100 byte/s、200byte のパケットを片方向に連続して送った場合) なので、下りだけで帯域を使い切る。さらに、Mission Planner や QGroundControl は接続したときに独自のストリームレートを要求してくるので、量はもっと増える。

### 「バイト数」だけでなく「パケット数」が効く

E220 は 1 パケットを送るたびに、**キャリアセンス 5ms + ToA (電波を出す時間) + 休止 50ms** かかる (920.6〜923.4MHz のチャンネルの場合)。小さなパケットでも、1 個あたり最低 60ms 前後かかる。そのため、上りと下りを合わせて**1 秒に十数個**しかパケットを送れない。

ArduPilot は、送信間隔が違うメッセージをばらばらのタイミングで送り出す。間隔の種類が多いと小さなパケットが量産され、バイト数が少なくても無線の時間を使い切ってしまう。

## 2. 設計の方針

1. **予算を決める**: 下りは **200 byte/s 以下**、LoRa のパケットは**下りで 1 秒に 3〜4 個以下**を目安にする。残りの時間は、上り (GCS の HEARTBEAT、コマンド) と再送に回す。
2. **監視に必要なメッセージだけを送る**: ストリーム単位 (`SRn_*` / `MAVn_*`) では、要らないメッセージまで一緒に送られてしまう。また値が整数 Hz なので、1Hz より遅くできない。そこで、ストリームはすべて 0 にして、**メッセージ間隔ファイル**でメッセージを 1 つずつ指定する。
3. **送信間隔の種類を減らす**: ArduPilot は、送信間隔が同じメッセージを同じ「バケット」にまとめて、一度に送り出す (`GCS_Common.cpp` の `deferred_message_bucket`、最大 10 個)。間隔を 1000ms と 5000ms の 2 種類程度にそろえると、1 回のまとまり (バースト) が 1 個の LoRa パケットにまとまりやすい。
4. **GCS の要求で増やされないようにする**: 「Ignore Streamrate」オプションを設定する。他の MAVLink 機器 (コンパニオンコンピューターなど) のトラフィックも、このポートに転送させない。
5. **重い操作はこのリンクでしない**: パラメータの全件取得、ログのダウンロード、MAVFTP、大きなミッションやフェンスの転送、RC オーバーライドやジョイスティックによる手動操縦。設定作業は USB や別のリンクで済ませておく。
6. **指示は少数の高レベルなコマンドにする**: ミッションは事前に入れておき、リンクでは「モード変更、開始、停止、目標地点」だけを送る。

この方針に沿った構成を 2 つ用意した。

| | 構成 A: 間引いた通常の MAVLink | 構成 B: HIGH_LATENCY2 |
|---|---|---|
| 下りの量 | 約 140〜180 byte/s | 約 11 byte/s (5 秒ごと)。1 秒ごとにしても約 54 byte/s |
| GCS | Mission Planner / QGC がほぼ普通に使える (地図、HUD、ミッション) | QGC (High Latency リンク)、Mission Planner (beta)、MAVProxy |
| 分かること | 位置、速度、方位、モード、ARM、電池、GPS、EKF、WP の進み具合 | 位置、方位、速度、モード、ARM、電池残量、現在の WP、異常フラグ |
| パラメータ | 取得しようとする (時間がかかる) | GCS は取得しない (仕様) |
| おすすめの LoRa 設定 | SF7〜8 / BW500 | SF9 / BW500〜125 (距離優先) |
| 向いている場面 | 数百 m〜1km 程度で、普段の運用に使う | 遠距離の端や、とにかく生存確認と指示だけできればよい場合 |

## 3. 構成 A: 間引いた通常の MAVLink

### 3.1 監視項目とメッセージの対応 (Rover の例)

| 知りたいこと | メッセージ (ID) | 1 件 | 送信間隔 | 1 秒あたり |
|---|---|---|---|---|
| モード、ARM 状態、生存確認 | HEARTBEAT (0) | 21 | 1000ms (固定) | 21 |
| 位置、高度、速度、方位 | GLOBAL_POSITION_INT (33) | 40 | 1000ms | 40 |
| 対地速度、方位、スロットル (HUD) | VFR_HUD (74) | 32 | 1000ms | 32 |
| 電池の電圧・電流・残量、センサーの健全性 | SYS_STATUS (1) | 55 | 5000ms | 11 |
| GPS のフィックス、衛星数、HDOP | GPS_RAW_INT (24) | 64 | 5000ms | 12.8 |
| 現在のウェイポイント番号 | MISSION_CURRENT (42) | 18 | 5000ms | 3.6 |
| 次の WP までの距離、目標方位 (AUTO/GUIDED の間だけ) | NAV_CONTROLLER_OUTPUT (62) | 38 | 5000ms | 7.6 |
| EKF の健全性 | EKF_STATUS_REPORT (193) | 38 | 5000ms | 7.6 |
| 時刻同期 (ArduPilot が自動で送る) | TIMESYNC (111) | 28 | 10 秒 | 2.8 |
| 警告やメッセージ | STATUSTEXT (253) | 66 | 何か起きたとき | — |
| **合計** | | | | **約 140 byte/s** |

- Copter / Plane で姿勢 (HUD の水平線) も見たい場合は、ATTITUDE (30) を 1000ms で足す (+40 byte/s)。
- BATTERY_STATUS (147)、VIBRATION (241)、POWER_STATUS (125)、MEMINFO (152)、RC_CHANNELS (65)、SERVO_OUTPUT_RAW (36)、IMU 系は、監視だけなら要らない。トラブルを調べるときだけ一時的に要求する (3.5 を参照)。

### 3.2 パラメータ

E220 をつないだポートが SERIAL1 (TELEM1) の場合。

| 目的 | 4.6 まで | 4.7 以降 (master) | 値 |
|---|---|---|---|
| プロトコル | `SERIAL1_PROTOCOL` | 同じ | 2 (MAVLink2) |
| UART の速度 | `SERIAL1_BAUD` | 同じ | 9 (9600bps) |
| フロー制御 | `BRD_SER1_RTSCTS` | 同じ | 0 |
| ストリームをすべて止める | `SR1_RAW_SENS`, `SR1_EXT_STAT`, `SR1_RC_CHAN`, `SR1_RAW_CTRL`, `SR1_POSITION`, `SR1_EXTRA1`, `SR1_EXTRA2`, `SR1_EXTRA3`, `SR1_ADSB` | `MAV2_` で始まる同じ名前の項目 | 0 |
| GCS の要求を無視する (Ignore Streamrate) | `SERIAL1_OPTIONS` の bit12 (+4096) | `MAV2_OPTIONS` の bit2 (+4) | オン |
| 他の機器のトラフィックを転送しない (必要な場合) | `SERIAL1_OPTIONS` の bit10 (+1024) | `MAV2_OPTIONS` の bit1 (+2) | オン |

- `SRn_PARAMS` / `MAVn_PARAMS` は 0 にしても、ArduPilot の中で最低 100ms 間隔に補正される。パラメータを要求されたときにしか送らないので、そのままでよい。
- 番号の対応 (SR1 か MAV2 か) は、MAVLink を使うシリアルポートの並び順で決まる。GCS のパラメータ一覧で、TELEM1 に対応する番号を確認すること。
- **MAVLink の署名 (signing) は使わない。** 1 メッセージあたり 13 byte 増える。

### 3.3 メッセージ間隔ファイル

ArduPilot は起動時に、SD カードの `message-intervals-chanN.txt` を読む (`GCS_Common.cpp` の `initialise_message_intervals_from_config_files`)。N は MAVLink チャンネルの番号で、0 は通常 USB、TELEM1 は通常 1。

- 書式: 1 行に `<MAVLink メッセージID> <間隔ms>`。
- この設定は、ストリームレートで決めた値を**メッセージ単位で上書き**する。
- フラッシュが 1MB を超えるボードで使える (Pixhawk1 (2MB) は使える。`Pixhawk1-1M` は使えない)。

`message-intervals-chan1.txt` (SD カードのルートに置く):

```
33 1000
74 1000
1 5000
24 5000
42 5000
62 5000
193 5000
```

HEARTBEAT は ArduPilot が常に 1000ms で送るので、書かなくてよい。Copter / Plane で姿勢も見たい場合は `30 1000` を足す。

### 3.4 LoRa の設定

予算が約 140〜180 byte/s なら、速度より距離を優先してよい。REG0 の値は、UART 9600bps と組み合わせた場合のもの。

| 設定 | REG0 | 片方向の連続容量 (200B パケット) | 受信感度 (計算値) |
|---|---|---|---|
| SF7 / BW500 | `0x6A` | 約 8.8kbps | 約 -117dBm |
| SF8 / BW500 | `0x6E` | 約 6.0kbps | 約 -121dBm |
| SF9 / BW500 | `0x72` | 約 3.8kbps | 約 -123.5dBm |

**構成 A では SF7 か SF8 (いずれも BW500) を出発点にする。** SF9 では、小さなパケットでも 1 個あたりの時間が長くなる。そのため、コマンドの応答やミッションの転送に余裕がなくなりやすい。

### 3.5 一時的に詳しく見たいとき

ArduPilot は、GCS から `MAV_CMD_SET_MESSAGE_INTERVAL` を受け取ると、そのメッセージの送信間隔を変える。Ignore Streamrate がオンでもこれは効く。

- Mission Planner: MAVLink Inspector から要求する。または Actions タブの Do Action で `SET_MESSAGE_INTERVAL` を選ぶ。
- QGroundControl: Analyze Tools の MAVLink Inspector で送信間隔を変えられる。

調べ終わったら、間隔を `-1` (送信停止) に戻すか、再起動して元の設定に戻す。

## 4. 構成 B: HIGH_LATENCY2 (衛星通信のような細いリンク向けの機能)

`SERIALn_PROTOCOL = 43` (MAVLink High Latency) にすると、そのポートからは **HIGH_LATENCY2 (ID 235、54 byte) を 5 秒ごとに 1 回**送るだけになる。コマンドへの応答 (COMMAND_ACK など) や、要求されたデータは、普段どおり返す。受信のほうは普段どおりに処理されるので、モード変更、ARM、ミッション開始などの指示はそのまま通る。

HIGH_LATENCY2 には、次の情報が入っている。

- 位置 (緯度・経度・高度)、方位、対地速度、スロットル
- モード (custom_mode)、ARM 状態 (base_mode)
- 電池残量 (%)、現在のウェイポイント番号、目標までの距離・方位
- 異常フラグ (GPS、コンパス、電池、EKF、ジオフェンス、RC など)

### 4.1 有効にする方法

HL リンクは**起動した直後は送信が無効**になっている (`GCS::high_latency_link_enabled`)。`MAV_CMD_CONTROL_HIGH_LATENCY` (param1=1) を受け取って、はじめて送信を始める。有効にする方法は次の 3 つ。

- **QGroundControl**: Comm Links でシリアルリンクを作るときに「High Latency」にチェックを入れて接続する。
- **Mission Planner**: Actions → Do Action で `CONTROL_HIGH_LATENCY` を送る。HL2 の表示には、**beta 版が必要という報告がある** (2024 年の ArduPilot フォーラム)。
- **機体側で自動で有効にする** (おすすめ): 再起動のたびに GCS から有効にし直さなくて済む。Lua スクリプトで次のように書く。

```lua
-- APM/scripts/hl_enable.lua  (SCR_ENABLE=1 が必要)
local HL2_MSG_ID = 235
local CHAN = 1          -- E220 をつないだ MAVLink チャンネル (TELEM1 なら通常 1)
local INTERVAL_US = 2000000  -- HIGH_LATENCY2 の送信間隔 (2 秒)。既定の 5 秒でよければ、この行と下の set_message_interval は消す

function update()
  gcs:enable_high_latency_connections(true)
  gcs:set_message_interval(CHAN, HL2_MSG_ID, INTERVAL_US)
  return  -- 一度だけ実行する
end

return update, 5000  -- 起動から 5 秒後に 1 回実行する
```

- `gcs:enable_high_latency_connections` と `gcs:set_message_interval` は、Lua のバインディングにある (`libraries/AP_Scripting/generator/description/bindings.desc`)。
- 有効・無効の切り替えは、**機体にあるすべての HL リンク**に効く。
- Pixhawk1 は RAM が少ない。スクリプトが動かないときは、起動時のメッセージで、メモリ不足のエラーが出ていないか確認する。

### 4.2 注意点

- HL リンクでは HEARTBEAT を送らない。GCS 側も、HL リンクでは HEARTBEAT を送らないことがある。**GCS フェイルセーフ (`FS_GCS_ENABLE`) が誤って発動しないか、必ず確認する。** 心配なら、HL 運用中は無効にしておく。
- GCS はパラメータを取得しない (Mission Planner beta で「パラメータが無いのは意図した動作」とされている)。設定は別のリンクで行う。
- USB や近距離用の別リンクを通常の MAVLink にしておき、E220 だけを HL にする、という使い分けが ArduPilot の公式ドキュメントで想定されている構成。
- 下りの量が非常に少ないので、**SF9 / BW125 (感度 -129dBm、最も遠くまで届く設定、REG0 = `0x70`)** も現実的に使える。ただし、200byte を送るのに約 1.4 秒かかるので、コマンドの応答は遅くなる。

## 5. 指示の出し方

| やりたいこと | 方法 (MAVLink) | 量の目安 |
|---|---|---|
| 一時停止 / 停止 | HOLD モードに変える (SET_MODE、または MAV_CMD_DO_SET_MODE) | 1 コマンド + ACK |
| 帰還 | RTL / SmartRTL モードに変える | 同上 |
| ミッションの開始・再開 | AUTO モードに変える。途中から始めるなら MAV_CMD_DO_SET_MISSION_CURRENT | 同上 |
| 目標地点の指示 | GUIDED モードにして、目標地点を送る (GCS の「Fly/Drive to here」) | 1〜2 コマンド |
| ARM / DISARM | MAV_CMD_COMPONENT_ARM_DISARM | 1 コマンド + ACK |
| ミッションの書き換え | **できるだけ事前に USB で入れておく。** リンク経由の場合、1 地点あたり MISSION_ITEM_INT (50 byte) と要求の往復がかかる。数十地点で十数秒以上を見込む | 多い |

- 無線レベルの ACK (送達確認) は無い。コマンドが届いたかは、**MAVLink の COMMAND_ACK と、そのあとの HEARTBEAT (モードの変化) で確認する**。GCS は ACK が来ないと再送するので、下りに余裕がないと再送が重なって悪化する。予算を守ることが、指示を確実に届けることにつながる。
- RC オーバーライド (RC_CHANNELS_OVERRIDE) やジョイスティックでの手動操縦は、高い頻度でデータを送り続ける必要があるので、このリンクには向かない。**手動操縦は RC の送受信機で行う。**

## 6. フェイルセーフの考え方

- メーカーの資料によると、パケット到達率は 70〜99%。「数秒に一度途切れる」ことを前提にする。
- Rover の GCS フェイルセーフは、`FS_GCS_ENABLE` と `FS_TIMEOUT` (既定値 1.5 秒) で決まる。`FS_TIMEOUT` は、スロットル (RC) フェイルセーフと**共通の値**なので、伸ばすと RC フェイルセーフも遅くなる。Copter は `FS_GCS_TIMEOUT` (既定値 5 秒) で、GCS 用だけ別に設定できる。
- 監視用のリンクが途切れても機体の安全が保てるように、ミッション、ジオフェンス、電池のフェイルセーフ、RC のフェイルセーフは機体側で完結させておく。そのうえで、GCS フェイルセーフをどう使うか決める。

## 7. 確認手順 (運用前に一度やる)

1. **机上で、E220 経由で GCS を接続する。** Mission Planner の MAVLink Inspector (Ctrl+F → MAVLink Inspector) で、届いているメッセージの種類・頻度・帯域を確認する。合計が予算 (構成 A で 200 byte/s 以下) に入っているか確認する。設定がおかしくて E220 では接続できない場合は、USB でつないでパラメータとメッセージ間隔ファイルを見直す。
2. **リンクの品質を見る。** Mission Planner の「linkqualitygcs」(Status タブ)、または QGC の MAVLink Status で、パケットロス率を確認する。
3. **コマンドの往復時間を測る。** HOLD ↔ AUTO の切り替えを 10 回ほど行い、ACK までの時間とモードが変わるまでの時間を記録する。
4. **距離を延ばしながら 1〜3 を繰り返す。** ロスが増えたら SF を 1 段上げる (遠くまで届くが、遅くなる)。
5. **フェイルセーフを試す。** GCS 側のアンテナを外し、意図したとおりに動くか (動かないか) を確認する。

## 参考

- ArduPilot ソース (master 2026-10 / Rover-4.6.0)
  - `libraries/GCS_MAVLink/GCS_MAVLink_Parameters.cpp`: ストリームの中身と既定のレート
  - `libraries/GCS_MAVLink/GCS_Common.cpp`: メッセージ間隔ファイル、バケット、HIGH_LATENCY2
  - `libraries/GCS_MAVLink/GCS_MAVLink.cpp`: HL リンクが無効なときの送信停止、txspace の確認
  - `libraries/AP_Scripting/generator/description/bindings.desc`: Lua のバインディング
- [ArduPilot: MAVLink High Latency](https://ardupilot.org/rover/docs/common-MAVLink-high-latency.html)
- [MAVLink: High Latency Protocol](https://mavlink.io/en/services/high_latency.html)
- [ArduPilot Discourse: Mission Planner で HL2 に接続できない (2024)](https://discuss.ardupilot.org/t/ac4-5-4-impossible-to-connect-hl2-serial-with-mp/120417)
- [E220-900T22S/L(JP) データシート firmware ver.2.0 (PDF)](https://dragon-torch.tech/wp-content/uploads/2024/09/DS240912JA_E220-900T22Xv2_Rev.1.0.1.pdf)
