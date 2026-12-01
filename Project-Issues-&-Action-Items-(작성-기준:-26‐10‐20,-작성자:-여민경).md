## 1. Overview of Project Issue Management

This document provides an overview of the implementation status and remaining tasks for the in-game currency, rewards, purchases, ownership management, and player asset persistence features handled by the HanCode team

Based on the source code in the project's main branch and the requirements specified in teams/HanCode.md, this document distinguishes between the implementation status of each feature and its integration status within the game

## 2. Key Issues by Major Feature

| Issue | Confirmed Implementation | Impact | Required Action |
| --- | --- | --- | --- |
| 1. Currency Management | Currency and asset management implemented through `CurrencyBalance` and `PlayerAssets` | Shared asset information can be used across reward and purchase systems | Verify the actual in-game usage flow |
| 2. Enemy Defeat Rewards | Reward calculation and accumulation by enemy type implemented in `RewardSystem` | Currency rewards can be calculated based on enemy defeats | Verify integration with actual enemy defeat events |
| 3. Level Completion Rewards | Difficulty-based level completion bonus calculation implemented | Additional rewards can be calculated upon successful level completion | Verify integration with stage completion events |
| 4. Reward Accumulation and Settlement | `settle()` implemented to apply accumulated rewards to the currency balance | Rewards earned during gameplay can be settled collectively | Verify integration with the actual game termination flow |
| 5. Settlement and Save Management | `RewardSettlementCoordinator` supports saving and failure handling after settlement | Settlement and file saving can be handled separately | Verify whether it is invoked during actual gameplay |
| 6. Shop and Purchase Features | `ShopScreen`, `ShopController`, and `PurchaseSystem` implemented | The shop screen includes code for browsing products, and the purchase code handles purchase requests. | Verify product registration and navigation to the shop screen |
| 7. Permanent Unlocks and Inventory Quantities | `UnlockManager` and `InventoryManager` implemented | Unlockable content and item ownership quantities can be managed | Verify integration with actual item data |
| 8. Consumable Item Usage | `ItemUseService` and `ItemUseController` implemented | The item-use code handles requests to use consumables in the player's inventory. | Verify integration with in-game effects and player input |
| 9. Asset Saving | `FileManager` implements saving of currency balances, permanent unlocks, and inventory quantities | Player asset states can be preserved | Validate saving at actual in-game save points |
| 10. Asset Loading | Asset loading implemented in `FileManager`, with initial asset loading confirmed in `Core` | Saved player assets can be restored when the game starts | Verify behavior under error conditions |
| 11. Testing | Feature-specific test code exists | Individual tests cover rewards, purchases, settlement, and asset saving and loading. | Confirm test execution results and integration testing |

## 3. Implementation and Integration Status Summary

**3.1 Confirmed Implemented Features**

As of October 20, we identified the following classes on the `main` branch for managing currency and rewards, handling shop purchases and items, and saving and loading player assets.

(1) Currency and Reward Management

- Currency balance management through `CurrencyBalance`
- Player asset management through `PlayerAssets`
- Reward calculation for enemy defeats and level completion through `RewardSystem`
- Reward accumulation and settlement processing
- Management of settlement and save results through `RewardSettlementCoordinator`

(2) Shop and Item Management

- Shop interface implementation through `ShopScreen`
- Purchase processing through `ShopController` and `PurchaseSystem`
- Permanent unlock management through `UnlockManager`
- Item quantity management through `InventoryManager`
- Consumable item usage processing through `ItemUseService` and `ItemUseController`

(3) Asset Saving and Loading

- Saving and loading of player assets through `FileManager`
- Saving of currency balances, permanent unlocks, and item quantities
- Save data format and validity verification
- Asset loading during game initialization in `Core`

The above findings are based on features implemented in the source code and do not necessarily indicate that their complete functionality has been verified within the actual game.

**3.2 Game Integration Status**

Code that emits enemy defeat events has been identified in `GameScreen` and `InfiniteGameScreen`. However, the connection between these events and the reward calculation methods in `RewardSystem` has not been confirmed.

Although the shop screen and purchase processing code have been implemented, the production product list is empty in the reviewed `main` branch, and no calls navigating from the main menu to the shop screen were found.

`RewardSettlementCoordinator` contains the code that settles rewards and saves player assets. We found no calls to this class in the game screen code we reviewed.

**3.3 Testing Status**

Test code exists for reward management, purchases, settlement, and player asset saving and loading.

However, the tests were not executed during the preparation of this document, so their pass status has not been verified.

The integrated functionality of these features during actual gameplay was also not verified within the scope of this review.

## 4. Unverified Items

In the next playtest, we’ll check whether the game credits rewards when enemies are defeated and when a stage ends. We’ll also trace the calls from each screen and review the changes in open, unmerged PRs.

- Whether enemy defeat events are properly connected to `RewardSystem`
- Whether level completion events are properly connected to the bonus calculation functionality
- Whether reward settlement is triggered upon stage success, failure, or normal early exit
- Whether `RewardSettlementCoordinator` is used during actual gameplay
- Whether the latest navigation flow between the main menu and the shop screen has been implemented
- Whether the final product list used in the actual game has been confirmed
- Whether consumable item usage is connected to actual in-game effects
- Whether full game integration tests have been executed and passed
- Additional implementations and fixes included in the latest unmerged pull requests (PRs)

## 5. References

**GitHub Repository**

<https://github.com/HyunseungJe/Invaders-SDP-24592>

**Development Documentation**

`teams/HanCode.md`

**Main source Code**

- `src/currency/`
- `src/shop/`
- `src/engine/Core.java`
- `src/engine/FileManager.java`
- `src/screen/`

**Test Code**

- `test/currency/`
- `test/shop/`
- `test/engine/`
- `test/screen/`

**Pull Request for Reward and save Documentation Improvement**

<https://github.com/HyunseungJe/Invaders-SDP-24592/pull/50>

[프로젝트 이슈 및 후속 작업 (작성 기준: 26-10-20, 작성자: 여민경)](https://app.notion.com/p/42796cde0801810d9ae3d8638c271442)