# BNBGamingCore × Cleanroom / Java 25 compatibility notes

このリポジトリは、Minecraft 1.12.2 / SkyFactory 4.2.4 環境で発生した BNBGamingCore の互換性問題について、再現調査・実行時バイトコード検査・ローカル修正・検証結果を記録するための資料置き場です。

- **非公式資料です。** BNBGamingCore、Cleanroom、SkyFactory 4 の公式プロジェクトではありません。
- **元MODのJAR、改変JAR、元ソースコード、逆コンパイルしたコードは収録していません。**
- ローカル修正版JARのハッシュ値は識別・検証用に記載していますが、JAR本体の再配布は行いません。
- このリポジトリは、まずPrivateで管理します。

## 対象・検証環境

- Minecraft 1.12.2 / SkyFactory 4 4.2.4
- Cleanroom 0.7.19-alpha
- OpenJDK 25.0.2
- BNBGamingCore 1.12.2-0.12.0
- BNBGamingLib 1.12.2-2.17.6
- Triumph 1.12.2-3.19.2
- Topography 1.12.2-1.14.2
- Fugue 0.25.5

この組み合わせ以外での互換性は保証・検証していません。

## 主な調査結果

1. `FunctionManager.func_193059_f()V` 内の `func_193061_h()V` 呼び出しは、検証環境の実行時バイトコードでは `INVOKEVIRTUAL`（opcode 182）。元のBNBGamingCore transformerは `INVOKESPECIAL`（opcode 183）のみを要求していました。
2. FunctionReload transformerが両opcodeを受け入れるローカル修正を適用し、Triumphのイベントハンドラー到達とカスタム関数23件のロードを確認しました。
3. AdvancementCompletion transformerがMCP名 `isDone()Z` のみを探す問題に対し、SRG名 `func_192105_a()Z` も解決するよう修正しました。
4. WorldServerEvents transformerがtickフックを挿入した時点でreturnし、updateEntitiesフックをスキップする制御フロー上の問題を修正しました。
5. probe modを用いたJava 25実行で、20個すべての設定可能Transformerについて変換後クラス内のフック／置換を確認しました。これは全20イベントを購読側まで個別に実動作確認したという意味ではありません。

詳細は [検証報告](docs/VERIFICATION-JA.md)、[変更履歴](docs/CHANGELOG-JA.md)、[Cleanroom公開情報メモ](docs/CLEANROOM-OFFICIAL-INFO-JA.md)、[権利関係の注意](docs/LEGAL-NOTES-JA.md) を参照してください。

## 関連Issue

- [CleanroomMC/Cleanroom #761](https://github.com/CleanroomMC/Cleanroom/issues/761) — FunctionReloadEvent.Post hook injection mismatch

## ローカル修正版JARの識別情報

最終確認したローカルJAR（このリポジトリには収録していません）:

`BNBGamingCore-1.12.2-0.12.0-cleanroom-java25-compat.jar`

SHA-256:

`5634b2fcbf98b70d870c653f546f7dc8fb9d96e9b4bf7f6f2e5b737c45dac09a`

## 権利・ライセンスに関する注意

このリポジトリにはBNBGamingCoreの実行ファイル・ソースコード・改変コードを含めません。BNBGamingCoreおよびその他の第三者プロジェクトに関する著作権・ライセンスは、それぞれの権利者に留保されます。このリポジトリの資料は、元MODの再配布・改変・派生物公開の許可を意味しません。

このリポジトリには包括的なオープンソースライセンスを付与していません。内容の再利用が必要な場合は、事前にリポジトリ所有者へ確認してください。
