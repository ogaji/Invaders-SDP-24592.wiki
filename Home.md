# Welcome to the Invaders-SDP-24592 Wiki

This Wiki brings together the current v0.5.1 guides, architecture documentation, playtest evidence, and dated project records. Current instructions are listed separately from historical snapshots so readers can identify which material applies to the published release.

## Current release and guides — v0.5.1

### Release and downloads

- [Space Invaders v0.5.1 — release notes and downloads](https://github.com/ogaji/Invaders-SDP-24592/releases/tag/v0.5.1)

### Current guides

- [v0.5.1 Player Guide ](https://github.com/ogaji/Invaders-SDP-24592/wiki/v0.5.1-Player-Guide%28Writer%3A-Yeo-minkyung%29) — Campaign controls, Credits, items, pause and Give Up, Stage 8, achievements, and skins.
- [v0.5.1 Launcher Guide](https://github.com/ogaji/Invaders-SDP-24592/blob/main/docs/LAUNCHER.md) — installation, launcher self-updates, game updates, and saved progress.
- [Build and testing instructions](https://github.com/ogaji/Invaders-SDP-24592/blob/main/docs/BUILDING.md) — JDK setup, IntelliJ, Gradle tasks, automated checks, and packaging.

### Second-half improvements

The second-half HanCode work expanded the currency system and connected it to Campaign progression, rewards, saved player data, and the launcher:

- **Campaign and rewards:** added the eligible Stage 8 boss branch, the first-defeat `Final Boss Down` achievement, and the Dreadnought reward.
- **Shop, items, and skins:** expanded Credit and consumable handling; introduced shared skin ownership with a separate equipped skin for each compatible ship.
- **Persistence:** saved per-ship skin selections and retained compatibility with older asset-save files; added a visible retry path for failed Hangar saves.
- **Pause and settings:** added Campaign pause, Resume, shared Audio / Controls settings, pause-safe timers, and Give Up settlement that abandons the run rather than completing it.
- **Distribution:** added the bootstrap-managed launcher self-update and verified fallback layer ahead of the existing game-update flow.

The [V3 architecture snapshot](https://github.com/ogaji/Invaders-SDP-24592/wiki/4%23-Currency-System-Architecture-and-Core-Code-Documentation-%2826%E2%80%9012%E2%80%905%2C-Writer%3A-Byambakhishig-Khishigjin%29) documents these changes against the v0.5.1 source commit.

### Playtest and release acceptance

The published release and current acceptance baseline is **v0.5.1**. All three assigned testers have now submitted reports in [GitHub Issue #63](https://github.com/ogaji/Invaders-SDP-24592/issues/63), but overall release acceptance is still open (**Issue #63: Open / acceptance pending; [SCRUM-56](https://hancode.atlassian.net/browse/SCRUM-56): In Progress**).

- **Khishigjin (macOS Intel):** common checks 1–7, assigned shop / consumables / shared-skin / save checks, and pause cases P1 and P4 passed.
- **Minkyung (Windows x64):** native install and startup, existing-launcher update, offline launch, save persistence, the one-time v0.3.0 launcher replacement, and pause cases P1, P3 and P5 passed.
- **Anukhishig (macOS Intel):** common checks 1–7 passed. Campaign / Stage 8 progression, boss rewards, SCRUM-49 last-life bullet-speed behavior, and pause cases P1, P2 and P6 were reported **Not tested**.

The remaining work is the untested Campaign / boss / last-life-speed and pause coverage, mapping any reused evidence to its tester and version, and PM / Dev Lead review with a recorded release decision. Individual reports are evidence for their stated scope, not project-wide approval. No v1.0.0 release is announced here.

## Current architecture — v0.5.1

### V3 architecture snapshot

- [V3 — Architecture and Core Code Documentation (5 December 2026)](https://github.com/ogaji/Invaders-SDP-24592/wiki/4%23-Currency-System-Architecture-and-Core-Code-Documentation-%2826%E2%80%9012%E2%80%905%2C-Writer%3A-Byambakhishig-Khishigjin%29) — canonical architecture snapshot for release `v0.5.1`, pinned to commit [`b7423cd4ea518921fc7e9f5da8f09b3df2b73f8a`](https://github.com/ogaji/Invaders-SDP-24592/commit/b7423cd4ea518921fc7e9f5da8f09b3df2b73f8a).

### V3 code maps, feature flows, and class relationships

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

### November 2026

- [Nov 30 — Playtest Issues & Pull Requests](https://github.com/ogaji/Invaders-SDP-24592/wiki/11.30%E2%80%93-Playtest-Issues-&-Pull-Requests%28Writer%3A-Byambakhishig-Anuskhishig%29)
- [Nov 28 — Self-directed Task Assignment & Reviewer Rotation](https://github.com/ogaji/Invaders-SDP-24592/wiki/11.28%E2%80%93-Self%E2%80%90directed-Task-Assignment-&-Reviewer-Rotation%28Writer%3A-Byambakhishig-Anukhishig%29)
- [Nov 24 — Workflow Retrospective & Merge Strategy](https://github.com/ogaji/Invaders-SDP-24592/wiki/11.24%E2%80%93-Workflow-Retrospective-%26-Merge-Strategy%28Writer%3AByambakhishig-Anukhishig-%29)
- [Nov 21 — Jira Backlog & New Sprint](https://github.com/ogaji/Invaders-SDP-24592/wiki/11.21%E2%80%93-Jira-Backlog-&-New-Sprint%28Writer%3A-Byambakhishig-Anukhishig%29)
- [Nov 19 — R1 Scope & Architecture Documentation](https://github.com/ogaji/Invaders-SDP-24592/wiki/11.19-%E2%80%93-R1-Scope-&-Architecture-Documentation%28Writer%3A-Byambakhishig-Anukhishig%29)
- [Nov 17 — Currency System Development Progress and Change History](https://github.com/ogaji/Invaders-SDP-24592/wiki/Currency-System-Development-Progress-and-Change-History%2826%E2%80%9011%E2%80%9017-%2C-Writer%3A-Byambakhishig-Anukhishig%29)
- [Nov 15 — Jira Tickets & Code Formatting](https://github.com/ogaji/Invaders-SDP-24592/wiki/11.15-Jira-Tickets-&-Code-Formatting%28Writer%3A-Byambakhishig-Anukhishig%29)
- [Nov 9 — Second-half Refactoring & Documentation Plan](https://github.com/ogaji/Invaders-SDP-24592/wiki/11.9-Second%E2%80%90half-Refactoring-&-Documentation-Plan%28Writer%3A-Byambakhishig-Anukhishig%29)
- [Nov 3 — Feedback](https://github.com/ogaji/Invaders-SDP-24592/wiki/11.3-Feedback%28Writer%3A-Yeo-minkyung%29)

### October 2026

- [Oct 27 — Midterm Presentation Content](https://github.com/ogaji/Invaders-SDP-24592/wiki/10.27-Midterm-Presentation-Content%28Writer%3A-Yeo-minkyung%29)
- [Oct 13 — Agile Implementation & Team Responsibilities Meeting](https://github.com/ogaji/Invaders-SDP-24592/wiki/10.13-Agile-Implementation-&-Team-Responsibilities-MEETING-%28Writer%3A-Byambakhishig-Khishigjin%29)

### September 2026

- [Sep 6 — Meeting Minutes](https://github.com/ogaji/Invaders-SDP-24592/wiki/9.6-Meeting-Minutes%28Writer%3A-Yeo-minkyung%29)

## Historical and supplemental guides

- [v0.4.0-rc1 Launcher Setup and Playtest Guide — historical](https://github.com/ogaji/Invaders-SDP-24592/wiki/v0.4.0%E2%80%90rc1-Launcher-Setup-and-Playtest-Guide%28Writer%3A-Yeo-minkyung%29)
- [Currency System — Feature-by-Feature Usage and Execution Guide (14 November 2026)](https://github.com/ogaji/Invaders-SDP-24592/wiki/Currency-System-Feature%E2%80%90by%E2%80%90Feature-Usage-and-Execution-Guide-%2826%E2%80%9011%E2%80%9014%2C-Writer%3A-Yeo-minkyung%29)
- [Project Issues & Action Items (20 October 2026)](https://github.com/ogaji/Invaders-SDP-24592/wiki/Project-Issues-&-Action-Items-%2826%E2%80%9010%E2%80%9020%2C-Writer%3A-Yeo-minkyung%29)

## First-half archive

The first-half course-team requirements and related records remain in the repository archive: [archive/docs/teams/](https://github.com/ogaji/Invaders-SDP-24592/tree/main/archive/docs/teams/).

---

The V3 page owns the detailed architecture content and source-pinned diagrams. This Home page provides navigation only; it does not replace or duplicate the dated architecture documents. V2 and earlier records remain available as historical evidence.
