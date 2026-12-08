# BNBGamingCore × Cleanroom / Java 25 互換性調査

このリポジトリは、Minecraft 1.12.2 / SkyFactory 4.2.4 環境で発生した BNBGamingCore 1.12.2-0.12.0 の互換性問題について、再現調査・実行時バイトコードの観測・ローカル修正・検証結果を記録する資料置き場です。

**非公式の技術資料です。** BNBGamingCore、Cleanroom、SkyFactory 4の各プロジェクトとは無関係で、公式の承認・保証を受けたものではありません。

## 調査の要点

- 検証環境: Minecraft 1.12.2 / SkyFactory 4 4.2.4 / Cleanroom 0.7.19-alpha / OpenJDK 25.0.2。
- 主な問題: BNBGamingCoreのFunctionReloadEvent.Post transformerはINVOKESPECIALを検索していましたが、検証環境のFunctionManager内の該当呼び出しはINVOKEVIRTUALでした。
- ローカル修正: 対象owner・method name・descriptorの照合を維持したまま、両opcodeを受け入れるよう変更しました。
- 実動作: 修正したフックが実行され、Triumphのイベントハンドラーが正常終了。Triumphのカスタム関数23件の読み込みと、Topographyの初期関数実行を確認しました。
- 全体監査: probe modを用いたJava 25 / Cleanroom実行で、設定可能な20 Transformerすべての変換後クラスに、対応するフックまたは置換が存在することを確認しました。
- 追加修正: AdvancementCompletionのMCP/SRGメソッド名fallback、およびWorldServerEventsの早期return制御フロー問題。

## 文書

- [Issue #761 技術補足（英語）](docs/ISSUE-761-TECHNICAL-SUPPLEMENT.md)
- [検証報告（日本語）](docs/VERIFICATION-JA.md)
- [変更履歴（日本語）](docs/CHANGELOG-JA.md)
- [Cleanroom公式公開情報の整理（日本語）](docs/CLEANROOM-OFFICIAL-INFO-JA.md)
- [第三者権利・再配布に関する注意（英語）](docs/THIRD-PARTY-RIGHTS.md)

## 関連Issue

[CleanroomMC/Cleanroom #761](https://github.com/CleanroomMC/Cleanroom/issues/761)

今回の観測から、Cleanroom自体に不具合があるとは断定していません。直接の原因は、BNBGamingCore側のTransformerがopcodeを厳密に固定していたことです。Cleanroomでこの実行時バイトコード形状が想定どおりか、また推奨される互換性対応があるかをメンテナーに確認しています。

## 収録しないもの

このリポジトリには、BNBGamingCoreの元JAR・改変JAR・元ソースコード・逆コンパイルしたコード・バイナリパッチを含めません。ローカル修正版JARは個人環境に保管し、SHA-256だけを識別情報として記録しています。

## ローカル修正版JARの識別情報

- ファイル名: BNBGamingCore-1.12.2-0.12.0-cleanroom-java25-compat.jar
- SHA-256: 5634b2fcbf98b70d870c653f546f7dc8fb9d96e9b4bf7f6f2e5b737c45dac09a

このハッシュ値はローカル保管物の識別用であり、再配布許可を意味しません。

## 検証上の制約

結果は記載した構成に対するものです。変換後バイトコードにフックが存在することと、全イベントを実際のsubscriber経由で発火させることは別です。変換の確認とイベントのend-to-end実行を区別し、ASM verifierの補助テストにも制約を明記しています。
