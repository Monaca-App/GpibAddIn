# コマンドリファレンス：Excel_Select

## 概要

`Excel_Select` は、引数 1 に指定された **1 起算のインデックス番号（`n`）** に応じて、引数 2 以降に列挙された複数のジャンプ先候補の中から **`n` 番目のジャンプ先パラメータキー名** を選択し、対応する Excel シート上のパラメータセルへ入力された遷移先（セル番地または Excel 名前定義）へ `現在位置`（プログラムカウンタ）を分岐遷移させる Excel エクステンション共通コマンドです。  
検査モード・品種番号・測定レンジ・エラーコードなどに応じた **多分岐（`switch` / `Select Case` 相当）** を 1 ステップで簡潔に記述できます。

> [!NOTE]
> 本コマンドは Excel Interop 非依存の共通コマンドアセンブリ（`Common.Commands.Excel`）として実装されており、解析エンジン層からはフロー制御識別子（`ExcelSequenceFlow.Jump` または `Next`）と選択された公開パラメータ列位置を単方向で返却します。実際のセル番地・名前定義の解決および `現在位置` セルの更新は Excel ブリッジ層（`CommunicationExcelBridgeBase`）が担当します。

---

## 💡 書式・パラメータ仕様

### コマンド構文

```csv
,SEQUENCE, [ステップキー], Excel_Select, "<SelectIndex>", "<TargetParamKey1>", "[TargetParamKey2]", ...
```

### パラメータ（引数）一覧

| 引数位置 | 引数名 | 説明 | 指定方法 / 有効な入力値 |
| :--- | :--- | :--- | :--- |
| 引数1 | `SelectIndex` | ジャンプ先候補を選択する 1 起算のインデックス番号 `n`（必須）。`n = 1` で引数 2、`n = 2` で引数 3、...、`n = k` で引数 `k + 1` を選択します。 | `1` 以上の整数（`"1"`, `"2"`, ...、16 進 `0x` / 2 進 `0b` 可）または `$PARAMキー$` 置換 |
| 引数2 | `TargetParamKey1` | `n = 1` のときに遷移するジャンプ先（セル番地または Excel 名前定義）を保持する公開パラメータキー名（必須）。 | 定義済み公開パラメータのキー名（例: `"DEST_1"`、`Work` 型は不可） |
| 引数3以降 | `TargetParamKey2` ... | `n = 2` 以降のときに遷移するジャンプ先を保持する公開パラメータキー名（任意・可変長、個数制限なし）。 | 定義済み公開パラメータのキー名（例: `"DEST_2"`, `"DEST_3"`） |

---

## 🔄 特殊置換規約・分岐規約の適用

本コマンドの引数およびシート展開における解釈ルールです。
* **動的置換（`$`）**: 引数 1（`SelectIndex`）内で `$PARAMキー$` のように記述すると、実行時に変数プール（`PARAM`）の値へ動的置換されたうえで整数パースされます。（適用可能な引数: 引数 1 `SelectIndex`）
* **ジャンプ先パラメータキー指定**: 引数 2 以降には、同一 `COMMAND` ブロック内で定義した **公開パラメータのキー名** （`Work` 型以外、例: `"DEST_1"`）を指定します（大文字小文字は区別しません）。
* **共通コマンド指定（`@`）**: 本コマンドは外部マクロを呼び出さないため適用されません。（適用可能な引数: 非適用）
* **カンマのエスケープ**: 引数文字列自体にカンマを含める場合は、必ず `","` と二重引用符で囲んで記述します。
* **エイリアス（別名）**: `ExcelSelect`
* **シート側でのセル番地・名前定義指定**: 対応するシート上の各パラメータ下段セルには、遷移先シーケンス行のセル番地（例: `A12`, `$A$12`）または Excel 名前定義（例: `MODE_A`, `MODE_B`, `MODE_C`）を指定します。
* **入力規則ドロップダウンの自動付与**: 本コマンドを含むマクロコマンドをシートへ配置すると、引数 2 以降で参照されているすべてのジャンプ先パラメータ列の下段セルに対し、シート内の単体実行ボタン行番地一覧と有効な Excel 名前定義一覧を統合したドロップダウンリストが自動設定されます。
* **単体実行ボタン押下時の非干渉**: 各行先頭の単体実行（`実行`）ボタンから実行された場合は、制御ブロックの `開始位置`・`現在位置` およびループスタックは変更されません（`Step` 実行および `Start` 一括実行時のみ遷移します）。

---

## 💡 動作例（正しい構文での記述例）

### スクリプト記述例

※ `COMMAND` ブロック配下の子要素行（`PARAM`, `SEQUENCE`）は必ず行頭カンマから開始し、スペースインデントや行末コメント（`;`）は記述しないでください。

```csv
COMMAND, "FLOW_SELECT_MODE", ""
,PARAM, "MODE_NO", Number, "モード番号(1-3)", "1"
,PARAM, "DEST_1", Text, "モード1遷移先", "MODE_A"
,PARAM, "DEST_2", Text, "モード2遷移先", "MODE_B"
,PARAM, "DEST_3", Text, "モード3遷移先", "MODE_C"
,SEQUENCE, 010, Excel_Select, "$MODE_NO$", "DEST_1", "DEST_2", "DEST_3"
```

### 実行時の挙動・シート状態変化

* **実行前の状態**:
  * `MODE_NO` 列にモード番号（例: `2`）が入力されている。
  * `DEST_1`〜`DEST_3` 列にそれぞれのジャンプ先（`MODE_A` / `MODE_B` / `MODE_C` またはセル番地）が入力され、各列の下段セルに遷移先候補ドロップダウンが自動付与されている。
* **実行後の状態**:
  * `MODE_NO = 1` の場合：引数 2（`"DEST_1"`）が選択され、`DEST_1`（`MODE_A`）へ `現在位置` が更新されます。
  * `MODE_NO = 2` の場合：引数 3（`"DEST_2"`）が選択され、`DEST_2`（`MODE_B`）へ `現在位置` が更新されます。
  * `MODE_NO = 3` の場合：引数 4（`"DEST_3"`）が選択され、`DEST_3`（`MODE_C`）へ `現在位置` が更新されます。
  * `MODE_NO` が `0` 以下・`4` 以上・非数値の場合：ジャンプせず次のシーケンス行を実行します。

---

## 🔄 動作フロー（シーケンス図）

本コマンド実行時における、解析エンジン・`ExcelSelectCommand`・Excel ブリッジ間のインタラクションを示すシーケンス図です。

```mermaid
sequenceDiagram
    autonumber
    participant Bridge as "CommunicationExcelBridgeBase"
    participant Engine as "解析エンジン (ParameterizedSequenceDriver)"
    participant Cmd as "ExcelSelectCommand"
    participant Sheet as "Excel シート (現在位置セル)"

    Bridge->>Engine: ExecuteStepAsync(rowData, cancellationToken)
    Engine->>Cmd: ExecuteAsync(context, args, cancellationToken)
    activate Cmd
    alt 1 <= SelectIndex <= 候補数 かつ 選択先パラメータキーが有効
        Cmd-->>Engine: AnalysisResult.ExcelJump(resolvedParamNo)
        Note over Engine: ミニシーケンス後続ステップ走査を完了
        Engine-->>Bridge: ExcelStepExecutionResult (Flow=Jump, ParamNo)
        Bridge->>Sheet: 該当パラメータセルの番地/名前定義を解決し現在位置へ書込
    else インデックスが 0 以下・範囲外・非数値・マクロ未解決
        Cmd->>Cmd: 警告ログ出力 (_log.LogWarning)
        Cmd-->>Engine: AnalysisResult.Success(...) (Flow=Next)
        Engine-->>Bridge: ExcelStepExecutionResult (Flow=Next)
        Bridge->>Sheet: ジャンプせず次のシーケンス行へ進行
    else 選択されたジャンプ先パラメータキーが未定義または Work 型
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

1. **不正な選択インデックスの指定（フォールスルー動作）**:
   - 引数 1 が空、`0` 以下の整数、整数変換できない文字列、または未定義の `$PARAM$` 置換であった場合、`_log.LogWarning` に警告を記録したうえで **ジャンプせず次の行を実行** （`ExcelSequenceFlow.Next`）します。
2. **選択インデックスの範囲外指定（フォールスルー動作）**:
   - 引数 1 の値 `n` が引数 2 以降に列挙されたジャンプ先候補の個数を超過した場合、`_log.LogWarning` に警告を記録したうえで **ジャンプせず次の行を実行** （`ExcelSequenceFlow.Next`）します（`switch` 文の `default` 相当として直下行にデフォルト処理を記述できます）。
3. **選択されたジャンプ先パラメータキーの未定義・解決不能**:
   - 選択された引数（引数 `n + 1`）がカレントコマンドの公開パラメータキー（`Work` 型以外）として見つからない場合、またはシート側の該当パラメータセルが有効なシーケンス行を指していない場合、エラーログを記録し発生行番地を `現在位置` に保持したまま安全停止（`Halt`）します。
4. **後方ジャンプによる無限ループ防御**:
   - `Start` 一括実行中に後方行へのジャンプが繰り返された場合でも、`Setting.xml` の `[Sequence] MaxExecutionSteps`（既定値 `10000`）または中断ダイアログ（`CancelDialog`）により確実に停止できます。

---

## 🧪 ユニットテスト仕様

本コマンドクラス（`ExcelSelectCommand.cs`）に実装されている `RunUnitTest()` メソッドが検証するユニットテストの仕様です。

### テスト実行前提条件

* **実行トリガー**: `RunUnitTest()` メソッドの呼び出し
* **有効化条件**: システム全体の最小ログレベル（`ErrorLogger.MinimumLevel`）が `LogLevel.Test` であること
* **検証結果出力**: `_log.LogTest` によるログ出力。検証失敗時は `_log.LogError`、予期せぬ例外発生時は `_log.LogCritical` で記録

### テストケース一覧

| No | テストカテゴリ | テスト条件（入力値） | 期待される結果（出力値） | 検証の目的 / 観点 |
| :---: | :--- | :--- | :--- | :--- |
| **1** | 正常系 | `("1", "DEST_1", "DEST_2", "DEST_3")` | `Flow = Jump` かつ `DEST_1` 列へ遷移 | `n = 1` で 1 番目のジャンプ先（引数 2）が選ばれることの検証 |
| **2** | 正常系 | `("$SEL_NO$", "DEST_1", "DEST_2", "DEST_3")`（`SEL_NO = "2"`） | `Flow = Jump` かつ `DEST_2` 列へ遷移 | `$PARAM$` 展開による 2 番目のジャンプ先（引数 3）選択検証 |
| **3** | 正常系 | `("3", "DEST_1", "DEST_2", "DEST_3")` | `Flow = Jump` かつ `DEST_3` 列へ遷移 | `n = 3` で 3 番目のジャンプ先（引数 4）が選ばれることの検証 |
| **4** | 境界・フォールスルー | `("0", "DEST_1", "DEST_2")` | 警告ログが出力され `Flow = Next`（ジャンプなし）が返る | 1 未満のインデックス指定時に次行継続することの検証 |
| **5** | 境界・フォールスルー | `("4", "DEST_1", "DEST_2")` | 警告ログが出力され `Flow = Next`（ジャンプなし）が返る | 候補数超過（範囲外）インデックス指定時に次行継続することの検証 |
| **6** | 異常入力・フォールスルー | `("ABC", "DEST_1", "DEST_2")` | 警告ログが出力され `Flow = Next`（ジャンプなし）が返る | 非数値インデックス指定時に次行継続することの検証 |
