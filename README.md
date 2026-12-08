# BNBGamingCore compatibility investigation for Cleanroom / Java 25

This repository contains independently collected reproduction notes, runtime-bytecode observations, and validation results for BNBGamingCore 1.12.2-0.12.0 in a Minecraft 1.12.2 / SkyFactory 4.2.4 environment running Cleanroom and Java 25.

**This is an unofficial technical report.** It is not affiliated with or endorsed by the BNBGamingCore, Cleanroom, or SkyFactory 4 projects.

## Scope at a glance

- Runtime under test: Minecraft 1.12.2, SkyFactory 4 4.2.4, Cleanroom 0.7.19-alpha, OpenJDK 25.0.2.
- Primary issue: the BNBGamingCore FunctionReloadEvent.Post transformer expected an INVOKESPECIAL instruction, but the matching call in the tested runtime FunctionManager bytecode was INVOKEVIRTUAL.
- Local workaround: the transformer was changed to accept both invocation opcodes while preserving its owner, method-name, and descriptor checks.
- Runtime outcome: the patched hook was reached, dispatched to Triumph's handler, and returned normally; Triumph loaded 23 custom command functions and Topography ran its initial function.
- Broader audit: all 20 configurable BNBGamingCore transformers were activated in a Java 25 / Cleanroom test run using a local probe mod; the expected hooks or replacements were observed in the transformed runtime classes.
- Additional local fixes: an MCP/SRG method-name fallback in AdvancementCompletion, and an early-return control-flow issue in WorldServerEvents.

## Main documents

- [Issue #761 technical supplement](docs/ISSUE-761-TECHNICAL-SUPPLEMENT.md) — concise English report intended as supporting material for the Cleanroom issue.
- [Japanese validation report](docs/VERIFICATION-JA.md) — environment, complete 20-transformer matrix, test boundaries, and local JAR identification.
- [Japanese change log](docs/CHANGELOG-JA.md) — summary of the three local transformer changes.
- [Cleanroom public information notes](docs/CLEANROOM-OFFICIAL-INFO-JA.md) — official public documentation, kept separate from the runtime observations.
- [Third-party rights and distribution note](docs/THIRD-PARTY-RIGHTS.md) — why no BNBGamingCore binary or source-derived patch is distributed here.
- [Japanese README](README-JA.md).

## Related upstream issue

[CleanroomMC/Cleanroom #761](https://github.com/CleanroomMC/Cleanroom/issues/761)

The issue asks whether the observed FunctionManager bytecode shape is expected under Cleanroom and whether any Cleanroom-specific compatibility action is recommended. The local evidence points to an overly strict matcher in BNBGamingCore; it does not establish that Cleanroom itself is defective.

## What is deliberately not included

This repository does not contain BNBGamingCore's original or modified JAR, its source code, decompiled code, or a binary patch. The local compatibility JAR's SHA-256 is recorded only to identify the privately held test artifact. No download or redistribution is provided.

## Test artifact identity

Locally held artifact (not included in this repository):

- Filename: BNBGamingCore-1.12.2-0.12.0-cleanroom-java25-compat.jar
- SHA-256: 5634b2fcbf98b70d870c653f546f7dc8fb9d96e9b4bf7f6f2e5b737c45dac09a

The tested JAR retained the original 94 archive entries and manifest; exactly three class files were modified. This is a description of the private test artifact, not a claim that redistribution is authorized.

## Important limitations

The results apply to the stated modpack and runtime combination. Observing a hook in transformed bytecode is not the same as exercising every event through a real event subscriber. The report distinguishes transformation verification from end-to-end event execution and documents the limits of the separate ASM verifier tests.

For Japanese-language detail, see the linked validation report.
