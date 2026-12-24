# Sharp MZ-2500 (SuperMZ) Emulator for ESP32

[ [English](#english) | [日本語](#日本語) ]

---

<a id="english"></a>
# English

An emulator for the Sharp MZ-2500 (SuperMZ) using ESP32 and the **FabGL** library: VGA output (640x400, 16 colours, 55.5 Hz as with the real machine's 24 kHz monitor), PS/2 keyboard and mouse, D88 disk images, YM2203 sound and a serial-connected joystick.
Technical notes (what is emulated, display, speed, developer options) are in `TECHNICAL.md`.

> ⚠️ **Notice Regarding Development**
>
> Most of the main source code is built and modified based on AI-generated code. Therefore, the developer does not completely grasp all internal logic and cannot answer detailed questions regarding source code specifications. Thank you for your understanding.

## 🤝 Credits & Acknowledgments

- **Graphics/Audio Engine**: Uses [FabGL](https://github.com/fdivitto/FabGL) by Fabrizio Di Vittorio.
- **Z80 CPU Core**: z80core, written for this collection (MIT License, Copyright Kure Ichiro; `z80core.c` / `z80core.h`).
- **Video, FDC, I/O and the rest**: newly written for this project. The hardware behaviour follows **Common Source Project** (EmuZ-2500, TAKEDA, toshiya) and **MAME** (mz2500.cpp). The YM2203 FM part is shared with the PC-8801 emulator.

### 📜 Core Licenses
The Z80 core (z80core) is under the **MIT License**; FabGL follows its own license.

## 🛠️ Build Settings

- **Board Manager**: ESP32 by Espressif Systems (**v2.0.5 Recommended**). **Board**: `ESP32 Dev Module` (TTGO VGA32). **Partition Scheme**: the default is fine.
- **Library**: FabGL v1.0.9, **with one file replaced** (required; otherwise the link fails with "iram0_0_seg overflowed"): copy `fabgl_patch/displaycontroller.cpp` over `FabGL/src/displaycontroller.cpp`. Other FabGL sketches keep working.
- **PSRAM** (ON = `"Enabled"`, OFF = `"Disabled"`): With PSRAM ON, a software workaround for the chip errata is built in, and the speed drops by about 20%. With PSRAM OFF, the sketch enables PSRAM by itself without the workaround; this needs an ESP32 of chip revision 3 or later, so on other revisions a PSRAM OFF build does not start. This project uses frame skipping to keep the feel close to the real machine, but with PSRAM ON it can still slow down. Turning PSRAM OFF brings it closer to 55 FPS.
- **SD card pins**: choose MISO / MOSI with the boot menu item `SD` (MISO 2 / MOSI 12 = TTGO VGA32 and similar boards, MISO 35 / MOSI 12 = ORANGE ESPer and similar, MISO 35 / MOSI 2 = Switch Science FabGL board and similar; SCLK 14 and CS 13 on all). The choice is kept in the ESP32 (NVS, shared by all machines) and used from the next reset. If the SD card cannot be read, a pin selection screen appears (keyboard: Left/Right, Enter = save and restart). Until pins are chosen, the pins near the top of the `.ino` are used (TTGO VGA32). On the FabGL board, add jumpers 16 → 35 and 17 → 2.
- **VGA refresh** (`MZ_VGA_HZ`): 55 (default) / 56 / 57 / 60, only for a monitor that does not accept 55.5 Hz (the software then runs faster by the same ratio).
- **EmuLauncher** (optional): a ready-built EmuLauncher and the `.BIN` files of all machines are provided as assets on the [Releases](https://github.com/KureIchiro/ESP32-FabGL-EmuLauncher/releases) page, so it can be flashed without building (see the EmuLauncher README). To build it yourself, copy `emu_switch.h` and `partitions.csv` from the `EmuLauncher` folder into this sketch folder (see `EmuLauncher/README.md`).

## 📂 SD Card

```text
/MZ25/IPL.ROM          IPL ROM 32KB (required)
/MZ25/KANJI.ROM        kanji ROM 256KB (for kanji)
/MZ25/DICT.ROM         dictionary ROM 256KB (optional)
/MZ25/PHONE.ROM        32KB ROM at pages 3Ch-3Fh (optional; FILE.ROM is also accepted)
/MZ25/<folders>/*.D88  disk images
```

## 🚀 Boot Menu

| Item | Description |
| :--- | :--- |
| FD1 / FD2 | D88 for each drive (and which disk of a multi-disk file) |
| JoyToKey | ON: the 1P controller presses keypad 8/2/4/6 (diagonals = two keys at once) and the Joy B1-B3 keys (joystick port 1 is then empty) |
| Joy B1-B3 | Keys pressed by buttons 1-3 with JoyToKey (Enter, then the key). Default SPACE / RETURN / ESC |
| SD | SD card pins: MISO / MOSI (Left/Right or Enter changes it; kept in the ESP32 and used from the next reset) |
| Next | Machine to start next (EmuLauncher only): Left/Right = choose, Enter = decide (written to the SD card, shown as "(NEXT AFTER RESET)") |
| Run | Start |

The 1P controller also works in the menus (Up/Down, Left/Right = page, button 1 = Enter, button 2 = ESC).

## 🕹️ Controls

- **`[F12]`**: Pause / Resume. **`[Shift] + [F12]`**: Reset (back to the boot menu).
- **While paused `[F10]` / `[F11]`**: change the disk in FD1 / FD2 (`<NONE>` ejects). **`[Shift] + [F10]` / `[Shift] + [F11]`**: write FD1 / FD2 back to the SD card.
- When not paused, F1-F10 are the MZ-2500 function keys and F11 is HELP.
- **Joystick**: the converter of the MSX / Mark III / PC-8801 / X1 emulators (serial `IO39`), ports 1 and 2. **Mouse**: a PS/2 mouse on the mouse port.
- **PC controllers**: controllers connected to a PC (USB / Bluetooth) also work. PadToSerial, the PC app of this collection, sends them in the same format from the TX of a 3.3 V USB-serial adapter to `IO39` (mode: 2 players, 3 buttons).
- **Bluetooth controllers without a PC**: write PadToSerialESP32, also part of this collection, to a separate ESP32 board and connect its GPIO25 to `IO39` and GND to GND (mode: 2 players, 3 buttons).

Keys that differ from their keytop (Japanese 106 keyboard):

| PC keyboard | MZ-2500 |
| :--- | :--- |
| End / PrintScreen / Home / Insert | BREAK / COPY / CLR / INST |
| BackSpace, Delete | DEL |
| Alt | GRPH |
| CapsLock / Katakana/Hiragana | LOCK / KANA (the LEDs toggle on each press) |
| Muhenkan / Henkan / Hankaku/Zenkaku | KJ1 / KJ2 / ARGO (logo) key |
| Ro (`\`) | `_` |
| F11 | HELP |

## Limitations

- No MZ-80B / MZ-2000 modes, cassette tape, RS-232C, printer or 2HD disks. The 4096-colour palette is rounded to the 64 colours of the TTGO VGA32; the 256-colour modes are shown with a dither.

## Disclaimer

IN NO EVENT SHALL FABRIZIO DI VITTORIO OR THE DEVELOPER BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL, OR CONSEQUENTIAL DAMAGES ARISING IN ANY WAY OUT OF THE USE OF THIS SOFTWARE. USE AT YOUR OWN RISK.

---

<a id="日本語"></a>
# 日本語

ESP32 と **FabGL** ライブラリを使った シャープ MZ-2500（SuperMZ）のエミュレータです。VGA 出力（640×400・16 色・55.5Hz。高解像度モニタをつないだ実機と同じ）、PS/2 キーボード・マウス、D88 ディスクイメージ、YM2203 の音、シリアル接続のジョイスティックに対応しています。
技術的な説明（再現しているもの、画面、速さの工夫、開発する人向けの設定）は `TECHNICAL.md` にあります。

> ⚠️ **開発に関するご注意**
>
> メインソースコードの大部分は AI 生成コードをベースに構築・改変しているため、開発者もすべてのロジックを完全に把握しているわけではありません。そのため、ソースコードの詳細な仕様や内部ロジックに関する質問にはお答えできかねます。あらかじめご了承ください。

## 🤝 クレジットと謝辞

- **グラフィック/オーディオエンジン**: Fabrizio Di Vittorio 氏による [FabGL](https://github.com/fdivitto/FabGL) を使用。
- **Z80 CPU コア**: このシリーズのために書いた z80core（MIT ライセンス、Copyright Kure Ichiro。`z80core.c`・`z80core.h`）。
- **画面・FDC・I/O など**: 本プロジェクトで新規に作成。実機の動作は **Common Source Project**（EmuZ-2500。TAKEDA, toshiya 氏）と **MAME**（mz2500.cpp）に合わせています。YM2203 の FM の部分は PC-8801 版と共通です。

### 📜 各コアのライセンスについて
Z80 コア（z80core）は **MIT ライセンス**、FabGL はそのライセンスに従います。

## 🛠️ ビルド設定

- **ボードマネージャ**: ESP32 by Espressif Systems（**v2.0.5 推奨**）。**ボード**: `ESP32 Dev Module`（TTGO VGA32）。**Partition Scheme**: 既定のままでかまいません。
- **ライブラリ**: FabGL v1.0.9。**ファイルを 1 つ差し替えてください**（必須。そのままではリンクで「iram0_0_seg overflowed」になります）: `FabGL/src/displaycontroller.cpp` を `fabgl_patch/displaycontroller.cpp` で上書きします。ほかの FabGL のスケッチもそのまま動きます。
- **PSRAM**（ON = `"Enabled"`、OFF = `"Disabled"`）: PSRAMをONにするとソフトでのエラッタ対策が入り、20%程度速度が低下します。PSRAMをOFFにするとソフトでPSRAMを有効にし、エラッタ対策は入りません。但し、ESP32のリビジョンが3以降でないと不具合が発生するため、それ以外のリビジョンでは起動しなくしてあります。本プロジェクトではフレームスキップで実機に近い操作感を実現していますが、PSRAMがONの時は処理落ちすることがあります。PSRAMをOFFにすることでより55FPSに近くなります。
- **SD カードのピン**: 起動メニューの「SD」で MISO / MOSI のピン番号を選びます（MISO 2・MOSI 12 = TTGO VGA32 など、MISO 35・MOSI 12 = ORANGE ESPer など、MISO 35・MOSI 2 = スイッチサイエンスの FabGL 開発ボードなど。SCLK 14・CS 13 は共通）。ESP32 の中（NVS。全機種共通）に保存し、次のリセットから使います。SD カードが読めないときはピンを選ぶ画面が出ます（キーボードの ←→、Enter = 保存して再起動）。選ぶまでは `.ino` の先頭近くのピン（TTGO VGA32）を使います。FabGL 開発ボードでは 16 → 35、17 → 2 にジャンパしてください。
- **VGA の周波数**（`MZ_VGA_HZ`）: 55（既定）/ 56 / 57 / 60。55.5Hz が映らないモニタのときだけ大きくしてください（そのぶんソフトも速くなります）。
- **EmuLauncher**（使うときだけ）: EmuLauncher は[リリース](https://github.com/KureIchiro/ESP32-FabGL-EmuLauncher/releases)にビルド済みのものと全機種分の `.BIN`（アセット）を用意しているので、ビルドしなくても書き込めます（手順は EmuLauncher の README）。自分でビルドするときは、`EmuLauncher` のフォルダの `emu_switch.h` と `partitions.csv` を、このスケッチのフォルダにコピーします（`EmuLauncher/README.md`）。

## 📂 SD カード

```text
/MZ25/IPL.ROM          IPL ROM 32KB（必須）
/MZ25/KANJI.ROM        漢字 ROM 256KB（漢字に必要）
/MZ25/DICT.ROM         辞書 ROM 256KB（無くてもよい）
/MZ25/PHONE.ROM        ページ 3Ch〜3Fh の 32KB の ROM（無くてもよい。FILE.ROM でもよい）
/MZ25/<フォルダ>/*.D88 ディスクイメージ
```

## 🚀 起動メニュー

| 項目 | 内容 |
| :--- | :--- |
| FD1 / FD2 | 各ドライブの D88（複数枚入ったファイルは何枚目か） |
| JoyToKey | ON: 1P のコントローラでテンキー 8・2・4・6（斜めは 2 つ同時押し）と Joy B1〜B3 のキーを押す（ジョイスティック端子 1 は空になる） |
| Joy B1〜B3 | JoyToKey のときボタン 1〜3 で押すキー（Enter のあとキーを押す）。既定は SPACE / RETURN / ESC |
| SD | SD カードのピン: MISO / MOSI（←→ か Enter で変える。ESP32 に保存して次のリセットから使う） |
| Next | 次に起動する機種（EmuLauncher を使うときだけ）: ←→ で選び、Enter で決める（このとき SD カードに書き、「(NEXT AFTER RESET)」と出る） |
| Run | 起動 |

メニューは 1P のコントローラでも操作できます（↑↓、←→ = 1画面送り、ボタン 1 = Enter、ボタン 2 = ESC）。

## 🕹️ 操作方法

- **`[F12]`**: 一時停止 / 再開。**`[Shift] + [F12]`**: リセット（起動メニューへ）。
- **一時停止中に `[F10]` / `[F11]`**: FD1 / FD2 のディスクを入れ替え（`<NONE>` で取り出し）。**`[Shift] + [F10]` / `[Shift] + [F11]`**: FD1 / FD2 を SD へ書き戻し。
- 一時停止していないときは、F1〜F10 が MZ-2500 のファンクションキー、F11 が HELP です。
- **ジョイスティック**: MSX・マーク III・PC-8801・X1 版と同じ変換器（シリアル `IO39`）、ポート 1・2。**マウス**: ボードのマウス端子の PS/2 マウス。
- **PC のコントローラ**: PC につないだコントローラ（USB・Bluetooth）も使えます。このシリーズの PC 用アプリ PadToSerial が、3.3V の USB シリアル変換の TX から `IO39` に同じ形式で送ります（送り方は「2 人・3 ボタン」）。
- **PC なしの Bluetooth コントローラ**: このシリーズの PadToSerialESP32 を別の ESP32 ボードに書き込み、その GPIO25 を `IO39` に、GND を GND につなぐと使えます（送り方は「2人3ボタン」）。

印字と機能が違うキー（日本語 106 キーボード）:

| PC のキーボード | MZ-2500 |
| :--- | :--- |
| End / PrintScreen / Home / Insert | BREAK / COPY / CLR / INST |
| BackSpace・Delete | DEL |
| Alt | GRPH |
| CapsLock / カタカナひらがな | LOCK / カナ（ランプは押すたびに切り替わる） |
| 無変換 / 変換 / 半角/全角 | KJ1 / KJ2 / アルゴ（ロゴ）キー |
| ろ（`\`） | `_` |
| F11 | HELP |

## できないこと

- MZ-80B / MZ-2000 モード、カセットテープ、RS-232C、プリンタ、2HD のディスクはありません。4096 色のパレットは TTGO VGA32 の 64 色に丸め、256 色のモードはディザで表示します。

## 免責事項

本ソフトウェアの使用によって生じたいかなる損害についても、FABRIZIO DI VITTORIO 氏および開発者は一切の責任を負いません。自己責任でご利用ください。
