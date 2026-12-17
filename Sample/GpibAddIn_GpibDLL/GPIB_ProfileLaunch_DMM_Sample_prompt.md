# GPIB プロファイル起動（`--profile=`）DMM 測定サンプル 自動生成 AI 指示書 ＆ 実行ガイド

> **生成AI**: Antigravity (Gemini 4 Carbon (Medium))

## 1. 概要・同梱ファイル一覧および参照ドキュメント

本サンプルは、Excel シート上の環境起動ボタンに `--profile=ADCMT_7461A_Sim` を指定し、機器プロファイル XML を自動適用してオフライン模擬モードでも即座に DMM 直流電圧（DCV）測定を実行できる `G-1` 機能体験用セットです。

* **同梱ファイル**:
  * `GPIB_ProfileLaunch_DMM_Sample.csv`（Shift-JIS / CRLF：プロファイル起動対応 DMM 測定マクロスクリプト）
  * `GPIB_ProfileLaunch_DMM_Sample.xlsx`（Excel サンプルブック：プロファイル起動対応 DMM 測定サンプルブック）
  * `GPIB_ProfileLaunch_DMM_Sample_prompt.md`（本書：AI 自動生成指示書 兼 実行ガイド）
  * `ADCMT_7461A_Sim.xml`（UTF-8 BOM / CRLF：`GpibDevice` 準拠のオフライン模擬対応プロファイル XML）
* **参照ドキュメント**:
  * `Manual/Apr/GpibAddIn/マクロスクリプト取扱説明書.Md`
  * `Manual/Apr/GpibAddIn/GPIB/Gpib_Open.Md` / `Gpib_Init.Md` / `Gpib_Send.Md` / `Gpib_Receive.Md` / `Gpib_DebugData.Md` / `Gpib_Close.Md`
  * 対象機器参考仕様: ADCMT 7461A / 7461P 6.5 桁デジタルマルチメータ取扱説明書（https://www.adcmt.com/products/dmm/7451）

---

## 2. システム絶対制約（全製品共通）

1. **文字コード・改行コード**: `.csv` は **Shift-JIS（CP932・BOM なし）＋ CRLF**、`.md` / `.xml` は **UTF-8 with BOM ＋ CRLF** とすること。
2. **行頭判定と第 2 フィールド鉄則**: `TITLE`, `COMMAND` は第 1 フィールド、子要素（`PARAM`, `SEQUENCE`, `DEVICEBOARD` 等）は必ず行頭カンマ `,` から開始すること。
3. **`PARAM` 定義の 6 大鉄則**: データ型は `Text` / `List` / `Range` / `Number` / `Label` / `Work` の 6 種限定とし、表示名・初期値（空なら `""`）を省略しないこと。`List` 選択肢に生カンマ `,` を含めないこと。
4. **`PARAM` と `SEQUENCE` の空行区切り ＆ 独立行コメント**: 同一 `COMMAND` 内で `PARAM` 群と `SEQUENCE` 群の間に空行を 1 行挿入し、コメントは独立行（`;`）で記述すること。
5. **ローカル絶対パス・機密情報禁止**: 個人環境パスや認証情報は一切記載しないこと。

---

## 3. 対象仕様および `TITLE`・接続条件定義

* **機器識別名**: `TITLE, "ADCMT_7461A"`
* **プロファイル XML**: `ADCMT_7461A_Sim.xml`（`Desktop\Monaca\GPIB\ADCMT_7461A_Sim.xml` またはブック同一フォルダへ配置）
* **物理設定**: `DEVICEBOARD = 0`, `DEVICEADDRESS1ST = 1`, `DEVICEADDRESS2ND = -1`, `DELIMITER = 1 (CRLF)`, `EOI = true`
* **ステータスバイト（`SERIALSTATUS` 1〜8）**: Bit0〜7 を日本語標準定義で記載する。

---

## 4. 実装すべき `COMMAND` ブロックと設計仕様

1. **`COMMAND, "INIT"`**: `Gpib_Open` → `Gpib_Init` → `*CLS;:TRIGger:SOURce IMMediate` 送信 → `Exit`。
2. **`COMMAND, "MEAS_DCV", "RESULT_DATA"`**:
   * パラメータ: `RANGE`（`AUTO`, `0.1`, `1`, `10`, `100`, `1000`）, `NPLC`（`1`, `0.1`, `10`）, `COUNT`, `INTERVAL`, `TIMESTAMP_EN`, `RESULT_DATA`, `LOOP_CNT`, `DEBUG_VAL`（`"+5.000123E+00"`）。
   * `:CONFigure:VOLTage:DC $RANGE$;:SENSe:VOLTage:DC:NPLC $NPLC$` 設定後、ループ内で `:READ?` → `Gpib_DebugData` → `Gpib_Receive` → `Set_Data` を実行する。
3. **`COMMAND, "CLOSE"`**: `Gpib_Close` → `Exit`。

---

## 5. 実機レス実行・再現手順（`--profile=` 起動連携）

1. `ADCMT_7461A_Sim.xml` を `%USERPROFILE%\Desktop\Monaca\GPIB\` またはワークブックと同一フォルダへ配置する。
2. Excel シート上の GPIB 環境起動ブロックのオプションセルへ `--profile=ADCMT_7461A_Sim`、ロードファイルセルへ `GPIB_ProfileLaunch_DMM_Sample.csv` を設定して起動ボタンを押す（または `GPIB.exe --profile=ADCMT_7461A_Sim --file=GPIB_ProfileLaunch_DMM_Sample.csv` を実行する）。
3. プロファイル名に `_Sim` が含まれるため、自動的にオフライン模擬モードが有効化され、実機なしで `INIT` → `MEAS_DCV` → `CLOSE` を完走できる。

---

## 6. 出力チェックリスト・検証要件

* [ ] `GPIB_ProfileLaunch_DMM_Sample.csv` が Shift-JIS（BOM なし）＋ CRLF である。
* [ ] `ADCMT_7461A_Sim.xml` が UTF-8 with BOM ＋ CRLF で XML パース正常である。
* [ ] `--profile=ADCMT_7461A_Sim` 指定で `GpibProfileLaunchHelper` が正常に機器設定を適用できる。
