> **Historical guide — 14 November 2026.** The repository reference, former Endless behavior and implementation examples below belong to that dated baseline. Use the [v1.0.0 Player Guide](https://github.com/ogaji/Invaders-SDP-24592/blob/main/docs/PLAYER_GUIDE.md) and [Launcher Guide](https://github.com/ogaji/Invaders-SDP-24592/blob/main/docs/LAUNCHER.md) for current instructions. Original authorship and content are preserved.

## HanCode Currency System – Feature-by-Feature Usage and Execution Guide

**Team:** HanCode

**Project:** Space Invaders – Software Development Practices (CSE2024)

**Document Type:** User Guide & Execution Manual

**Last Reviewed:** 2026-11-14

**GitHub Repository:** [https://github.com/HyunseungJe/Invaders-SDP-24592](https://github.com/HyunseungJe/Invaders-SDP-24592)

---

## 1. Currency System Overview

### 1.1. Introduction

The Currency System manages Credits, the currency used in Space Invaders. Players earn Credits by defeating enemies or completing stages and can spend them in the Shop to purchase permanent upgrades and unlock ships.

The game tracks Credits separately from the player's Score and saves earned Credits and purchased content so they remain available after the game ends.

### 1.2. Main Features

| Feature | Description |
| --- | --- |
| Balance Management | Checks the Credits balance, adds and deducts Credits, and validates transactions. |
| Reward System | Awards Credits for defeating enemies and clearing Campaign stages. |
| Shop / Purchase System | Lets players spend Credits on permanent upgrades and ship unlocks. |
| Ownership Management | Tracks ownership of purchased upgrades and unlocked content. |
| Data Persistence | Saves the balance and purchase status to a file and restores them when the game restarts. |
| HUD Integration | Displays current Credits and pending rewards on the HUD during play. |

### 1.3. Main Classes

| Class | Role |
| --- | --- |
| `CurrencyBalance` | Tracks the Credits balance and handles additions and deductions |
| `PlayerAssets` | Manages the currency balance and permanent unlocks together |
| `RewardSystem` | Calculates rewards for defeating enemies and clearing stages |
| `CampaignRewards` | Manages Campaign reward events and settles rewards |
| `EndlessRewards` | Manages rewards for defeating enemies in Endless mode |
| `ShopCatalog` | Manages available content and prices |
| `PurchaseSystem` | Validates purchase requirements and processes purchases |
| `ShopController` | Connects Shop purchases to the save process |
| `ShopScreen` | Handles the Shop UI and user input |
| `PermanentUpgrade` | Defines permanent upgrade types, levels, and effects |
| `FileManager` | Saves and loads player data |

---

## 2. Project Environment and Setup

### 2.1. Runtime Environment

The project requires the following environment.

| Item | Requirement |
| --- | --- |
| Programming Language | Java |
| Java Version | JDK 17 or later |
| Recommended IDE | IntelliJ IDEA |
| Build Tool | Gradle Wrapper |
| Main Class | `engine.Core` |
| Source Directory | `src` |
| Resource Directory | `res` |

The project uses Java 17 as its language level. The Gradle Wrapper runs the required build tools.

### 2.2. Downloading the GitHub Repository

First, run the following commands in a terminal to download the project.

```txt
git clone https://github.com/HyunseungJe/Invaders-SDP-24592.git

cd Invaders-SDP-24592
```

### 2.3. Running with Gradle

**Windows**

```txt
.\gradlew.bat run
```

**macOS / Linux**

```txt
sh ./gradlew run
```

When the game starts successfully, the Space Invaders window opens. The main menu provides access to Campaign, Endless, and the Shop, among other features.

### 2.4. Running in IntelliJ IDEA

1. Launch IntelliJ IDEA.
2. Select `Open` to open the downloaded project folder.
3. Import the Gradle project.
4. Verify that the Project SDK is set to Java 17 or later.
5. Run the Gradle `run` task.

To run the game directly without Gradle, mark `src` as Sources Root and `res` as Resources Root, then run the `engine.Core` class.

The `res` folder contains images, fonts, and other resources required by the game, so it must be accessible on the runtime classpath.

### 2.5. Running Tests

Run the following command to execute the project's tests and verification tasks.

**Windows**

```txt
.\gradlew.bat check
```

**macOS / Linux**

```txt
sh ./gradlew check
```

The `check` task runs the registered tests and verification tasks. If any fail, check the error messages in the terminal.

---

## 3. Currency Balance Management

### 3.1. Feature Description

The `CurrencyBalance` class manages the player's Credits.

Its main functions are as follows.

- Check the current balance
- Add Credits
- Deduct Credits
- Check whether the balance covers a purchase
- Prevent invalid amounts and deductions that exceed the balance

The balance cannot be negative. An invalid transaction leaves the balance unchanged.

### 3.2. Code Example for Checking and Updating the Balance

Related file: `src/currency/CurrencyBalance.java`

```txt
import currency.CurrencyBalance;

CurrencyBalance balance = new CurrencyBalance();

// Add 100 Credits
balance.add(100);

// Check current balance
System.out.println(balance.getBalance());

// Check affordability
boolean canBuy = balance.canAfford(50);

// Deduct 50 Credits
boolean success = balance.deduct(50);

// Check remaining balance
System.out.println(balance.getBalance());
```

**Expected Output**

```txt
100
50
```

This standalone example demonstrates the basic behavior of a `CurrencyBalance` object. The game uses separate logic to process Shop purchases.

### 3.3. Main Methods

| Method | Description | Return Value |
| --- | --- | --- |
| `getBalance()` | Returns the current Credits balance | `int` |
| `add(int amount)` | Adds the specified amount of Credits | `boolean` |
| `deduct(int amount)` | Deducts the specified amount of Credits | `boolean` |
| `canAfford(int amount)` | Checks whether the balance covers the specified amount | `boolean` |

`add()` and `deduct()` return `true` on success and `false` for an invalid request.

### 3.4. Usage Notes

- The amount of Credits added or deducted must be greater than 0.
- A deduction cannot exceed the current balance.
- The system rejects additions that would exceed the integer range.
- In `PlayerAssets`, methods that directly change the balance have package-private access.
- In the game, Credits must be awarded through `RewardSystem` and deducted for purchases through `PurchaseSystem`.

---

## 4. Reward System – Earning Credits and Receiving Rewards

### 4.1. Feature Description

The Reward System awards Credits when enemies are defeated or stages are cleared during play.

Campaign and Endless currently use different reward rules.

### 4.2. Campaign Rewards for Defeating Enemies

In Campaign, the number of Credits awarded depends on the enemy type.

| Enemy Type | Credits Awarded |
| --- | --- |
| Enemy A | 10 |
| Enemy B | 15 |
| Enemy C | 20 |
| Bonus Enemy | 20 |
| Boss A | 50 |
| Boss B | 50 |

The system calculates the reward when the defeat event for that enemy occurs.

If the same defeat event ID is received more than once, the system awards the reward only once.

### 4.3. Campaign Stage Clear Rewards

Completing a Campaign stage awards additional Credits based on difficulty.

| Difficulty | Additional Credits |
| --- | --- |
| Easy | 50 |
| Normal | 100 |
| Hard | 200 |

The stage clear reward is settled after the game screen finishes its end-of-stage processing and the end delay has elapsed.

A failed or unfinished stage awards no clear bonus. However, the player may retain rewards earned for defeating enemies before the stage failed.

### 4.4. Reward Calculation Example

Suppose a player completes the following actions on Normal difficulty.

| Event | Calculation | Credits Earned |
| --- | --- | --- |
| Defeat 3 Enemy A units | 3 × 10 | 30 |
| Defeat 2 Enemy B units | 2 × 15 | 30 |
| Clear a Normal stage | 1 × 100 | 100 |
| Total | | **160** |

The player earns a total of 160 Credits in this stage.

### 4.5. RewardSystem Code Example

Related file: `src/currency/RewardSystem.java`

```txt
import currency.PlayerAssets;
import currency.RewardSystem;
import engine.GameplayConfig;

PlayerAssets assets = new PlayerAssets();
RewardSystem rewards = new RewardSystem(assets);

// Enemy A defeated
rewards.rewardEnemy("A");

// Normal stage completed
rewards.rewardLevel(GameplayConfig.NORMAL);

// Check pending rewards
System.out.println(rewards.getPendingCurrency());

// Transfer rewards to player assets
rewards.settle();

// Check updated balance
System.out.println(assets.getBalance());
```

**Expected Output**

```txt
110
110
```

`rewardEnemy()` and `rewardLevel()` accumulate rewards in `pendingCurrency` before they are added to the balance.

The balance changes when `settle()` runs successfully.

This example shows how the reward system works. In Campaign, `CampaignRewards` manages game events and determines when rewards are settled.

### 4.6. Endless Rewards

In Endless, each defeat event awards 1 Credit regardless of enemy type.

```txt
static final int CREDITS_PER_DEFEAT = 1;
```

For example, defeating 30 enemies in Endless earns 30 Credits.

Endless has no separate stage clear or difficulty bonus.

When the player dies or exits the game screen with Escape, the game attempts to settle and save the Credits accumulated during that run.

### 4.7. Checking Rewards in the Game

1. Launch the game.
2. Select Campaign or Endless from the main menu.
3. Defeat enemies during play.
4. Check how the Credits shown on the HUD change.
5. In Campaign, also check the stage clear bonus.
6. Exit the game screen and return to the main menu.
7. Open the Shop and check the current Credits balance.

During play, the HUD may include rewards for defeated enemies that have yet to be saved. The Credits shown on the HUD may therefore differ temporarily from the Credits saved to disk.

---

## 5. Shop & Purchase System – Making Purchases and Deducting Credits

### 5.1. Feature Description

The Shop System lets players spend their Credits on permanent upgrades and ship unlocks.

The Shop currently has the following sections.

| Section | Content Available for Purchase |
| --- | --- |
| Upgrades | Hull, Engine, Reloader |
| Unlocks | Standard Ship, Heavy Tank, Speedster |

### 5.2. Using the Shop

1. Launch the game and select Shop from the main menu.
2. Use the arrow keys to select the desired product.
3. Check the price of the selected product and your current Credits.
4. Press Space or Enter to purchase it.
5. Check the purchase result message.
6. Press Esc to return to the main menu.

**Shop Controls**

| Key | Action |
| --- | --- |
| ↑ / ↓ | Switch Shop sections |
| W / S | Switch Shop sections |
| ← / → | Change the selected product |
| A / D | Change the selected product |
| Space / Enter | Purchase or select a product |
| Esc | Exit the Shop |
| R | Retry saving after a save failure |

### 5.3. Purchase Process

When a purchase is requested, the system takes the following steps.

1. Check that the product ID is valid.
2. Check that the product is of a purchasable type.
3. Check whether the content has already been purchased.
4. Check whether the purchase prerequisites have been met.
5. Check that the player's Credits cover the product price.
6. Deduct the Credits if the requirements are met.
7. Mark the purchased content as unlocked.

If a problem occurs during a purchase, the system preserves the original balance and ownership status or restores the deducted amount as needed.

### 5.4. Purchase Processing Code Example

Related file: `src/shop/ShopController.java`

```txt
public synchronized PurchaseResult purchase(String productId) {
    for (ShopProduct product : products) {
        if (product.getId().equals(productId)
                && product.isAvailableByDefault()) {
            return PurchaseResult.ALREADY_UNLOCKED;
        }
    }

    PurchaseResult result =
            purchases.purchaseUnlockable(productId);

    if (result == PurchaseResult.SUCCESS) {
        saveLatestAssets();
    }

    return result;
}
```

This method handles product purchase requests in the Shop.

It uses `purchaseUnlockable()` to validate the purchase requirements and saves the updated player assets after a successful purchase.

The method returns the purchase result as a `PurchaseResult`.

### 5.5. Purchase Results and Error Handling

| PurchaseResult | Meaning |
| --- | --- |
| `SUCCESS` | Purchase succeeded |
| `INSUFFICIENT_FUNDS` | Insufficient Credits |
| `ALREADY_UNLOCKED` | Content already owned |
| `INVALID_ITEM_ID` | Invalid product ID |
| `CATEGORY_MISMATCH` | Incorrect product category or unregistered product |
| `ITEM_NOT_AVAILABLE` | Purchase unavailable, for example because a prerequisite has not been met |

A failed purchase should leave both the Credits balance and product ownership unchanged.

A purchase result of `SUCCESS` confirms the purchase only. Check separately whether the file was saved successfully.

---

## 6. Permanent Upgrades & Ship Unlocks

### 6.1. Types of Permanent Upgrades

The Shop currently offers three permanent upgrades: Hull, Engine, and Reloader.

Each upgrade can be purchased up to Level 3.

| Upgrade | Level 1 | Level 2 | Level 3 |
| --- | --- | --- | --- |
| Hull | Maximum lives +1 | Maximum lives +2 | Maximum lives +3 |
| Engine | Movement speed +1 | Movement speed +2 | Movement speed +3 |
| Reloader | 10% reduction in firing interval | 20% reduction in firing interval | 30% reduction in firing interval |

Each level shows the total effect relative to the ship's base stats. Effects do not stack with those of previous levels.

### 6.2. Upgrade Prices

| Level | Price |
| --- | --- |
| Level 1 | 100 Credits |
| Level 2 | 250 Credits |
| Level 3 | 500 Credits |
| Total | **850 Credits** |

Purchasing all three levels of one upgrade costs a total of 850 Credits.

Upgrade levels must be purchased in sequence. Level 1 must be purchased before Level 2 or Level 3.

Once Level 3 has been purchased, the Shop displays `MAX`.

### 6.3. Applying Upgrades

1. Earn Credits by playing Campaign or Endless.
2. Open the Shop from the main menu.
3. Select the desired upgrade in the Upgrades section.
4. Spend Credits to purchase that level.
5. Leave the Shop and start a new Campaign.
6. Check that the purchased upgrade has taken effect.

Permanent upgrades take effect at the start of the next Campaign.

In the current implementation, permanent upgrades do not apply to Endless or Custom Level.

### 6.4. Ship Unlocks

The Shop currently manages the following three ships.

| Ship | Price | Initial Status |
| --- | --- | --- |
| Standard Ship | 0 Credits | Available by default |
| Heavy Tank | 0 Credits | Available by default |
| Speedster | 200 Credits | Locked |

Speedster must be purchased in the Shop before it can be used.

**Purchasing Speedster**

1. Go to the Unlocks section of the Shop.
2. Select Speedster.
3. Check that you have at least 200 Credits.
4. Press Space or Enter to purchase it.
5. From the main menu, go to `Hangar > Choose ship`.
6. Select the unlocked Speedster.

Speedster cannot be selected in the Hangar until it is purchased. After purchase, the ship is available to use.

Purchase and unlock status are retained when the game restarts.

The current upgrade effects and some product prices are provisional and may change as the game is balanced.

---

## 7. Data Persistence – Saving and Loading Data

### 7.1. Feature Description

The Currency System saves the player's Credits and purchase history so they are retained after the game ends.

`FileManager` handles saving and stores the data in a Java Properties file.

### 7.2. Save File Details

| Item | Details |
| --- | --- |
| File name | `player_assets.properties` |
| File format | Properties |
| Save class | `engine.FileManager` |
| Saved data | Credits balance, permanent unlock IDs, and legacy item quantities for compatibility |
| Save location | Path specified by `invaders.storageDir` |

Running the game with Gradle's `run` task sets the save location to the project root directory.

In a typical Gradle run, the file is located as shown below.

```txt
Invaders-SDP-24592/
    player_assets.properties
```

The save location may differ when the game is run directly or from a JAR.

### 7.3. Save File Example

The following example illustrates the save file structure.

```txt
version=1
balance=250
unlockedContentIds=upgrade.hull.1,ship.speedster
itemQuantities=
```

The actual file may include Properties comments or date information, and the unlock IDs may appear in a different order.

The fields have the following meanings.

| Field | Meaning |
| --- | --- |
| `version` | Save data format version |
| `balance` | Current Credits balance |
| `unlockedContentIds` | IDs of purchased or unlocked content |
| `itemQuantities` | Item quantities retained for compatibility with the previous save format |

The services for purchasing and using consumable items have been removed. The related field is retained for compatibility with existing save data.

### 7.4. Code Example for Saving Data

Related file: `src/engine/FileManager.java`

```txt
public void savePlayerAssets(
        final PlayerAssetsState state) throws IOException {

    savePlayerAssets(
            state,
            resolveStoragePath(ASSETS_FILENAME)
    );
}
```

This method writes the supplied `PlayerAssetsState` to the designated save location.

The save process creates a temporary file and then atomically replaces the existing file. This reduces the risk of corrupting a valid file if saving fails.

### 7.5. Loading Data

When the game starts, it loads the saved player assets to restore the Credits balance and purchase status.

The relevant method is shown below.

```txt
public PlayerAssetsState loadPlayerAssets()
        throws IOException {

    return loadPlayerAssets(
            resolveStoragePath(ASSETS_FILENAME)
    );
}
```

If no save file exists, the game starts with the default state.

The default state is as follows.

- Credits: 0
- Unlocked content: None
- Saved item quantities: None

Even if the save file exists, loading may fail if the data format, balance, or another value is invalid.

### 7.6. Verifying Saves

1. Launch the game.
2. Earn Credits by playing Campaign or Endless.
3. Exit the game screen to settle the rewards.
4. Check the balance in the Shop and purchase a product.
5. Exit the game normally.
6. Check that the `player_assets.properties` file has been created.
7. Restart the game.
8. Verify that the previous Credits balance and purchased content have been retained.

### 7.7. Save Failures and Retries

If a file save fails, changes from a purchase or reward settlement may remain in memory while the game is running.

If saving fails in the Shop, press R or select Retry save to try again.

Related file: `src/shop/ShopController.java`

```txt
public synchronized boolean retrySave() {
    return saveStatus != SaveStatus.FAILED
            || saveLatestAssets();
}
```

A retry saves the latest player assets without repeating the purchase.

If saving rewards fails in Campaign or Endless, the player can select Retry or Continue on the end-of-game screen.

Forcing the game process to quit after a save failure may cause data held only in memory to be lost.

---

## 8. Feature-by-Feature Execution and Verification Guide

The following scenarios describe how to verify the main features of the Currency System.

| Test Case | Test Procedure | Expected Result |
| --- | --- | --- |
| TC-01 | Defeat one Enemy A in Campaign | The Credits shown on the HUD increase by 10 |
| TC-02 | Complete a stage on Normal difficulty | A clear bonus of 100 is awarded after end-of-stage processing |
| TC-03 | Defeat 10 enemies in Endless | The player earns 10 Credits |
| TC-04 | Purchase Hull Level 1 with sufficient Credits | 100 Credits are deducted and Level 1 is unlocked |
| TC-05 | Attempt a purchase with insufficient Credits | The purchase fails and the balance stays the same |
| TC-06 | Attempt to repurchase a product already owned | The duplicate purchase is rejected |
| TC-07 | Request Level 2 without owning Level 1 | The purchase is rejected because the prerequisite is unmet |
| TC-08 | Purchase Hull through Level 3 | The Shop displays MAX |
| TC-09 | Try to select Speedster in the Hangar before purchase | Selection is blocked |
| TC-10 | Select Speedster in the Hangar after purchase | The ship is available to use |
| TC-11 | Exit and restart the game after a purchase | Credits and purchase status are retained |
| TC-12 | Select Retry save after a save failure | Saving is retried without repeating the purchase |

+) This table lists verification procedures and expected results for the current implementation. Record whether each test was actually completed in the results of a separate QA run.

---

## 9. Usage Notes and Limitations

### 9.1. Credits and Score

Credits are the currency used for Shop purchases. Score measures game performance. The game tracks the two values separately.

### 9.2. Reward Settlement Timing

Rewards for defeating enemies accumulate during play. The game settles the balance and saves it to a file when the player exits the game screen.

The Campaign clear bonus is awarded after end-of-stage processing is complete.

### 9.3. Preventing Duplicate Rewards

Both Campaign and Endless check enemy defeat event IDs to prevent duplicate rewards for the same event.

### 9.4. Preserving Data After a Failed Purchase

If a purchase is rejected because of insufficient Credits, prior ownership, or unmet purchase prerequisites, the balance and purchase status should remain unchanged.

### 9.5. Where Permanent Upgrades Apply

Purchased permanent upgrades apply to Campaign mode. They do not apply to Endless or Custom Level.

### 9.6. Managing the Save File

Editing `player_assets.properties` directly may introduce invalid formatting or values that cause loading errors.

Before testing changes that reset or modify save data, back up the existing file.

### 9.7. Force Quit Precautions

Forcing the game to quit after a save failure may cause the loss of Credits or purchase records that have yet to be written to the file.

Use the game's normal exit option when possible. If a save failure message appears, use the retry option.

### 9.8. Currently Unsupported Features

The services for purchasing and using consumable items have been removed from the Currency System.

A separate Item System manages field item pickups and temporary item effects.

---

## 10. Related Source Code and Reference Documents

| File | Description |
| --- | --- |
| `src/currency/CurrencyBalance.java` | Credits balance management |
| `src/currency/PlayerAssets.java` | Currency and unlock status management |
| `src/currency/RewardSystem.java` | Reward calculation and settlement |
| `src/currency/PurchaseSystem.java` | Purchase validation and Credits deduction |
| `src/currency/ShopCatalog.java` | Product catalog management |
| `src/currency/PermanentUpgrade.java` | Permanent upgrade information |
| `src/engine/CampaignRewards.java` | Campaign reward events |
| `src/engine/EndlessRewards.java` | Endless reward events |
| `src/shop/ShopController.java` | Shop purchase and save handling |
| `src/screen/ShopScreen.java` | Shop UI |
| `src/engine/FileManager.java` | Saving and loading |
| `docs/Permanent-Upgrades.md` | Existing guide to using permanent upgrades |
| `teams/HanCode.md` | HanCode team requirements and implementation status |

**GitHub Reference Links**

- Repository: [https://github.com/HyunseungJe/Invaders-SDP-24592](https://github.com/HyunseungJe/Invaders-SDP-24592)
- Team Requirements: [https://github.com/HyunseungJe/Invaders-SDP-24592/blob/main/teams/HanCode.md](https://github.com/HyunseungJe/Invaders-SDP-24592/blob/main/teams/HanCode.md)
- Permanent Upgrades: [https://github.com/HyunseungJe/Invaders-SDP-24592/blob/main/docs/Permanent-Upgrades.md](https://github.com/HyunseungJe/Invaders-SDP-24592/blob/main/docs/Permanent-Upgrades.md)

---

**Document Review Scope:** This guide is based on the Currency, Shop, Reward, and Persistence implementations and project documentation on the GitHub `main` branch as of November 14, 2026. The code examples and test scenarios are based on the repository implementation. No separate local build or verification by running the game was performed.