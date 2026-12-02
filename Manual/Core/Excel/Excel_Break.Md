# コマンドリファレンス：Excel_Break

## 概要

EExcel_BreakE は、実行コンテキストに応じて **① シート行反復ループ（[EExcel_LoopE](./Excel_Loop.Md) 〜 [EExcel_NextE](./Excel_Next.Md)）からのスタック解放付き早期脱出** 、または **② EStartE 一括実行中のブレークポイント一時中断（ESteppingE 待機状態への遷移）** を行う Excel エクステンション共通コマンドです。

> [!NOTE]
> ループ途中で [EExcel_JumpE](./Excel_Jump.Md) によりループ外へ飛び出すとループフレームがスタックに残りますが、EExcel_BreakE を使用することで最上位フレームを確実に Pop 解放して外側のループ構造を正しく保ちます。また、ループ外で実行した場合は再開先番地を E現在位置E に保持したまま EStartE 連続実行を一時中断するため、実機状態を確認してから EStepE または EStartE でそのまま再開できます。

---

## 💡 書式・パラメータ仕様

### コマンド構文

EEEcsv
,SEQUENCE, [ステップキー], Excel_Break, "[ExitJumpParamKey]"
EEE

### パラメータ（引数）一覧

| 引数位置 | 引数名 | 説明 | 指定方法 / 有効な入力値 |
| :--- | :--- | :--- | :--- |
| 引数1 | EExitJumpParamKeyE | 脱出先または再開先のシート行を保持する公開パラメータキー名（任意・省略可）。 | 定義済み公開パラメータキー名（例: E"EXIT_DEST"E）または省略 |

---

## 🔄 特殊置換規約・分岐規約の適用

本コマンドにおける実行コンテキスト別の動作ルールです。
* **動的置換（E$E）**: 引数 1 は公開パラメータのキー名を指定します（E"$EXIT_DEST$"E のように E$E 付き表記もキー名 E"EXIT_DEST"E として解決されます）。
* **ジャンプ先指定（E#E）**: ミニシーケンス内ラベル E#ラベル名#E ではなく、公開パラメータキー名を介して脱出先シート行を指定します。（適用可能な引数: 非適用）
* **共通コマンド指定（E@E）**: 本コマンドは外部マクロを呼び出さないため適用されません。（適用可能な引数: 非適用）
* **カンマのエスケープ**: 引数文字列自体にカンマを含める場合は、必ず E","E と二重引用符で囲んで記述します。
* **エイリアス（別名）**: EExcelBreakE
* **ループ実行中かつ脱出先が解決可能な場合**: 最上位のループフレームを Pop 解放し、EExitJumpParamKeyE の解決番地（省略時は [EExcel_LoopE](./Excel_Loop.Md) の第 2 引数で登録された既定脱出先番地）へ E現在位置E を更新して実行を継続します。
* **ループ外または脱出先未指定の場合（ブレークポイント一時中断）**: ループ中であれば最上位フレームを Pop したうえで、再開先番地（または EtargetRow + 2E）を E現在位置E に設定し、EStartE 連続ループのみを一時中断します。

---

## 💡 動作例（正しい構文での記述例）

### スクリプト記述例

※ ECOMMANDE ブロック配下の子要素行（EPARAME, ESEQUENCEE）は必ず行頭カンマから開始し、スペースインデントや行末コメント（E;E）は記述しないでください。

EEEcsv
COMMAND, "POLL_READY_OR_BREAK", "RESP"
,PARAM, "EXIT_DEST", Text, "完了時脱出先", "POST_LOOP"
,PARAM, "RESP", Work, "受信応答", ""
,SEQUENCE, 010, Gpib_Send, "STATUS?"
,SEQUENCE, 020, Gpib_Receive, "RESP"
; RESP が "READY" と一致すれば次行 (Excel_Break) へ進み、不一致なら #CONTINUE_LOOP# へ分岐
,SEQUENCE, 030, Judge, "EQU", "$RESP$", "READY", #CONTINUE_LOOP#
,SEQUENCE, 040, Excel_Break, "EXIT_DEST"
,SEQUENCE, #CONTINUE_LOOP#, Exit
EEE

### 実行時の挙動・シート状態変化

* **実行前の状態**: シート上の第 1 公開パラメータに脱出先 E"POST_LOOP"E が設定され、シート行反復ループが実行中である状態。
* **実行後の状態**: 応答が E"READY"E 以外のときは E#CONTINUE_LOOP#E へ分岐してポーリングを継続し、E"READY"E になった時点で EExcel_Break, 1E によりループフレームが Pop 解放され E"POST_LOOP"E のシート行へ即座に脱出します。

---

## 🔄 動作フロー（シーケンス図）

本コマンド実行時における、解析エンジン・EExcelBreakCommandE・Excel ブリッジ間のインタラクションを示すシーケンス図です。

EEEmermaid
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
EEE

---

## 🚫 エラーハンドリング・安全設計（仕様制限）

入力データの異常に対し、解析エンジンおよびブリッジ層が実行するセーフティ規約です。

1. **未定義・非公開パラメータキー名の指定**:
   - EExitJumpParamKeyE に未定義キーや EWorkE 型内部パラメータが指定された場合、E_log.LogErrorE に記録し EExcelSequenceFlow.HaltE で安全停止します。
2. **指定された脱出先セルが解決不能な場合**:
   - EExitJumpParamKeyE（または EExcel_LoopE 側の既定脱出先）に未定義の名前や空行番地が入力されている場合、ブリッジ層でエラーログを記録し安全停止（EHaltE）します。

---

## 🧪 ユニットテスト仕様

本コマンドクラス（EExcelBreakCommand.csE）に実装されている ERunUnitTest()E メソッドが検証するユニットテストの仕様です。

### テスト実行前提条件

* **実行トリガー**: ERunUnitTest()E メソッドの呼び出し
* **有効化条件**: システム全体の最小ログレベル（EErrorLogger.MinimumLevelE）が ELogLevel.TestE であること
* **検証結果出力**: E_log.LogTestE によるログ出力。検証失敗時は E_log.LogErrorE、予期せぬ例外発生時は E_log.LogCriticalE で記録

### テストケース一覧

| No | テストカテゴリ | テスト条件（入力値） | 期待される結果（出力値） | 検証の目的 / 観点 |
| :---: | :--- | :--- | :--- | :--- |
| **1** | 正常系 | 引数省略で実行 | EFlow = BreakE かつ ETargetParamNumber = 0E が返る | ブレークポイント中断・既定脱出の基本検証 |
| **2** | 正常系 | 脱出先キー名指定（E"EXIT_DEST"E） | EFlow = BreakE かつ EEXIT_DESTE 列へ解決 | 明示脱出先パラメータキー名指定の検証 |
| **3** | 異常系 | 未定義キー／数値指定（E"2"E） | エラーログが出力され EFlow = HaltE が返る | 未定義パラメータキーに対する防御検証 |
