# Keithley Instruments (Tektronix) Series 2400 SourceMeter (2400 / 2410 / 2420) 用 GPIBマクロスクリプト自動生成 AI指示書

> **生成AI**: Antigravity (Gemini 3.1 Pro)

あなたは、独自仕様のGPIB制御システム向けマクロスクリプト（CSV形式）を設計・出力する専門のエンジニアリングAIです。
以下の「参照ドキュメント」「システム絶対制約」「機器通信仕様・SCPIコマンド体系」を厳格に遵守し、Keithley Instruments (Tektronix) 製 ソースメータ (SMU / 直流電圧・電流源＆測定) **Series 2400 SourceMeter (2400 / 2410 / 2420)** を制御・測定するためのGPIBマクロスクリプト（Keithley_2400.csv）を作成してください。

---

## 📚 1. 参照ドキュメントおよび準拠規格

1. **システム文法・構文規約（最優先遵守）**
   * `Manual/Apr/GpibAddIn/マクロスクリプト取扱説明書.Md`（GPIBマクロスクリプト 総合取扱説明書 兼 AI自動生成指示書）
2. **通信・制御個別仕様（GPIB 専用コマンドセットおよび共通基盤）**
   * `Manual/Apr/GpibAddIn/GPIB/Gpib_Open.Md` / `Gpib_Init.Md` / `Gpib_Close.Md`（GPIB ボード接続・初期化・切断）
   * `Manual/Apr/GpibAddIn/GPIB/Gpib_Send.Md` / `Gpib_Receive.Md` / `Gpib_Wait.Md` / `Gpib_DebugData.Md`（GPIB 送受信・バス待機・デバッグ疑似データ設定）
   * `Manual/Apr/Core/Work/Time_Stamp.Md` / `Manual/Apr/Core/Work/Set_Data.Md`（タイムスタンプ制御・受信データ抽出）
   * `Manual/Apr/Core/Param/Param_Set.Md` / `Param_Add.Md` / `Exit.Md`（パラメータ設定・加算・終了制御）
   * `Manual/Apr/Core/Sequence/Judge.Md` / `Jump.Md` / `Wait.Md`（比較判定・ジャンプ・周期ウェイト制御）
3. **対象機器マニュアル（通信仕様・SCPIコマンド仕様）**
   * Series 2400 SourceMeter User's Manual (2400S-900-01)
   * URL: https://www.tek.com/en/manual/series-2400-sourcemeter-users-manual

---

## 🚨 2. システム絶対制約（構文エラー・実行時クラッシュ防止の鉄則）

1. **表記言語・文字コード・AI生成元の明記**
   * **表記言語**: コメント・パラメータ表示名・`SERIALSTATUS` の各ビット名称はすべて日本語で記述すること。
   * **文字コード**: 生成する CSV ファイル（`Keithley_2400.csv`）は **Shift-JIS (CP932) / CRLF** で保存すること。
   * **AI生成元の明記**: 先頭ヘッダコメント行（`;`）に対象機器情報・準拠マニュアル URL・自身の AI エンジン名を明記すること。
   * **パス表記**: 個人環境固有の絶対パスは厳禁とし、相対パスまたは URL のみを使用すること。
2. **行頭判定と「第2フィールド」の鉄則**
   * 親ブロック（`TITLE`, `COMMAND`）は第1フィールドから記述し、子要素（`PARAM`, `SEQUENCE`, `TITLE` 配下設定行）は必ず行頭カンマ `,` から開始すること（スペース・タブインデント禁止）。
3. **PARAM 定義における第5（表示名）・第6（初期値）フィールドの省略完全禁止**
   * データ型は `Text`, `List`, `Range`, `Number`, `Label`, `Work` の6種類のみ使用可能。空初期値は必ず `""` を明記すること。
   * **【制限事項】`List` 選択肢内のカンマ `,` 禁止と回避策**: Excel のデータ入力規則（リスト生成）の制限により、`,`（カンマ）を含む文字列を `List` パラメータの選択肢にしてはなりません。実コマンド引数等に `,` を含む候補を切り替える場合は、カンマを含まない **分かりやすい識別子（ラベル）のリスト** を定義し、シーケンス内の **`Judge` 分岐** によって実際のカンマ付き文字列を直接埋め込んで回避してください。
   * **【必須規約】コマンド命名規則（重複防止）**: 機器ごとに一意な英数字識別子を `TITLE` に設定し、同一 `TITLE` 内および `GENERAL` ブロック内で `COMMAND` 名を重複させないこと（`GENERAL` 配下には用途を識別できるプレフィックスを付与すること）。
4. **COMMAND ブロック配下での独立行コメント推奨**
   * コメントは独立行（行頭 `;`）での記述を推奨すること（現行パーサーはクォート外の `;` 以降を自動除去するため、引数文字列内に `;` を含める場合は二重引用符で囲むこと）。
5. **正式マクロコマンド名の厳守**
   * `Gpib_Open`, `Gpib_Init`, `Gpib_Send`, `Gpib_DebugData`, `Gpib_Receive`, `Gpib_Wait`, `Gpib_Close`, `Time_Stamp`, `Set_Data`, `Param_Set`, `Param_Add`, `Judge`, `Jump`, `Wait`, `Exit` の正式名称のみを使用すること。

---

## 📡 3. Series 2400 SourceMeter (2400 / 2410 / 2420) 機器通信仕様および TITLE ブロック定義

* **機器識別名**: `"KEITHLEY_2400"`
* **物理設定**:
  * `,DEVICEBOARD, 0` （GPIBボード番号: 0）
  * `,DEVICEADDRESS1ST, 24` （デフォルトGPIBアドレス: 24）
  * `,DEVICEADDRESS2ND, -1` （セカンダリアドレス: 不使用）
  * `,DELIMITER, 3` （標準ターミネータ: LF + EOI）
  * `,EOI, true` （EOI信号送出: 有効）
* **シリアルポール・ステータスバイト定義（`SERIALSTATUS` 1〜8：日本語定義）**:
  * `,SERIALSTATUS, 1, "測定イベントサマリ(MSB)"` （Bit 0）
  * `,SERIALSTATUS, 2, "未使用"` （Bit 1）
  * `,SERIALSTATUS, 3, "エラーキューあり(EAV)"` （Bit 2）
  * `,SERIALSTATUS, 4, "クエスチョナブルサマリ(QSB)"` （Bit 3）
  * `,SERIALSTATUS, 5, "メッセージあり(MAV)"` （Bit 4）
  * `,SERIALSTATUS, 6, "標準イベントサマリ(ESB)"` （Bit 5）
  * `,SERIALSTATUS, 7, "サービスリクエスト(RQS/MSS)"` （Bit 6）
  * `,SERIALSTATUS, 8, "オペレーションサマリ(OSB)"` （Bit 7）

---

## 📐 4. 実装すべき COMMAND ブロックと設計仕様

### 初期化コマンド：`COMMAND, "INIT"`
* `Gpib_Open` ➔ `Gpib_Init` ➔ `Gpib_Send, "*CLS;:OUTPut OFF"` ➔ `Exit` の順で実行する独立初期化マクロ。

### 電圧測定コマンド（単発・連続統合型）：`COMMAND, "MEAS_VOLT", "RESULT_DATA"`
* **共通パラメータ**: `COUNT`（初期値 `"1"`）、`INTERVAL`（サンプリング周期 ms）、`TIMESTAMP_EN`（`"false"` / `"true"`）、`RESULT_DATA`（`Range` 型）、`LOOP_CNT`（`Work` 型）、`DEBUG_VAL`（`Text` 型、初期値 `"+5.000123E+00"`）に加え、以下の専用パラメータを定義する。
  * `,PARAM, "RANGE", List, "電圧測定レンジ(V)", "AUTO", "0.2", "2", "20", "200"`
  * `,PARAM, "NPLC", List, "積分時間(PLC)", "1", "0.1", "5", "10"`
* **測定前設定 SCPI**: `:SENSe:FUNCtion "VOLT";:SENSe:VOLT:NPLC $NPLC$;:FORMat:ELEMents VOLT`
* **測定要求 SCPI**: `:READ?`
* **シーケンス規約**: ステップ 10 で `Time_Stamp, $TIMESTAMP_EN$` を最優先実行し、ループ内の `Gpib_Receive` 直前に `Gpib_DebugData, "$DEBUG_VAL$"` を配置する。タイムスタンプ有無で `Set_Data` を分岐し、規定回数到達時は `Wait` をスキップして `#FINISH#` で `Time_Stamp, false` ➔ `Exit` とする。

### 電流測定コマンド（単発・連続統合型）：`COMMAND, "MEAS_CURR", "RESULT_DATA"`
* **共通パラメータ**: `COUNT`（初期値 `"1"`）、`INTERVAL`（サンプリング周期 ms）、`TIMESTAMP_EN`（`"false"` / `"true"`）、`RESULT_DATA`（`Range` 型）、`LOOP_CNT`（`Work` 型）、`DEBUG_VAL`（`Text` 型、初期値 `"+1.002345E-02"`）に加え、以下の専用パラメータを定義する。
  * `,PARAM, "NPLC", List, "積分時間(PLC)", "1", "0.1", "5", "10"`
* **測定前設定 SCPI**: `:SENSe:FUNCtion "CURR";:SENSe:CURR:NPLC $NPLC$;:FORMat:ELEMents CURR`
* **測定要求 SCPI**: `:READ?`
* **シーケンス規約**: ステップ 10 で `Time_Stamp, $TIMESTAMP_EN$` を最優先実行し、ループ内の `Gpib_Receive` 直前に `Gpib_DebugData, "$DEBUG_VAL$"` を配置する。タイムスタンプ有無で `Set_Data` を分岐し、規定回数到達時は `Wait` をスキップして `#FINISH#` で `Time_Stamp, false` ➔ `Exit` とする。

### 抵抗測定コマンド（単発・連続統合型）：`COMMAND, "MEAS_RES", "RESULT_DATA"`
* **共通パラメータ**: `COUNT`（初期値 `"1"`）、`INTERVAL`（サンプリング周期 ms）、`TIMESTAMP_EN`（`"false"` / `"true"`）、`RESULT_DATA`（`Range` 型）、`LOOP_CNT`（`Work` 型）、`DEBUG_VAL`（`Text` 型、初期値 `"+1.000450E+03"`）に加え、以下の専用パラメータを定義する。
  * `,PARAM, "RES_MODE", List, "抵抗測定モード", "AUTO", "MAN"`
  * `,PARAM, "NPLC", List, "積分時間(PLC)", "1", "0.1", "5", "10"`
* **測定前設定 SCPI**: `:SENSe:FUNCtion "RES";:SENSe:RES:MODE $RES_MODE$;:SENSe:RES:NPLC $NPLC$;:FORMat:ELEMents RES`
* **測定要求 SCPI**: `:READ?`
* **シーケンス規約**: ステップ 10 で `Time_Stamp, $TIMESTAMP_EN$` を最優先実行し、ループ内の `Gpib_Receive` 直前に `Gpib_DebugData, "$DEBUG_VAL$"` を配置する。タイムスタンプ有無で `Set_Data` を分岐し、規定回数到達時は `Wait` をスキップして `#FINISH#` で `Time_Stamp, false` ➔ `Exit` とする。

### 定電圧出力設定コマンド：`COMMAND, "SRC_VOLT"`
* **パラメータ**:
  * `,PARAM, "SRC_LEVEL", Text, "出力電圧値(V)", "5.000"`
  * `,PARAM, "CURR_CMPL", Text, "電流コンプライアンス(A)", "0.100"`
* **送出 SCPI**: `:SOURce:FUNCtion VOLT;:SOURce:VOLT:MODE FIX;:SOURce:VOLT:LEVel $SRC_LEVEL$;:SENSe:CURR:PROTection $CURR_CMPL$` 送信後に `Exit`。

### 定電流出力設定コマンド：`COMMAND, "SRC_CURR"`
* **パラメータ**:
  * `,PARAM, "SRC_LEVEL", Text, "出力電流値(A)", "0.010"`
  * `,PARAM, "VOLT_CMPL", Text, "電圧コンプライアンス(V)", "10.0"`
* **送出 SCPI**: `:SOURce:FUNCtion CURR;:SOURce:CURR:MODE FIX;:SOURce:CURR:LEVel $SRC_LEVEL$;:SENSe:VOLT:PROTection $VOLT_CMPL$` 送信後に `Exit`。

### 出力 ON/OFF 制御コマンド：`COMMAND, "OUTP_SET"`
* **パラメータ**:
  * `,PARAM, "OUTP_STATE", List, "出力状態", "OFF", "ON"`
* **送出 SCPI**: `:OUTPut $OUTP_STATE$` 送信後に `Exit`。

### 通信終了コマンド：`COMMAND, "CLOSE"`
* `Gpib_Send, ":OUTPut OFF"` ➔ `Gpib_Close` ➔ `Exit` を実行する独立終了マクロ。

---

## ✅ 5. 出力前セルフチェックリスト

- [ ] 先頭ヘッダコメントに生成 AI 名・対象機器情報・公式マニュアル URL が記載されているか
- [ ] `SERIALSTATUS` 1〜8 がすべて日本語で定義されているか
- [ ] すべての `PARAM` / `SEQUENCE` / `TITLE` 配下設定行が行頭カンマ `,` から始まっているか
- [ ] 【制限事項】Excel のリスト生成の制限に準拠し、`List` 型パラメータの選択肢に `,`（カンマ）を含む文字列が一切使われていないか（`,` を含む引数を切り替える場合は、識別子のリストとシーケンス内 `Judge` 分岐による文字列埋め込みで回避しているか）
- [ ] 【命名規則】機器ごとに一意な `TITLE` 識別子が設定され、同一 `TITLE` 内および `GENERAL` ブロック内で `COMMAND` 名が重複していないか
- [ ] すべての `PARAM` 行が第5（表示名）・第6（初期値）フィールドを備えているか
- [ ] `COMMAND` ブロック配下に行末コメント（`;`）が含まれていないか
- [ ] すべての測定コマンドで `COUNT` / `INTERVAL` / `TIMESTAMP_EN` / `DEBUG_VAL`（`Text`型）および `Time_Stamp, false` 復帰が実装されているか
- [ ] `Keithley_2400.csv` が **Shift-JIS (CP932) / CRLF** で保存されているか

## 第5節：実機レス実行・再現手順（模擬モード連携）

1. GPIB.exe のメニュー **「環境設定...」→「デバッグ」** を有効化（または Gpib_DebugData 模擬モードを使用）します。
2. Excel で Keithley_2400.xlsx を開き、使い方 シートの案内および [GPIB 起動] ボタンで General.csv+Keithley_2400.csv を読み込みます。
3. Sheet1 の [START]（C2:C3）または各ステップの [実行]（C 列）をクリックし、実機計測器なしで模擬測定値が結果セルへ出力されることを確認します。
