# 変更履歴

## Cleanroom / Java 25 compatibility build（v2最終化）

元の BNBGamingCore 1.12.2-0.12.0 をベースとするローカル修正版で、次の3 Transformerクラスのみを変更しました。

1. ModuleFunctionReloadEventPost
   - 対象呼び出しのopcode照合で INVOKESPECIAL と INVOKEVIRTUAL の両方を許容。
   - Java 25 / Cleanroom 0.7.19-alphaの実行時FunctionManagerでフック挿入を確認。

2. ModuleAdvancementCompletionEvent
   - MCP名 isDone()Z に加えてSRG名 func_192105_a()Z を解決。

3. ModuleWorldServerEvents
   - WorldServerのtickとupdateEntitiesを別々に検索し、それぞれにpreフックを挿入。
   - 元実装でtickフック挿入後に早期returnしていた問題を修正。

### パッケージ比較

- 元JARのエントリー数: 94
- 修正版JARのエントリー数: 94
- 追加／削除エントリー: なし
- Manifest: 元JARと同一
- 内容変更クラス: 3

### 検証

- Java 25 / Cleanroom 0.7.19-alpha / SkyFactory 4 4.2.4で起動・新規ワールド作成・Triumph関数ロードを確認。
- FunctionReloadEvent.PostとAdvancementCompletionEventのハンドラー到達・正常終了をトレース。
- probe modを使用して全20個の設定可能Transformerについて変換後フック／置換を確認。
- 全20種類の購読側イベントを個別に発火させた完全な機能試験ではない。詳細は VERIFICATION-JA.md を参照。

この修正版はBNBGamingCore公式リリースではありません。元MODのバイナリやソースコードはこのリポジトリに含めていません。
