# GPIB 2台構成・全27コマンド網羅 総合サンプル AI自動生成指示書 (GPIB_2Unit_AllCommands.csv)

> **生成AI**: Antigravity (Gemini 3.1 Pro)

本指示書は、**GPIB 計測器 2 台構成（1 台目: DC 電源 Keysight E3631A [Addr 5] ＋ 2 台目: 6.5 桁 DMM Keysight 34401A [Addr 22]）** を用い、`GpibAnalysis.GPIB` に実装された **全 27 種類の GPIB コマンドおよび主要 Core 制御コマンド** を 1 ファイルで網羅する総合リファレンス兼デモサンプル（`GPIB_2Unit_AllCommands.csv`）を生成するための指示書です。

---

## 1. 参照ドキュメントおよび準拠規格
* `Manual/Apr/GpibAddIn/マクロスクリプト取扱説明書.Md`
* `Manual/Apr/GpibAddIn/GPIB/` 配下の全 27 GPIB コマンド仕様書
* `Manual/Apr/Core/` 配下の共通基盤コマンド仕様書（`Time_Stamp`, `Set_Data`, `Param_Set`, `Param_Add`, `Judge`, `Jump`, `Wait`, `Exit`）

---

## 2. 網羅対象コマンド一覧（GPIB 全 27 コマンド）
1. **バス初期化・検索 (`G2U_BUS_INIT`)**: `Gpib_Open`, `Gpib_Init`, `Gpib_IFC`, `Gpib_REN`, `Gpib_DCL`, `Gpib_Find`
2. **1 台目 電源 Direct 制御 (`G2U_PSU_SET_VOLT`)**: `Gpib_SDC`, `Gpib_SendDirect`, `Gpib_ReceiveDirect`, `Gpib_DebugData`
3. **2 台目 DMM 複数回測定 (`G2U_DMM_MEAS_LOOP`)**: `Gpib_Send`, `Gpib_Wait`, `Gpib_DebugData`, `Gpib_Receive` ＋ `COUNT`/`INTERVAL`/`TIMESTAMP_EN` ループ蓄積（`Time_Stamp`, `Param_Set`, `Param_Add`, `Judge`, `Set_Data`, `Wait`, `Jump`, `Exit`）
4. **一括クエリ (`G2U_QUERY_IDN`)**: `Gpib_SendReceive`, `Gpib_DebugData`
5. **2 台同時トリガ・ポーリング・SRQ (`G2U_SYNC_TRIGGER`)**: `Gpib_GET`, `Gpib_SPL`, `Gpib_PPL`, `Gpib_SRQSend`
6. **非同期 DMA 転送 (`G2U_ASYNC_TRANSFER`)**: `Gpib_StartAsyncTransfer`, `Gpib_WaitAsyncTransfer`
7. **外部ファイル一括送信 (`G2U_SEND_BATCH_FILE`)**: `Gpib_SendFile`
8. **ボードレジスタ診断 (`G2U_BOARD_REG_DIAG`)**: `Gpib_ReadRegisterByte`, `Gpib_WriteRegisterByte`
9. **2 台個別リセット・ローカル復帰・LLO (`G2U_DEVICE_RESET_LOCAL`)**: `Gpib_LLO`, `Gpib_Reset`, `Gpib_GTL`
10. **バス終了・クローズ (`G2U_BUS_CLOSE`)**: `Gpib_REN` (`"0"`), `Gpib_Close`

---

## 3. 統合サンプルブック (`GPIB_2Unit_AllCommands.xlsx`) の構成
* **`使い方` シート**: ActiveX 環境起動ブロック 10 個（GPIB、`TermEmulator` 全 7 チャネル一括起動、Term タスク `P1`〜`P8`）を配置。
  * `P1`: `Comm.csv`（RS-232C 全 6 コマンド）
  * `P2`: `Telnet.csv`
  * `P3`: `Modbus_TCP.csv`
  * `P4`: `MelcoMC.csv`
  * `P5`: `Omron_FINS.csv`
  * `P6`: `Keyence_KV.csv`
  * `P7`: `LxiRaw.csv`
  * `P8`: `Core` 全 6 ドメイン（`Core_Array.csv`＋`Core_Excel.csv`＋`Core_File.csv`＋`Core_Param.csv`＋`Core_Sequence.csv`＋`Core_Work.csv`）
* **`Sheet1` シート**: ActiveX ボタン計 36 個（`Start`／`Step`、GPIB 2 台 8 ステップ、`P1`〜`P7` 各プロトコル 14 ステップ、`P8:Core` 全 6 ドメイン 12 ステップ［`ARITH_DEMO`, `CALC_EXPR`, `TABLE_BUILD`, `TABLE_TRANSPOSE`, `FILE_WRITE`, `FILE_READ_ALL`, `GET_TIMESTAMP`, `PARSE_LINES`, `LOOP_SUM`, `BRANCH_DEMO`, `EX_WAIT`, `EX_JUDGE`］）を 1 シートへ統合配置し、名前定義セルへ結果を自動展開する。

---

## 4. 文字コードおよび構文規約
* CSV は **Shift-JIS (CP932) + CRLF** で保存すること。
* `DELIMITER` は数値識別子 `3`（LF）を使用し、`SERIALSTATUS` は 1〜8 の日本語定義とすること。
* `List` 型パラメータ選択肢にはカンマ `,` を含めないこと。
* すべての測定・読出コマンドは `Gpib_DebugData` により実機未接続のデバッグ環境でも動作検証可能とすること。