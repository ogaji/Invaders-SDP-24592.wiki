
## 1. Purpose and Scope

This document describes the overall structure of the Invaders project. It explains the responsibilities of the main source packages, how the main parts of the game work together, and the important connections between them.

The Currency System is included as one subsystem because it connects the shop, Campaign rewards, and saved player data. This document focuses on the overall architecture rather than repeating every detail of the Currency System.

The descriptions below focus on the active game source structure. Archived files are kept separate from the active implementation.

## 2. Project Package Structure

| Package | Main responsibility | Representative classes |
|---|---|---|
| `engine` | Application startup, shared game state, input, drawing, configuration, file access, and gameplay support | `Core`, `Frame`, `DrawManager`, `InputManager`, `GameState`, `FileManager`, `GameSettings`, `GameplayConfig` |
| `screen` | Menus, settings pages, shop, hangar, gameplay, and result screens | `Screen`, `TitleScreen`, `GameModeScreen`, `GameScreen`, `ShopScreen`, `ScoreScreen` |
| `entity` | Game-world objects such as ships, enemies, bullets, bosses, and obstacles | `Entity`, `Ship`, `EnemyShip`, `Bullet`, `Boss`, `EnemyShipFormation` |
| `entity.item` | Concrete collectible items and item-effect implementations | `ShieldItem`, `Hyperfire`, `TwinCanon`, `ChameleonHull`, `ClusterGrenadeItem` |
| `item` | Item management, item drops, pickup handling, and buff application | `ItemManager`, `ItemDropper`, `ItemPickupReceiver`, `BuffManager`, `ItemApplier` |
| `campaign` | Campaign progression, stage data, permanent upgrade calculations, and difficulty adjustment | `CampaignManager`, `CampaignStageData`, `CampaignUpgrades`, `DifficultyAdjustWhilePlaying` |
| `level` | Level and wave definitions, JSON import/export, and validation | `LevelDefinition`, `WaveDefinition`, `JsonLevelReader`, `JsonLevelWriter`, `LevelValidator` |
| `event` | Gameplay event types, listeners, and event publication | `GameplayEvent`, `GameplayEventPublisher`, `EnemyDefeatedEvent`, `LevelCompletedEvent` |
| `boss` | Boss configuration, spawning, attacks, status, and boss-specific events | `BossManager`, `BossAttackSystem`, `BossAttackConfig`, `BossEventManager` |
| `currency` | Credits balance, permanent unlocks, player assets, and reward calculation | `PlayerAssets`, `CurrencyBalance`, `UnlockManager`, `PlayerAssetsState`, `RewardSystem` |
| `shop` | Shop product definitions and the controller connecting the shop UI to purchase processing | `ShopProduct`, `ShopProducts`, `ShopController` |
| `records` | Run sessions, high-score records, achievements, profile snapshots, and records service | `RecordsService`, `RunSession`, `RunRecord`, `Achievement`, `ProfileStore` |
| `audio` | Audio settings, cached audio resources, playback buses, and mixing | `AudioManager`, `AudioControls`, `AudioCache`, `AudioBus`, `AudioMixer` |
| `hud` | HUD data snapshots and floating score display | `AssetHudSnapshot`, `FloatingScoreHud` |
| `vfx` | Visual effects and sprite-related presentation helpers | `ParticleSystem`, `Particle`, `Starfield`, `ShipSprites`, `RankBadge` |

The table lists representative classes to show the role of each package. It is not intended to replace the Java source or provide every class and method.

## 3. Overall Architecture

`Core` coordinates the application. It initializes the main window and shared services, then manages screen navigation. Screens present the user interface and forward actions to the relevant game or service classes.

During gameplay, `GameScreen` coordinates the active game objects and uses other packages for campaign data, events, items, boss behavior, audio, HUD, and visual effects.

```mermaid
flowchart TD
    Core["engine.Core"] --> Frame["engine.Frame"]
    Core --> Services["Shared services"]
    Core --> Navigation["Screen navigation"]

    Frame --> Draw["engine.DrawManager"]
    Frame --> Input["engine.InputManager"]
    Navigation --> Screens["screen.*"]

    Screens --> Gameplay["screen.GameScreen"]
    Gameplay --> Entities["entity.*"]
    Gameplay --> Items["item.* / entity.item.*"]
    Gameplay --> Campaign["campaign.*"]
    Gameplay --> Boss["boss.*"]
    Gameplay --> Events["event.*"]

    Events --> Currency["currency.*"]
    Events --> Records["records.*"]
    Services --> Shop["shop.*"]

    Gameplay -. supporting packages .-> Level["level.*"]
    Gameplay -. supporting packages .-> Audio["audio.*"]
    Gameplay -. supporting packages .-> HUD["hud.*"]
    Gameplay -. supporting packages .-> VFX["vfx.*"]
    Services --> FileManager["engine.FileManager"]
```

This is a high-level view of package responsibilities. It does not mean that every class directly depends on every package shown. Individual dependencies are defined by the source code.

## 4. Main Architecture Components

### 4.1 `engine` — Application and shared services

The `engine` package contains the classes that connect the application and its supporting systems.

- **`Core`** starts the application, initializes shared services, manages screen navigation, starts Campaign runs, and coordinates reward settlement and records persistence.
- **`Frame`** creates the application window and runs the selected screen.
- **`DrawManager`** manages drawing and delegates interface and gameplay rendering to specialized renderer classes.
- **`InputManager`** receives keyboard and mouse input and provides the current input state to the active screen.
- **`GameState`** stores changing values for the current run, such as level, score, lives, and other stage state.
- **`GameSettings`, `GameplayConfig`, and `ControlsConfig`** provide gameplay, difficulty, and control configuration values.
- **`FileManager`** handles file-based data used by the application, including player asset saves and game resources.
- **`Cooldown`** provides timing support for gameplay actions.
- **`CustomLevelSession` and `LevelGameplayAdapter`** connect custom level data to the gameplay path.
- **`CampaignRewards` and `RewardSettlementCoordinator`** connect Campaign reward events to player assets and the save process.

### 4.2 `screen` — User interface and navigation

The `screen` package contains the screens displayed to the player. Menu and selection screens include `TitleScreen`, `GameModeScreen`, `HangarMenuScreen`, and `ShipSelectionScreen`. `ShopScreen` displays shop products, while settings screens provide configuration options. `GameScreen` runs active gameplay. Result and record screens include `ScoreScreen`, `HighScoreScreen`, and `PlayerRecordsScreen`.

`Destination` represents the navigation result returned by a screen. `Core` uses this result to decide which screen or activity should run next.

`ShopScreen` forwards purchase requests to `ShopController`. Purchase validation is handled by the purchase logic and player asset classes rather than by the screen itself.

### 4.3 `entity`, `item`, and `entity.item` — Game objects and item behavior

The `entity` package contains the objects used in the game world. `Entity` is the base type for game objects. `Ship`, `EnemyShip`, `Boss`, `Bullet`, `BossBullet`, `Grenade`, `GrenadeFragment`, and `FallingObstacle` represent specific objects. `EnemyShipFormation`, `BonusEnemyManager`, `BulletPool`, `ShipType`, `EnemyType`, and `BulletType` support grouping, creation, or classification.

`PlayerStatus` and its event/listener classes represent player status changes.

The `item` package contains item coordination logic. `ItemManager`, `ItemDropper`, `ItemPickupReceiver`, `BuffManager`, and `ItemApplier` support item management, drops, pickup handling, and applying effects.

The `entity.item` package contains concrete item implementations, such as `ShieldItem`, `Hyperfire`, `TwinCanon`, `ChameleonHull`, `ClusterGrenadeItem`, and `AnnihilatorItem`. Keeping item coordination separate from concrete item classes makes the roles of these packages easier to distinguish.

### 4.4 `campaign` and `level` — Campaign progression and level data

The `campaign` package contains Campaign-specific progression and configuration.

- `CampaignManager` tracks Campaign progression.
- `CampaignStageData` represents stage data.
- `CampaignUpgrades` derives active permanent upgrade effects from player assets.
- `DifficultyAdjustWhilePlaying` manages in-run difficulty adjustment.

The `level` package represents level layouts and waves separately from screen implementation. `LevelDefinition` and `WaveDefinition` hold level and wave data. `EnemyCell` represents an enemy position/type entry. `LevelReader` and `LevelWriter` define read/write interfaces, while `JsonLevelReader` and `JsonLevelWriter` provide JSON implementations. `LevelJsonParser`, `LevelValidator`, `LevelImportPolicy`, and `LevelFormatException` support parsing, validation, import rules, and format errors.

The custom-level session and adapter classes in `engine` connect level data to gameplay.

### 4.5 `event` and `boss` — Gameplay notifications and boss behavior

The `event` package provides the general gameplay event structure. `GameplayEvent` is the common event contract, `GameplayEventListener` defines a listener, and `GameplayEventPublisher` registers listeners and publishes events. Event types include `EnemyDefeatedEvent` and `LevelCompletedEvent`.

The `boss` package contains boss-specific behavior. `BossManager` coordinates boss status, spawning, attacks, and boss events. `BossAttackSystem`, `BossAttackConfig`, `AttackPattern`, and `SpecialAttack` describe attack behavior. `BossEventManager`, `BossEvent`, and `BossEventListener` support boss-specific notifications. Boss status and spawn-related classes carry the data needed by the boss system.

General gameplay events and boss-specific events serve separate purposes.

### 4.6 `currency` and `shop` — Player assets and purchases

The `currency` package manages Credits, permanent ownership, player asset snapshots, and reward calculation. The `shop` package defines products and connects the shop interface to purchase processing.

Main classes include:

- **`PlayerAssets`** — shared in-memory entry point for the player's Credits and permanent unlocks.
- **`CurrencyBalance`** — stores the Credits balance and controls valid balance changes.
- **`UnlockManager`** — stores permanently unlocked content IDs.
- **`PlayerAssetsState`** — snapshot used to save and restore player asset data.
- **`RewardSystem`** — calculates rewards and holds pending currency until settlement.
- **`ShopProduct` and `ShopProducts`** — define and assemble products displayed in the shop.
- **`ShopController`** — connects the shop screen to purchase logic and save operations.
- **`PurchaseSystem` and `PurchaseResult`** — process purchase requests and represent their outcomes.
- **`PermanentUpgrade`** — defines permanent Campaign upgrade types, levels, prices, and bonuses.
- **`CampaignRewards`** — receives Campaign gameplay events and queues applicable rewards.
- **`RewardSettlementCoordinator`** — transfers pending rewards to player assets and coordinates saving.

The same `PlayerAssets` instance is used by shop purchases and Campaign reward handling. This keeps the player's balance and unlock state consistent.

### 4.7 `records` — Run records and achievements

The `records` package manages run sessions, records, achievements, and profile data.

- `RunSession` identifies a play session.
- `RunRecord` represents a completed run record.
- `RecordsService` coordinates record and achievement operations.
- `RunRecordRepository` defines the repository contract, and `InMemoryRunRecordRepository` provides an in-memory implementation.
- `ProfileSnapshot` and `ProfileStore` represent and store profile data.
- `Achievement` defines achievement types.
- `RunRecordFormatter` formats run-record information for display.

The records/profile data is stored separately from player asset data.

### 4.8 `audio`, `hud`, and `vfx` — Presentation support

The `audio` package handles audio configuration and playback. `AudioControls` applies audio settings, `AudioManager` exposes playback operations, and `AudioCache`, `AudioResource`, `AudioBus`, and `AudioMixer` support resource loading and audio playback.

The `hud` package contains data and display helpers for the heads-up display. `AssetHudSnapshot` represents asset information used by the HUD, while `FloatingScoreHud` displays score feedback.

The `vfx` package contains visual-effect and sprite helpers. `ParticleSystem` manages particles, `Particle` represents an individual particle, and `Starfield`, `ShipSprites`, `Icon`, and `RankBadge` support visual presentation.

## 5. Main System Flows

### 5.1 Application startup and screen navigation

```mermaid
flowchart TD
    A["engine.Core.main()"] --> B["engine.Core.run()"]
    B --> C["Configure application settings"]
    C --> D["Create Frame and drawing/input services"]
    D --> E["Create PlayerAssets and restore saved assets"]
    E --> F["Initialize ShopController and Campaign reward handling"]
    F --> G["Initialize RecordsService"]
    G --> H["Screen navigation"]
    H --> I["Title / Game Mode / Hangar / Shop / Settings"]
    H --> J["Campaign gameplay and result screens"]
    H --> K["High Scores / Player Records"]
    I --> L["Application exit"]
    J --> L
    K --> L
```

### 5.2 Gameplay flow

```mermaid
flowchart TD
    A["Core starts a Campaign run"] --> B["Create RunSession and GameState"]
    B --> C["Create and run GameScreen for the stage"]
    C --> D["Read input through InputManager"]
    C --> E["Update ship, enemies, bullets, items, obstacles, and boss"]
    C --> F["Process collisions and stage conditions"]
    C --> G["Publish gameplay events"]
    C --> H["Update score, player status, HUD, audio, and visual effects"]
    D --> I["Stage completion / defeat / exit"]
    E --> I
    F --> I
    G --> I
    H --> I
    I --> J["Return to Core and show result screen"]
```

`GameScreen` coordinates the active gameplay. Entity, item, boss, event, audio, HUD, and visual-effect classes provide specialized behavior used during the gameplay flow.

### 5.3 Level data flow

```mermaid
flowchart TD
    A["JSON level data"] --> B["JsonLevelReader / LevelJsonParser"]
    B --> C["LevelValidator and import policy"]
    C --> D["LevelDefinition"]
    D --> E["WaveDefinition"]
    E --> F["CustomLevelSession / LevelGameplayAdapter"]
    F --> G["Gameplay screen"]
    G -. export path .-> H["JsonLevelWriter"]
```

`JsonLevelWriter` provides the corresponding export path. The reader/writer interfaces keep level data handling separate from the gameplay code that uses the definitions.

### 5.4 Gameplay event and records flow

```mermaid
flowchart TD
    A["Gameplay action"] --> B["GameplayEventPublisher"]
    B --> C["EnemyDefeatedEvent"]
    B --> D["LevelCompletedEvent"]
    B --> E["Other published gameplay events"]
    C --> F["Registered listeners"]
    D --> F
    E --> F
    F --> G["CampaignRewards"]
    F --> H["Other registered listeners"]
    G --> I["Reward processing"]
    H --> J["Records and other event-related processing"]
```

The event publisher distributes gameplay events to registered listeners. `CampaignRewards` uses relevant events to determine which rewards should be queued. Records-related components handle run and achievement data through the records service.

### 5.5 Shop purchase flow

```mermaid
flowchart TD
    A["ShopScreen"] --> B["ShopController"]
    B --> C["Purchase processing"]
    C --> D["Check product and purchase requirements"]
    C --> E["Check ownership and available Credits"]
    D --> F{"Purchase accepted?"}
    E --> F
    F -- No --> G["Return purchase result"]
    F -- Yes --> H["Update PlayerAssets"]
    H --> I["ShopController requests save"]
    I --> J["FileManager"]
    J --> K["player_assets.properties"]
```

The shop screen forwards the selected product request. Purchase processing and player asset updates are handled by the relevant logic classes.

A successful in-memory purchase and a successful disk save are separate outcomes. If saving fails after the purchase updates memory, the latest state can be saved again without processing the purchase a second time.

### 5.6 Campaign reward and settlement flow

```mermaid
flowchart TD
    A["EnemyDefeatedEvent / LevelCompletedEvent"] --> B["CampaignRewards"]
    B --> C["RewardSystem"]
    C --> D["Pending reward amount"]
    D --> E["RewardSettlementCoordinator"]
    E --> F["Transfer pending reward to PlayerAssets"]
    F --> G["PlayerAssets snapshot"]
    G --> H["FileManager"]
    H --> I["player_assets.properties"]
```

`RewardSystem` calculates and accumulates pending currency. `CampaignRewards` connects Campaign events to reward calculation and prevents duplicate defeat events from being rewarded within a run. `RewardSettlementCoordinator` transfers the pending amount and coordinates saving.

A save retry saves the latest player asset snapshot without transferring the same reward again.

### 5.7 Records and profile persistence

```mermaid
flowchart TD
    A["Gameplay / completed run"] --> B["RecordsService"]
    B --> C["RunSession / RunRecord"]
    B --> D["Achievement checks"]
    C --> E["ProfileSnapshot"]
    D --> E
    E --> F["ProfileStore"]
    F --> G["records-achievements.properties"]
```

The records/profile path is separate from the player asset path. Run records and achievement/profile data are not part of the Credits save file.

## 6. Persistence and Data Boundaries

Player asset data is stored in `player_assets.properties`. It contains the balance, unlocked content IDs, and item-quantity data retained by the save format.

Records and achievement/profile data use a separate persistence path through `ProfileStore` and `records-achievements.properties`.

The project has two related but distinct item areas:

- `item` contains item management, drops, pickup handling, and buff application.
- `entity.item` contains concrete item implementations.

The `itemQuantities` field in the player asset save format is retained data. It should not be described as a complete inventory service.

Older Endless-related files are kept under `archive/endless/` and are not part of the active `src` architecture described here.

## 7. Important Architecture Rules

1. **Core coordinates the application.** It initializes shared services and manages screen navigation.
2. **Frame runs screens.** Screen classes implement their own interface or gameplay behavior.
3. **GameScreen coordinates gameplay.** Entity, item, boss, event, audio, HUD, and VFX classes provide specialized responsibilities.
4. **General gameplay events and boss events are separate.** The general `event` publisher handles gameplay events, while boss event classes handle boss-specific notifications.
5. **Screens forward requests to service/controller classes.** For example, `ShopScreen` forwards purchase requests to `ShopController`.
6. **The same PlayerAssets instance is shared.** Shop purchases and Campaign rewards update the same in-memory player asset state.
7. **A save retry must not repeat a transaction.** Retrying persistence saves the latest snapshot without repeating a purchase or reward transfer.
8. **Player asset data and records data are separate.** `player_assets.properties` and `records-achievements.properties` serve different purposes.
9. **Active source and archived code are separate.** Files under `archive/` are not presented as active `src/` implementation.
10. **Item management and concrete item classes have separate roles.** `item` and `entity.item` should not be merged into one package description.

## 8. Source Areas Covered

- `src/engine/` — application startup, frame, drawing, input, game state, settings/configuration, file handling, custom-level support, and reward settlement.
- `src/screen/` — screen base class, gameplay screen, menus, settings, shop, hangar, and result/record screens.
- `src/entity/` and `src/entity/item/` — game entities, player status, enemy formation, bullets, obstacles, and concrete item classes.
- `src/item/` — item management, drops, pickup handling, and buff application.
- `src/campaign/` and `src/level/` — Campaign progression, upgrades, difficulty adjustment, level/wave models, JSON reader/writer, and validation.
- `src/event/` and `src/boss/` — gameplay event publication, event types/listeners, boss management, attacks, and boss events.
- `src/currency/` and `src/shop/` — player assets, balance, unlocks, purchase/reward logic, shop products, and shop controller.
- `src/records/` — run sessions, records, achievements, profile store, and records service.
- `src/audio/`, `src/hud/`, and `src/vfx/` — audio playback, HUD data/display, and visual-effect helpers.

This document summarizes the architecture and main responsibilities. Exact method signatures and detailed behavior are defined by the corresponding Java source files.
