# MCP ベースのチャットボット

（日本語 | [中文](README_zh.md) | [English](README.md)）

> **imcp.pro カスタムブランチ:** このブランチ (`nvs-key`) は [imcp.pro](https://imcp.pro) 向けにカスタマイズされたコードであり、以下の NVS provisioning 機能は XiaoZhi 公式ファームウェアの機能ではありません。

## はじめに

📖 シャオジーAIの公式ガイド：[English](https://docs.xiaozhi.me/en/) | [中文](https://docs.xiaozhi.me/zh/)

👉 [人間：AIにカメラを装着 vs AI：その場で飼い主が3日間髪を洗っていないことを発見【bilibili】](https://www.bilibili.com/video/BV1bpjgzKEhd/)

👉 [手作りでAIガールフレンドを作る、初心者入門チュートリアル【bilibili】](https://www.bilibili.com/video/BV1XnmFYLEJN/)

シャオジーAIチャットボットは音声インタラクションの入口として、Qwen / DeepSeekなどの大規模モデルのAI能力を活用し、MCPプロトコルを通じてマルチエンド制御を実現します。

<img src="docs/mcp-based-graph.jpg" alt="MCPであらゆるものを制御" width="320">

## imcp.pro NVS provisioning

このブランチは [imcp.pro](https://imcp.pro) プラットフォーム向けのカスタマイズです。imcp.pro のプロビジョニングツールがデバイスの Serial Number と Device Key を NVS パーティションへ直接書き込み、ファームウェアはアクティベーション時にその値を使用します。eFuse を焼く必要はありません。

機能は `CONFIG_XIAOZHI_PROVISION_NVS`（デフォルト: 無効）で制御します。

- NVS の `provision/sn` と `provision/key` が両方存在し、key が有効な 64 文字の 16 進文字列である場合、アクティベーションでは NVS の Serial Number を使用し、ソフトウェア HMAC-SHA256 で署名を計算します。
- どちらかが欠けている、または key が無効な場合は警告を出力し、従来の eFuse 経路へフォールバックします。
- このオプションが無効の場合、上流の eFuse 動作を維持します。
- ファームウェアは UART/USB 経由でプロビジョニングコマンドを待ち受けません。設定は起動前に NVS パーティションへ直接書き込みます。

設計メモは [docs/web_provisioning_design.md](docs/web_provisioning_design.md) を参照してください。

### 有効化とビルド

ESP-IDF v6.0.1 以降が必要です（`release/v6.1` を推奨）。`menuconfig` で有効にするか、`sdkconfig` に追加します。

```text
CONFIG_XIAOZHI_PROVISION_NVS=y
```

```bash
idf.py build
idf.py -p <PORT> app-flash
```

`app-flash` はアプリケーションパーティションだけを書き込むため、既存の NVS データは保持されます。通常の `idf.py flash` もデフォルトでは NVS パーティションを書き込みません。

### NVS パーティションへの書き込み

imcp.pro のプロビジョニングツールは以下の NVS エントリを書き込みます。

| ネームスペース | キー | 型 | 値 |
| --- | --- | --- | --- |
| `provision` | `sn` | string | デバイスの Serial Number |
| `provision` | `key` | string | Device Key、64 文字の 16 進文字列（32 バイト） |

NVS バイナリを自分で生成する場合、パーティションのオフセットとサイズはボードのパーティションテーブルに合わせる必要があります（例: `partitions/v2/16m.csv` では `0x9000` と `0x4000`）。上流ファームウェアは任意の `wifi/ota_url` キーにも対応しています。

```csv
key,type,encoding,value
provision,namespace,,
sn,data,string,SCDC-20241105-001
key,data,string,0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef
```

```bash
python3 $IDF_PATH/components/nvs_flash/nvs_partition_generator/nvs_partition_gen.py generate nvs.csv nvs.bin 0x4000
python3 -m esptool --chip <chip> --port <port> write_flash 0x9000 nvs.bin
```

### 他の XiaoZhi フォークへの移植

このブランチにはコーディングエージェント用の skill が含まれています：[`.opencode/skills/imcp-pro-nvs-provision/SKILL.md`](.opencode/skills/imcp-pro-nvs-provision/SKILL.md)。OpenCode などのコーディングエージェントが対象コードベースを分析し、コードの競合を明示的に処理しながら機能を適応するための手順を提供します。patch をそのまま適用するためのものではありません。

以下の prompt をコーディングエージェントに貼り付けてください（URL は skill が `imcp-pro/xiaozhi-esp32` にある前提です。メインブランチへマージ済みの場合は `nvs-key` を `main` に置き換えてください）。

```text
imcp.pro の XiaoZhi NVS provisioning skill をインストールして、このリポジトリに適用してください。
1. https://raw.githubusercontent.com/imcp-pro/xiaozhi-esp32/nvs-key/.opencode/skills/imcp-pro-nvs-provision/SKILL.md を ~/.config/opencode/skills/imcp-pro-nvs-provision/SKILL.md にダウンロードしてください（ディレクトリがなければ作成）。
2. そのファイルを読み、imcp.pro NVS provisioning のカスタマイズを現在の XiaoZhi コードベースに適用してください。既存の Kconfig と Ota のアクティベーション実装を確認し、このリポジトリの構造に合わせて調整し、競合は明示的に処理してください。patch をそのまま適用せず、変更したファイルと検証結果を報告してください。
```

## 最近の更新

- 本プロジェクトはESP-IDF v6.0.1以降を必須とし、推奨SDKは[ESP-IDF `release/v6.1`](https://github.com/espressif/esp-idf/tree/release/v6.1)ブランチです。ESP-IDF 5.xはサポートしません。現在のマトリクスは171バリアントで、ESP32-S31バリアントにはIDF 6.1以降が必要です。
- MQTTとBluFiの暗号処理をPSA Cryptoへ移行し、IDF 6のコンポーネント分割およびサードパーティ依存関係にも対応しました。
- オーディオパイプラインの並行処理、MQTT/UDPパケット検証、リリースマトリクス選択処理を強化しました。
- ESP-SR 2.4.7を使用すると、ESP32-P4 Rev1とRev3の両方がIDF 6に対応します。

### 実装済み機能

- Wi-Fi、有線Ethernet、USB RNDIS、およびML307/EC801EまたはNT26 Cat.1 4Gに対応し、一部のボードではWi-Fiと4Gを切り替え可能
- [ESP-SR](https://github.com/espressif/esp-sr)によるオフライン音声ウェイクアップとカスタムウェイクワード
- 2種類の通信方式：[WebSocket](docs/websocket.md)と[MQTT + UDP](docs/mqtt-udp.md)
- Opusオーディオストリーミングにより、従来のストリーミングASR + LLM + TTS構成とRealtimeエンドツーエンド音声モデルの両方に対応。AEC対応ハードウェアではリアルタイム全二重対話が可能
- 話者認識、現在話している人を識別 [3D Speaker](https://github.com/modelscope/3D-Speaker)
- OLED / LCDディスプレイで絵文字や豊かな感情表現を表示し、一部のボードではカメラによる視覚入力にも対応
- バッテリー表示と電源管理
- 38言語の画面表示に対応し、音声プロンプトはローカライズ済みリソースを優先して、未収録時は英語へフォールバック
- ESP32、ESP32-C3、ESP32-C5、ESP32-C6、ESP32-S3、ESP32-P4チッププラットフォーム
- ホットスポットまたはBluFiによるWi-Fiプロビジョニング
- デバイス側MCPによるデバイス制御（音量・明るさ調整、アクション制御など）
- クラウド側MCPで大規模モデル能力を拡張（スマートホーム制御、PCデスクトップ操作、知識検索、メール送受信など）
- カスタマイズ可能なウェイクワード、フォント、絵文字、チャット背景、オンラインWeb編集に対応 ([カスタムアセットジェネレーター](https://github.com/78/xiaozhi-assets-generator))

## ハードウェア

### ブレッドボード手作り実践

詳しい組み立て手順は、以下のガイドをご覧ください：

👉 [ESP32-S3 ブレッドボードガイド（英語）](https://docs.xiaozhi.me/en/hardware/breadboard-esp32-s3.html)

ブレッドボードのデモ：

![ブレッドボードデモ](docs/v1/wiring2.jpg)

### 138のボードディレクトリと171のリリースバリアントに対応（一部のみ表示）

- <a href="https://oshwhub.com/li-chuang-kai-fa-ban/li-chuang-shi-zhan-pai-esp32-s3-kai-fa-ban" target="_blank" title="立創・実戦派 ESP32-S3 開発ボード">立創・実戦派 ESP32-S3 開発ボード</a>
- <a href="https://github.com/espressif/esp-box" target="_blank" title="楽鑫 ESP32-S3-BOX-3">楽鑫 ESP32-S3-BOX-3</a>
- <a href="https://docs.m5stack.com/zh_CN/core/CoreS3" target="_blank" title="M5Stack CoreS3">M5Stack CoreS3</a>
- <a href="https://docs.m5stack.com/en/atom/Atomic%20Echo%20Base" target="_blank" title="AtomS3R + Echo Base">M5Stack AtomS3R + Echo Base</a>
- <a href="https://gf.bilibili.com/item/detail/1108782064" target="_blank" title="マジックボタン2.4">マジックボタン2.4</a>
- <a href="https://www.waveshare.net/shop/ESP32-S3-Touch-AMOLED-1.8.htm" target="_blank" title="微雪電子 ESP32-S3-Touch-AMOLED-1.8">微雪電子 ESP32-S3-Touch-AMOLED-1.8</a>
- <a href="https://github.com/Xinyuan-LilyGO/T-Circle-S3" target="_blank" title="LILYGO T-Circle-S3">LILYGO T-Circle-S3</a>
- <a href="https://oshwhub.com/tenclass01/xmini_c3" target="_blank" title="エビ兄さん Mini C3">エビ兄さん Mini C3</a>
- <a href="https://oshwhub.com/movecall/cuican-ai-pendant-lights-up-y" target="_blank" title="Movecall CuiCan ESP32S3">CuiCan AIペンダント</a>
- <a href="https://github.com/WMnologo/xingzhi-ai" target="_blank" title="無名科技Nologo-星智-1.54">無名科技Nologo-星智-1.54TFT</a>
- <a href="https://www.seeedstudio.com/SenseCAP-Watcher-W1-A-p-5979.html" target="_blank" title="SenseCAP Watcher">SenseCAP Watcher</a>
- <a href="https://www.bilibili.com/video/BV1BHJtz6E2S/" target="_blank" title="ESP-HI 超低コストロボット犬">ESP-HI 超低コストロボット犬</a>

<div style="display: flex; justify-content: space-between;">
  <a href="docs/v1/lichuang-s3.jpg" target="_blank" title="立創・実戦派 ESP32-S3 開発ボード">
    <img src="docs/v1/lichuang-s3.jpg" width="240" />
  </a>
  <a href="docs/v1/espbox3.jpg" target="_blank" title="楽鑫 ESP32-S3-BOX3">
    <img src="docs/v1/espbox3.jpg" width="240" />
  </a>
  <a href="docs/v1/m5cores3.jpg" target="_blank" title="M5Stack CoreS3">
    <img src="docs/v1/m5cores3.jpg" width="240" />
  </a>
  <a href="docs/v1/atoms3r.jpg" target="_blank" title="AtomS3R + Echo Base">
    <img src="docs/v1/atoms3r.jpg" width="240" />
  </a>
  <a href="docs/v1/magiclick.jpg" target="_blank" title="マジックボタン2.4">
    <img src="docs/v1/magiclick.jpg" width="240" />
  </a>
  <a href="docs/v1/waveshare.jpg" target="_blank" title="微雪電子 ESP32-S3-Touch-AMOLED-1.8">
    <img src="docs/v1/waveshare.jpg" width="240" />
  </a>
  <a href="docs/v1/lilygo-t-circle-s3.jpg" target="_blank" title="LILYGO T-Circle-S3">
    <img src="docs/v1/lilygo-t-circle-s3.jpg" width="240" />
  </a>
  <a href="docs/v1/xmini-c3.jpg" target="_blank" title="エビ兄さん Mini C3">
    <img src="docs/v1/xmini-c3.jpg" width="240" />
  </a>
  <a href="docs/v1/movecall-cuican-esp32s3.jpg" target="_blank" title="CuiCan">
    <img src="docs/v1/movecall-cuican-esp32s3.jpg" width="240" />
  </a>
  <a href="docs/v1/wmnologo_xingzhi_1.54.jpg" target="_blank" title="無名科技Nologo-星智-1.54">
    <img src="docs/v1/wmnologo_xingzhi_1.54.jpg" width="240" />
  </a>
  <a href="docs/v1/sensecap_watcher.jpg" target="_blank" title="SenseCAP Watcher">
    <img src="docs/v1/sensecap_watcher.jpg" width="240" />
  </a>
  <a href="docs/v1/esp-hi.jpg" target="_blank" title="ESP-HI 超低コストロボット犬">
    <img src="docs/v1/esp-hi.jpg" width="240" />
  </a>
</div>

## ソフトウェア

### ファームウェア書き込み

初心者の方は、まず開発環境を構築せずに書き込み可能なファームウェアを使用することをおすすめします。

ファームウェアはデフォルトで公式 [xiaozhi.me](https://xiaozhi.me) サーバーに接続します。個人ユーザーはアカウント登録でQwenリアルタイムモデルを無料で利用できます。

👉 [初心者向けファームウェア書き込みガイド（英語）](https://docs.xiaozhi.me/en/firmware/flashing.html)

### 開発環境

- Cursor または VSCode
- ESP-IDFプラグインをインストールしてください。最低要件は[ESP-IDF v6.0.1](https://github.com/espressif/esp-idf/releases/tag/v6.0.1)、推奨は[ESP-IDF `release/v6.1`](https://github.com/espressif/esp-idf/tree/release/v6.1)ブランチです。ESP-IDF 5.xはサポートしません
- LinuxはWindowsよりも優れており、コンパイルが速く、ドライバの問題も少ない
- 本プロジェクトはGoogle C++コードスタイルを採用、コード提出時は準拠を確認してください

`v6.1`リリースタグではなく、`release/v6.1`ブランチを使用してください。このタグではESP32-C3のWi-Fi初期化に失敗する問題が[#2344](https://github.com/78/xiaozhi-esp32/issues/2344)で報告されています。SDKのリビジョンを切り替えた後は、ESP-IDFディレクトリで`git submodule update --init --recursive`を実行し、その`export.sh`を読み込み直してから、本プロジェクトで`idf.py fullclean`を実行して再ビルドしてください。

### 開発者ドキュメント

- [カスタム開発ボードガイド](docs/custom-board.md) - シャオジーAI用のカスタム開発ボード作成方法
- [MCPプロトコルIoT制御使用法](docs/mcp-usage.md) - MCPプロトコルでIoTデバイスを制御する方法
- [MCPプロトコルインタラクションフロー](docs/mcp-protocol.md) - デバイス側MCPプロトコルの実装方法
- [MQTT + UDP ハイブリッド通信プロトコルドキュメント](docs/mqtt-udp.md)
- [詳細なWebSocket通信プロトコルドキュメント](docs/websocket.md)

## 大規模モデル設定

すでにシャオジーAIチャットボットデバイスをお持ちで、公式サーバーに接続済みの場合は、[xiaozhi.me](https://xiaozhi.me) コンソールで設定できます。

👉 [バックエンド操作ビデオチュートリアル（旧インターフェース）](https://www.bilibili.com/video/BV1jUCUY2EKM/)

## 関連オープンソースプロジェクト

個人PCでサーバーをデプロイする場合は、以下のオープンソースプロジェクトを参照してください：

- [xinnan-tech/xiaozhi-esp32-server](https://github.com/xinnan-tech/xiaozhi-esp32-server) Pythonサーバー
- [joey-zhou/xiaozhi-esp32-server-java](https://github.com/joey-zhou/xiaozhi-esp32-server-java) Javaサーバー
- [AnimeAIChat/xiaozhi-server-go](https://github.com/AnimeAIChat/xiaozhi-server-go) Golangサーバー
- [hackers365/xiaozhi-esp32-server-golang](https://github.com/hackers365/xiaozhi-esp32-server-golang) Golangサーバー

シャオジー通信プロトコルを利用した他のクライアントプロジェクト：

- [huangjunsen0406/py-xiaozhi](https://github.com/huangjunsen0406/py-xiaozhi) Pythonクライアント
- [TOM88812/xiaozhi-android-client](https://github.com/TOM88812/xiaozhi-android-client) Androidクライアント
- [100askTeam/xiaozhi-linux](http://github.com/100askTeam/xiaozhi-linux) 百問科技提供のLinuxクライアント
- [78/xiaozhi-sf32](https://github.com/78/xiaozhi-sf32) 思澈科技のBluetoothチップファームウェア
- [QuecPython/solution-xiaozhiAI](https://github.com/QuecPython/solution-xiaozhiAI) 移遠提供のQuecPythonファームウェア

## プロジェクトについて

これはエビ兄さんがオープンソースで公開しているESP32プロジェクトで、MITライセンスのもと、誰でも無料で、商用利用も可能です。

このプロジェクトを通じて、AIハードウェア開発を理解し、急速に進化する大規模言語モデルを実際のハードウェアデバイスに応用できるようになることを目指しています。

ご意見やご提案があれば、いつでもIssueを提出するか、[Discord](https://discord.gg/C759fGMBcZ) または QQグループ：1034828326 にご参加ください。

## スター履歴

<a href="https://star-history.com/#78/xiaozhi-esp32&Date">
 <picture>
   <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=78/xiaozhi-esp32&type=Date&theme=dark" />
   <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/svg?repos=78/xiaozhi-esp32&type=Date" />
   <img alt="Star History Chart" src="https://api.star-history.com/svg?repos=78/xiaozhi-esp32&type=Date" />
 </picture>
</a> 
