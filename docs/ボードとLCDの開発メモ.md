# ボードとLCDの動作確認記録

MIMXRT1170-EVKBで実際に確認できた環境と動作を記録します。未実施のサンプルや、資料上の仕様だけの情報はここに確定事項として記載しません。

## 動作確認できたこと

- macOS上のVisual Studio Codeから、EVKB上のMCU-Linkを使ってデバッグできました。
- FreeRTOS Hello WorldのCM7版をビルドしてEVKBに書き込み、UART出力を確認しました。
- 接続済みLCDにGUI Guiderサンプルを書き込み、画面表示を確認しました。
- GUI Guiderサンプルの画面をタッチし、画面上の四角をドラッグして動かせました。
- GUI GuiderサンプルはFreeRTOS上で動作します。画面を扱うLVGLタスクを作成してFreeRTOSスケジューラーを開始する構成です。
- GUI GuiderサンプルのCM7向けCMake configureとbuildが成功し、`lvgl_guider_cm7.elf`と`.bin`が生成されました。
- GUI Guiderサンプルのデバッグ設定には、EVKBのLinkServerデバイス`MIMXRT1176:MIMXRT1170-EVKB`と`cm7`コアを指定しています。
- UART出力はmacOSの`screen`で確認できました。

## 接続済みLCD

- LCDはEVKBのMIPI LCDコネクタJ48に接続されています。
- 接続済みLCDはタッチ入力に対応し、今回のGUI Guiderサンプルでタッチ操作を確認しました。
- LCDの型番は`RK055HDMIPI4MA0`です。SDKのLVGL設定では`RK055MHD091A0-CTG`として扱われます。
- GUI Guiderサンプルの初期画面には、青い四角と「Drag Me」のラベルが表示されます。四角をタッチしてドラッグできます。
- 画面上の文字は小さめですが、表示とタッチ操作は確認できています。文字サイズの変更はまだ行っていません。

## プロジェクトとビルド

- VS CodeワークスペースにGUI Guiderサンプルを追加しています。プロジェクト名は`evkbmimxrt1170_lvgl_guider_cm7`です。
- サンプルのソースフォルダーは`RemoteArchive/mimxrt1170_evkb/mcuxsdk/examples/lvgl_examples/lvgl_guider`です。
- ビルド構成は`flexspi_nor_sdram_debug`、対象コアはCM7です。
- CMakeのconfigure/buildは成功しています。生成物はサンプルフォルダー内の`flexspi_nor_sdram_debug/lvgl_guider_cm7.elf`および`lvgl_guider_cm7.bin`です。
- GUI Guiderサンプルの`launch.json`にはEVKB向けLinkServerデバイスとCM7コアを設定しています。デバッグ開始時はこのプロジェクトの設定を使います。
- CMake configure/buildと、実機への書き込み・画面動作確認は別の段階です。この記録では両方を確認しました。

### ビルドとデバッグでつまずいた点

- VS CodeのBuild操作がターミナル起動失敗になる場合がありました。MCUXpressoのCMakeタスクをそのまま使わず、プロジェクトの`.vscode/tasks.json`からCMake実行ファイルを直接呼ぶタスクにするとconfigure/buildできました。
- GUI Guiderプロジェクトの`CMakePresets.json`は、SDKルート、ARM GCCツールチェーン、Python実行環境が正しく必要です。今回使ったSDKルートは`.../RemoteArchive/mimxrt1170_evkb`で、CMakeのツールチェーンファイルはその配下の`mcuxsdk/cmake/toolchain/armgcc.cmake`です。
- SDKのCMake処理はPyYAMLを必要とします。システムPythonではなく、MCUXpressoの仮想環境`~/.mcuxpressotools/.mcux-venv-3.12/bin/python3`を`Python3_EXECUTABLE`に指定するとconfigureできました。
- configure/buildが成功しても、それだけではボードへ書き込まれません。VS CodeのGUI GuiderプロジェクトでDebugを開始し、LinkServerでEVKB内蔵MCU-Linkを選んで実行します。

### JSON設定と選択するファイル

- VS Code設定JSONはプロジェクト直下ではなく、そのプロジェクトの`.vscode/`にあります。今回のGUI Guiderでは`examples/lvgl_examples/lvgl_guider/.vscode/`の設定を使います。
- `launch.json`で特に重要なのは、ELFの場所、LinkServerデバイス名、対象コアです。今回動作した値は以下です。
  - ELF: `${workspaceFolder}/flexspi_nor_sdram_debug/lvgl_guider_cm7.elf`
  - LinkServer device: `MIMXRT1176:MIMXRT1170-EVKB`
  - core: `cm7`
- `launch.json`でLinkServerの`device`や`core`が空だと、デバッグ時にデバイス選択が出たり、設定エラーになったりしました。EVKBでは上記のデバイスとCM7を指定します。MCU-Linkのシリアル番号は空欄のままでも、接続したプローブをVS Codeから選べました。
- `skipBuildBeforeDebug`は`true`にしています。先にCMake Buildを実行し、生成済みELFをデバッグで使います。
- SVDを複数候補から選ぶ場合は、今回のMC7プロジェクトに対応するMIMXRT1176のCM7用SVDを選びます。SVDはデバッガの周辺レジスタ表示用で、書き込むファームウェアではありません。
- 書き込み・デバッグ対象は通常`.elf`です。`.elf`にはデバッグシンボルが含まれます。`.bin`は変換済みイメージですが、通常のDebug構成で選ぶファイルではありません。
- 今回のGUI Guiderでは`flexspi_nor_sdram_debug/lvgl_guider_cm7.elf`をDebug構成で使用し、画面とタッチが動作しました。別のサンプルをビルドした時は、そのサンプル自身の出力ディレクトリとELF名を確認してください。
- `.json`は編集後にVS Code上でエラー表示がないことを確認します。CMake関連ファイルでは、`CMakePresets.json`や`mcux_include.json`もプロジェクトごとに異なるため、別プロジェクトの値をそのまま流用しないようにします。

## UART出力

実際に使えたコマンド形式です。ポート名は環境により変わります。

```sh
screen /dev/cu.usbmodemXFXOSIKI0PN443 115200
```

接続可能なポートを調べるコマンドです。

```sh
ls /dev/cu.usbmodem*
```

`screen`の終了は`Ctrl-A`、続けて`K`、確認で`Y`です。

## まだ動作確認していないこと

- Ethernetサンプルのビルド・書き込み・通信
- EthernetとLCDを組み合わせたアプリケーション
- GUI Guiderでの画面編集や文字サイズ変更

これらは今後必要になった時点でSDK資料やソースを確認し、実機で試した結果を追記します。

## 参照したローカル資料

- `RemoteArchive/mimxrt1170_evkb/mcuxsdk/examples/lvgl_examples/lvgl_guider/`
- `RemoteArchive/mimxrt1170_evkb/mcuxsdk/examples/_boards/evkbmimxrt1170/lvgl_examples/`
- `RemoteArchive/mimxrt1170_evkb/mcuxsdk/examples/freertos_examples/freertos_hello/`
