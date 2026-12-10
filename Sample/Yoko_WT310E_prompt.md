# 横河計測株式会社 (YOKOGAWA) WT310E / WT330E デジタルパワーメータ 用 GPIBマクロスクリプト自動生成 AI指示書

> **生成AI**: Antigravity (Gemini 3.1 Pro)

あなたは、独自仕様のGPIB制御システム向けマクロスクリプト（CSV形式）を設計・出力する専門のエンジニアリングAIです。
以下の「参照ドキュメント」「システム絶対制約」「機器通信仕様・SCPIコマンド体系」を厳格に遵守し、横河計測株式会社 (YOKOGAWA) 製 デジタルパワーメータ (電力計) **WT310E / WT330E デジタルパワーメータ** を制御・測定するためのGPIBマクロスクリプト（Yoko_WT310E.csv）を作成してください。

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
   * WT310E / WT310EH / WT332E / WT333E 通信インタフェース ユーザーズマニュアル (IM WT310E-17JA)
   * URL: https://tmi.yokogawa.com/

---

## 🚨 2. システム絶対制約（構文エラー・実行時クラッシュ防止の鉄則）

1. **表記言語・文字コード・AI生成元の明記**
   * **表記言語**: コメント・パラメータ表示名・`SERIALSTATUS` の各ビット名称はすべて日本語で記述すること。
   * **文字コード**: 生成する CSV ファイル（`Yoko_WT310E.csv`）は **Shift-JIS (CP932) / CRLF** で保存すること。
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

## 📡 3. WT310E / WT330E デジタルパワーメータ 機器通信仕様および TITLE ブロック定義

* **機器識別名**: `"YOKO_WT310E"`
* **物理設定**:
  * `,DEVICEBOARD, 0` （GPIBボード番号: 0）
  * `,DEVICEADDRESS1ST, 1` （デフォルトGPIBアドレス: 1）
  * `,DEVICEADDRESS2ND, -1` （セカンダリアドレス: 不使用）
  * `,DELIMITER, 3` （標準ターミネータ: LF + EOI）
  * `,EOI, true` （EOI信号送出: 有効）
* **シリアルポール・ステータスバイト定義（`SERIALSTATUS` 1〜8：日本語定義）**:
  * `,SERIALSTATUS, 1, "未使用"` （Bit 0）
  * `,SERIALSTATUS, 2, "未使用"` （Bit 1）
  * `,SERIALSTATUS, 3, "エラーキューあり(EAV)"` （Bit 2）
  * `,SERIALSTATUS, 4, "拡張イベントサマリ(EES)"` （Bit 3）
  * `,SERIALSTATUS, 5, "メッセージあり(MAV)"` （Bit 4）
  * `,SERIALSTATUS, 6, "標準イベントサマリ(ESB)"` （Bit 5）
  * `,SERIALSTATUS, 7, "サービスリクエスト(RQS/MSS)"` （Bit 6）
  * `,SERIALSTATUS, 8, "未使用"` （Bit 7）

---

## 📐 4. 実装すべき COMMAND ブロックと設計仕様

### 初期化コマンド：`COMMAND, "INIT"`
* `Gpib_Open` ➔ `Gpib_Init` ➔ `Gpib_Send, "*CLS;:COMMunicate:HEADer OFF;:NUMeric:FORMat ASCii"` ➔ `Exit` の順で実行する独立初期化マクロ。

### 有効電力 (P) 測定コマンド（単発・連続統合型）：`COMMAND, "MEAS_POWER", "RESULT_DATA"`
* **共通パラメータ**: `COUNT`（初期値 `"1"`）、`INTERVAL`（サンプリング周期 ms）、`TIMESTAMP_EN`（`"false"` / `"true"`）、`RESULT_DATA`（`Range` 型）、`LOOP_CNT`（`Work` 型）、`DEBUG_VAL`（`Text` 型、初期値 `"+125.430000E+00"`）に加え、以下の専用パラメータを定義する。
  * `,PARAM, "ELEM", List, "測定エレメント", "1", "SIGMA"`
* **測定前設定 SCPI**: `:NUMeric:NORMal:NUMber 1;:NUMeric:NORMal:ITEM1 P,$ELEM$`
* **測定要求 SCPI**: `:NUMeric:NORMal:VALue?`
* **シーケンス規約**: ステップ 10 で `Time_Stamp, $TIMESTAMP_EN$` を最優先実行し、ループ内の `Gpib_Receive` 直前に `Gpib_DebugData, "$DEBUG_VAL$"` を配置する。タイムスタンプ有無で `Set_Data` を分岐し、規定回数到達時は `Wait` をスキップして `#FINISH#` で `Time_Stamp, false` ➔ `Exit` とする。

### 実効電圧 (Urms) 測定コマンド（単発・連続統合型）：`COMMAND, "MEAS_VRMS", "RESULT_DATA"`
* **共通パラメータ**: `COUNT`（初期値 `"1"`）、`INTERVAL`（サンプリング周期 ms）、`TIMESTAMP_EN`（`"false"` / `"true"`）、`RESULT_DATA`（`Range` 型）、`LOOP_CNT`（`Work` 型）、`DEBUG_VAL`（`Text` 型、初期値 `"+100.120000E+00"`）に加え、以下の専用パラメータを定義する。
  * `,PARAM, "ELEM", List, "測定エレメント", "1", "SIGMA"`
* **測定前設定 SCPI**: `:NUMeric:NORMal:NUMber 1;:NUMeric:NORMal:ITEM1 U,$ELEM$`
* **測定要求 SCPI**: `:NUMeric:NORMal:VALue?`
* **シーケンス規約**: ステップ 10 で `Time_Stamp, $TIMESTAMP_EN$` を最優先実行し、ループ内の `Gpib_Receive` 直前に `Gpib_DebugData, "$DEBUG_VAL$"` を配置する。タイムスタンプ有無で `Set_Data` を分岐し、規定回数到達時は `Wait` をスキップして `#FINISH#` で `Time_Stamp, false` ➔ `Exit` とする。

### 実効電流 (Irms) 測定コマンド（単発・連続統合型）：`COMMAND, "MEAS_IRMS", "RESULT_DATA"`
* **共通パラメータ**: `COUNT`（初期値 `"1"`）、`INTERVAL`（サンプリング周期 ms）、`TIMESTAMP_EN`（`"false"` / `"true"`）、`RESULT_DATA`（`Range` 型）、`LOOP_CNT`（`Work` 型）、`DEBUG_VAL`（`Text` 型、初期値 `"+1.253000E+00"`）に加え、以下の専用パラメータを定義する。
  * `,PARAM, "ELEM", List, "測定エレメント", "1", "SIGMA"`
* **測定前設定 SCPI**: `:NUMeric:NORMal:NUMber 1;:NUMeric:NORMal:ITEM1 I,$ELEM$`
* **測定要求 SCPI**: `:NUMeric:NORMal:VALue?`
* **シーケンス規約**: ステップ 10 で `Time_Stamp, $TIMESTAMP_EN$` を最優先実行し、ループ内の `Gpib_Receive` 直前に `Gpib_DebugData, "$DEBUG_VAL$"` を配置する。タイムスタンプ有無で `Set_Data` を分岐し、規定回数到達時は `Wait` をスキップして `#FINISH#` で `Time_Stamp, false` ➔ `Exit` とする。

### 電圧・電流測定レンジ設定コマンド：`COMMAND, "SET_RANGE"`
* **パラメータ**:
  * `,PARAM, "VOLT_RANGE", List, "電圧レンジ(V)", "150", "15", "30", "60", "300", "600"`
  * `,PARAM, "CURR_RANGE", List, "電流レンジ(A)", "5", "0.5", "1", "2", "10", "20"`
* **送出 SCPI**: `:INPut:VOLTage:RANGe $VOLT_RANGE$;:INPut:CURRent:RANGe $CURR_RANGE$` 送信後に `Exit`。

### 通信終了コマンド：`COMMAND, "CLOSE"`
* `Gpib_Send, "*CLS"` ➔ `Gpib_Close` ➔ `Exit` を実行する独立終了マクロ。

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
- [ ] `Yoko_WT310E.csv` が **Shift-JIS (CP932) / CRLF** で保存されているか

## 第5節：実機レス実行・再現手順（模擬モード連携）

1. GPIB.exe のメニュー **「環境設定...」→「デバッグ」** を有効化（または Gpib_DebugData 模擬モードを使用）します。
2. Excel で Yoko_WT310E.xlsx を開き、使い方 シートの案内および [GPIB 起動] ボタンで General.csv+Yoko_WT310E.csv を読み込みます。
3. Sheet1 の [START]（C2:C3）または各ステップの [実行]（C 列）をクリックし、実機計測器なしで模擬測定値が結果セルへ出力されることを確認します。
