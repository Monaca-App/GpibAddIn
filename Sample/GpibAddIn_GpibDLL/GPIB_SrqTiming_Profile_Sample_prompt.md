# GPIB SRQ / STB タイミング計測 ＆ 最適ウェイト自動提案サンプル 自動生成 AI 指示書 ＆ 実行ガイド

> **生成AI**: Antigravity (Gemini 4 Carbon (Medium))

## 1. 概要・同梱ファイル一覧および参照ドキュメント

本サンプルは、`*OPC?` / `SRQ` / `SPL`（シリアルポール）を用いた測定完了待ちシーケンスを実行し、`GpibSrqTimingAnalyzer` によって実測応答時間（平均・P95・最大値）から最適な `Wait(ms)` と安全なタイムアウト値をチューニングする `G-4` 機能向けサンプルです。

* **同梱ファイル**:
  * `GPIB_SrqTiming_Profile_Sample.csv`（Shift-JIS / CRLF：`*OPC?` / `SPL` 同期応答時間プロファイル用マクロスクリプト）
  * `GPIB_SrqTiming_Profile_Sample.xlsx`（Excel サンプルブック：SRQ / STB タイミング計測サンプルブック）
  * `GPIB_SrqTiming_Profile_Sample_prompt.md`（本書：AI 自動生成指示書 兼 実行ガイド）
* **参照ドキュメント**:
  * `Manual/Apr/GpibAddIn/マクロスクリプト取扱説明書.Md`
  * `Manual/Apr/GpibAddIn/GPIB/Gpib_SPL.Md` / `Gpib_SRQSend.Md` / `Gpib_Wait.Md` / `Gpib_Send.Md` / `Gpib_Receive.Md`

---

## 2. システム絶対制約（全製品共通）

1. **文字コード・改行コード**: `.csv` は **Shift-JIS（CP932・BOM なし）＋ CRLF**、`.md` は **UTF-8 with BOM ＋ CRLF**。
2. **行頭判定・`PARAM` 6 大鉄則・空行区切り・独立行コメント**: 規約に厳格準拠すること。
3. **正式コマンド名厳守**: `Gpib_Open`, `Gpib_Init`, `Gpib_Send`, `Gpib_DebugData`, `Gpib_Receive`, `Gpib_SPL`, `Gpib_Wait`, `Gpib_Close`, `Time_Stamp`, `Set_Data`, `Param_Set`, `Param_Add`, `Judge`, `Jump`, `Wait`, `Exit` のみを使用する。

---

## 3. 対象仕様および `TITLE`・接続条件定義

* **機器識別名**: `TITLE, "GPIB_SRQ_PROFILER"`
* **物理設定**: `DEVICEBOARD = 0`, `DEVICEADDRESS1ST = 1`, `DEVICEADDRESS2ND = -1`, `DELIMITER = 1 (CRLF)`, `EOI = true`
* **同期方式**: `*ESE 1;*SRE 32` による完了イベント有効化 → `:INIT;*OPC?` 応答および `Gpib_SPL` によるステータスバイト（MAV / ESB / RQS）確認。

---

## 4. 実装すべき `COMMAND` ブロックと設計仕様

1. **`COMMAND, "INIT_SRQ"`**: `Gpib_Open` → `Gpib_Init` → `*CLS;*ESE 1;*SRE 32` 送信 → `Exit`。
2. **`COMMAND, "PROFILE_OPC", "RESULT_DATA"`**:
   * パラメータ: `COUNT`（`"10"`, `"5"`, `"20"`, `"50"`）, `WAIT_MS`（`"50"`, `"20"`, `"100"`, `"200"`, `"500"`）, `TIMESTAMP_EN`（`"true"`, `"false"`）, `RESULT_DATA`（`Range`）, `LOOP_CNT`（`Work`）, `DEBUG_OPC`（`"+1"`）。
   * 指定回数ループで `:INIT;*OPC?` → `Gpib_DebugData` → `Gpib_Receive` → `Gpib_SPL` → `Set_Data` を繰り返し実行し、タイムスタンプ付きで応答ログを採取する。
3. **`COMMAND, "CLOSE"`**: `Gpib_Close` → `Exit`。

---

## 5. 実機レス実行・再現手順（タイミング分析ダイアログ連携）

1. GPIB メイン画面で「オフライン模擬: ON」とし、`GPIB_SrqTiming_Profile_Sample.csv` を読み込む。
2. クイック SCPI パネルで `*OPC?` や `:READ?` を複数回送信するか、メイン画面上部バーの **［⏱ タイミング分析］** ボタンをクリックする。
3. `GpibSrqTimingAnalyzerForm` が開き、計測件数・平均・P95・最大値および **推奨 `Wait(ms)`**・**推奨 Timeout(ms)** がタイムライングラフ付きで表示される（履歴が空の場合は［🧪 模擬データ読込］で即座に可視化を確認可能）。

---

## 6. 出力チェックリスト・検証要件

* [ ] `GPIB_SrqTiming_Profile_Sample.csv` が Shift-JIS（BOM なし）＋ CRLF である。
* [ ] `GpibMainForm` の［⏱ タイミング分析］ボタンからタイムライングラフと推奨 Wait が正常表示される。
* [ ] 実機なしで `INIT_SRQ` → `PROFILE_OPC` → `CLOSE` が完走する。
