# Technical supplement for CleanroomMC/Cleanroom #761

**Purpose:** Supporting technical material for [CleanroomMC/Cleanroom issue #761](https://github.com/CleanroomMC/Cleanroom/issues/761). This report records a reproducible runtime-bytecode mismatch, a local BNBGamingCore-side workaround, and the scope of the subsequent transformer audit.

This is an independent compatibility investigation. It does not claim that Cleanroom itself is defective, and it is not an official statement from any of the projects mentioned.

## 1. Tested environment

| Component | Version / details |
|---|---|
| Minecraft | 1.12.2 |
| Modpack | SkyFactory 4 4.2.4 |
| Loader | Cleanroom 0.7.19-alpha |
| Forge compatibility layer | 14.23.5.2864 |
| Java | Eclipse Adoptium OpenJDK 25.0.2 |
| Operating system | Windows 11 |
| BNBGamingCore | 1.12.2-0.12.0 |
| BNBGamingLib | 1.12.2-2.17.6 |
| Triumph | 1.12.2-3.19.2 |
| Topography | 1.12.2-1.14.2 |
| Fugue | 0.25.5 |

The runtime class dump used for the Java 25 investigation contained 51 class files. The Minecraft classes in that dump had class-file major version 69. This is separate from an earlier Java 8 dump and from the static Cleanroom 0.7.16-alpha source comparison mentioned in the issue history. The actual runtime reproduction and validation described here use Cleanroom 0.7.19-alpha.

## 2. Root cause observed in the unmodified BNBGamingCore

The original BNBGamingCore transformer, ModuleFunctionReloadEventPost, searches FunctionManager.func_193059_f()V for a call to FunctionManager.func_193061_h()V.

The matcher requires an exact invocation opcode:

| | Opcode | Meaning |
|---|---:|---|
| Expected by the original matcher | 183 | INVOKESPECIAL |
| Observed in the tested runtime FunctionManager | 182 | INVOKEVIRTUAL |

Because the opcode is part of the exact instruction match, the original transformer reports:

    Unexpected instruction pattern in method: func_193059_f post in class: net.minecraft.advancements.FunctionManager

The runtime trace with the original JAR showed the matching call as INVOKEVIRTUAL and did not show BNBEventFactory.onFunctionReloadPost in the transformed target method.

This identifies the immediate failure mechanism: the transformer's matcher is too restrictive for the bytecode shape observed in this runtime. The observation by itself does not establish which upstream change or transformation produced that opcode.

## 3. Local workaround and end-to-end result

The local ModuleFunctionReloadEventPost change accepts both INVOKESPECIAL and INVOKEVIRTUAL while retaining the target owner, method name, and descriptor checks.

With the patched build in the same SkyFactory 4.2.4 / Cleanroom 0.7.19-alpha / Java 25.0.2 setup, the instrumented trace confirmed:

1. FunctionManager.func_193059_f()V contains the BNBEventFactory.onFunctionReloadPost hook.
2. BNBEventFactory.onFunctionReloadPost is entered.
3. The event is dispatched to Triumph's CoreEventHandler.onFunctionReloadEventPost.
4. Both the Triumph handler and the BNB event factory method return normally.

The full game log also records the following sequence:

- Loading Custom Functions
- Loaded 23 custom command functions
- Topography running its initial function triumph:start_standard

Thus, in this test setup, accepting the observed opcode restores the FunctionReloadEvent.Post path used by Triumph.

The original and patched traces, plus the full launch log, were retained locally during the investigation. They are not embedded in this repository because the raw files contain machine-specific paths and additional environment details; sanitized copies can be supplied if maintainers need them.

## 4. Broader audit: all 20 configurable transformers

After the FunctionReload failure was isolated, all 20 configurable BNBGamingCore transformer modules were reviewed. In the Java 25 / Cleanroom 0.7.19-alpha test run, a local probe mod activated the nine modules that were not enabled by the ordinary SF4 manifests. A transformed-class dump was then inspected for the expected event calls or replacement calls.

The 20 modules fall into the following groups:

| Activation in the tested setup | Transformer modules |
|---|---|
| Active in the ordinary SF4 profile (11) | advancementBuildEventPre; advancementBuildEventPost; functionReloadEventPost; advancementCriterionCompletedEvent; advancementAboutToLoadEvent; advancementSync; grantCriterionEvent; advancementVisibilityEvent; advancementCompletionEvent; transformStructureVillagePiecesVillage; hurtCameraEffectEvent |
| Activated by the local probe for the all-module run (9) | itemRightClickEvent; buildDamageSourceList; registerWorldEvent; transformMapGenBase; transformMapGenStructure; createChunkGeneratorEvent; worldServerEvents; minecraftServerPostTickEvent; mobSpawningEvent |

**Result:** the transformed runtime classes contained the expected hook or replacement for all 20 configurable modules during the probe-enabled Java 25 run.

This statement is specifically about transformer activation and the presence of the expected hook/replacement in the transformed runtime classes. It is not a claim that all 20 event types were individually triggered and tested through real event subscribers. The FunctionReloadEvent.Post path was traced end-to-end as described above. AdvancementCompletion and AdvancementCriterionCompleted were also separately traced to their Triumph handlers.

Some relevant target coverage from the all-module run:

- transformMapGenStructure: the base class and 13 selected MapGenStructure-derived classes were transformed.
- createChunkGeneratorEvent: 14 selected WorldProvider-related classes were transformed.
- worldServerEvents and mobSpawningEvent: both modified the same WorldServer class; their hook insertions were retained together.
- registerWorldEvent and createChunkGeneratorEvent: both modified WorldProvider-related classes; both sets of hooks were retained.

## 5. Two additional local fixes found during the audit

These two findings are independent of the FunctionReloadEvent.Post failure.

### 5.1 AdvancementCompletion method-name mapping

The original ModuleAdvancementCompletionEvent searched only for the MCP method name isDone()Z. The tested runtime AdvancementProgress class exposed the SRG method name func_192105_a()Z instead.

The local change resolves both method names. In the patched runtime, the completion hook was present, and a separate trace confirmed dispatch to Triumph's handler and normal return.

### 5.2 WorldServerEvents early return

The original ModuleWorldServerEvents transformer returned after successfully inserting the WorldServer tick hook. That control flow skipped the subsequent search for the separate updateEntities target method.

The local change handles the tick and updateEntities methods independently. The transformed WorldServer class contains both onWorldServerTickPre and onWorldServerUpdateEntitiesPre. This insertion was verified in the transformed class; an end-to-end event-subscriber test for UpdateEntities.Pre was not performed.

## 6. Local compatibility JAR identity and scope of changes

The local compatibility JAR is based on BNBGamingCore 1.12.2-0.12.0. Exactly three class files were changed:

1. ModuleFunctionReloadEventPost
2. ModuleAdvancementCompletionEvent
3. ModuleWorldServerEvents

Archive comparison:

| Check | Original | Local compatibility build |
|---|---:|---:|
| JAR entries | 94 | 94 |
| Added entries | — | 0 |
| Removed entries | — | 0 |
| Manifest | Original | Unchanged |
| Modified class files | — | 3 |

SHA-256 of the locally held test JAR:

    5634b2fcbf98b70d870c653f546f7dc8fb9d96e9b4bf7f6f2e5b737c45dac09a

The JAR itself is not distributed from this repository. The hash is provided only to identify the privately held test artifact.

## 7. Supplementary offline verifier tests and limitations

A separate isolation harness applied the original transformer implementations to classes extracted from the Java 25 runtime dump. It also tested both transformation orders for the two pairs of modules that modify the same target class.

A JDK 21-bundled ASM version could not directly read class-file major version 69. For this offline harness only, the class-file header's major-version field was temporarily changed from 69 to 65 before running the transformer and ASM BasicVerifier checks. Method instructions, descriptors, and constant-pool contents were not replaced with those of another Minecraft runtime.

BasicVerifier summary:

- 41 transformed class files
- 1,211 methods analyzed
- 0 verifier errors

This is supplementary structural validation of the instruction sequences and stack behavior. It is not Java 25 JVM class-definition proof. The actual Java 25 runtime probe run and transformed-class dump described in section 4 are separate evidence.

## 8. Questions still open for Cleanroom maintainers

1. Is the INVOKEVIRTUAL call observed in FunctionManager.func_193059_f()V the expected runtime bytecode shape under Cleanroom 0.7.19-alpha?
2. Is there any Cleanroom-specific transformation or compatibility guidance that a legacy Forge Coremod transformer should follow for this case?
3. Do maintainers agree that the immediate fix belongs in BNBGamingCore's matcher (accepting both invocation opcodes), rather than in Cleanroom?

The local workaround restores the tested Triumph function-reload path. The issue remains useful for confirming whether the observed runtime bytecode is expected and whether Cleanroom recommends any additional compatibility handling.

## 9. References

- Upstream issue: https://github.com/CleanroomMC/Cleanroom/issues/761
- BNBGamingCore project and license information: https://www.curseforge.com/minecraft/mc-mods/bnbgamingcore
- BNBGamingCore license page: https://www.curseforge.com/minecraft/mc-mods/bnbgamingcore/license
- Cleanroom source repository: https://github.com/CleanroomMC/Cleanroom
- Cleanroom modpack preparation guide: https://cleanroommc.com/wiki/end-user-guide/preparing-your-modpack

For Japanese-language details, see VERIFICATION-JA.md.
