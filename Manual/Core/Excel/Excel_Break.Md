# コマンドリファレンス：Excel_Break

## 概要

`Excel_Break` は、実行コンテキストに応じて **① シート行反復ループ（[`Excel_Loop`](./Excel_Loop.Md) 〜 [`Excel_Next`](./Excel_Next.Md)）からのスタック解放付き早期脱出** 、または **② `Start` 一括実行中のブレークポイント一時中断（`Stepping` 待機状態への遷移）** を行う Excel エクステンション共通コマンドです。

> [!NOTE]
> ループ途中で [`Excel_Jump`](./Excel_Jump.Md) によりループ外へ飛び出すとループフレームがスタックに残りますが、`Excel_Break` を使用することで最上位フレームを確実に Pop 解放して外側のループ構造を正しく保ちます。また、ループ外で実行した場合は再開先番地を `現在位置` に保持したまま `Start` 連続実行を一時中断するため、実機状態を確認してから `Step` または `Start` でそのまま再開できます。

---

## 💡 書式・パラメータ仕様

### コマンド構文

```csv
,SEQUENCE, [ステップキー], Excel_Break, "[ExitJumpParamKey]"
```

### パラメータ（引数）一覧

| 引数位置 | 引数名 | 説明 | 指定方法 / 有効な入力値 |
| :--- | :--- | :--- | :--- |
| 引数1 | `ExitJumpParamKey` | 脱出先または再開先のシート行を保持する公開パラメータキー名（任意・省略可）。 | 定義済み公開パラメータキー名（例: `"EXIT_DEST"`）または省略 |

---

## 🔄 特殊置換規約・分岐規約の適用

本コマンドにおける実行コンテキスト別の動作ルールです。
* **動的置換（`$`）**: 引数 1 は公開パラメータのキー名を指定します（`"$EXIT_DEST$"` のように `$` 付き表記もキー名 `"EXIT_DEST"` として解決されます）。
* **ジャンプ先指定（`#`）**: ミニシーケンス内ラベル `#ラベル名#` ではなく、公開パラメータキー名を介して脱出先シート行を指定します。（適用可能な引数: 非適用）
* **共通コマンド指定（`@`）**: 本コマンドは外部マクロを呼び出さないため適用されません。（適用可能な引数: 非適用）
* **カンマのエスケープ**: 引数文字列自体にカンマを含める場合は、必ず `","` と二重引用符で囲んで記述します。
* **エイリアス（別名）**: `ExcelBreak`
* **ループ実行中かつ脱出先が解決可能な場合**: 最上位のループフレームを Pop 解放し、`ExitJumpParamKey` の解決番地（省略時は [`Excel_Loop`](./Excel_Loop.Md) の第 2 引数で登録された既定脱出先番地）へ `現在位置` を更新して実行を継続します。
* **ループ外または脱出先未指定の場合（ブレークポイント一時中断）**: ループ中であれば最上位フレームを Pop したうえで、再開先番地（または `targetRow + 2`）を `現在位置` に設定し、`Start` 連続ループのみを一時中断します。

---

## 💡 動作例（正しい構文での記述例）

### スクリプト記述例

※ `COMMAND` ブロック配下の子要素行（`PARAM`, `SEQUENCE`）は必ず行頭カンマから開始し、スペースインデントや行末コメント（`;`）は記述しないでください。

```csv
COMMAND, "POLL_READY_OR_BREAK", "RESP"
,PARAM, "EXIT_DEST", Text, "完了時脱出先", "POST_LOOP"
,PARAM, "RESP", Work, "受信応答", ""
,SEQUENCE, 010, Gpib_Send, "STATUS?"
,SEQUENCE, 020, Gpib_Receive, "RESP"
; RESP が "READY" と一致すれば次行 (Excel_Break) へ進み、不一致なら #CONTINUE_LOOP# へ分岐
,SEQUENCE, 030, Judge, "EQU", "$RESP$", "READY", #CONTINUE_LOOP#
,SEQUENCE, 040, Excel_Break, "EXIT_DEST"
,SEQUENCE, #CONTINUE_LOOP#, Exit
```

### 実行時の挙動・シート状態変化

* **実行前の状態**: シート上の第 1 公開パラメータに脱出先 `"POST_LOOP"` が設定され、シート行反復ループが実行中である状態。
* **実行後の状態**: 応答が `"READY"` 以外のときは `#CONTINUE_LOOP#` へ分岐してポーリングを継続し、`"READY"` になった時点で `Excel_Break, "EXIT_DEST"` によりループフレームが Pop 解放され `"POST_LOOP"` のシート行へ即座に脱出します。

---

## 🔄 動作フロー（シーケンス図）

本コマンド実行時における、解析エンジン・`ExcelBreakCommand`・Excel ブリッジ間のインタラクションを示すシーケンス図です。

```mermaid
sequenceDiagram
    autonumber
    participant Bridge as "CommunicationExcelBridgeBase"
    participant Engine as "解析エンジン (ParameterizedSequenceDriver)"
    participant Cmd as "ExcelBreakCommand"
    participant Stack as "シート単位ループスタック"

    Bridge->>Engine: ExecuteStepAsync(rowData, cancellationToken)
    Engine->>Cmd: ExecuteAsync(context, args, cancellationToken)
    activate Cmd
    Cmd-->>Engine: AnalysisResult.ExcelBreak(resolvedExitParamNo)
    deactivate Cmd
    Engine-->>Bridge: ExcelStepExecutionResult (Flow=Break, ParamNo)
    alt ループスタック非空 かつ 脱出先 (ParamNo または frame.ExitTarget) あり
        Bridge->>Stack: Pop() 最上位フレーム解放
        Bridge->>Bridge: 脱出先番地を現在位置へ設定し実行継続
    else ループ外 または 脱出先省略 (ブレークポイント一時中断)
        opt ループスタック非空
            Bridge->>Stack: Pop() 最上位フレーム解放
        end
        Bridge->>Bridge: 再開先番地 (または targetRow + 2) を現在位置に保持して Start 一時中断
    end
```

---

## 🚫 エラーハンドリング・安全設計（仕様制限）

入力データの異常に対し、解析エンジンおよびブリッジ層が実行するセーフティ規約です。

1. **未定義・非公開パラメータキー名の指定**:
   - `ExitJumpParamKey` に未定義キーや `Work` 型内部パラメータが指定された場合、`_log.LogError` に記録し `ExcelSequenceFlow.Halt` で安全停止します。
2. **指定された脱出先セルが解決不能な場合**:
   - `ExitJumpParamKey`（または `Excel_Loop` 側の既定脱出先）に未定義の名前や空行番地が入力されている場合、ブリッジ層でエラーログを記録し安全停止（`Halt`）します。

---

## 🧪 ユニットテスト仕様

本コマンドクラス（`ExcelBreakCommand.cs`）に実装されている `RunUnitTest()` メソッドが検証するユニットテストの仕様です。

### テスト実行前提条件

* **実行トリガー**: `RunUnitTest()` メソッドの呼び出し
* **有効化条件**: システム全体の最小ログレベル（`ErrorLogger.MinimumLevel`）が `LogLevel.Test` であること
* **検証結果出力**: `_log.LogTest` によるログ出力。検証失敗時は `_log.LogError`、予期せぬ例外発生時は `_log.LogCritical` で記録

### テストケース一覧

| No | テストカテゴリ | テスト条件（入力値） | 期待される結果（出力値） | 検証の目的 / 観点 |
| :---: | :--- | :--- | :--- | :--- |
| **1** | 正常系 | 引数省略で実行 | `Flow = Break` かつ `TargetParamNumber = 0` が返る | ブレークポイント中断・既定脱出の基本検証 |
| **2** | 正常系 | 脱出先キー名指定（`"EXIT_DEST"`） | `Flow = Break` かつ `EXIT_DEST` 列へ解決 | 明示脱出先パラメータキー名指定の検証 |
| **3** | 異常系 | 未定義キー／数値指定（`"2"`） | エラーログが出力され `Flow = Halt` が返る | 未定義パラメータキーに対する防御検証 |
