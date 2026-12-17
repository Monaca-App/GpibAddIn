# GPIB 直流電源＋DMM I-V 同期スイープ測定サンプル 自動生成 AI 指示書 ＆ 実行ガイド

> **生成AI**: Antigravity (Gemini 4 Carbon (Medium))

## 1. 概要・同梱ファイル一覧および参照ドキュメント

本サンプルは、直流電源（PAD=5）を 1.0V〜5.0V まで 0.5V 刻み（9 点）で掃引しながら、DMM（PAD=1）で直流電流（DCI）を同期測定し、I-V 特性表＋散布図グラフを自動生成する `G-3` 複数計測器同期スイープ機能向けサンプルです。

* **同梱ファイル**:
  * `GPIB_PowerDmm_IVSweep_Sample.csv`（Shift-JIS / CRLF：電源＋DMM I-V 同期スイープ用マクロスクリプト）
  * `GPIB_PowerDmm_IVSweep_Sample.xlsx`（Excel サンプルブック：電源＋DMM I-V 同期スイープサンプルブック）
  * `GPIB_PowerDmm_IVSweep_Sample_prompt.md`（本書：AI 自動生成指示書 兼 実行ガイド）
* **参照ドキュメント**:
  * `Manual/Apr/GpibAddIn/マクロスクリプト取扱説明書.Md`
  * `Manual/Apr/GpibAddIn/GPIB/Gpib_Open.Md` / `Gpib_Send.Md` / `Gpib_Receive.Md` / `Gpib_DebugData.Md` / `Gpib_Close.Md`
  * 対象機器参考仕様: Keysight E3631A 直流電源 ＆ ADCMT 7461A DMM

---

## 2. システム絶対制約（全製品共通）

1. **文字コード・改行コード**: `.csv` は **Shift-JIS（CP932・BOM なし）＋ CRLF**、`.md` は **UTF-8 with BOM ＋ CRLF**。
2. **行頭判定・`PARAM` 6 大鉄則・空行区切り・独立行コメント**: 規約に厳格準拠し、`List` 選択肢に生カンマを含めないこと。
3. **安全停止の徹底**: スイープ終了後は必ず電源出力を `OUTP OFF` にするステップを配置すること。

---

## 3. 対象仕様および `TITLE`・接続条件定義

* **機器識別名**: `TITLE, "IV_SWEEP_PSU_DMM"`
* **物理設定**: `DEVICEBOARD = 0`, `DEVICEADDRESS1ST = 5`（電源既定 PAD=5、DMM 連携 PAD=1）, `DEVICEADDRESS2ND = -1`, `DELIMITER = 1 (CRLF)`, `EOI = true`
* **既定スイープ条件**: 開始 `1.0 V` / 終了 `5.0 V` / 刻み `0.5 V`（全 9 点）/ 電流制限 `0.5 A` / 安定待ち `200 ms`。

---

## 4. 実装すべき `COMMAND` ブロックと設計仕様

1. **`COMMAND, "SWEEP_INIT"`**: 電源（`OUTP ON`・電流制限設定）および DMM（`:CONFigure:CURRent:DC AUTO`）の初期設定を行う。
2. **`COMMAND, "SWEEP_POINT", "RESULT_DATA"`**:
   * パラメータ: `SET_VOLT`（`List`: `"1.0"`, `"1.5"`, `"2.0"`, `"2.5"`, `"3.0"`, `"3.5"`, `"4.0"`, `"4.5"`, `"5.0"`）, `SETTLE_MS`（`"200"`）, `TIMESTAMP_EN`, `RESULT_DATA`（`Range`）, `DEBUG_CURR`（`"+1.000000E-02"`）。
   * `VOLT $SET_VOLT$` 送信 → `Wait, $SETTLE_MS$` → `:READ?` → `Gpib_DebugData` → `Gpib_Receive` → `Set_Data` を実行する。
3. **`COMMAND, "SWEEP_STOP"`**: `OUTP OFF` 送信 → `Gpib_Close` → `Exit`。

---

## 5. 実機レス実行・再現手順（ウィザード連携）

1. Excel の［アドイン］タブ →［GPIB制御］グループ → **［同期スイープ］** ボタンをクリックし、`GpibSyncSweepWizardForm` を開く。
2. 直流電源 PAD=`5`（1.0V〜5.0V / 0.5V 刻み）、DMM PAD=`1`（直流電流 DCI）を確認して［シートを生成］をクリックする。
3. アクティブシートへ同期スイープシーケンス・I-V 特性結果表（`J5:L14`）・散布図グラフ領域が自動生成される。オフライン模擬 ON のまま［START］で動作確認できる。

---

## 6. 出力チェックリスト・検証要件

* [ ] `GPIB_PowerDmm_IVSweep_Sample.csv` が Shift-JIS（BOM なし）＋ CRLF である。
* [ ] 同期スイープウィザードから 1 クリックでシート・結果表・散布図が生成できる。
* [ ] 終了時に `OUTP OFF` および `Gpib_Close` が実行される安全構成である。
