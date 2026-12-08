# Welcome to the Invaders-SDP-24592 Wiki

This Wiki brings together the current v1.0.0 guides, architecture updates, completed release acceptance, and dated project records. Current instructions are listed separately from historical snapshots so readers can identify which material applies to the published release.

## Current release and guides — v1.0.0

### Release and downloads

- [Space Invaders v1.0.0 — release notes and downloads](https://github.com/ogaji/Invaders-SDP-24592/releases/tag/v1.0.0) — stable, published 7 December 2026 at 20:54 KST.
- [Final changes, architecture additions and release evidence](https://github.com/ogaji/Invaders-SDP-24592/blob/main/docs/RELEASE_1.0.0.md).

### Current guides

- [v1.0.0 Player Guide](https://github.com/ogaji/Invaders-SDP-24592/blob/main/docs/PLAYER_GUIDE.md) — Campaign, Credits, purchased Energy Shield, pause, Stage 8, achievements and skins.
- [v1.0.0 Launcher Guide](https://github.com/ogaji/Invaders-SDP-24592/blob/main/docs/LAUNCHER.md) — installation, launcher self-updates, game updates, and saved progress.
- [Build and testing instructions](https://github.com/ogaji/Invaders-SDP-24592/blob/main/docs/BUILDING.md) — JDK setup, IntelliJ, Gradle tasks, automated checks, and packaging.
- [Campaign balance changes](https://github.com/ogaji/Invaders-SDP-24592/blob/main/docs/CAMPAIGN_BALANCE.md).
- [Test / Debug presets](https://github.com/ogaji/Invaders-SDP-24592/blob/main/docs/PLAYTEST_DEBUG.md) — assisted checks with isolated persistent test profiles.
- [Share a checked build before merge](https://github.com/ogaji/Invaders-SDP-24592/blob/main/docs/TEST_BUILDS.md) — request, download, verify and report on the exact PR build.

### Second-half improvements

The second-half HanCode work expanded the currency system and connected it to Campaign progression, rewards, saved player data, and the launcher:

- **Campaign and rewards:** added the eligible Stage 8 boss branch, the first-defeat `Final Boss Down` achievement, and the Dreadnought reward.
- **Shop, items, and skins:** expanded Credit and consumable handling; introduced shared skin ownership with a separate equipped skin for each compatible ship.
- **Persistence:** saved per-ship skin selections and retained compatibility with older asset-save files; added a visible retry path for failed Hangar saves.
- **Pause and settings:** added Campaign pause, Resume, shared Audio / Controls settings, pause-safe timers, and Give Up settlement that abandons the run rather than completing it.
- **Distribution:** added the bootstrap-managed launcher self-update and verified fallback layer ahead of the existing game-update flow.
- **Final v1.0.0 additions:** late-Campaign balance tuning, a purchasable Heavy Tank Shield, launcher Test / Debug and the optional CI test-build sharing procedure.

The [V3 architecture snapshot](https://github.com/ogaji/Invaders-SDP-24592/wiki/4%23-Currency-System-Architecture-and-Core-Code-Documentation-%2826%E2%80%9012%E2%80%905%2C-Writer%3A-Byambakhishig-Khishigjin%29) records the v0.5.1 baseline. The [v1.0.0 update](https://github.com/ogaji/Invaders-SDP-24592/blob/main/docs/RELEASE_1.0.0.md) describes the later additions.

### Playtest and release acceptance

**v1.0.0 release acceptance and deployment verification are complete.** [Issue #63](https://github.com/ogaji/Invaders-SDP-24592/issues/63) is closed and [SCRUM-56](https://hancode.atlassian.net/browse/SCRUM-56) is Done with all six acceptance items checked. Sprint 5 closed on **7 December 2026 at 21:03 KST**, with **9/9 cards Done**. The 19:00 KST target remains part of the schedule history.

- [Historical support-team reports and coverage map](https://github.com/ogaji/Invaders-SDP-24592/issues/63) retain each tester's actual version, platform and Pass / Fail / Not tested results.
- [RC1 PM follow-up](https://github.com/ogaji/Invaders-SDP-24592/issues/63#issuecomment-7479656009) records published-binary and controlled checks; [PM manual confirmation](https://github.com/ogaji/Invaders-SDP-24592/issues/63#issuecomment-7479760759) completes its earlier pending manual cases.
- [Dev Lead approval](https://github.com/ogaji/Invaders-SDP-24592/issues/63#issuecomment-7480925018) and [PM release decision](https://github.com/ogaji/Invaders-SDP-24592/issues/63#issuecomment-7481085870) authorize the stable release from the reviewed RC1 source.
- [Deployment closeout](https://github.com/ogaji/Invaders-SDP-24592/issues/63#issuecomment-7481306128) records all 10 release jobs, seven distribution checksums, update/offline paths and Windows launch/close smoke checks. It does not claim new full Campaign tests on every platform.

See the [final evidence map](https://github.com/ogaji/Invaders-SDP-24592/blob/main/docs/RELEASE_1.0.0.md#acceptance-and-deployment-evidence). The delegated follow-up is attributed to SEYUN OH, not to the three original support testers.

## Architecture — v1.0.0 update and v0.5.1 baseline

- [v1.0.0 architecture additions](https://github.com/ogaji/Invaders-SDP-24592/blob/main/docs/RELEASE_1.0.0.md#architecture-additions) — test launch contract, isolated state, purchased Shield and CI delivery; source `ff416b91ae210de605bea5c401ea62500641d347`.

### Historical V3 architecture snapshot

- [V3 — Architecture and Core Code Documentation (5 December 2026)](https://github.com/ogaji/Invaders-SDP-24592/wiki/4%23-Currency-System-Architecture-and-Core-Code-Documentation-%2826%E2%80%9012%E2%80%905%2C-Writer%3A-Byambakhishig-Khishigjin%29) — canonical architecture snapshot for release `v0.5.1`, pinned to commit [`b7423cd4ea518921fc7e9f5da8f09b3df2b73f8a`](https://github.com/ogaji/Invaders-SDP-24592/commit/b7423cd4ea518921fc7e9f5da8f09b3df2b73f8a).

### V3 baseline code maps, feature flows, and class relationships

Use these direct links to open the relevant section of the V3 snapshot. The detailed diagrams and revision-pinned source references are maintained in that page rather than duplicated here.

- [Overview code map](https://github.com/ogaji/Invaders-SDP-24592/wiki/4%23-Currency-System-Architecture-and-Core-Code-Documentation-%2826%E2%80%9012%E2%80%905%2C-Writer%3A-Byambakhishig-Khishigjin%29#3-v3-overview-code-map)
- [Startup, launcher self-update, game update, and launch sequence](https://github.com/ogaji/Invaders-SDP-24592/wiki/4%23-Currency-System-Architecture-and-Core-Code-Documentation-%2826%E2%80%9012%E2%80%905%2C-Writer%3A-Byambakhishig-Khishigjin%29#4-startup-update-and-launch-flow)
- [Startup class relationships](https://github.com/ogaji/Invaders-SDP-24592/wiki/4%23-Currency-System-Architecture-and-Core-Code-Documentation-%2826%E2%80%9012%E2%80%905%2C-Writer%3A-Byambakhishig-Khishigjin%29#42-startup-class-relationship)
- [Combat and item handling](https://github.com/ogaji/Invaders-SDP-24592/wiki/4%23-Currency-System-Architecture-and-Core-Code-Documentation-%2826%E2%80%9012%E2%80%905%2C-Writer%3A-Byambakhishig-Khishigjin%29#5-combat-and-item-handling)
- [Rewards, Stage 8, and saved data](https://github.com/ogaji/Invaders-SDP-24592/wiki/4%23-Currency-System-Architecture-and-Core-Code-Documentation-%2826%E2%80%9012%E2%80%905%2C-Writer%3A-Byambakhishig-Khishigjin%29#6-rewards-stage-8-and-saved-data)
- [Stage 8 eligibility and first-boss rewards](https://github.com/ogaji/Invaders-SDP-24592/wiki/4%23-Currency-System-Architecture-and-Core-Code-Documentation-%2826%E2%80%9012%E2%80%905%2C-Writer%3A-Byambakhishig-Khishigjin%29#61-stage-8-unlock-and-reward-path)
- [Asset and profile persistence](https://github.com/ogaji/Invaders-SDP-24592/wiki/4%23-Currency-System-Architecture-and-Core-Code-Documentation-%2826%E2%80%9012%E2%80%905%2C-Writer%3A-Byambakhishig-Khishigjin%29#62-asset-and-profile-persistence)
- [Shared skin ownership and per-ship selection](https://github.com/ogaji/Invaders-SDP-24592/wiki/4%23-Currency-System-Architecture-and-Core-Code-Documentation-%2826%E2%80%9012%E2%80%905%2C-Writer%3A-Byambakhishig-Khishigjin%29#63-shared-skin-ownership-versus-per-ship-selection)
- [Rewards and persistence class relationships](https://github.com/ogaji/Invaders-SDP-24592/wiki/4%23-Currency-System-Architecture-and-Core-Code-Documentation-%2826%E2%80%9012%E2%80%905%2C-Writer%3A-Byambakhishig-Khishigjin%29#64-focused-class-relationships)
- [Campaign pause eligibility and menu actions](https://github.com/ogaji/Invaders-SDP-24592/wiki/4%23-Currency-System-Architecture-and-Core-Code-Documentation-%2826%E2%80%9012%E2%80%905%2C-Writer%3A-Byambakhishig-Khishigjin%29#71-pause-eligibility-and-menu-actions)
- [Pause-safe timers and shared Audio / Controls settings](https://github.com/ogaji/Invaders-SDP-24592/wiki/4%23-Currency-System-Architecture-and-Core-Code-Documentation-%2826%E2%80%9012%E2%80%905%2C-Writer%3A-Byambakhishig-Khishigjin%29#72-pause-safe-timing-and-shared-settings)
- [Give Up settlement and Cancel behavior](https://github.com/ogaji/Invaders-SDP-24592/wiki/4%23-Currency-System-Architecture-and-Core-Code-Documentation-%2826%E2%80%9012%E2%80%905%2C-Writer%3A-Byambakhishig-Khishigjin%29#73-give-up-settlement-semantics)
- [Pause and settings class relationships](https://github.com/ogaji/Invaders-SDP-24592/wiki/4%23-Currency-System-Architecture-and-Core-Code-Documentation-%2826%E2%80%9012%E2%80%905%2C-Writer%3A-Byambakhishig-Khishigjin%29#74-focused-class-relationships)
- [UI, feedback, and input details](https://github.com/ogaji/Invaders-SDP-24592/wiki/4%23-Currency-System-Architecture-and-Core-Code-Documentation-%2826%E2%80%9012%E2%80%905%2C-Writer%3A-Byambakhishig-Khishigjin%29#8-ui-feedback-and-input-details)
- [Verification and playtest evidence](https://github.com/ogaji/Invaders-SDP-24592/wiki/4%23-Currency-System-Architecture-and-Core-Code-Documentation-%2826%E2%80%9012%E2%80%905%2C-Writer%3A-Byambakhishig-Khishigjin%29#9-verification-and-playtest-evidence)
- [Revision-pinned source map](https://github.com/ogaji/Invaders-SDP-24592/wiki/4%23-Currency-System-Architecture-and-Core-Code-Documentation-%2826%E2%80%9012%E2%80%905%2C-Writer%3A-Byambakhishig-Khishigjin%29#12-revision-pinned-source-map)

### Historical architecture snapshots

- [V2 — Architecture and Core Code Documentation (29 November 2026)](https://github.com/ogaji/Invaders-SDP-24592/wiki/3%23-Currency-System-Architecture-and-Core-Code-Documentation-%2826%E2%80%9011%E2%80%9029%2C-Writer%3A-Yeo-minkyung%29) — preserved historical snapshot at commit [`85667465e7a20ce4d3e4c2156a6b3fe2de0f4d4a`](https://github.com/ogaji/Invaders-SDP-24592/commit/85667465e7a20ce4d3e4c2156a6b3fe2de0f4d4a).
- [2# — Architecture and Core Code Documentation (22 November 2026)](https://github.com/ogaji/Invaders-SDP-24592/wiki/2%23-Currency-System-Architecture-and-Core-Code-Documentation-%2826%E2%80%9011%E2%80%9022%2C-Writer%3A-Byambakhishig-Khishigjin%29)
- [1# — Architecture and Core Code Documentation (16 November 2026)](https://github.com/ogaji/Invaders-SDP-24592/wiki/1%23-Currency-System-Architecture-and-Core-Code-Documentation-%2826%E2%80%9011%E2%80%9016%2C-Writer%3A-Byambakhishig-Khishigjin%29)

## Development progress and change log

### December 2026

- [Dec 7 — v1.0.0 release and Sprint 5 closeout](https://github.com/ogaji/Invaders-SDP-24592/blob/main/docs/RELEASE_1.0.0.md) — final changes, accepted evidence and actual completion times.

### November 2026

- [Nov 30 — Playtest Issues & Pull Requests](https://github.com/ogaji/Invaders-SDP-24592/wiki/11.30%E2%80%93-Playtest-Issues-&-Pull-Requests%28Writer%3A-Byambakhishig-Anuskhishig%29)
- [Nov 28 — Self-directed Task Assignment & Reviewer Rotation](https://github.com/ogaji/Invaders-SDP-24592/wiki/11.28%E2%80%93-Self%E2%80%90directed-Task-Assignment-&-Reviewer-Rotation%28Writer%3A-Byambakhishig-Anukhishig%29)
- [Nov 24 — Workflow Retrospective & Merge Strategy](https://github.com/ogaji/Invaders-SDP-24592/wiki/11.24%E2%80%93-Workflow-Retrospective-%26-Merge-Strategy%28Writer%3AByambakhishig-Anukhishig-%29)
- [Nov 21 — Jira Backlog & New Sprint](https://github.com/ogaji/Invaders-SDP-24592/wiki/11.21%E2%80%93-Jira-Backlog-%26-New-Sprint%28Writer%3AByambakhishig-Anukhishig%29)
- [Nov 19 — R1 Scope & Architecture Documentation](https://github.com/ogaji/Invaders-SDP-24592/wiki/11.19-%E2%80%93-R1-Scope-%26-Architecture-Documentation%28Writer%3AByambakhishig-Anukhishig%29)
- [Nov 17 — Currency System Development Progress and Change History](https://github.com/ogaji/Invaders-SDP-24592/wiki/Currency-System-Development-Progress-and-Change-History%2826%E2%80%9011%E2%80%9017-%2C-Writer%3A-Byambakhishig-Anukhishig%29)
- [Nov 15 — Jira Tickets & Code Formatting](https://github.com/ogaji/Invaders-SDP-24592/wiki/11.15-Jira-Tickets-&-Code-Formatting%28Writer%3A-Byambakhishig-Anukhishig%29)
- [Nov 9 — Second-half Refactoring & Documentation Plan](https://github.com/ogaji/Invaders-SDP-24592/wiki/11.9-Second%E2%80%90half-Refactoring-%26-Documentation-Plan%28Writer-%3A-Byambakhishig-Anukhishig%29)
- [Nov 3 — Feedback](https://github.com/ogaji/Invaders-SDP-24592/wiki/11.3-Feedback%28Writer%3A-Yeo-minkyung%29)

### October 2026

- [Oct 27 — Midterm Presentation Content](https://github.com/ogaji/Invaders-SDP-24592/wiki/10.27-Midterm-Presentation-Content%28Writer%3A-Yeo-minkyung%29)
- [Oct 13 — Agile Implementation & Team Responsibilities Meeting](https://github.com/ogaji/Invaders-SDP-24592/wiki/10.13-Agile-Implementation-&-Team-Responsibilities-MEETING-%28Writer%3A-Byambakhishig-Khishigjin%29)

### September 2026

- [Sep 6 — Meeting Minutes](https://github.com/ogaji/Invaders-SDP-24592/wiki/9.6-Meeting-Minutes%28Writer%3A-Yeo-minkyung%29)

## Historical and supplemental guides

- [v0.5.1 Player Guide — historical](https://github.com/ogaji/Invaders-SDP-24592/wiki/v0.5.1-Player-Guide%28Writer%3A-Yeo-minkyung%29) — Campaign controls, Credits, items, pause and Give Up, Stage 8, achievements, and skins.

- [v0.4.0-rc1 Launcher Setup and Playtest Guide — historical](https://github.com/ogaji/Invaders-SDP-24592/wiki/v0.4.0%E2%80%90rc1-Launcher-Setup-and-Playtest-Guide%28Writer%3A-Yeo-minkyung%29)
- [Currency System — Feature-by-Feature Usage and Execution Guide (14 November 2026)](https://github.com/ogaji/Invaders-SDP-24592/wiki/Currency-System-Feature%E2%80%90by%E2%80%90Feature-Usage-and-Execution-Guide-%2826%E2%80%9011%E2%80%9014%2C-Writer%3A-Yeo-minkyung%29)
- [Project Issues & Action Items (20 October 2026)](https://github.com/ogaji/Invaders-SDP-24592/wiki/Project-Issues-&-Action-Items-%2826%E2%80%9010%E2%80%9020%2C-Writer%3A-Yeo-minkyung%29)

## First-half archive

The first-half course-team requirements and related records remain in the repository archive: [archive/docs/teams/](https://github.com/ogaji/Invaders-SDP-24592/tree/main/archive/docs/teams/).

---

The V3 page owns the detailed v0.5.1 architecture and source-pinned diagrams. The v1.0.0 update documents later additions separately. This Home page provides navigation; dated architecture documents, original reports and meeting records remain historical evidence.
