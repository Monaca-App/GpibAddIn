# コマンドリファレンス：Excel_Jump

## 概要

`Excel_Jump` は、実行中のミニシーケンスを完了し、指定された公開パラメータキー名（`<TargetParamKey>`）に対応する Excel シート上のパラメータセルへ入力された遷移先（セル番地または Excel 名前定義）へ `現在位置`（プログラムカウンタ）を無条件に遷移させる Excel エクステンション共通コマンドです。  
検査モード別の処理スキップ、異常処理後の合流点への遷移、および条件分岐後の共通終了ステップへの移動などに使用します。

> [!NOTE]
> 本コマンドは Excel Interop 非依存の共通コマンドアセンブリ（`Common.Commands.Excel`）として実装されており、解析エンジン層からはフロー制御識別子（`ExcelSequenceFlow.Jump`）と対象公開パラメータの列位置を単方向で返却します。実際のセル番地・名前定義の解決および `現在位置` セルの更新は Excel ブリッジ層（`CommunicationExcelBridgeBase`）が担当します。

---

## 💡 書式・パラメータ仕様

### コマンド構文

```csv
,SEQUENCE, [ステップキー], Excel_Jump, "<TargetParamKey>"
```

### パラメータ（引数）一覧

| 引数位置 | 引数名 | 説明 | 指定方法 / 有効な入力値 |
| :--- | :--- | :--- | :--- |
| 引数1 | `TargetParamKey` | 遷移先（セル番地または Excel 名前定義）が入力されているシート側公開パラメータのキー名（必須）。 | 同一コマンド内で定義された公開パラメータキー名（例: `"DEST_ROW"`、`Work` 型は不可） |

---

## 🔄 特殊置換規約・分岐規約の適用

本コマンドの引数およびシート展開における解釈ルールです。
* **動的置換（`$`）**: 引数 1 はパラメータのキー名そのものを指定します（`"$DEST_ROW$"` のように `$` で囲まれた表記もキー名 `"DEST_ROW"` として解決されます）。
* **ジャンプ先指定（`#`）**: ミニシーケンス内ラベル `#ラベル名#` ではなく、シート側公開パラメータキー名を介して Excel シート行番地／名前定義へ遷移します。（適用可能な引数: 非適用）
* **共通コマンド指定（`@`）**: 本コマンドは外部マクロを呼び出さないため適用されません。（適用可能な引数: 非適用）
* **カンマのエスケープ**: 引数文字列自体にカンマを含める場合は、必ず `","` と二重引用符で囲んで記述します。
* **エイリアス（別名）**: `ExcelJump`
* **公開パラメータキー名指定（`Work` 型除外）**: `COMMAND` ブロック内の `,PARAM` 定義のうち、内部作業用の `Work` 型を除いた外部公開パラメータのキー名（大文字小文字区別なし）を指定します。
* **シート側でのセル番地・名前定義指定**: 対応するシート上のパラメータ下段セルには、遷移先シーケンス行のセル番地（例: `A12`, `$A$12`）または Excel 名前定義（例: `FINAL_STEP`, `RETRY_MEAS`）を指定します。
* **入力規則ドロップダウンの自動付与**: 本コマンドを含むマクロコマンドをシートへ配置すると、`<TargetParamKey>` が指すパラメータ列の下段セルに対し、シート内の単体実行ボタン行番地一覧と有効な Excel 名前定義一覧を統合したドロップダウンリストが自動設定されます。
* **単体実行ボタン押下時の非干渉**: 各行先頭の単体実行（`実行`）ボタンから実行された場合は、制御ブロックの `開始位置`・`現在位置` およびループスタックは変更されません（`Step` 実行および `Start` 一括実行時のみ遷移します）。

---

## 💡 動作例（正しい構文での記述例）

### スクリプト記述例

※ `COMMAND` ブロック配下の子要素行（`PARAM`, `SEQUENCE`）は必ず行頭カンマから開始し、スペースインデントや行末コメント（`;`）は記述しないでください。

```csv
COMMAND, "FLOW_JUMP_FINISH", ""
,PARAM, "DEST_ROW", Text, "ジャンプ先セル/名前定義", "FINAL_STEP"
,SEQUENCE, 010, Excel_Jump, "DEST_ROW"
```

### 実行時の挙動・シート状態変化

* **実行前の状態**: `DEST_ROW` パラメータ列の上段セルに `"ジャンプ先セル/名前定義"`、下段セルに初期値 `"FINAL_STEP"` と遷移先候補ドロップダウンが展開されている状態。
* **実行後の状態**: `Excel_Jump, "DEST_ROW"` により `SequenceFlow = Jump` が返却され、`DEST_ROW` に入力された `"FINAL_STEP"`（または `"A20"` 等）の基準セル番地へ制御ブロックの `現在位置` が更新されます。

---

## 🔄 動作フロー（シーケンス図）

本コマンド実行時における、解析エンジン・`ExcelJumpCommand`・Excel ブリッジ間のインタラクションを示すシーケンス図です。

```mermaid
sequenceDiagram
    autonumber
    participant Bridge as "CommunicationExcelBridgeBase"
    participant Engine as "解析エンジン (ParameterizedSequenceDriver)"
    participant Cmd as "ExcelJumpCommand"
    participant Sheet as "Excel シート (現在位置セル)"

    Bridge->>Engine: ExecuteStepAsync(rowData, cancellationToken)
    Engine->>Cmd: ExecuteAsync(context, args, cancellationToken)
    activate Cmd
    alt TargetParamKey が定義済み公開パラメータキー
        Cmd-->>Engine: AnalysisResult.ExcelJump(resolvedParamNo)
        Note over Engine: ミニシーケンス後続ステップ走査を完了
        Engine-->>Bridge: ExcelStepExecutionResult (Flow=Jump, ParamNo)
        Bridge->>Sheet: 該当パラメータセルの番地/名前定義を解決し現在位置へ書込
    else 未定義キーまたは Work 型パラメータ
        Cmd->>Cmd: エラーログ出力 (_log.LogError)
        Cmd-->>Engine: AnalysisResult.ExcelHalt(...)
        Engine-->>Bridge: ExcelStepExecutionResult (Flow=Halt)
        Bridge->>Sheet: 当該行番地を現在位置に保持して安全停止
    end
    deactivate Cmd
```

---

## 🚫 エラーハンドリング・安全設計（仕様制限）

入力データの異常や実行時エラーに対し、解析エンジンおよびブリッジ層が実行するセーフティ規約です。

1. **未定義・非公開パラメータキー名の指定**:
   - 引数未指定、未定義のキー名、または `Work` 型内部パラメータが指定された場合、`_log.LogError` に記録し `ExcelSequenceFlow.Halt` で直ちに安全停止します。
2. **シート側遷移先の未入力または解決不能**:
   - 該当パラメータセルに入力された番地・名前定義が有効なシーケンス行（下段コマンドセルが非空）を指していない場合、ブリッジ層でエラーログを記録し、発生行番地を `現在位置` に保持したまま安全停止（`Halt`）します。
3. **後方ジャンプによる無限ループ防御**:
   - `Start` 一括実行中に後方行へのジャンプが繰り返された場合でも、`Setting.xml` の `[Sequence] MaxExecutionSteps`（既定値 `10000`）または中断ダイアログ（`CancelDialog`）により確実に停止できます。

---

## 🧪 ユニットテスト仕様

本コマンドクラス（`ExcelJumpCommand.cs`）に実装されている `RunUnitTest()` メソッドが検証するユニットテストの仕様です。

### テスト実行前提条件

* **実行トリガー**: `RunUnitTest()` メソッドの呼び出し
* **有効化条件**: システム全体の最小ログレベル（`ErrorLogger.MinimumLevel`）が `LogLevel.Test` であること
* **検証結果出力**: `_log.LogTest` によるログ出力。検証失敗時は `_log.LogError`、予期せぬ例外発生時は `_log.LogCritical` で記録

### テストケース一覧

| No | テストカテゴリ | テスト条件（入力値） | 期待される結果（出力値） | 検証の目的 / 観点 |
| :---: | :--- | :--- | :--- | :--- |
| **1** | 正常系 | パラメータキー名指定 `("DEST_1")` | `Flow = Jump` かつ `DEST_1` 列へ遷移 | 無条件シート行ジャンプの基本動作検証 |
| **2** | 正常系 | ドル記号付きパラメータキー名指定 `("$DEST_2$")` | `Flow = Jump` かつ `DEST_2` 列へ遷移 | `$` 付きキー名表記の正規化・解決検証 |
| **3** | 異常系 | `Work` 型パラメータキー指定 `("INTERNAL")` | エラーログが出力され `Flow = Halt` が返る | 非公開パラメータ指定に対する防御検証 |
| **4** | 異常系 | 未定義キー／数値指定 `("1")` | エラーログが出力され `Flow = Halt` が返る | 未定義キー入力時の安全停止検証 |
