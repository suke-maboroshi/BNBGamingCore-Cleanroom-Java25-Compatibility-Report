# Cleanroom公式公開情報の整理（2026-12-08確認）

この文書はCleanroomが公開している情報を整理したものです。Cleanroom公式へ個別に問い合わせた際の非公開・Discord上の回答を転記したものではありません。

## 1. バージョン

2026-12-08に確認した公式ダウンロードページでは、Minecraft 1.12.2向けの0.7.19-alphaが掲載されていました。今回のSkyFactory 4検証環境でもCleanroom 0.7.19-alphaを使用しています。

- 公式ダウンロード: https://download.cleanroommc.com/

## 2. Java

Cleanroom公式GitHub READMEは、CleanroomをJava 25以上で動作するMinecraft 1.12.2向けエコシステムとして説明しています。公式WikiのJVM ArgumentsページもJava 25を最新のテスト済みバージョンとして案内しています。

今回の実行ログではOpenJDK 25.0.2とCleanroom 0.7.19-alphaを確認しています。

- 公式README: https://github.com/CleanroomMC/Cleanroom
- 公式JVM Arguments: https://cleanroommc.com/wiki/end-user-guide/args

## 3. Forge MOD / ASM互換性

公式READMEは旧Forge MODとの互換性をできる限り維持する方針を説明しています。公式WikiのModpack準備ガイドはForge MODの多くが動作する旨を案内する一方、Binary patchingやASM incompatなどの理由で個別に問題となるMODも扱っています。

したがって、一般的なForge MOD互換性の方針は、個々のCoremod／ASM transformerの動作保証を意味しません。今回のBNBGamingCore調査では、公式の一般説明だけで結論を出さず、実際の実行時バイトコードを検査しました。

- 公式Modpack準備ガイド: https://cleanroommc.com/wiki/end-user-guide/preparing-your-modpack
- 公式ダウンロード／バージョン履歴: https://download.cleanroommc.com/

## 4. 今回の調査との関係

BNBGamingCoreはMinecraft本体クラスへASMによるフック／呼び出し置換を行います。今回、Cleanroom 0.7.19-alpha + Java 25.0.2で採取したクラスのうち、Minecraft本体クラスはclass-file major version 69でした。

FunctionReloadEvent.Postについて実測された直接原因は、BNBGamingCore側のTransformerが INVOKESPECIAL のみを要求する一方、対象ランタイムの呼び出しが INVOKEVIRTUAL だったことです。今回のローカル修正はBNBGamingCore側のopcode matcherに両方を許容させています。

この観測から、Cleanroom自体にこの箇所の修正が必要だとは断定していません。実行時opcodeが異なる理由と、Cleanroom側に推奨される互換性上の対応があるかは、CleanroomMC/Cleanroom #761でメンテナーに確認しています。

- Issue: https://github.com/CleanroomMC/Cleanroom/issues/761

## 5. 情報の区別

- **公式公開情報:** 上記の公式README、Wiki、ダウンロードページに記載された内容。
- **今回の実測:** 記載のSF4構成・Java 25.0.2・Cleanroom 0.7.19-alphaで採取したログ／バイトコードの観測。
- **未確認:** CleanroomメンテナーによるBNBGamingCore個別の正式な互換性判断・サポート表明。

この文書はCleanroom公式のBNBGamingCore互換性保証を意味しません。
