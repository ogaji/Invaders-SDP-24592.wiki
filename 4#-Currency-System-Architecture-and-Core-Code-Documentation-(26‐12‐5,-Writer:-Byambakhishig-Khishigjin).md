> **Historical snapshot — v0.5.1. Status update: 8 December 2026.** The source links, diagrams, authorship and reports below retain their 5 December baseline. Their pending-review and pending-acceptance statements describe that earlier point in time. [PR #67](https://github.com/ogaji/Invaders-SDP-24592/pull/67) is merged, SCRUM-60 and SCRUM-61 are Done, and [#63](https://github.com/ogaji/Invaders-SDP-24592/issues/63) / [SCRUM-56](https://hancode.atlassian.net/browse/SCRUM-56) are complete. [v1.0.0 changes and final evidence](https://github.com/ogaji/Invaders-SDP-24592/blob/main/docs/RELEASE_1.0.0.md) describe the later implementation, PM verification, approval and deployment. The earlier Not tested results have not been rewritten as tests performed by their original authors.

# V3 — Currency System Architecture and Core Code Documentation

**Snapshot date:** 5 December 2026  
**Writer:** Khishigjin  
**Project:** HanCode — Invaders-SDP-24592  
**Release:** [v0.5.1](https://github.com/ogaji/Invaders-SDP-24592/releases/tag/v0.5.1)  
**Source baseline:** [`b7423cd4ea518921fc7e9f5da8f09b3df2b73f8a`](https://github.com/ogaji/Invaders-SDP-24592/commit/b7423cd4ea518921fc7e9f5da8f09b3df2b73f8a)  
**Previous snapshot:** [V2 — 29 November 2026](https://github.com/ogaji/Invaders-SDP-24592/wiki/3%23-Currency-System-Architecture-and-Core-Code-Documentation-%2826%E2%80%9011%E2%80%9029%2C-Writer%3A-Yeo-minkyung%29), pinned to [`85667465e7a20ce4d3e4c2156a6b3fe2de0f4d4a`](https://github.com/ogaji/Invaders-SDP-24592/commit/85667465e7a20ce4d3e4c2156a6b3fe2de0f4d4a).

> V2 is a historical snapshot and is intentionally not overwritten. This page records the V3 state at the exact v0.5.1 release commit. Source links below use the V3 commit unless explicitly labelled otherwise.

## 1. Scope and evidence standard

V3 follows the November 29 architecture snapshot. It concentrates on changes visible in the v0.5.1 baseline: the Stage 8 Campaign branch and fleet-wide skin themes; per-ship skin persistence; expanded rewards and records; the Campaign pause menu; shared Audio and Controls settings; pause-safe clocks; Give Up settlement; and the v0.5.1 native release packages.

Three evidence types are kept separate:

- **Source inspection:** relationships and behavior described from code at the pinned V3 revision. The relevant files are linked beside each diagram and in the [source map](#12-revision-pinned-source-map).
- **Automated checks:** test and release-check results reported by the merged pull requests and the release workflow. This document does not claim to have run those commands independently.
- **Manual playtest:** all three assigned v0.5.1 reports are available in [Issue #63](https://github.com/ogaji/Invaders-SDP-24592/issues/63) (see §9.3). Each report records only its tester's environment and completed scope; the untested Campaign / boss / last-life-speed and pause cases, plus overall release acceptance, remain open.

The V3 code baseline is the release tag `v0.5.1`, pointing to `b7423cd4ea518921fc7e9f5da8f09b3df2b73f8a`. The preceding Stage 8 / skin work is in [`e5c1eaa97e545c701f6cfdc8ad338517a0f5e615`](https://github.com/ogaji/Invaders-SDP-24592/commit/e5c1eaa97e545c701f6cfdc8ad338517a0f5e615), authored by HyunseungJe and co-authored by tuugy-rvn on 4 December 2026. The pause-menu work is in [`b7423cd4ea518921fc7e9f5da8f09b3df2b73f8a`](https://github.com/ogaji/Invaders-SDP-24592/commit/b7423cd4ea518921fc7e9f5da8f09b3df2b73f8a), authored by tuugy-rvn on 4 December 2026 at 23:00 KST. The V3 release was published on 4 December 2026.

## 2. What changed since V2

| Area | V2 baseline (29 Nov) | V3 baseline (v0.5.1) | Architectural effect |
|---|---|---|---|
| Launcher bootstrap, self-update and game startup | V2 documents a separate launcher process that checks for game releases, installs versioned game JARs and starts `Core` in a child JVM. It does not include the later bootstrap-managed launcher-payload cache and self-update/recovery layer. | Since the V2 baseline, the native-package entry point is `launcher.Bootstrap`. New `LauncherCache`, `LauncherProcess` and `StartupContext` components select and verify launcher payload candidates, check for a newer payload online, start the selected `launcher.Launcher` process, wait for startup acknowledgement and try a verified fallback if startup fails. The running launcher payload then performs game updates and starts `Core` in a separate JVM. The release also ships native Windows x64, macOS Apple Silicon, macOS Intel and Linux x64 packages with Java 17 included. | V3 adds a recoverable launcher self-update layer ahead of the already-existing launcher-to-game process boundary. Launcher-payload recovery and game-version updating are separate flows; the native package provides the stable bootstrap entry point. |
| Campaign progression | Regular Campaign stages are created through `Core` and `GameScreen`. | A previously completed Campaign can branch from the final regular stage to a hidden Stage 8 boss when the player clears that stage with at least two lives. | `Core` now uses persisted prior-clear state and remaining lives to decide whether to create the bonus stage. |
| Boss and rewards | Boss defeats feed reward and record paths. | Stage 8 has a distinct boss type and a 15-Credit reward mapping. Its first defeat unlocks the `Final Boss Down` achievement and the Dreadnought skin. | The Stage 8 boss is represented distinctly in defeat classification and can trigger a one-time achievement reward. |
| Skins and assets | `PlayerAssets` holds Credits, unlocked content and item quantities. | Skin themes declare compatible hulls and unlock sources. `PlayerAssets` also stores an equipped skin per ship; the immutable asset snapshot and save format include this map. | The theme can be owned once while each compatible ship keeps its own equipped selection. |
| Save compatibility and retry | V2 documents asset saves through `FileManager` and run records through `ProfileStore`. | Old asset saves without `equippedSkins` load with an empty skin-selection map. Hangar save failures are visible and can be retried with `R`. | The new optional field is backward-compatible with pre-skin save files; failed Hangar writes have a user-facing retry path. |
| Items and controls | V2's `ItemManager` → `ItemApplier` → `BuffManager` split remains the item architecture. | Timed item effects and associated cooldowns are suspended during pause and their clocks are shifted on resume. The existing Controls settings logic is reused in the pause menu. | Item timing remains consistent across pauses; settings behavior is shared rather than duplicated. |
| Campaign pause | No in-game Campaign pause menu in the V2 snapshot. | `Esc` opens Resume / Settings / Give Up during an active Campaign stage. Audio and Controls settings are available; Gameplay difficulty is not exposed mid-run. | A new `PauseMenu` coordinates menu navigation while `GameScreen` owns the paused game state. |
| Timing and Give Up | Active Campaign stage is the normal run lifecycle. | Pause freezes world updates, BGM, active-play duration and timed effects. Give Up abandons the active run, settles asset changes, skips ScoreScreen and returns to Title. | Run time and in-world timers do not progress during pause; Give Up is treated as abandonment rather than a completed run. |

**Launcher comparison note.** The separate launcher/game process boundary is not new: V2 already documents the launcher payload starting the game in a separate JVM. The change since the pinned V2 commit is the bootstrap layer that updates and recovers the launcher payload itself. At v0.5.1, `launcher.Bootstrap` is the native-package JAR entry point. It assembles current, previous and bundled candidates from `LauncherCache`, checks for a newer launcher release when online, downloads and SHA-256-verifies a newer payload, creates a `StartupContext`, and starts the selected `launcher.Launcher` payload through `LauncherProcess`. The bootstrap waits for startup acknowledgement; if a candidate fails, it is rejected and the next verified candidate is tried. After the payload starts, its existing `Launcher` / `Updater` / `Installation` / `GameRunner` path handles game-version updates and starts `Core` in a separate JVM. The v0.5.1 release also adds the native package matrix. See the pinned sources in §4 and §12, plus [V2's historical launcher flow](https://github.com/ogaji/Invaders-SDP-24592/wiki/3%23-Currency-System-Architecture-and-Core-Code-Documentation-(26%E2%80%9011%E2%80%9029,-Writer:-Yeo-minkyung)#3-main-execution-flows).

## 3. V3 overview code map

The map retains the V2 component boundaries and adds the Stage 8 / skin reward branch and Campaign pause controls. Edge labels state whether a relation is a call, event, data transfer or process launch.

```mermaid
flowchart TB
    subgraph BOOT[Native package and launcher self-update]
        PKG[Native package with bundled runtime]
        BOOTSTRAP[Bootstrap stable entry point]
        CACHE[LauncherCache current / previous / bundled candidates]
        RELEASE[Latest launcher release metadata]
        VERIFY[Download and SHA-256 verify payload]
        CONTEXT[StartupContext handoff]
        PROCESS[LauncherProcess]
        PAYLOAD[Selected launcher payload: launcher.Launcher]
        PKG --> BOOTSTRAP
        BOOTSTRAP -->|loads verified candidates| CACHE
        BOOTSTRAP -.->|online check| RELEASE
        RELEASE -->|newer payload| VERIFY
        VERIFY -->|verified launcher JAR| CACHE
        BOOTSTRAP -->|creates startup handoff| CONTEXT
        BOOTSTRAP -->|starts candidate| PROCESS
        PROCESS -->|child launcher process| PAYLOAD
        PAYLOAD -->|startup acknowledgement| CONTEXT
        PROCESS -.->|startup not acknowledged| BOOTSTRAP
        BOOTSTRAP -->|records rejected payload hash| CACHE
    end

    subgraph LAUNCH[Game update and launch]
        UPDATER[Game Updater]
        INSTALL[Installation]
        RUNNER[GameRunner]
        C[Core main and run]
        PAYLOAD -->|checks game release| UPDATER
        UPDATER -->|downloads / verifies / installs| INSTALL
        PAYLOAD -->|launch request| RUNNER
        RUNNER -->|starts separate game JVM| C
    end

    subgraph GAME[Game process]
        F[Frame and Screen]
        G[GameScreen]
        S[ShopScreen]
        H[HangarScreen]
        PM[PauseMenu]
        DM[DrawManager and SettingsRenderer]
        COMBAT[Ship, enemy formations and BossManager]
        IM[ItemManager]
        IA[ItemApplier]
        BM[BuffManager]
        EP[GameplayEventPublisher]
        ID[ItemDropper]
        SC[ShopController]
        PS[PurchaseSystem]
        C -->|routes destinations| F
        F --> G
        F --> S
        F --> H
        G -->|owns Campaign stage state| PM
        PM -->|renders through| DM
        G -->|updates world| COMBAT
        COMBAT -->|pickup handling| IM
        IM -->|pickup callback| IA
        IA -->|timed effects| BM
        G -.->|publishes defeat events| EP
        G -->|drop handling| ID
        ID -->|creates field items| IM
        S -->|purchase request| SC
        H -->|equip / save request| SC
        SC -->|validates products| PS
    end

    subgraph DATA[Rewards, records and persistence]
        CR[CampaignRewards]
        RW[RewardSystem]
        PA[PlayerAssets]
        PAS[PlayerAssetsState]
        FM[FileManager]
        RS[RecordsService]
        PR[ProfileStore]
        EP -.->|event subscription| CR
        EP -.->|event subscription| RS
        CR -->|Credit settlement| RW
        RW -->|reward data| PA
        PS -->|purchase / unlock| PA
        SC -->|save snapshot| PAS
        PA -->|creates snapshot| PAS
        PAS -->|asset data| FM
        FM -->|restored asset data| PA
        RS -->|profile snapshot| PR
        RS -->|first Stage 8 boss reward callback| SC
    end

    DM -->|draw calls| HUD[GameplayHudRenderer and HUD]
```

**How to read it.** The upper distribution path separates two update layers. `Bootstrap` is the stable entry point and manages launcher-payload candidates, checksum verification, startup handoff and fallback. The selected `launcher.Launcher` payload then performs the existing game-version update/install flow and starts `Core` in a separate JVM. Solid arrows labelled `calls`, `routes`, `launch`, `save`, or `draw` represent control or data operations; dashed arrows represent release lookup or event publication/subscription as labelled. `Core` is the in-game composition point. `FileManager` persists player assets, while `ProfileStore` persists records and achievements.

**Pinned source links:** [Bootstrap](https://github.com/ogaji/Invaders-SDP-24592/blob/b7423cd4ea518921fc7e9f5da8f09b3df2b73f8a/launcher/src/main/java/launcher/Bootstrap.java) · [LauncherCache](https://github.com/ogaji/Invaders-SDP-24592/blob/b7423cd4ea518921fc7e9f5da8f09b3df2b73f8a/launcher/src/main/java/launcher/LauncherCache.java) · [LauncherProcess](https://github.com/ogaji/Invaders-SDP-24592/blob/b7423cd4ea518921fc7e9f5da8f09b3df2b73f8a/launcher/src/main/java/launcher/LauncherProcess.java) · [StartupContext](https://github.com/ogaji/Invaders-SDP-24592/blob/b7423cd4ea518921fc7e9f5da8f09b3df2b73f8a/launcher/src/main/java/launcher/StartupContext.java) · [Launcher](https://github.com/ogaji/Invaders-SDP-24592/blob/b7423cd4ea518921fc7e9f5da8f09b3df2b73f8a/launcher/src/main/java/launcher/Launcher.java) · [Core](https://github.com/ogaji/Invaders-SDP-24592/blob/b7423cd4ea518921fc7e9f5da8f09b3df2b73f8a/src/engine/Core.java) · [GameScreen](https://github.com/ogaji/Invaders-SDP-24592/blob/b7423cd4ea518921fc7e9f5da8f09b3df2b73f8a/src/screen/GameScreen.java) · [PauseMenu Give Up Cancel path](https://github.com/ogaji/Invaders-SDP-24592/blob/b7423cd4ea518921fc7e9f5da8f09b3df2b73f8a/src/screen/PauseMenu.java#L215-L262) · [DrawManager](https://github.com/ogaji/Invaders-SDP-24592/blob/b7423cd4ea518921fc7e9f5da8f09b3df2b73f8a/src/engine/DrawManager.java) · [PlayerAssets](https://github.com/ogaji/Invaders-SDP-24592/blob/b7423cd4ea518921fc7e9f5da8f09b3df2b73f8a/src/currency/PlayerAssets.java) · [FileManager](https://github.com/ogaji/Invaders-SDP-24592/blob/b7423cd4ea518921fc7e9f5da8f09b3df2b73f8a/src/engine/FileManager.java) · [RecordsService](https://github.com/ogaji/Invaders-SDP-24592/blob/b7423cd4ea518921fc7e9f5da8f09b3df2b73f8a/src/records/RecordsService.java).

## 4. Startup, update and launch flow

### 4.1 Runtime sequence

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant Bootstrap
    participant Cache as LauncherCache
    participant Releases as GitHubReleases
    participant Transfer
    participant Context as StartupContext
    participant Process as LauncherProcess
    participant Payload as launcher.Launcher payload
    participant Updater as Game Updater
    participant Install as Installation
    participant Runner as GameRunner
    participant Core
    participant Frame
    participant Screen

    User->>Bootstrap: Open native package entry point
    Bootstrap->>Cache: Read current and previous candidates
    Bootstrap->>Cache: Validate bundled candidate
    alt Online and newer launcher payload exists
        Bootstrap->>Releases: latestLauncher(channel)
        Releases-->>Bootstrap: Launcher release metadata
        Bootstrap->>Transfer: Download payload and checksum file
        Transfer-->>Bootstrap: Payload and checksum
        Bootstrap->>Bootstrap: Verify SHA-256 digest
        Bootstrap->>Cache: Cache verified launcher payload
    else Offline or no newer launcher payload
        Bootstrap->>Cache: Use available verified candidates
    end
    loop Candidates in version order
        Bootstrap->>Context: Create startup handoff
        Bootstrap->>Process: Create and start selected candidate process
        alt Child process can be created
            Process->>Payload: Launch launcher.Launcher in child process
            Payload->>Context: Acknowledge selected version
            Process-->>Bootstrap: awaitStartup(timeout)
            alt Startup acknowledged
                Bootstrap->>Cache: Activate selected candidate
                Note over Payload: The launcher payload continues with game updates
                Payload->>Updater: Check game release and installed version
                alt Game update required and online
                    Updater->>Install: Verify and install game version
                    Install-->>Updater: Installed version / active pointer
                else Offline or already current
                    Updater-->>Payload: Use available local installation
                end
                Payload->>Runner: Start selected game version
                Runner->>Core: Launch Core.main() in game JVM
                Core->>Core: Initialize services and persisted state
                Core->>Frame: Select first screen destination
                Frame->>Screen: Run current screen
                Screen-->>Frame: Return next destination on exit
                Frame-->>Core: Continue destination routing
                Note over Bootstrap,Cache: Candidate accepted. Stop trying further launcher candidates
            else Startup not acknowledged or timed out
                Bootstrap->>Cache: Reject failed candidate hash
                Note over Bootstrap,Cache: Stop the failed child and try the next verified candidate
            end
        else Child process cannot be created
            Note over Bootstrap,Process: Skip this candidate for this attempt. Continue to the next candidate
        end
    end
```

The **separate launcher/game process boundary** and the launcher payload's game-version update/install path are already present in V2. The V3 baseline adds a layer before that existing flow: the native-package JAR starts at `launcher.Bootstrap`, which manages launcher-payload self-update and recovery. `Bootstrap` loads the current and previous cached candidates plus the bundled candidate, filters rejected hashes, and orders the remaining versions. When online, it checks the latest launcher release; if a newer payload exists, it downloads the JAR and checksum, verifies the SHA-256 digest, and adds the verified payload to the candidate list. For each candidate it creates a `StartupContext` handoff and starts the selected JAR through `LauncherProcess` as `launcher.Launcher`. The bootstrap waits for the startup acknowledgement before activating that candidate. If the child process cannot be created (for example, if the Java executable cannot be started), that candidate is skipped for the current attempt and the next candidate is tried. If the child process starts but does not acknowledge startup before the timeout, the bootstrap stops it, records that candidate's hash as rejected, and tries the next verified fallback. Only after a launcher payload has acknowledged startup does its `Launcher` / `Updater` / `Installation` / `GameRunner` flow check, download and install the game version, then start `Core` in a separate game JVM. This distinction explains why replacing an old v0.3.0 launcher is a one-time migration: the newer native package supplies the stable bootstrap entry point and bundled runtime; reusing the same data directory preserves saves.

The v0.5.1 native package matrix is Windows x64 ZIP, macOS Apple Silicon DMG, macOS Intel DMG and Linux x64 archive. Native packages include Java 17 and install the game on first online run. For first-run offline play, the release directs users to the full game ZIP with Java 17 or later.

The release page reports Java 17 checks on Windows, Linux and macOS, smoke tests for all four native packages, and SHA-256 verification for seven release assets. These are release-workflow results, not manual tests performed for this document.

**Pinned source and release links:** [JAR manifest / entry-point configuration](https://github.com/ogaji/Invaders-SDP-24592/blob/b7423cd4ea518921fc7e9f5da8f09b3df2b73f8a/launcher/build.gradle#L34) · [Bootstrap main and run flow](https://github.com/ogaji/Invaders-SDP-24592/blob/b7423cd4ea518921fc7e9f5da8f09b3df2b73f8a/launcher/src/main/java/launcher/Bootstrap.java#L19-L99) · [LauncherCache](https://github.com/ogaji/Invaders-SDP-24592/blob/b7423cd4ea518921fc7e9f5da8f09b3df2b73f8a/launcher/src/main/java/launcher/LauncherCache.java) · [LauncherProcess](https://github.com/ogaji/Invaders-SDP-24592/blob/b7423cd4ea518921fc7e9f5da8f09b3df2b73f8a/launcher/src/main/java/launcher/LauncherProcess.java) · [StartupContext](https://github.com/ogaji/Invaders-SDP-24592/blob/b7423cd4ea518921fc7e9f5da8f09b3df2b73f8a/launcher/src/main/java/launcher/StartupContext.java) · [Launcher payload](https://github.com/ogaji/Invaders-SDP-24592/blob/b7423cd4ea518921fc7e9f5da8f09b3df2b73f8a/launcher/src/main/java/launcher/Launcher.java) · [Updater](https://github.com/ogaji/Invaders-SDP-24592/blob/b7423cd4ea518921fc7e9f5da8f09b3df2b73f8a/launcher/src/main/java/launcher/Updater.java) · [Installation](https://github.com/ogaji/Invaders-SDP-24592/blob/b7423cd4ea518921fc7e9f5da8f09b3df2b73f8a/launcher/src/main/java/launcher/Installation.java) · [GameRunner](https://github.com/ogaji/Invaders-SDP-24592/blob/b7423cd4ea518921fc7e9f5da8f09b3df2b73f8a/launcher/src/main/java/launcher/GameRunner.java) · [v0.5.1 release and package matrix](https://github.com/ogaji/Invaders-SDP-24592/releases/tag/v0.5.1).

### 4.2 Startup class relationship

```mermaid
classDiagram
    class Bootstrap {
      main(args)
      run(args, options, config, original, ...)
    }
    class LauncherCache {
      current()
      previous()
      cache(source, version)
      activate(candidate)
      reject(candidate)
    }
    class StartupContext {
      create(...)
      load()
      acknowledge()
      ready()
    }
    class LauncherProcess {
      awaitStartup(timeout)
      awaitExit()
    }
    class Launcher {
      main(args)
    }
    class Updater {
      refresh(...)
    }
    class Installation
    class GameRunner {
      start(...)
    }
    class Core {
      +main(args)
      +run()
      -playCampaign(...)
    }
    class Frame {
      +setScreen(screen)
    }
    class Screen {
      +initialize()
      +run()
      #update()
      #shouldUpdateBackground()
    }
    class GitHubReleases
    Bootstrap --> LauncherCache : loads and updates candidates
    Bootstrap ..> GitHubReleases : checks latest payload
    Bootstrap --> StartupContext : creates handoff
    Bootstrap --> LauncherProcess : starts and awaits candidate
    LauncherProcess ..> Launcher : starts launcher.Launcher child process
    Launcher --> StartupContext : loads handoff and acknowledges startup
    Launcher --> Updater : checks game release
    Updater --> Installation : verifies and installs game
    Launcher --> GameRunner : starts installed game
    GameRunner ..> Core : starts game JVM
    Core --> Frame : routes screens
    Frame --> Screen : runs current screen
```

This is an interaction map, not an inheritance diagram. `LauncherProcess ..> Launcher` is the launcher-payload child-process launch; `GameRunner ..> Core` is the separate game-JVM launch. `Bootstrap` coordinates launcher-payload selection and recovery, while the selected `Launcher` payload continues with the game updater and installation flow. The `Screen` methods shown here are the methods verified in the pinned source revision.

## 5. Combat and item handling

The V2 item architecture remains in place: `ItemDropper` determines drops; `ItemManager` detects field pickups; `ItemApplier` implements the pickup receiver and applies immediate effects or registers timed effects with `BuffManager`. The V3 pause feature changes how timed effects advance while paused; it does not replace the item pipeline.

```mermaid
flowchart TD
    GS[GameScreen update and collision handling]
    DEF[handleEnemyDefeat / recordEnemyDefeat]
    EVT[GameplayEventPublisher]
    DROP[ItemDropper]
    FIELD[Field item]
    MGR[ItemManager]
    RECV[ItemPickupReceiver]
    APPLY[ItemApplier]
    BUFF[BuffManager]
    HUD[BuffHud and item HUD]

    GS -->|calls| DEF
    DEF -->|publishes defeat event| EVT
    DEF -->|calls drop logic| DROP
    DROP -->|creates| FIELD
    FIELD -->|collision / pickup check| MGR
    MGR -->|pickup callback| RECV
    RECV -->|implemented by| APPLY
    APPLY -->|immediate effect or timed effect registration| BUFF
    BUFF -->|buff state data| HUD
```

Enemy defeat is the point where the game coordinates downstream work. The event stream carries defeat information to reward and record subscribers; item drop handling is a separate direct path from `GameScreen`. In V3, Stage 8 adds `BOSS_STAGE_EIGHT` as a distinct defeated-enemy classification. `RewardSystem` maps it to 15 Credits, while `RecordsService` can recognize the first such defeat as a one-time achievement and invoke the Dreadnought-unlock callback. The Stage 8 boss uses its own attack configuration and boss event data, including the width needed by the full-width boss health bar.

During Campaign pause, the world update loop is suspended. `BuffManager` is paused and its timed effects are not allowed to expire. On resume, `GameScreen` shifts relevant deadlines forward by the paused duration; this includes item/buff timers as well as ship, enemy, boss and special-attack cooldowns. This preserves the remaining effect/cooldown duration instead of consuming it while the pause screen is open.

**Pinned source links:** [GameScreen](https://github.com/ogaji/Invaders-SDP-24592/blob/b7423cd4ea518921fc7e9f5da8f09b3df2b73f8a/src/screen/GameScreen.java) · [BuffManager](https://github.com/ogaji/Invaders-SDP-24592/blob/b7423cd4ea518921fc7e9f5da8f09b3df2b73f8a/src/item/BuffManager.java) · [BossManager](https://github.com/ogaji/Invaders-SDP-24592/blob/b7423cd4ea518921fc7e9f5da8f09b3df2b73f8a/src/boss/BossManager.java) · [BossAttackSystem](https://github.com/ogaji/Invaders-SDP-24592/blob/b7423cd4ea518921fc7e9f5da8f09b3df2b73f8a/src/boss/BossAttackSystem.java) · [Cooldown](https://github.com/ogaji/Invaders-SDP-24592/blob/b7423cd4ea518921fc7e9f5da8f09b3df2b73f8a/src/engine/Cooldown.java) · [RewardSystem](https://github.com/ogaji/Invaders-SDP-24592/blob/b7423cd4ea518921fc7e9f5da8f09b3df2b73f8a/src/currency/RewardSystem.java) · [Stage 8 feature commit](https://github.com/ogaji/Invaders-SDP-24592/commit/e5c1eaa97e545c701f6cfdc8ad338517a0f5e615).

## 6. Rewards, Stage 8 and saved data

### 6.1 Stage 8 unlock and reward path

A Stage 8 attempt is not offered on the first Campaign clear. The player must have a previously recorded Campaign clear before starting the current run, clear the last regular stage (Stage 7), and leave it with at least two lives. If those conditions are not met, the regular Campaign ends normally. This condition is evaluated by the Campaign progression logic in `Core`.

The Stage 8 boss is classified as `BOSS_STAGE_EIGHT`. Its base Credit reward is 15. On the first Stage 8 boss defeat, `RecordsService` records the `STAGE_EIGHT_BOSS` achievement (display name: **Final Boss Down**) and invokes the configured reward callback. `Core.initializeRecords()` wires that callback to `ShopController.grantUnlock(ShipSkin.DREADNOUGHT.getId())`. The Dreadnought skin is an achievement reward, not a Credit purchase. The achievement guard prevents repeat boss defeats from granting the one-time reward again; the unlock is also reapplied when the achievement is loaded from the profile.

The first completed Campaign clear is separately recorded as `FIRST_CAMPAIGN_CLEAR`. That persisted history is what permits the later eligible run to unlock the Stage 8 branch.

### 6.2 Asset and profile persistence

```mermaid
flowchart TD
    subgraph GAMEPLAY[Gameplay reward path]
        E[Defeat event]
        CR[CampaignRewards]
        RW[RewardSystem]
    end
    subgraph ASSETS[Player asset state]
        PA[PlayerAssets]
        SNAP[PlayerAssetsState snapshot]
        FM[FileManager]
    end
    subgraph RECORDS[Profile history]
        RS[RecordsService]
        PS[ProfileStore]
    end
    SHOP[ShopController]
    E -.->|event subscription| CR
    CR -->|settles accrued reward| RW
    RW -->|Credit update| PA
    SHOP -->|purchase or achievement unlock| PA
    PA -->|"snapshot()"| SNAP
    SNAP -->|save / load asset properties| FM
    E -.->|defeat classification and achievement| RS
    RS -->|profile snapshot| PS
    RS -->|first Stage 8 boss reward callback| SHOP
```

The two storage paths remain distinct:

- **Player assets (`FileManager`):** Credit balance, unlocked content, consumable quantities and now the equipped skin ID for each ship. `PlayerAssets.snapshot()` creates a `PlayerAssetsState`; restore applies that validated snapshot to `PlayerAssets`.
- **Run records and achievements (`ProfileStore`):** completed-run records, achievement unlock timestamps and the persisted first-Campaign-clear / Stage 8 boss state. `RecordsService` manages this profile path.

For backward compatibility, `FileManager.loadPlayerAssets()` treats a missing `equippedSkins` property as an empty map, so an older pre-skin asset save can still be loaded. When present, the field is parsed as encoded ship-ID / skin-ID pairs and validated; malformed or duplicate entries are rejected as an I/O error rather than silently accepted. In the Hangar, a failed asset save is surfaced as **Save failed. Press R to retry.** `ShopController.retrySave()` retries the pending write, and the Hangar can display the saved state after success.

### 6.3 Shared skin ownership versus per-ship selection

A `ShipSkin` defines a persistent skin ID, unlock source, price and set of compatible `ShipType` hulls. A shared theme can be owned once and used on every hull listed as compatible; compatibility does not imply that every theme fits every hull. The equipped selection is stored separately for each ship ID in `PlayerAssets.equippedSkins`, rather than as one global selected skin. `HangarScreen` uses the selected ship and its equipped skin to preview and equip a theme. `ShipSprites` chooses the hull-specific visual representation.

This separates three concepts: **ownership** (whether the theme is unlocked), **compatibility** (which hulls can use it), and **equipped selection** (which theme a particular hull currently displays). Cosmetic skin selection is visual and does not change gameplay statistics.

**Pinned source links:** [Core](https://github.com/ogaji/Invaders-SDP-24592/blob/b7423cd4ea518921fc7e9f5da8f09b3df2b73f8a/src/engine/Core.java) · [RecordsService](https://github.com/ogaji/Invaders-SDP-24592/blob/b7423cd4ea518921fc7e9f5da8f09b3df2b73f8a/src/records/RecordsService.java) · [PlayerAssets](https://github.com/ogaji/Invaders-SDP-24592/blob/b7423cd4ea518921fc7e9f5da8f09b3df2b73f8a/src/currency/PlayerAssets.java) · [PlayerAssetsState](https://github.com/ogaji/Invaders-SDP-24592/blob/b7423cd4ea518921fc7e9f5da8f09b3df2b73f8a/src/currency/PlayerAssetsState.java) · [FileManager](https://github.com/ogaji/Invaders-SDP-24592/blob/b7423cd4ea518921fc7e9f5da8f09b3df2b73f8a/src/engine/FileManager.java) · [ShipSkin](https://github.com/ogaji/Invaders-SDP-24592/blob/b7423cd4ea518921fc7e9f5da8f09b3df2b73f8a/src/entity/ShipSkin.java) · [HangarScreen](https://github.com/ogaji/Invaders-SDP-24592/blob/b7423cd4ea518921fc7e9f5da8f09b3df2b73f8a/src/screen/HangarScreen.java) · [ShopController](https://github.com/ogaji/Invaders-SDP-24592/blob/b7423cd4ea518921fc7e9f5da8f09b3df2b73f8a/src/shop/ShopController.java) · [PurchaseSystem](https://github.com/ogaji/Invaders-SDP-24592/blob/b7423cd4ea518921fc7e9f5da8f09b3df2b73f8a/src/shop/PurchaseSystem.java) · [ShipSprites](https://github.com/ogaji/Invaders-SDP-24592/blob/b7423cd4ea518921fc7e9f5da8f09b3df2b73f8a/src/vfx/ShipSprites.java).

### 6.4 Focused class relationships

```mermaid
classDiagram
    class PlayerAssets {
      -balance
      -unlockedContentIds
      -itemQuantities
      -equippedSkins
      +setEquippedSkin(shipId, skinId)
      +snapshot()
      +restore(state)
    }
    class PlayerAssetsState {
      -balance
      -unlockedContentIds
      -itemQuantities
      -equippedSkins
      +getEquippedSkins()
    }
    class FileManager {
      +savePlayerAssets(state, path)
      +loadPlayerAssets(path)
    }
    class ShipSkin {
      +fits(shipType)
      +compatibleWith(shipType)
      +getUnlockSource()
      +getPrice()
    }
    class HangarScreen {
      #update()
      #draw()
      -equipPreviewedSkin()
    }
    class ShopController {
      +purchase(productId)
      +grantUnlock(contentId)
      +retrySave()
      +getEquippedSkin(shipType)
    }
    class PurchaseSystem {
      +purchase(productId)
    }
    class RecordsService {
      +enemyDefeated(runId, eventId, enemyType)
      +completeRun(record, clearedCampaign)
      +hasClearedCampaign()
      +abandonRun(runId)
    }
    class ProfileStore {
      +write(snapshot)
    }
    PlayerAssets --> PlayerAssetsState : snapshot and restore data
    FileManager --> PlayerAssetsState : serializes / parses
    HangarScreen --> ShopController : equip and retry requests
    ShopController --> PurchaseSystem : validates purchase
    ShopController --> PlayerAssets : updates asset state
    ShopController --> FileManager : save callback
    ShipSkin ..> PlayerAssets : skin IDs in per-ship map
    RecordsService --> ProfileStore : profile persistence
    RecordsService ..> ShopController : one-time reward callback
```

The class diagram shows the key persistence and reward responsibilities rather than every field or helper method. `PlayerAssetsState` is the validated snapshot boundary; `FileManager` serializes that state. `RecordsService` and `ProfileStore` are the separate achievement / run-record path.

## 7. Campaign pause, resume, settings and Give Up

### 7.1 Pause eligibility and menu actions

`GameScreen` detects a new `Esc` press and checks `canPause()`. Pause is permitted only after the stage countdown has completed, before the stage is finished, and when the screen is not a custom-level session. The `PauseMenu` root contains **Resume**, **Settings** and **Give Up**. Settings leads to Audio, Controls and Back; it does not expose Gameplay difficulty during a Campaign run. The Give Up confirmation defaults to Cancel.

```mermaid
flowchart TD
    KEY[New Esc key press]
    CHECK{Campaign stage active?}
    PAUSE[GameScreen.enterPause]
    MENU[PauseMenu root]
    RESUME[Resume]
    SETTINGS[Settings]
    AUDIO[Audio settings]
    CONTROLS[Controls settings]
    BACK[Back to pause menu]
    GIVEUP[Give Up]
    CONFIRM{Confirm Give Up?}
    CANCEL[Cancel confirmation]
    END[GameScreen.giveUpCampaign]
    SAVE["Core.resolveAssetSaves(false)"]
    CORE[Core.finishCampaignRun]
    ABANDON[RecordsService.abandonRun]
    TITLE[Destination.TITLE]

    KEY -->|input edge| CHECK
    CHECK -->|yes: not countdown, not finished, not custom| PAUSE
    CHECK -->|no| PLAY[Continue normal gameplay]
    PAUSE -->|opens| MENU
    MENU --> RESUME
    RESUME -->|returns to the active stage| GAMEPLAY[Active Campaign gameplay]
    MENU --> SETTINGS
    SETTINGS --> AUDIO
    SETTINGS --> CONTROLS
    AUDIO --> BACK
    CONTROLS --> BACK
    BACK --> MENU
    MENU --> GIVEUP
    GIVEUP --> CONFIRM
    CONFIRM -->|No| CANCEL
    CANCEL -->|returns to paused root menu; run remains paused| MENU
    CONFIRM -->|Yes| END
    END -->|stage result marked givenUp| SAVE
    SAVE -->|resolve pending asset writes first| CORE
    CORE -->|abandon, not complete| ABANDON
    ABANDON --> TITLE
```

### 7.2 Pause-safe timing and shared settings

`PauseMenu` delegates Audio and Controls interaction to `AudioSettingsController` and `ControlsSettingsController`. Those controllers are also used by the corresponding standalone settings screens, avoiding a second implementation of volume, mute and key-binding behavior. The pause menu handles key-release gating so a held `Esc` or confirm key does not repeatedly switch menu levels. On resume, the active fire key is suppressed until release to prevent an unintended shot.

When pause begins, `GameScreen` records millisecond and nanosecond timestamps, stops the current `RunSession` active segment, pauses `BuffManager`, the orbital annihilator and floating-score HUD, and pauses BGM. The stage's world update loop does not advance while the menu is active. On resume it calculates the paused duration and shifts active deadlines across the affected systems, including player and enemy cooldowns, bonus enemy timers, boss and special-attack cooldowns, particles and HUD notice time. BGM and the paused systems are then resumed. This is why the feature needs coordinated timer handling beyond merely drawing a pause overlay.

### 7.3 Give Up settlement semantics

Cancel closes the confirmation view and returns to the paused root menu; the same Campaign stage remains paused. The player must select **Resume** to continue that stage. Confirming Give Up sets the stage result's `givenUp` flag, ends the stage loop and stops BGM. Before finalizing the run, `Core` calls `resolveAssetSaves(false)` to settle pending asset writes. It then calls `finishCampaignRun()`, which checks `givenUp` before the normal completed-run path, calls `RecordsService.abandonRun(runId)` and returns `Destination.TITLE`. This bypasses `completeRun()` and the ScoreScreen route. The Give Up path therefore does not convert the remaining lives into a completion bonus; only the earned Credit and consumed-item settlement already associated with the stage is retained.

### 7.4 Focused class relationships

```mermaid
classDiagram
    class GameScreen {
      -paused
      -givenUp
      -pausedAtMillis
      -pausedAtNanos
      #update()
      -canPause(countdownFinished)
      -enterPause()
      -resumeFromPause()
      -shiftPausedTimers(deltaMillis, deltaNanos)
      -giveUpCampaign()
      +isGivenUp()
    }
    class PauseMenu {
      +open(inputManager)
      +update(screen, drawManager, inputManager)
      +draw(screen, drawManager)
    }
    class AudioSettingsController {
      +update(screen, drawManager, inputManager, inputDelay)
      +draw(screen, drawManager)
    }
    class ControlsSettingsController {
      +update(screen, drawManager, inputManager, inputDelay)
      +draw(screen, drawManager)
    }
    class AudioControlScreen
    class ControlsSettingsScreen
    class Cooldown {
      +shiftBy(deltaMillis)
    }
    class BuffManager {
      +pause()
      +resume()
      +shiftTimers(deltaMillis)
    }
    class Core {
      -playCampaign()
      ~finishCampaignRun(result, runSession, records, showScoreScreen)
    }
    class RecordsService {
      +abandonRun(runId)
    }
    GameScreen --> PauseMenu : owns and updates
    PauseMenu --> AudioSettingsController : delegates Audio view
    PauseMenu --> ControlsSettingsController : delegates Controls view
    AudioControlScreen --> AudioSettingsController : reuses
    ControlsSettingsScreen --> ControlsSettingsController : reuses
    GameScreen --> BuffManager : pauses and resumes
    GameScreen --> Cooldown : shifts related deadlines
    GameScreen --> Core : returns CampaignStageResult
    Core --> RecordsService : abandonRun on Give Up
```

**Pinned source links:** [GameScreen](https://github.com/ogaji/Invaders-SDP-24592/blob/b7423cd4ea518921fc7e9f5da8f09b3df2b73f8a/src/screen/GameScreen.java) · [PauseMenu](https://github.com/ogaji/Invaders-SDP-24592/blob/b7423cd4ea518921fc7e9f5da8f09b3df2b73f8a/src/screen/PauseMenu.java) · [AudioSettingsController](https://github.com/ogaji/Invaders-SDP-24592/blob/b7423cd4ea518921fc7e9f5da8f09b3df2b73f8a/src/screen/AudioSettingsController.java) · [ControlsSettingsController](https://github.com/ogaji/Invaders-SDP-24592/blob/b7423cd4ea518921fc7e9f5da8f09b3df2b73f8a/src/screen/ControlsSettingsController.java) · [SettingsRenderer](https://github.com/ogaji/Invaders-SDP-24592/blob/b7423cd4ea518921fc7e9f5da8f09b3df2b73f8a/src/engine/SettingsRenderer.java) · [Cooldown](https://github.com/ogaji/Invaders-SDP-24592/blob/b7423cd4ea518921fc7e9f5da8f09b3df2b73f8a/src/engine/Cooldown.java) · [BuffManager](https://github.com/ogaji/Invaders-SDP-24592/blob/b7423cd4ea518921fc7e9f5da8f09b3df2b73f8a/src/item/BuffManager.java) · [Pull Request #65](https://github.com/ogaji/Invaders-SDP-24592/pull/65).

## 8. UI, feedback and input details

The Stage 8 work adds a boss-specific stage configuration, attack patterns and a full-width boss health bar. The `BossEvent` carries boss width so the HUD can present the larger encounter correctly. `GameplayHudRenderer` also received the associated HUD updates. The V3 ancestry includes the HUD notice-layout fix from [commit `0b17d7c`](https://github.com/ogaji/Invaders-SDP-24592/commit/0b17d7c): gameplay notices are rendered in a dedicated HUD area to avoid covering essential gameplay information. The V3 pause menu adds a dimmed overlay and mouse / keyboard selection. The menu key-release logic is part of correctness, not only presentation: it avoids accidentally toggling through menus or firing immediately when resuming.

## 9. Verification and playtest evidence

### 9.1 Source inspection

The architecture and behavior described above were checked against the V3 source tree and the two feature commits:

- [Stage 8, fleet-wide skins, records and persistence — commit `e5c1eaa`](https://github.com/ogaji/Invaders-SDP-24592/commit/e5c1eaa97e545c701f6cfdc8ad338517a0f5e615).
- [Campaign pause, settings reuse, timer shift and Give Up — commit `b7423cd`](https://github.com/ogaji/Invaders-SDP-24592/commit/b7423cd4ea518921fc7e9f5da8f09b3df2b73f8a).
- [v0.5.1 release and distribution notes](https://github.com/ogaji/Invaders-SDP-24592/releases/tag/v0.5.1).

### 9.2 Automated checks reported by the project

The merged [PR #65](https://github.com/ogaji/Invaders-SDP-24592/pull/65) reports that `./gradlew test spotlessCheck` passed, including root tests, standalone suite verification, launcher tests and Spotless checks. It added `PauseMenuTest` for pause input/eligibility, settings, Give Up confirmation, mouse interactions, fire suppression and timer/session freezing, plus `CampaignGiveUpTest` for Campaign-loop termination, run abandonment, ScoreScreen bypass and Title return.

The merged [PR #61](https://github.com/ogaji/Invaders-SDP-24592/pull/61) reports a successful Windows validation using `.\gradlew.bat --offline --console=plain clean check assemble` with Temurin JDK 17.0.21.1; its page records nine checks passed. Its regression coverage includes Stage 8 eligibility, duplicate reward prevention, skin restoration after restart and recovery after an asset-save failure. The PR also records reviewer manual verification of Stage 7 → Stage 8 progression, the boss encounter, achievement and skin unlock. The release page separately reports Java 17 checks across Windows, Linux and macOS; four native-package smoke tests; and SHA-256 verification for seven release assets.

These are project-reported automated and release checks. They are not represented here as commands personally run by the V3 document writer.

### 9.3 Manual playtest — submitted v0.5.1 reports

[Issue #63 — playtest and release acceptance](https://github.com/ogaji/Invaders-SDP-24592/issues/63) contains all three assigned v0.5.1 reports:

- **Khishigjin — macOS Intel:** common checks 1–7 passed; assigned Shop, Consumables, Shared Skins, Skin Gameplay Stats and Saved Data checks passed; pause cases P1 and P4 passed.
- **Minkyung — Windows x64 follow-up:** native installation and startup, existing-launcher update, offline launch, save persistence, one-time v0.3.0 launcher replacement, and pause cases P1, P3 and P5 passed. No bugs were reported in those tested cases.
- **Anukhishig — macOS Intel:** common checks 1–7 passed. Campaign / Stage 8 progression, boss rewards, SCRUM-49 last-life bullet-speed behavior, and pause cases P1, P2 and P6 were explicitly reported as **Not tested**.

All three reports are submitted, but the untested focus cases and overall release acceptance remain open. The reports must be interpreted only within each tester's stated environment, version and scope. PM / Dev Lead review and the final release decision are still pending; this document does not claim project-wide QA completion or approval for v1.0.0.
## 10. Responsibilities and component interactions

| Component | Responsibility in V3 | Important interaction |
|---|---|---|
| `Core` | Initializes shared services, routes screens, creates Campaign stages and finalizes a Campaign run. | Wires RecordsService's Stage 8 reward callback to ShopController; branches Give Up away from normal completion. |
| `GameScreen` | Owns the active stage, update loop, collisions, pause eligibility and stage result. | Coordinates gameplay entities, item processing, defeat events, pause timing and Give Up state. |
| `PauseMenu` | Owns pause-menu navigation and confirmation state. | Delegates Audio/Controls views to shared controllers; returns Resume or Give Up actions to GameScreen. |
| Settings controllers | Share Audio and Controls input/state/render logic. | Used by both standalone settings screens and the in-game pause menu. |
| `CampaignRewards` / `RewardSystem` | Accumulate and settle Credits from Campaign events. | Subscribe to defeat events and update PlayerAssets when stage rewards are settled. |
| `RecordsService` / `ProfileStore` | Persist records, achievements and Campaign-clear history. | Detect the first Stage 8 boss defeat and invoke the Dreadnought reward callback. |
| `ShopController` / `PurchaseSystem` | Validate purchases, grant unlocks, equip skin themes and coordinate asset saves. | Updates PlayerAssets and passes snapshots to FileManager; also accepts one-time achievement unlocks. |
| `PlayerAssets` / `PlayerAssetsState` / `FileManager` | Own, snapshot, validate, save and restore player assets. | Keep Credits, unlocks, consumable counts and equipped skin per ship. |
| `ItemManager` / `ItemApplier` / `BuffManager` | Detect item pickup, apply immediate effects and manage timed effects. | Paused timers are held and shifted by the GameScreen resume path. |
| Bootstrap / LauncherCache / LauncherProcess / StartupContext | Select, verify, cache and start launcher-payload candidates; confirm startup and recover through a verified fallback. | The selected `launcher.Launcher` payload then uses Updater / Installation / GameRunner to update the game and start Core in a separate JVM. |
| Launcher / Updater / Installation / GameRunner | Check game releases, install game versions and start the game process. | The game-launch path is distinct from the bootstrap-managed launcher self-update path. |

## 11. Release readiness, limits and follow-up

- V3 is an architecture snapshot for the exact v0.5.1 commit, not a guarantee that the next `main` commit has identical code.
- The November 29 V2 page and its source links remain historical evidence and should stay unchanged.
- Developer review is still required for technical sign-off. In particular, the implementation owner should review the diagrams against the final baseline and confirm any nuanced behavior before treating the architecture as approved.
- [SCRUM-60](https://hancode.atlassian.net/browse/SCRUM-60) owns the canonical V3 diagram content and technical accuracy. Coordinate the compact reader entry-point overview and its README / Wiki navigation links with [SCRUM-61](https://hancode.atlassian.net/browse/SCRUM-61).
- [Issue #63](https://github.com/ogaji/Invaders-SDP-24592/issues/63) remains the source of submitted playtest evidence and pending acceptance cases. Submitted individual reports must not be mistaken for all-team release acceptance.
- GitHub supports Mermaid in Wiki pages and Markdown files when diagrams are placed in fenced blocks labelled `mermaid`. After publishing, open the page in GitHub's rendered view and check each diagram's layout and label readability at normal browser width. The rendered-on-GitHub check cannot be certified from this prepared local file alone.

## 12. Revision-pinned source map

All links below point to the V3 release commit `b7423cd4ea518921fc7e9f5da8f09b3df2b73f8a`, unless the row explicitly links to a historical commit.

| Area | Key source files |
|---|---|
| Bootstrap / launcher self-update | [JAR entry-point configuration](https://github.com/ogaji/Invaders-SDP-24592/blob/b7423cd4ea518921fc7e9f5da8f09b3df2b73f8a/launcher/build.gradle#L34), [Bootstrap](https://github.com/ogaji/Invaders-SDP-24592/blob/b7423cd4ea518921fc7e9f5da8f09b3df2b73f8a/launcher/src/main/java/launcher/Bootstrap.java#L19-L99), [LauncherCache](https://github.com/ogaji/Invaders-SDP-24592/blob/b7423cd4ea518921fc7e9f5da8f09b3df2b73f8a/launcher/src/main/java/launcher/LauncherCache.java), [LauncherProcess](https://github.com/ogaji/Invaders-SDP-24592/blob/b7423cd4ea518921fc7e9f5da8f09b3df2b73f8a/launcher/src/main/java/launcher/LauncherProcess.java), [StartupContext](https://github.com/ogaji/Invaders-SDP-24592/blob/b7423cd4ea518921fc7e9f5da8f09b3df2b73f8a/launcher/src/main/java/launcher/StartupContext.java), [GitHubReleases](https://github.com/ogaji/Invaders-SDP-24592/blob/b7423cd4ea518921fc7e9f5da8f09b3df2b73f8a/launcher/src/main/java/launcher/GitHubReleases.java), [Transfer](https://github.com/ogaji/Invaders-SDP-24592/blob/b7423cd4ea518921fc7e9f5da8f09b3df2b73f8a/launcher/src/main/java/launcher/Transfer.java) |
| Launcher payload / game update | [Launcher](https://github.com/ogaji/Invaders-SDP-24592/blob/b7423cd4ea518921fc7e9f5da8f09b3df2b73f8a/launcher/src/main/java/launcher/Launcher.java), [Updater](https://github.com/ogaji/Invaders-SDP-24592/blob/b7423cd4ea518921fc7e9f5da8f09b3df2b73f8a/launcher/src/main/java/launcher/Updater.java), [Installation](https://github.com/ogaji/Invaders-SDP-24592/blob/b7423cd4ea518921fc7e9f5da8f09b3df2b73f8a/launcher/src/main/java/launcher/Installation.java), [GameRunner](https://github.com/ogaji/Invaders-SDP-24592/blob/b7423cd4ea518921fc7e9f5da8f09b3df2b73f8a/launcher/src/main/java/launcher/GameRunner.java) |
| Entry point / screens | [Core](https://github.com/ogaji/Invaders-SDP-24592/blob/b7423cd4ea518921fc7e9f5da8f09b3df2b73f8a/src/engine/Core.java), [Frame](https://github.com/ogaji/Invaders-SDP-24592/blob/b7423cd4ea518921fc7e9f5da8f09b3df2b73f8a/src/engine/Frame.java), [Screen methods (`initialize`, `run`, `update`, `shouldUpdateBackground`)](https://github.com/ogaji/Invaders-SDP-24592/blob/b7423cd4ea518921fc7e9f5da8f09b3df2b73f8a/src/screen/Screen.java#L80-L129), [GameScreen](https://github.com/ogaji/Invaders-SDP-24592/blob/b7423cd4ea518921fc7e9f5da8f09b3df2b73f8a/src/screen/GameScreen.java) |
| Combat / bosses | [BossManager](https://github.com/ogaji/Invaders-SDP-24592/blob/b7423cd4ea518921fc7e9f5da8f09b3df2b73f8a/src/boss/BossManager.java), [BossAttackSystem](https://github.com/ogaji/Invaders-SDP-24592/blob/b7423cd4ea518921fc7e9f5da8f09b3df2b73f8a/src/boss/BossAttackSystem.java), [SpecialAttack](https://github.com/ogaji/Invaders-SDP-24592/blob/b7423cd4ea518921fc7e9f5da8f09b3df2b73f8a/src/boss/SpecialAttack.java), [BossEvent](https://github.com/ogaji/Invaders-SDP-24592/blob/b7423cd4ea518921fc7e9f5da8f09b3df2b73f8a/src/boss/BossEvent.java), [Boss entity](https://github.com/ogaji/Invaders-SDP-24592/blob/b7423cd4ea518921fc7e9f5da8f09b3df2b73f8a/src/entity/Boss.java) |
| Items / timed effects | [ItemManager](https://github.com/ogaji/Invaders-SDP-24592/blob/b7423cd4ea518921fc7e9f5da8f09b3df2b73f8a/src/item/ItemManager.java), [ItemDropper](https://github.com/ogaji/Invaders-SDP-24592/blob/b7423cd4ea518921fc7e9f5da8f09b3df2b73f8a/src/item/ItemDropper.java), [ItemApplier](https://github.com/ogaji/Invaders-SDP-24592/blob/b7423cd4ea518921fc7e9f5da8f09b3df2b73f8a/src/item/ItemApplier.java), [BuffManager](https://github.com/ogaji/Invaders-SDP-24592/blob/b7423cd4ea518921fc7e9f5da8f09b3df2b73f8a/src/item/BuffManager.java), [BuffHud](https://github.com/ogaji/Invaders-SDP-24592/blob/b7423cd4ea518921fc7e9f5da8f09b3df2b73f8a/src/hud/BuffHud.java), [GameplayEventPublisher](https://github.com/ogaji/Invaders-SDP-24592/blob/b7423cd4ea518921fc7e9f5da8f09b3df2b73f8a/src/event/GameplayEventPublisher.java), [Cooldown](https://github.com/ogaji/Invaders-SDP-24592/blob/b7423cd4ea518921fc7e9f5da8f09b3df2b73f8a/src/engine/Cooldown.java) |
| Rewards / assets / records | [CampaignRewards](https://github.com/ogaji/Invaders-SDP-24592/blob/b7423cd4ea518921fc7e9f5da8f09b3df2b73f8a/src/engine/CampaignRewards.java), [RewardSystem](https://github.com/ogaji/Invaders-SDP-24592/blob/b7423cd4ea518921fc7e9f5da8f09b3df2b73f8a/src/currency/RewardSystem.java), [PlayerAssets](https://github.com/ogaji/Invaders-SDP-24592/blob/b7423cd4ea518921fc7e9f5da8f09b3df2b73f8a/src/currency/PlayerAssets.java), [PlayerAssetsState](https://github.com/ogaji/Invaders-SDP-24592/blob/b7423cd4ea518921fc7e9f5da8f09b3df2b73f8a/src/currency/PlayerAssetsState.java), [FileManager](https://github.com/ogaji/Invaders-SDP-24592/blob/b7423cd4ea518921fc7e9f5da8f09b3df2b73f8a/src/engine/FileManager.java), [RecordsService](https://github.com/ogaji/Invaders-SDP-24592/blob/b7423cd4ea518921fc7e9f5da8f09b3df2b73f8a/src/records/RecordsService.java) |
| Shop / skin / Hangar | [ShopController](https://github.com/ogaji/Invaders-SDP-24592/blob/b7423cd4ea518921fc7e9f5da8f09b3df2b73f8a/src/shop/ShopController.java), [PurchaseSystem](https://github.com/ogaji/Invaders-SDP-24592/blob/b7423cd4ea518921fc7e9f5da8f09b3df2b73f8a/src/shop/PurchaseSystem.java), [ShopProduct](https://github.com/ogaji/Invaders-SDP-24592/blob/b7423cd4ea518921fc7e9f5da8f09b3df2b73f8a/src/shop/ShopProduct.java), [ShipSkin](https://github.com/ogaji/Invaders-SDP-24592/blob/b7423cd4ea518921fc7e9f5da8f09b3df2b73f8a/src/entity/ShipSkin.java), [HangarScreen](https://github.com/ogaji/Invaders-SDP-24592/blob/b7423cd4ea518921fc7e9f5da8f09b3df2b73f8a/src/screen/HangarScreen.java), [ShipSprites](https://github.com/ogaji/Invaders-SDP-24592/blob/b7423cd4ea518921fc7e9f5da8f09b3df2b73f8a/src/vfx/ShipSprites.java) |
| Pause / settings | [PauseMenu](https://github.com/ogaji/Invaders-SDP-24592/blob/b7423cd4ea518921fc7e9f5da8f09b3df2b73f8a/src/screen/PauseMenu.java), [AudioSettingsController](https://github.com/ogaji/Invaders-SDP-24592/blob/b7423cd4ea518921fc7e9f5da8f09b3df2b73f8a/src/screen/AudioSettingsController.java), [ControlsSettingsController](https://github.com/ogaji/Invaders-SDP-24592/blob/b7423cd4ea518921fc7e9f5da8f09b3df2b73f8a/src/screen/ControlsSettingsController.java), [SettingsRenderer](https://github.com/ogaji/Invaders-SDP-24592/blob/b7423cd4ea518921fc7e9f5da8f09b3df2b73f8a/src/engine/SettingsRenderer.java), [DrawManager](https://github.com/ogaji/Invaders-SDP-24592/blob/b7423cd4ea518921fc7e9f5da8f09b3df2b73f8a/src/engine/DrawManager.java) |
| Test evidence | [PauseMenuTest](https://github.com/ogaji/Invaders-SDP-24592/blob/b7423cd4ea518921fc7e9f5da8f09b3df2b73f8a/test/screen/PauseMenuTest.java), [CampaignGiveUpTest](https://github.com/ogaji/Invaders-SDP-24592/blob/b7423cd4ea518921fc7e9f5da8f09b3df2b73f8a/test/engine/CampaignGiveUpTest.java), [Issue #63 manual playtest evidence](https://github.com/ogaji/Invaders-SDP-24592/issues/63) |

## 13. Published Wiki page and navigation coordination

This file is the revised content for the existing [GitHub Wiki — 4# V3 Architecture and Core Code Documentation (5 December 2026)](https://github.com/ogaji/Invaders-SDP-24592/wiki/4%23-Currency-System-Architecture-and-Core-Code-Documentation-(26%E2%80%9012%E2%80%905,-Writer:-Byambakhishig-Khishigjin)). Replace the content of that existing V3 page with this revision; do not create a duplicate page. Keep the [V2 — 29 November 2026 snapshot](https://github.com/ogaji/Invaders-SDP-24592/wiki/3%23-Currency-System-Architecture-and-Core-Code-Documentation-(26%E2%80%9011%E2%80%9029,-Writer:-Yeo-minkyung)) unchanged as historical evidence.

- [SCRUM-60](https://hancode.atlassian.net/browse/SCRUM-60) owns this page's code maps, focused class relationships, feature-flow diagrams and technical accuracy.
- [SCRUM-61](https://hancode.atlassian.net/browse/SCRUM-61) coordinates the compact overview and reader-facing README / Wiki Home navigation that links to these maintained diagrams.
- The Wiki Home should link to the current V3 overview, startup/update flow, combat/items, rewards/saves, and pause/settings/Give Up sections; it should also distinguish current guides from dated historical records.
- After updating the published page, open its GitHub-rendered view and verify the overview and all focused Mermaid diagrams, link targets, labels and source references. A local Markdown check cannot certify GitHub's rendered result.
- Keep manual playtest evidence in [Issue #63](https://github.com/ogaji/Invaders-SDP-24592/issues/63); the v0.5.1 report is already posted there. Follow the live issue and [SCRUM-56](https://hancode.atlassian.net/browse/SCRUM-56) for remaining acceptance work.
