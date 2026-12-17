# GpibAddIn + Gpib DLL（実機 GPIB ボード・標準 VISA）サンプル集

## 1. 概要
本フォルダには、実機 GPIB 計測器（CONTEC / Interface ベンダ DLL または標準 NI-VISA / Keysight VISA）と接続して利用する各種計測器別マクロ CSV・Excel サンプルブック・プロファイル XML を収録しています。

## 2. 使用手順
1. `Monaca GPIB`（または Excel `GpibAddIn`）のプロパティ画面 → **「プロファイル・バックエンド」** タブを開きます。
2. 通信バックエンドに **「ベンダ DLL（CONTEC / Interface）」** または **「VISA（推奨・既定）」**（実機 VISA ランタイム導入環境）を選択します。
3. 本フォルダ内の対象計測器 `.csv`（コマンド定義）を読み込み、対応する `.xlsx` サンプルブックから実行してください。