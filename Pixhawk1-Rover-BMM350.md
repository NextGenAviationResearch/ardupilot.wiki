# Pixhawk1 + Rover で外付け BMM350 コンパスを使う

Pixhawk1 向けに ArduRover をビルド・書き込みし、外付け BMM350 (Bosch) コンパスを認識させるまでの手順と、つまずいた点のメモ。

BMM350 をボードに依存せずに使う方法は [BMM350 コンパスを ArduPilot で使う (汎用)](BMM350) を参照。

- 対象: Ubuntu 24.04 / ArduPilot master / ボード `Pixhawk1`
- BMM350 の I2C アドレス: 0x14〜0x17 (今回の個体は 0x14 = 10進で 20)

## 1. ビルド環境の構築

ARM 用クロスコンパイラ (`arm-none-eabi-gcc`) が無いと、configure が次のエラーで止まる。

```
Could not find the program ['arm-none-eabi-ar']
```

### 公式スクリプトで入れる (推奨)

```sh
cd ~/workspace/ardupilot
Tools/environment_install/install-prereqs-ubuntu.sh -y
. ~/.profile
```

このスクリプトがすること:

- apt でビルドに必要なパッケージを入れる
- Python の仮想環境 `~/venv-ardupilot` を作る
- `gcc-arm-none-eabi-10-2020-q4-major` を `/opt` に入れ、PATH を `~/.profile` に追加する
- **`modemmanager` と `brltty` をアンインストールする** (書き込み時にシリアルポートを奪うのを防ぐため)

### コンパイラだけ手動で入れる場合

```sh
cd /opt
sudo wget https://firmware.ardupilot.org/Tools/STM32-tools/gcc-arm-none-eabi-10-2020-q4-major-x86_64-linux.tar.bz2
sudo tar xjf gcc-arm-none-eabi-10-2020-q4-major-x86_64-linux.tar.bz2
sudo rm gcc-arm-none-eabi-10-2020-q4-major-x86_64-linux.tar.bz2
echo 'export PATH=/opt/gcc-arm-none-eabi-10-2020-q4-major/bin:$PATH' >> ~/.profile
. ~/.profile
arm-none-eabi-gcc --version   # 10.2.1 20201103 ならOK
```

Ubuntu の apt にある `gcc-arm-none-eabi` はバージョンが違い、ArduPilot ではサポートされていないので使わない。

## 2. ビルド

BMM350 ドライバ (`AP_COMPASS_BMM350_ENABLED`) は Pixhawk1 では**デフォルトで有効**なので、特別な指定は要らない。

```sh
./waf configure --board Pixhawk1
./waf rover
# 成果物: build/Pixhawk1/bin/ardurover.apj
```

明示的に有効にしたい場合は、次のどちらかを使う。

```sh
# 方法A: configure で define を渡す
./waf configure --board Pixhawk1 --define AP_COMPASS_BMM350_ENABLED=1

# 方法B: 追加の hwdef ファイルを使う
echo "define AP_COMPASS_BMM350_ENABLED 1" > ~/bmm350.hwdef
./waf configure --board Pixhawk1 --extra-hwdef ~/bmm350.hwdef
```

ドライバが組み込まれたかの確認:

```sh
arm-none-eabi-nm -C build/Pixhawk1/bin/ardurover | grep -i bmm350
```

フラッシュが実質 1MB しか使えない初期型 Pixhawk1 では `--board Pixhawk1-1M` を使う (この場合も BMM350 ドライバは入る)。

## 3. 書き込み

```sh
# ビルドして、そのまま書き込む
./waf rover --upload
./waf rover --upload --upload-port /dev/ttyACM0   # ポートを指定する場合

# ビルド済みの .apj を書き込む
python3 Tools/scripts/uploader.py --port /dev/ttyACM0 build/Pixhawk1/bin/ardurover.apj
```

GCS から書き込む場合 (先に GCS との接続を切っておく):

- Mission Planner: SETUP → Install Firmware → Load custom firmware
- QGroundControl: Vehicle Setup → Firmware → Advanced settings → Custom firmware file

| 症状 | 対処 |
|---|---|
| `Permission denied: /dev/ttyACM0` | `sudo usermod -aG dialout $USER` を実行してログインし直す |
| ポートが見つからない / すぐ切れる | `sudo apt remove modemmanager` |
| 「Waiting for bootloader」で止まる | USB を抜き差しする |
| 書き込みは成功したのに起動しない | `Pixhawk1-1M` でビルドし直す |

## 4. BMM350 が認識しないとき

ArduPilot は起動時に**一度だけ**、外付け I2C バスのアドレス 0x14〜0x17 を探し、チップ ID が 0x33 のものを BMM350 として登録する。

### 配線

- Pixhawk1 では、**GPS ポートのコネクタに I2C は通っていない**。SDA/SCL は側面の 4 ピン「I2C」ポートにつなぐ。
- SDA と SCL が逆になっていないか確認する。
- BMM350 が Pixhawk と同時に電源が入るようにする (後から電源を入れると見つからない)。

### パラメータで状態を見る

- `COMPASS_DEV_ID` / `COMPASS_DEV_ID2` / `COMPASS_DEV_ID3`: 実際に使われているコンパス
- `COMPASS_DEV_ID4`〜`COMPASS_DEV_ID8`: 検出はされたが、枠が足りなくて使われていないコンパス

外付けバスにつながった BMM350 の DEV_ID:

| アドレス | DEV_ID |
|---|---|
| 0x14 (20) | 1512457 |
| 0x15 (21) | 1512713 |
| 0x16 (22) | 1512969 |
| 0x17 (23) | 1513225 |

ほかの値が何のセンサーかは `python3 Tools/scripts/decode_devid.py <値>` で調べられる。

### よくある原因

- **コンパスの枠があふれている**: Pixhawk1 は内蔵の HMC5883 と LSM303D で最初から 2 つの枠を使っている。コンパスは最大 3 つまでなので、GPS モジュールにほかのコンパスも載っているとあふれる。対処は次のどちらか。
  - `COMPASS_PRIO1_ID = 1512457` を設定する
  - `COMPASS_DISBLMSK = 3` にして内蔵コンパス 2 つを無効にする
- **ドライバが無効になっている**: `COMPASS_DISBLMSK` の bit21 (値 2097152) が立っていないか、`COMPASS_ENABLE = 1` になっているかを確認する。

## 5. 認識したあとの設定

1. BMM350 を優先順位の 1 番にする (Mission Planner: SETUP → Mandatory Hardware → Compass、またはパラメータで `COMPASS_PRIO1_ID` を設定)。
2. Onboard Mag Calibration で、機体を全方向にゆっくり回す。「Automatically learn offsets / orientation」を有効にしておくと、`COMPASS_ORIENT` も自動で決まる。
3. 再起動したら、機体を手で回し、マップ上の機首方向が実際の向きと合っているかを確認する。
4. モーターを回すと方位がずれる場合は、配置を見直すか、`COMPASS_MOTCT` でモーター電流による干渉の補正を検討する。
