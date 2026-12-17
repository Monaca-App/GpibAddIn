# GpibAddIn + VisaEmulator サンプル

## 1. 概要
実機 GPIB 計測器や商用 VISA ランタイム（NI-VISA 等）なしで、`Monaca VisaEmulator` の仮想 GPIB バス（`GPIB0::22::INSTR`）と接続して `REN` / `LLO` / `SDC` / `SPL(SRQ)` / SCPI 送受信を検証するためのサンプルです。

## 2. 使用手順
1. スタートメニューから **Monaca VisaEmulator** を起動します（起動と同時に `\\.\pipe\MonacaVisaEmulator` が待受開始し、既定の仮想計測器が ONLINE になります）。
2. `Monaca GPIB`（または Excel `GpibAddIn`）のプロパティ画面 → **「プロファイル・バックエンド」** タブを開き、通信バックエンドに **「VISA（推奨・既定）」** を選択します。
3. 本フォルダの `GpibAddIn_VisaEmulator_DMM.csv` を読み込み、`GpibAddIn_VisaEmulator_DMM.xlsx` またはクイック SCPI 送信から `*IDN?` / `MEAS:VOLT:DC?` を実行してください。