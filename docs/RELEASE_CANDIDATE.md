# Rust Music release candidate — 2026-11-29

**Status: NOT RELEASEABLE.** This record starts a release-focused work queue on
`codex/release-candidate-20261129`. It is not a release approval, version tag,
or claim that the current source has passed fresh release validation.

## Candidate source

- Starting branch: `main`
- Starting commit: `8e1e651e225a3f39b0ae54409f3ee98a5f882532`
- Target edition: macOS standalone v1.0 candidate, with Pip-Boy and other
  platform certification tracked separately.
- Release artifacts: none produced or published by this record.

## Release gates

| Gate | Current evidence from repository | Required before release |
| --- | --- | --- |
| Reproducible source and build | Historical offline gate/build evidence exists at older commits; it is not proof for this candidate SHA. | Run `sh scripts/offline-gate.sh` and `sh scripts/build-macos-app.sh` from a clean checkout at the candidate commit; record toolchain, OS, commit, exit status, and artifact hashes. |
| Core playback | The roadmap records operator-confirmed audible GUI playback for a supplied album, while same-file CLI/server route parity and broader acceptance remain open. | Repeat controlled real-FLAC GUI playback on a supported Mac; verify truthful Playing/Paused/Stopped state, queue transitions, and capture sanitized evidence. |
| Output/device reliability | Simulated AudioQueue failure tests exist; physical invalid-device recovery and DAC qualification remain open. | Explicitly decide product claim. For a general macOS release, document supported device behavior and validate unplug/reconnect recovery on real hardware. Do not claim bit-perfect DAC output without physical capture and device negotiation evidence. |
| UX and accessibility | Several UI checks are recorded, but the roadmap marks MAC07 work in progress and VoiceOver acceptance open. | Complete the agreed minimum-window and resize checks, keyboard traversal, VoiceOver review, library/queue/playlist flows, and verify no startup scan/autoplay. |
| Security and dependencies | Project contract requires offline, workspace-local runtime dependencies and no bundled third-party codecs. | Re-run dependency audit and release packaging inspection; confirm no private media, paths, filenames, or credentials enter artifacts. |
| Distribution | Historical builds use local/ad-hoc signing. Developer ID signing and notarization remain open. | Choose distribution model. If public macOS download is intended, sign with Developer ID, notarize, staple, and verify the distributed artifact on a clean Mac. |
| Final review | No release approval is recorded. | Independent engineering review of the exact tagged commit and its evidence; resolve all blockers or explicitly narrow the edition and claims. |

## Execution order

1. Reconcile the current source against the MAC07 roadmap, pass index, and open
   implementation PRs. Do not merge draft PRs or incomplete work merely to
   reduce the queue.
2. Select a single exact candidate commit and run the offline Rust gate plus
   macOS bundle build on macOS.
3. Close the P0 playback route/parity acceptance with a real supported FLAC and
   record the output device and sanitized observations.
4. Complete only the UX and hardware gates required by the chosen edition.
   Keep hardware-specific claims out of the release notes if their gates remain
   open.
5. Decide distribution scope, complete signing/notarization if applicable, and
   review the packaged artifact.
6. Publish only after exact-source evidence and independent review are attached.

## Current blocking items

- This workspace has no checkout of `rust_music` and is Linux, so native macOS
  build, app launch, audio output, VoiceOver, signing, and notarization cannot
  be validated here.
- Repository evidence is dated and spans different source commits. Fresh
  candidate-SHA evidence is mandatory.
- Existing project records explicitly leave CLI/server route parity, broader
  playback acceptance, VoiceOver, physical device recovery, and Developer ID
  distribution unresolved.

## Evidence log

Append entries only after an action actually runs. Include exact source SHA,
environment/toolchain, command or manual procedure, result, and artifact hashes
where relevant. Never infer a pass from source review or a successful older run.
