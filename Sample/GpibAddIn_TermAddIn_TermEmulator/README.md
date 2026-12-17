# GpibAddIn + TermAddIn（LXI） + TermEmulator サンプル

## 1. 概要
商用 VISA ランタイムを使用せず、`GpibAddIn` の自社 IVI VISA 準拠レイヤ（**`VISA (TermAddIn 経由)`**）から下位 LXI Raw Socket（`TCPIP0::127.0.0.1::5025::SOCKET`）経由で `Monaca TermEmulator` と疎通するサンプルです。

## 2. 使用手順
1. **Monaca TermEmulator** を起動し、本フォルダの `TermEmulator_ScpiDmm_5025.temu.xml` をインポートして開始します（TCP Port `5025` で SCPI DMM サーバーが待受開始します）。
   * コマンドライン起動例: `TermEmulator.exe run --profile TermEmulator_ScpiDmm_5025.temu.xml`
2. `Monaca GPIB`（または Excel `GpibAddIn`）のプロパティ画面 → **「プロファイル・バックエンド」** タブを開きます。
3. 通信バックエンドに **「VISA (TermAddIn 経由)」** を選択し、`VISA リソース:` 欄に **`TCPIP0::127.0.0.1::5025::SOCKET`** を指定して接続します。
4. 本フォルダの `GpibAddIn_TermVisa_LxiRaw_DMM.csv` を読み込み、`GpibAddIn_TermVisa_LxiRaw_DMM.xlsx` またはクイック SCPI 送信から `*IDN?` / `MEAS:VOLT:DC?` / `SPL`（`*STB?`）を実行してください。