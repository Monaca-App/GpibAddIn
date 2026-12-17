# サンプルガイド：Monaca_FullLine_Integration_Sample

> **生成AI**: Antigravity (Gemini 4 Carbon (Medium))

## 1. 概要・同梱ファイル一覧および参照ドキュメント

本サンプルは、Monaca シリーズ全 4 AddIn（**GPIB・Term・Vision・DB**）と共通基盤（**C-1〜C-3**）を一気通貫で連携させる **複合連携フルライン・サンプル** です。すべてのステップを各エミュレータまたはオフライン模擬モードで実機なしに完走でき、現場 PC への一括展開見本となる .monacapack.zip も同梱しています。

### 同梱ファイル
* Monaca_FullLine_Integration_Sample.csv: 4 製品横断フルライン統合サンプルスクリプト（Shift-JIS / CRLF）
* Monaca_FullLine_Integration_Sample.xlsx: 4 製品環境起動ボタン・実行シーケンス収録 Excel ブック（ActiveX ボタン配置済）
* Monaca_FullLine_Integration_Sample_prompt.md: 本ガイド兼 AI 自動生成指示書（UTF-8 BOM / CRLF）
* Monaca_FullLine_Pack.monacapack.zip: 現場 PC 移行パック見本（各製品の正規ローダ互換 XML：Vision/CamTop.xml・DB/Line1_SQLite.xml・Term/PLC_MC3E.xml・GPIB/ADCMT_7461A_Sim.xml＋サンプル CSV 同梱）

### 参照ドキュメント
* 各製品 Excel アドイン取扱説明書（Manual/Apr/{VisionAddIn,DBAddIn,TermAddIn,GpibAddIn}/Excelアドイン取扱説明書.Md）
* 各製品マクロスクリプト取扱説明書

## 2. システム絶対制約（全製品共通）

* 表記言語は日本語標準とし、.csv は **Shift-JIS（CP932・BOM なし）＋ CRLF**、.md / .xml は **UTF-8 with BOM ＋ CRLF** で保存すること。
* すべての製品起動ボタンは --profile=<プロファイル名> 形式で統一し、ローカル絶対パスをハードコードしないこと。
* DPAPI 保護された DB パスワード等は .monacapack.zip インポート後に移行先 PC 上で再入力すること。

## 3. 対象仕様および 4 製品連携フロー

1. **TermAddIn（--profile=PLC_MC3E）**: TermEmulator（MC3E・Port 5002）と連携し、開始ビット ON 待ち → ワーク番号読出 → 完了ビット書込を実行。
2. **GpibAddIn（--profile=ADCMT_7461A_Sim）**: オフライン模擬モードで直流電源 5.0V 出力および DMM 電流計測を実行。
3. **VisionAddIn（--profile=CamTop）**: VisionEmulator（http://127.0.0.1:18080/snapshot.png）から撮像し、基準比較判定＋NG 時 ZOOM_NG セル貼付を実行。
4. **DBAddIn（--profile=Line1_SQLite）**: 計測・検査結果テーブルを Db_BulkInsertRange で 1 トランザクション一括登録し、SPC 管理図（UCL/LCL）を更新。
5. **実行時間プロファイラ（C-2）**: SequenceStepProfiler により各ステップの所要時間（ms）と上位ボトルネックをヒートマップ色分け出力。

## 4. 実装すべき COMMAND ブロックと設計仕様

* **Monaca_FullLine_Integration_Sample**（戻り値キー: RESULT）:
  * PARAM: LOT_NO（Text・"LOT2026-FL01"）、PLC_PROFILE（Text・"PLC_MC3E"）、GPIB_PROFILE（Text・"ADCMT_7461A_Sim"）、VISION_PROFILE（Text・"CamTop"）、DB_PROFILE（Text・"Line1_SQLite"）、RESULT（Text・""）。
  * SEQUENCE: Param_Set による統合結果初期化、Wait 同期、Exit 終了。

## 5. 実機レス実行・移行パック展開手順

1. MonacaMigrationPackService.ImportPack で Monaca_FullLine_Pack.monacapack.zip を Desktop\Monaca\ 配下へ展開します。
2. TermEmulator・VisionEmulator・DbEmulator を起動し、GpibAddIn はオフライン模擬モードを選択します。
3. Monaca_FullLine_Integration_Sample.xlsx の 使い方 シート上にある 4 製品環境起動ボタン（オプション列 --profile=... 設定済）を押下して各製品を起動します。
4. Sheet1 の [START] を実行し、全工程の合否判定・DB 登録・実行時間プロファイラ集計が完了することを確認します。

## 6. 出力チェックリスト・検証要件

* .csv が Shift-JIS（BOM なし）＋ CRLF、_prompt.md が UTF-8 BOM ＋ CRLF であること。
* Monaca_FullLine_Pack.monacapack.zip 内 4 製品のプロファイル XML が各製品ローダ（GpibDevice / DpapiProfileStore / TermProfileStore / VisionCameraProfileStore）でエラー 0 件で読み込めること。
