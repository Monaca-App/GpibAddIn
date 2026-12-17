# GPIB オシロスコープ波形取得 ＆ グラフ自動描画サンプル 自動生成 AI 指示書 ＆ 実行ガイド

> **生成AI**: Antigravity (Gemini 4 Carbon (Medium))

## 1. 概要・同梱ファイル一覧および参照ドキュメント

本サンプルは、オシロスコープからの波形データ（IEEE-488.2 バイナリブロック `#N...` およびカンマ区切り ASCII 波形）を取得し、`GpibWaveformParser` と `GpibWaveformChartHelper` を用いて Excel 配列へ高速展開・折れ線グラフ自動描画を体験する `G-2` 機能向けサンプルです。

* **同梱ファイル**:
  * `GPIB_Oscillo_WaveformChart_Sample.csv`（Shift-JIS / CRLF：オシロスコープ波形取得マクロスクリプト）
  * `GPIB_Oscillo_WaveformChart_Sample.xlsx`（Excel サンプルブック：オシロスコープ波形取得・グラフ描画サンプルブック）
  * `GPIB_Oscillo_WaveformChart_Sample_prompt.md`（本書：AI 自動生成指示書 兼 実行ガイド）
* **参照ドキュメント**:
  * `Manual/Apr/GpibAddIn/マクロスクリプト取扱説明書.Md`
  * `Manual/Apr/GpibAddIn/GPIB/Gpib_Open.Md` / `Gpib_Send.Md` / `Gpib_Receive.Md` / `Gpib_DebugData.Md` / `Gpib_Close.Md`
  * 対象機器参考仕様: Tektronix TDS2000 シリーズ プログラママニュアル

---

## 2. システム絶対制約（全製品共通）

1. **文字コード・改行コード**: `.csv` は **Shift-JIS（CP932・BOM なし）＋ CRLF**、`.md` は **UTF-8 with BOM ＋ CRLF**。
2. **行頭判定・`PARAM` 6 大鉄則・空行区切り・独立行コメント**: 規約に厳格準拠し、`List` 選択肢に生カンマを含めないこと。
3. **正式コマンド名厳守**: `Gpib_Open`, `Gpib_Init`, `Gpib_Send`, `Gpib_DebugData`, `Gpib_Receive`, `Gpib_Wait`, `Gpib_Close`, `Time_Stamp`, `Set_Data`, `Param_Set`, `Param_Add`, `Judge`, `Jump`, `Wait`, `Exit` のみを使用する。

---

## 3. 対象仕様および `TITLE`・接続条件定義

* **機器識別名**: `TITLE, "TEK_OSC_WAVE"`
* **物理設定**: `DEVICEBOARD = 0`, `DEVICEADDRESS1ST = 2`, `DEVICEADDRESS2ND = -1`, `DELIMITER = 3 (LF)`, `EOI = true`
* **波形データ形式**: `DATa:ENCdg ASCIi`（カンマ区切り正弦波模擬データ）および `DATa:ENCdg RIBinary`（IEEE-488.2 `#216...` バイナリブロック）両対応。

---

## 4. 実装すべき `COMMAND` ブロックと設計仕様

1. **`COMMAND, "INIT"`**: `Gpib_Open` → `Gpib_Init` → `HEADer OFF;:DATa:SOUrce CH1` 設定 → `Exit`。
2. **`COMMAND, "GET_WAVE_ASCII", "RESULT_DATA"`**:
   * パラメータ: `CHANNEL`（`CH1`, `CH2`）, `POINTS`（`16`, `64`, `256`）, `RESULT_DATA`（`Range`）, `DEBUG_WAVE`（カンマ区切り 16 点正弦波初期値）。
   * `DATa:SOUrce $CHANNEL$;:DATa:ENCdg ASCIi;:CURVe?` を送信し、模擬波形データを受信・展開する。
3. **`COMMAND, "GET_WAVE_BINARY", "RESULT_DATA"`**:
   * パラメータ: `CHANNEL`（`CH1`, `CH2`）, `RESULT_DATA`（`Range`）, `DEBUG_BIN`（IEEE-488.2 バイナリブロック模擬ヘッダ `#216...`）。
   * `DATa:SOUrce $CHANNEL$;:DATa:ENCdg RIBinary;:CURVe?` を送信し、`GpibWaveformParser` 解析対象となる応答を取得する。
4. **`COMMAND, "CLOSE"`**: `Gpib_Close` → `Exit`。

---

## 5. 実機レス実行・再現手順（模擬波形モード）

1. GPIB メイン画面で「オフライン模擬: ON」とし、`GPIB_Oscillo_WaveformChart_Sample.csv` を読み込む。
2. `INIT` → `GET_WAVE_ASCII`（または `GET_WAVE_BINARY`）を実行すると、`Gpib_DebugData` により模擬正弦波データが返却される。
3. 取得した波形文字列は `GpibWaveformParser.ParseAuto(...)` で高速に `double[]` へ変換され、`GpibWaveformChartHelper.WriteWaveformAndCreateChart(...)` により Excel 2 次元配列展開と折れ線グラフ自動描画が行われる。

---

## 6. 出力チェックリスト・検証要件

* [ ] `GPIB_Oscillo_WaveformChart_Sample.csv` が Shift-JIS（BOM なし）＋ CRLF である。
* [ ] `DEBUG_WAVE` および `DEBUG_BIN` が `GpibWaveformParser.ParseAuto` で 0 エラー解析可能である。
* [ ] 実機なしで `INIT` → `GET_WAVE_ASCII` → `GET_WAVE_BINARY` → `CLOSE` が完走する。
