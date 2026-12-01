## 1.Purpose

The Currency System manages the player's Credits, permanent unlocks, shop purchases, gameplay rewards, and saved player asset data.

The implementation connects three main areas:

- `currency` : player balance, permanent ownership, purchase data, reward calculation, and player asset snapshots.
- `shop`: shop product definitions and the controller used by the shop screen.
- `engine`: application initialization, Campaign reward handling, reward settlement, and file persistence.

The same `PlayerAssets` instance is shared by the shop and Campaign reward handling. This keeps the player's balance and permanent unlock state consistent across these systems.

## 2. Overall Structure

```mermaid
flowchart TD
    Core --> PlayerAssets
    Core --> ShopController
    Core --> CampaignRewards

    ShopController --> PurchaseSystem
    PurchaseSystem --> ShopCatalog
    PurchaseSystem --> PlayerAssets

    CampaignRewards --> RewardSystem
    RewardSystem --> PlayerAssets

    PlayerAssets --> PlayerAssetsState
    PlayerAssetsState --> FileManager
    FileManager --> PlayerSave["player_assets.properties"]

    ShopController -. product definitions .-> ShopProducts
    ShopProducts --> ShopProduct
```

The shop also uses `ShopProducts`, `ShopProduct`, and `ShopCatalog` to define products and their purchase requirements.

## 3. Main Classes and Responsibilities

### 3.1 `CurrencyBalance`

`CurrencyBalance` stores and updates the player’s current Credits balance.

Main responsibilities:

- Starts with an initial balance.
- Returns the current balance through `getBalance()`.
- Checks whether an amount can be afforded through `canAfford(int amount)`.
- Adds Credits through `add(int amount)`.
- Deducts Credits through `deduct(int amount)`.

The class prevents the balance from becoming negative. It also rejects invalid additions and protects against integer overflow. Balance changes are normally accessed through `PlayerAssets`.

### 3.2 `UnlockManager`

`UnlockManager` stores the IDs of content that the player has permanently unlocked.

Main methods:

- `isUnlocked(String contentId)`: checks whether an ID is unlocked.
- `unlock(String contentId)`: adds a valid ID to the unlocked set.
- `copyUnlockedContentIds()`: returns a separate copy of the unlocked IDs for a save snapshot.

The class rejects null, blank, and duplicate IDs. It is responsible for permanent ownership, not consumable item usage.

### 3.3 `PlayerAssets`

`PlayerAssets` is the shared in-memory entry point for player asset data. It combines `CurrencyBalance` and `UnlockManager`.

Main methods:

- `getBalance()`: returns the current Credits balance.
- `canAfford(int amount)`: checks whether the player can afford an amount.
- `isUnlocked(String contentId)`: checks permanent ownership.
- `snapshot()`: creates a `PlayerAssetsState` from the current data.
- `restore(PlayerAssetsState state)`: validates and restores saved data.

The class also provides the operations used by the currency-related logic to add or deduct Credits and unlock content.

When restoring a snapshot, the data is validated before the current state is replaced. This prevents an invalid save from partially changing the player’s assets.

The class retains legacy item-quantity data for save compatibility. This data should not be confused with a complete consumable inventory API.

### 3.4 `PlayerAssetsState`

`PlayerAssetsState` is an immutable snapshot of player asset data. It is used when saving and restoring progress.

The snapshot contains:

- `balance`: the player’s Credits balance.
- `unlockedContentIds`: IDs of permanently unlocked content.
- `itemQuantities`: item-quantity data retained by the save format.

The constructor validates the data and makes defensive copies. Its returned collections cannot be modified through the snapshot.

### 3.5 `ShopCatalog`

`ShopCatalog` stores product information used during purchase validation.

It distinguishes upgrade products from unlockable products and stores their prices and prerequisite unlock IDs.

Main responsibilities:

- Register upgrade and unlockable products.
- Retrieve a product’s registered price.
- Retrieve its prerequisite unlock ID.
- Check whether a product is registered as an upgrade or unlockable.

The catalog is the source of purchase requirements. The shop screen does not decide or override the purchase price.

### 3.6 `PurchaseSystem`

`PurchaseSystem` validates and processes permanent unlock purchases. It works with `PlayerAssets` and the product information in `ShopCatalog`.

The purchase process checks the product ID, product registration, existing ownership, prerequisite unlocks, and the player’s available Credits. When the purchase succeeds, the price is deducted and the content is unlocked.

The operation returns a `PurchaseResult`, allowing the shop interface to respond to the purchase outcome rather than relying only on a boolean value.

### 3.7 `PurchaseResult`

`PurchaseResult` represents the outcome of a purchase.

The documented result values are:

- `SUCCESS`
- `INVALID_ITEM_ID`
- `ITEM_NOT_AVAILABLE`
- `CATEGORY_MISMATCH`
- `INSUFFICIENT_FUNDS`
- `ALREADY_UNLOCKED`

The shop screen uses the result to display an appropriate message to the player.

### 3.8 `PermanentUpgrade`

`PermanentUpgrade` defines the permanent Campaign upgrade types and their levels.

The configured upgrade types are:

- `HULL`: increases maximum lives.
- `ENGINE`: increases movement speed.
- `RELOADER`: reduces the shot interval.

Each upgrade defines its name, maximum level, product ID, prerequisite, price, and bonus for a level. Upgrade levels are cumulative: a higher level is effective only when the required earlier levels have also been unlocked.

### 3.9 `RewardSystem`

`RewardSystem` calculates rewards for defeated enemies and completed Campaign stages. Rewards are first accumulated as pending currency. The player’s balance is updated when settlement succeeds.

Main responsibilities include:

- Configure and retrieve enemy reward amounts.
- Add enemy rewards to the pending amount.
- Configure the base stage-completion reward.
- Calculate a difficulty-adjusted stage reward.
- Add a stage reward to the pending amount.
- Return the pending currency amount.
- Settle pending currency into `PlayerAssets`.

The default enemy reward configuration includes BASIC = 10, FAST = 25, and TANK = 50. The base stage reward is handled separately and is adjusted according to the selected difficulty.

Pending rewards are cleared only after the transfer succeeds. If the balance cannot accept the transfer, the pending amount remains available for another settlement attempt. `RewardSystem` does not save data to disk by itself.

## 4. Supporting Classes and Integration

### 4.1 `ShopProduct`

`ShopProduct` is an immutable description of a product shown in the shop. It stores product information such as its ID, name, category, price, description, prerequisite unlock ID, and related ship information.

The `ship(...)` factory method is used to create ship products. Products marked as available by default do not need to be purchased as permanent unlocks.

### 4.2 `ShopProducts`

`ShopProducts.availableProducts()` builds the products available to the shop. It creates the configured levels for permanent upgrades and adds products for the ship types.

`visibleProducts(...)` determines which products are shown, including the next available upgrade level. When an upgrade reaches its maximum level, the shop can display it as `MAX`.

### 4.3 `ShopController`

`ShopController` connects the shop interface to player assets and purchase processing.

Main responsibilities include:

- Return the products currently visible in the shop.
- Return the current Credits balance.
- Check whether a ship is available by default or has been unlocked.
- Provide a player asset snapshot.
- Forward purchase requests to `PurchaseSystem`.
- Save the updated player assets after a successful purchase.
- Report the save status and retry saving when necessary.

A successful purchase and a successful disk save are separate outcomes. If saving fails after the in-memory purchase succeeds, the updated state remains in memory. Retrying the save writes the latest state without processing the purchase again.

### 4.4 `RewardSettlementCoordinator`

`RewardSettlementCoordinator` connects `RewardSystem`, `PlayerAssets`, and `FileManager`.

- `processSettlement()` transfers pending rewards to the player’s balance and then saves a fresh asset snapshot.
- `retrySave()` saves the latest snapshot without transferring the same pending rewards again.

The returned settlement result distinguishes a failed reward transfer from a failed save operation.

### 4.5 `CampaignRewards`

`CampaignRewards` connects Campaign gameplay events to `RewardSystem`.

It listens for enemy-defeated and level-completed events. It tracks defeat event IDs so that the same defeat event is not rewarded more than once during a run. Stage-completion bonuses are processed after the stage screen closes.

The class also coordinates queued rewards and settlement retries. Reward calculation and event deduplication remain separate responsibilities: `RewardSystem` calculates and accumulates the amount, while `CampaignRewards` determines which gameplay events should produce rewards.

### 4.6 `FileManager`

`FileManager` handles player asset persistence. Player asset data is stored in `player_assets.properties`.

The saved data includes:

- `version`
- `balance`
- `unlockedContentIds`
- `itemQuantities`

Saving uses a temporary file and an atomic replacement operation. Loading validates the stored format and player asset values. If the save file does not exist, an empty player asset state is used. Invalid or unsupported save data produces an `IOException`.

### 4.7 `Core`

`Core` initializes the shared player assets and the systems that use them.

During application startup, it creates `PlayerAssets`, loads the saved state through `FileManager`, restores that state, and creates the shop and Campaign reward handling with the shared asset object. It also initializes the records service used by the rest of the application.

This shared setup ensures that shop purchases and Campaign rewards update the same player asset state.

## 5. Main Data and Control Flows

### 5.1 Purchase flow

```mermaid
flowchart TD
    A["Player selects product in ShopScreen"] --> B["ShopController.purchase()"]
    B --> C["PurchaseSystem"]
    C --> D["ShopCatalog: product and requirements"]
    C --> E["PlayerAssets: ownership and Credits"]
    D --> F{"Purchase valid?"}
    E --> F
    F -- No --> G["PurchaseResult: rejected"]
    F -- Yes --> H["Deduct Credits and unlock content"]
    H --> I["PurchaseResult: success"]
    I --> J["ShopController saves snapshot"]
    J --> K["FileManager"]
    K --> L["player_assets.properties"]
```

A rejected purchase does not change the player’s balance or unlock state. A successful purchase updates the in-memory state before the save is attempted.

### 5.2 Campaign reward flow

```mermaid
flowchart TD
    A["EnemyDefeatedEvent / LevelCompletedEvent"] --> B["CampaignRewards"]
    B --> C["RewardSystem"]
    C --> D["Pending currency"]
    D --> E["RewardSettlementCoordinator"]
    E --> F["PlayerAssets"]
    F --> G["PlayerAssetsState snapshot"]
    G --> H["FileManager"]
    H --> I["player_assets.properties"]
```

Rewards are accumulated first and transferred to the player’s balance during settlement. Event deduplication is handled by the Campaign reward handler, not by `RewardSystem`.

### 5.3 Save and load flow

```mermaid
flowchart TD
    subgraph Startup["Application startup"]
        A["FileManager loads player asset data"] --> B["PlayerAssetsState"]
        B --> C["PlayerAssets.restore()"]
        C --> D["Shared player state"]
    end

    subgraph Saving["After purchase or reward settlement"]
        E["PlayerAssets.snapshot()"] --> F["PlayerAssetsState"]
        F --> G["FileManager saves snapshot"]
        G --> H["player_assets.properties"]
    end
```

## 6. Important Design Rules

1. **Credits and score are separate values.** The currency balance is managed by `CurrencyBalance`.
2. **The balance must not become negative.** Purchase processing checks affordability before deducting Credits.
3. **Purchase requirements come from the catalog.** The shop interface does not set the authoritative price.
4. **Permanent ownership is ID-based.** `UnlockManager` stores unlocked content IDs.
5. **Upgrade levels depend on earlier levels.** A higher tier requires the earlier tiers to be unlocked.
6. **The same `PlayerAssets` instance is shared.** Shop purchases and Campaign rewards update the same in-memory state.
7. **A save retry must not repeat a transaction.** Retrying persistence saves the latest state without repeating a purchase or reward transfer.
8. **Reward event deduplication is separate from reward calculation.** `CampaignRewards` tracks gameplay event IDs; `RewardSystem` calculates and accumulates rewards.
9. **Snapshots are immutable.** `PlayerAssetsState` validates and protects its stored collections.
10. **Legacy item-quantity data is not the same as a consumable inventory service.** The save format retains this data, while item behavior is handled by the game’s item-related classes.

## 7. Implementation Scope

The Currency System covers Credits balance management, permanent unlock ownership, shop purchase processing, Campaign reward calculation and settlement, and player asset persistence.

The player asset save format retains `itemQuantities` for compatibility. This field is documented as saved data and is not presented as a complete consumable inventory feature.

The active reward flow described here is the Campaign reward flow. Older Endless-related reward code is not included in the active system structure.

## 8. Related Source Areas

- `src/currency/` — balance, player assets, unlock ownership, catalog data, and reward calculation.
- `src/shop/` — shop products and shop controller.
- `src/engine/` — application initialization, Campaign reward handling, reward settlement, and file persistence.
- `src/screen/` — shop interface and screen navigation.

This document summarizes the main responsibilities and data flow. Exact method signatures and implementation details are defined by the corresponding Java source files.