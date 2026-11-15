# E220-900T22S(JP) を Pixhawk1 + Rover で実際につないだ記録

[E220-900T22S(JP) を ArduPilot のテレメトリーとして使う](E220-900T22S-JP-Telemetry) の設定を、実機 (芝刈り機) で試したときの記録。うまくいった設定、つまずいたところ、切り分けの方法をまとめる。

- 試した日: 2026-11-15
- FC: Pixhawk1 (STM32F427、fmuv3)、**ArduRover 4.6.3**
- 無線: E220-900T22S(JP) **無印版 (firmware ver.1.0、VERSION レジスタ = `0x10`)** × 2
- FC 側: TELEM2 (SERIAL2)。地上局側: USB-UART 変換器 (FTDI FT230X)
- 設定作業用に、別系統の Wi-Fi ブリッジ (TELEM1 = SERIAL1、921600bps、UDP 14550) も使った

## 1. 結果の要点

- 下り (FC → 地上局) は、机の上で**到達率 99〜100%** になった。10 秒あたり約 300 パケット (約 30 パケット/秒) 届いた。
- **上り (地上局 → FC) は不安定なまま。** パラメータ要求が 1 回目で通るのは 2〜4 割だった。原因は特定できていない (4.4 を参照)。そのため Mission Planner のパラメータ取得が終わらない。
- 持ち歩いての距離試験では、出発から約 1 分で到達率が下がり始め、約 3 分で断続的に途切れた (最長 32.6 秒受信なし)。**GPS が測位できていなかったので、距離は分からない** (6 を参照)。

## 2. 使った設定

### E220 のレジスタ (2 台とも同じ)

```
書き込み: C0 00 06 00 02 C1 01 06 05
読み出し: C1 00 09 → C1 00 09 00 02 C1 01 06 05 00 00 10
```

| アドレス | 値 | 意味 |
|---|---|---|
| ADDH / ADDL | `00 02` | アドレス 0x0002。トランスペアレント送信なので 2 台で同じにする |
| REG0 | `C1` | UART **57600bps** (`110`) + **SF5 / BW250kHz** (`00001`、約 31.25kbps) |
| REG1 | `01` | ペイロード長 200byte、環境ノイズ RSSI 無効、送信出力 13dBm |
| REG2 | `06` | CH6。BW250kHz では **921.9MHz** (送信ごとに 50ms 休止するチャンネル帯) |
| REG3 | `05` | RSSI バイト無効、**トランスペアレント送信 (bit6=0)**、低電圧動作有効、WOR 3000ms (mode 0 では使わない) |

元の記事は UART 9600bps と BW500 をすすめている。今回は UART 57600bps と BW250 にした。ストリームを 1Hz 程度に絞れば、57600bps でもバッファはあふれなかった。

### ArduPilot (SERIAL2 = TELEM2 の場合)

| パラメータ | 値 |
|---|---|
| `SERIAL2_PROTOCOL` | 2 (MAVLink2) |
| `SERIAL2_BAUD` | 57 (57600bps) |
| `SERIAL2_OPTIONS` | 0 |
| `BRD_SER2_RTSCTS` | 0 |
| `SR2_EXT_STAT` / `SR2_POSITION` / `SR2_EXTRA1` / `SR2_EXTRA2` | 1 |
| `SR2_RAW_SENS` / `SR2_RC_CHAN` / `SR2_RAW_CTRL` / `SR2_EXTRA3` / `SR2_ADSB` | 0 |

この設定で、FC は 1 秒あたり約 10 パケット (約 320 byte) を送る。そのとき地上局側では、**200byte のパケットと 100byte 前後のパケットが 1 秒ごとに届いた**。

## 3. つまずいたところ

### 3.1 REG1 が `0x00` (送信出力 "Not available") になっていた

手元の 2 台は、どちらも REG1 が `0x00` だった。送信出力のビット (下位 2bit、ver.2.0 では下位 4bit) が `00` のときは「Not available」で、13dBm ではない。読み出して `00` なら `01` (13dBm) に書き直す。

### 3.2 Pixhawk1 の「USART2」は SERIAL2 ではない

ArduPilot の `SERIALn` の番号と、MCU の USART の番号は一致しない。Pixhawk1 (fmuv3) では次のとおり。

| ArduPilot | MCU | 基板の表記 |
|---|---|---|
| SERIAL0 | USB | USB |
| SERIAL1 | USART2 | TELEM1 |
| SERIAL2 | USART3 | TELEM2 |
| SERIAL3 | UART4 | GPS |
| SERIAL4 | UART8 | SERIAL4/5 |
| SERIAL5 | UART7 | SERIAL4/5 (デバッグ) |

パラメータを変えるときは、基板の表記 (TELEM1/TELEM2) で考える。

### 3.3 Pixhawk1 (F4) では TX/RX をソフトで入れ替えられない

`SERIALn_OPTIONS` の bit3 (Swap) は、STM32 F7/H7 のボードでしか効かない。Pixhawk1 で TX と RX を逆につないだら、配線を直すしかない。

### 3.4 `SRn_*` の変更は再起動するまで効かない

ArduRover 4.6.3 で `SR2_RAW_SENS` を 0 にしても、再起動するまで RAW_IMU が流れ続けた。ストリームレートは起動時にメッセージ間隔へ変換されるためと思われる。変更したら再起動する。

### 3.5 REQUEST_DATA_STREAM を送ると、そのチャンネルの `SRn_*` が書き換わって保存される

スクリプトから `REQUEST_DATA_STREAM` (rate 0) を送ったら、そのリンク (Wi-Fi = SR1) の `SR1_*` が PARAMS 以外すべて 0 で保存された。Mission Planner も接続のたびにこれを送るので、E220 のリンクに Mission Planner をつなぐと `SR2_*` が Mission Planner の Telemetry Rates の値に変わる。今回も、Mission Planner を一度つないだあとは約 30 パケット/秒に増えていた。元の記事にある Ignore Streamrate (`SERIALn_OPTIONS` の bit12) を使うとよい。

### 3.6 `SR2_PARAMS` が 1 だと、パラメータ取得が終わらない

`SR2_PARAMS = 1` になっていた (SR0/SR1 は 10)。上りが不安定なこともあり、Mission Planner の GetParam で止まった。表示だけなら、パラメータ取得のダイアログで Cancel を押せばテレメトリーは見られる。

## 4. 症状と切り分け

### 4.1 AUX ピンの読み方

AUX は、送信バッファにデータがある間、受信データを UART に出している間、起動直後のセルフチェックの間は LOW になる。

- **テスターで測ってほぼ 0V**: 送信が絶え間なく続いているか、RXD に何かが入り続けている。テレメトリーを流している間は、正常でも LOW の時間が長いので、テスターでは 0V 近くに見える。
- **RXD を外すと 3.3V に戻る**: モジュールは正常。FC 側の線を疑う。
- 確認には、RXD ピンの電圧も測る。**UART が送っていないときは 3.3V (High) が正常。** 0V なら線が違うピンにつながっているか、GND とショートしている。
- `SERIALn_PROTOCOL = -1` にすると ArduPilot はその UART を初期化しないので、TX が High に保たれない。この状態で AUX を見ても切り分けにならない。

### 4.2 200byte のパケットが約 3.7 秒に 1 個しか届かない

受信側でバイトが届く時刻を記録すると、何が起きているか分かりやすい。

```python
import serial, time
s = serial.Serial('/dev/ttyUSB0', 57600, timeout=0.01); s.reset_input_buffer()
t0 = time.time(); cur = None; bursts = []
while time.time() - t0 < 12:
    b = s.read(256); now = time.time() - t0
    if not b: continue
    if cur and now - cur[1] < 0.02: cur[1] = now; cur[2] += len(b)
    else:
        if cur: bursts.append(cur)
        cur = [now, now, len(b)]
bursts.append(cur)
for st, en, n in bursts: print(f"t={st:.2f}s {n}byte")
```

今回は、200byte のかたまりが 3.7 秒ごとに 1 個だけ届き、MAVLink の欠落が 90% を超えた。SF5/BW250 なら 200byte は 0.1 秒で送れるので、無線の速度のせいではない。

- WOR 送信モード (M0 = High、M1 = Low) だと、パケットごとに WOR サイクル分のプリアンブルを付けるので、同じような症状になる。まず M0/M1 が両方 GND か確認する。
- 今回の原因は **FC の TX から E220 の RXD への線の接続不良**だった。つなぎ直したら、到達率は 100% になった。

### 4.3 データが全く届かない

1. モジュールを mode 3 にして、9600bps で `C1 00 09` を送る。応答が無ければ、USB-UART 変換器とモジュールの間の配線か電源を疑う。
2. 応答があれば、2 台のレジスタを読み比べる。アドレス、チャンネル、REG0 の下位 5bit が一致しているか。
3. mode 0 に戻したら、受信側で上の 4.2 のスクリプトを動かす。何も届かなければ、送信側の M0/M1、AUX、RXD を確認する。

### 4.4 上り (地上局 → FC) だけ届きにくい (未解決)

- 下りが 100% 届いているときでも、パラメータを 1 件ずつ要求すると、1 回目で応答が返るのは 2〜4 割だった。
- `SR2_*` をすべて 0 にして HEARTBEAT だけにしても、改善しなかった。そのため、半二重の衝突 (FC 側が送信中で受信できない) だけが原因ではなさそうだ。
- 地上局側のモジュールは、mode 3 のコマンドに一度も応答しなかった。そのため、**USB-UART 変換器の TX から E220 の RXD への線**を疑っている。まだ確認していない。
- `SERIAL_CONTROL` やルーティングで上りの到達率を測る方法は、まだ確立していない。

## 5. ログの取り方と数え方

- pymavlink で受信したメッセージを、8 byte のタイムスタンプ (μs、ビッグエンディアン) と `get_msgbuf()` の組で書くと、Mission Planner で再生できる tlog になる。
- 欠落はシーケンス番号の飛びで数えるが、**送信元 (sysid, compid) ごとに数える**。
- **数個前の番号が後から届くことがある。** `(今の番号 - 前の番号 - 1) % 256` が 200 以上なら、順番の入れ替わりとして扱い、欠落に数えない。これを数えると、1 回で約 250 個の偽の欠落になる。
- 壊れたバイト列から、sysid 0 の偽のメッセージができることがある。集計から外す。
- 電波が完全に切れている間は番号を観測できない。そのため、受信が 0 の時間帯は欠落も 0 になる。「最長の無受信時間」もあわせて見る。

## 6. GPS (Unicore UM982) が測位しないときの切り分け

距離試験の間ずっと、GPS の衛星数は 0 だった。`GPS1_TYPE = 25` (Unicore Moving Baseline NMEA) の UM982 がつながっていた。

ArduPilot の `SERIAL_CONTROL` (デバイス `SERIAL_CONTROL_DEV_GPS1`) を使うと、MAVLink 経由で GPS の生の出力を読めるし、コマンドも送れる。分解しなくても状態が分かる。

```python
from pymavlink import mavutil
import time
m = mavutil.mavlink_connection('udpin:0.0.0.0:14550', source_system=254); m.wait_heartbeat()
D = mavutil.mavlink.SERIAL_CONTROL_DEV_GPS1
F = (mavutil.mavlink.SERIAL_CONTROL_FLAG_RESPOND | mavutil.mavlink.SERIAL_CONTROL_FLAG_EXCLUSIVE
     | mavutil.mavlink.SERIAL_CONTROL_FLAG_BLOCKING)
def send(txt):
    b = list(txt.encode()); m.mav.serial_control_send(D, F, 100, 0, len(b), b + [0] * (70 - len(b)))
def read(sec):
    buf = b''; t = time.time()
    while time.time() - t < sec:
        m.mav.serial_control_send(D, F, 100, 0, 0, [0] * 70)
        x = m.recv_match(type='SERIAL_CONTROL', blocking=True, timeout=0.5)
        if x and x.count: buf += bytes(x.data[:x.count])
    return buf
print(read(5).decode('ascii', 'replace'))   # NMEA / Unicore ログ
send('VERSIONA\r\n'); print(read(3).decode('ascii', 'replace'))
m.mav.serial_control_send(D, 0, 0, 0, 0, [0] * 70)   # EXCLUSIVE を解除して ArduPilot に返す
```

- EXCLUSIVE を付けている間は、ArduPilot の GPS ドライバーが止まる。最後に必ず解除する。
- `VERSIONA`、`CONFIG`、`MASK` (引数なし) は読み出すだけのコマンドで、設定は変わらない。

今回分かったこと:

- `#VERSIONA` の応答は `UM982`、`R4.10Build11826`。`CONFIG ANTENNA POWERON` (アンテナへの給電あり)、`CONFIG HEADING LENGTH 40.00` (アンテナの間隔は 40cm)。
- `$GPGSV,1,1,00`、`$GNGGA,...,0,00,9999.0`、`#UNIHEADINGA ... INSUFFICIENT_OBS`。捕捉している衛星は 0 個。
- 受信機と FC の通信や ArduPilot の設定は正常で、ArduPilot も GPS を「正常」と判断していた (SYS_STATUS の GPS ビット)。**衛星数 0 なのはアンテナ側の問題**と考えている。位置を計算する ANT1 の接続、ケーブル、アンテナへの給電電圧を確認する予定。
- `GPS_RAW_INT` の `fix_type = 1` (NO_FIX) は「GPS はつながっているが測位していない」という意味。つながっていなければ 0 (NO_GPS) になる。

## 参考

- [E220-900T22S(JP) データシート (無印版 / ver.1.0・1.2, Rev.2.1.1, PDF)](https://dragon-torch.tech/wp-content/uploads/2024/09/DS240911JA_E220-900T22Sv1_Rev2.1.1.pdf): レジスタ表 (表 8〜12)、AUX の動作 (6.9 節)
- [E220-900T22S/L(JP) データシート (ver.2.0, Rev.1.0.2, PDF)](https://akizukidenshi.com/goodsaffix/DS241012JA_E220-900T22Xv2_Rev.1.0.2.pdf)
- [MAVLink: SERIAL_CONTROL](https://mavlink.io/en/messages/common.html#SERIAL_CONTROL)
