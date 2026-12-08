# BNBGamingCore Java 25 / Cleanroom 0.7.19-alpha 検証報告

検証記録日: 2026-12-08  
対象: BNBGamingCore 1.12.2-0.12.0 ベースのローカル互換修正版  
元MODのJAR、改変JAR、元ソースコードはこのリポジトリに含めていません。

## 1. 検証環境

| 項目 | 値 |
|---|---|
| Minecraft | 1.12.2 |
| Modpack | SkyFactory 4 4.2.4 |
| Loader | Cleanroom 0.7.19-alpha |
| Forge互換層 | 14.23.5.2864 |
| CleanMix | 0.10.0 |
| Java | OpenJDK 25.0.2 / Windows 11 |
| BNBGamingCore | 1.12.2-0.12.0ベース、3クラス修正版 |
| BNBGamingLib | 1.12.2-2.17.6 |
| Triumph | 1.12.2-3.19.2 |
| Topography | 1.12.2-1.14.2 |
| Fugue | 0.25.5 |

ユーザー提供の実行時ダンプは51クラスを含み、Minecraft本体クラスのclass-file major versionは69（Java 25）でした。これは以前のJava 8ダンプやCleanroom 0.7.16-alphaの静的ソース比較とは別の証拠です。

## 2. ゲーム起動・SkyFactory 4機能の確認

修正版を導入した起動ログと実行時ダンプで、次を確認しました。

- Cleanroom 0.7.19-alpha / OpenJDK 25.0.2で起動。
- 修正版BNBGamingCoreがCoremodとしてロード。
- Triumphがカスタム関数の読み込みを開始し、23 custom command functionsをロード。
- Topographyが初期関数 triumph:start_standard を実行。
- 新規ワールド作成時にTorch、Coffee、Toasted Bread、Builder's Wandの初期アイテム配布を確認。
- sf4:age1/root の進捗付与を確認。

初期root advancementのtoast／チャット通知が出ないのは、SkyFactory 4の config/triumph/script/sf4/age1/root.txt にある setShowToast(false) と setAnnounceToChat(false) による意図的な抑制でした。BNBGamingCoreの不具合ではありません。

## 3. 全20個の設定可能Transformer

通常のSF4構成で有効な11個に加え、probe modで残り9個も有効化しました。Java 25環境で採取した変換後クラスに、以下のフック／置換が存在することを確認しています。

| # | Transformer | 対象クラス | 確認したフック／置換 |
|---:|---|---|---|
| 1 | advancementBuildEventPre | AdvancementManager | onAdvancementBuildPre |
| 2 | advancementBuildEventPost | AdvancementManager | onAdvancementBuildPost |
| 3 | functionReloadEventPost | FunctionManager | onFunctionReloadPost |
| 4 | advancementCriterionCompletedEvent | PlayerAdvancements | onAdvancementCriterionCompleted |
| 5 | advancementAboutToLoadEvent | AdvancementManager | onAdvancementAboutToLoad |
| 6 | advancementSync | Advancement$Builder | DisplayInfo.read を ExtendedDisplayInfo.read へ置換 |
| 7 | grantCriterionEvent | ICriterionTrigger$Listener | onCriterionGranted |
| 8 | advancementVisibilityEvent | PlayerAdvancements | onAdvancementVisibilityEvent |
| 9 | advancementCompletionEvent | AdvancementProgress | onAdvancementCompletionEvent |
| 10 | transformStructureVillagePiecesVillage | StructureVillagePieces$Village | onVillageGetAverageGroundLevel、onStructureVillageFillBlocksDown |
| 11 | hurtCameraEffectEvent | EntityRenderer | onHurtCameraEffectEvent |
| 12 | itemRightClickEvent | ItemStack | onUseItemRightClick |
| 13 | buildDamageSourceList | DamageSource | onInitDamageSource |
| 14 | registerWorldEvent | WorldProvider | onRegisterWorldPre、onRegisterWorldPost |
| 15 | transformMapGenBase | MapGenBase | onMapGenGenerate |
| 16 | transformMapGenStructure | MapGenStructureと派生クラス | 構造生成・内部判定系フック |
| 17 | createChunkGeneratorEvent | WorldProviderと派生クラス | onCreateChunkGenerator |
| 18 | worldServerEvents | WorldServer | onWorldServerTickPre、onWorldServerUpdateEntitiesPre |
| 19 | minecraftServerPostTickEvent | MinecraftServer | onMinecraftServerPostTickEvent |
| 20 | mobSpawningEvent | WorldServer | onMobSpawningEvent |

**判定:** probe modを含む検証起動で、20/20モジュールの変換後クラスに対応するフック／置換を確認しました。MapGenStructureとWorldProviderでは複数の派生クラスも対象に含まれています。

これは「20個すべてでフック／置換が変換後バイトコードに存在する」という確認です。全20種類のイベントをそれぞれ実ゲームで発火させ、全購読側処理の結果まで個別に試験したという意味ではありません。

### 個別イベント実行まで確認した主な経路

- FunctionReloadEvent.Post: onFunctionReloadPost からTriumphのハンドラーへの到達と正常終了をトレース。カスタム関数23件のロードとTopography初期関数実行もログで確認。
- AdvancementCompletion: onAdvancementCompletionEvent からTriumphハンドラーへの到達・正常終了を確認。
- AdvancementCriterionCompleted: イベント発火とTriumphハンドラー到達をトレース。

WorldServerEvents.UpdateEntities.Pre は変換後クラスへの挿入まで確認しましたが、これを購読する別MOD構成での実イベント発火テストは未実施です。

## 4. 修正内容

### ModuleFunctionReloadEventPost

Java 25の実行時バイトコードでは、FunctionManager.func_193059_f()V 内の func_193061_h()V 呼び出しが INVOKEVIRTUAL（opcode 182）でした。元のTransformerは INVOKESPECIAL（opcode 183）だけを要求していたため、対象命令を見つけられませんでした。

修正版では両opcodeを受け入れ、ターゲットのowner・method name・descriptorによる照合を維持します。

### ModuleAdvancementCompletionEvent

元実装がMCP名 isDone()Z のみを検索していたのに対し、検証環境の実行時クラスはSRG名 func_192105_a()Z を公開していました。修正版では両方を解決します。

### ModuleWorldServerEvents

元実装はtickフックを挿入すると早期returnし、同じWorldServerに存在するupdateEntitiesメソッドの検索・挿入を飛ばす制御フローでした。修正版では両メソッドを独立して処理します。

## 5. 追加の静的検証とその制約

Java 25ダンプ由来クラスへのTransformer分離実行、同一クラスに複数Transformerを適用する順序テスト、ASM BasicVerifierによる検査を行いました。

- BasicVerifier検査: 41クラス、1,211メソッド、エラー0件。
- 分離テスト時に使えるASMはJDK 21内蔵版だったため、major version 69を直接扱えませんでした。検査ではclass-fileヘッダーのmajor version値だけを一時的に65へ変更しました。
- この補助検査は命令列やスタック整合性の検証であり、Java 25 JVMによる実クラス定義・イベント発火の証明とは区別します。

## 6. ローカル修正版JARの識別

ローカルに保管している修正版JARのファイル名:

BNBGamingCore-1.12.2-0.12.0-cleanroom-java25-compat.jar

SHA-256:

5634b2fcbf98b70d870c653f546f7dc8fb9d96e9b4bf7f6f2e5b737c45dac09a

このJARはライセンス／再配布条件を確認できていないため、このリポジトリにはアップロードしていません。ハッシュ値はローカル保管物の識別用です。

元JARとの比較:

- エントリー数: 元94 / 修正版94
- 追加エントリー: 0
- 削除エントリー: 0
- Manifest: 同一
- 内容変更クラス: 3

変更したクラス名:

1. ModuleFunctionReloadEventPost
2. ModuleAdvancementCompletionEvent
3. ModuleWorldServerEvents

## 7. 検証範囲外

- 記載したSF4 4.2.4 / Cleanroom 0.7.19-alpha / OpenJDK 25.0.2以外の組み合わせ。
- 全20イベントの実ゲーム内での購読・発火・副作用の完全な回帰試験。
- ModuleASMAdditionHelper と ModulePerformAdditions の対象外MODによる動的登録の可能性を完全に排除すること。
- Cleanroom公式によるBNBGamingCore個別の互換性保証。

この文書は当該環境で得られた観測・検証結果を記録するものであり、公式サポートや一般的な互換性保証ではありません。
