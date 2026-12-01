## Development Meeting Notes (Development Meeting Notes)

#### 1. Review of Development Documents

The team agreed to review the following three documents before starting development to understand the project requirements and overall implementation approach.

- `requirements.md`: Defines the project requirements and features to be implemented.
- `Currency_System_Implementation_Overview.md`: Outlines the overall implementation approach and development direction.
- `Architecture_Design.md`: Provides detailed class designs and specifications.

#### 2. Class Implementation and Task Assignments

A total of eight new classes are planned. The following three classes have been assigned as the initial implementation tasks.

| Class | Assignee |
| --- | --- |
| `CurrencyBalance` | Joshua |
| `InventoryManager` | Issac |
| `PlayerAssetsState` | Tuugy |

**Responsibilities**

- Implement the assigned class.
- Write unit tests using JUnit 5 and verify functionality.
- Create a Pull Request (PR) after implementation.

If writing unit tests or setting up JUnit 5 is difficult, developers may prioritize completing the class implementation and creating a PR first.

#### 3. PR Workflow and CI Verification

The team agreed to follow this PR and CI workflow to verify code stability.

**Step 1. Create a PR for CI verification**

- Create a Draft PR from the feature branch to `ci`.
- Example: `feature/example` → `ci`
- This PR is intended only for CI verification and should not be merged into `ci`.
- Draft mode is recommended to prevent accidental merges.

**Step 2. Run automated CI checks**

- The CI pipeline automatically runs build checks and unit tests when the PR is created.

**Step 3. Review CI results**

- If all checks pass, proceed with creating the final PR targeting `main`.
- If checks fail, review the errors, fix the issues, commit the changes, and push again.
- Pushing new commits automatically reruns the CI checks while the CI PR is open.

**Step 4. Create the final PR**

- Once all CI checks pass, create a PR from `feature/example` → `main`.

#### 4. Development Timeline and Deadline

- Estimated effective development period: Approximately two weeks
- Initial goal: Complete the assigned class implementation and create a PR
- **Deadline: Saturday, October 10, 11:59 PM (KST)**
- All assigned developers should create their PRs targeting `main` by the deadline.

Given the limited development timeline, each developer agreed to proceed with implementation as quickly as possible.

#### 5. Questions and Collaboration

- Contact Hyunseung with any questions regarding the documentation or implementation.
- Share implementation issues early to minimize development delays.

## Development Meeting Notes

#### 1. Review of Development Documents

Before starting implementation, all team members should review the following documents to understand the project requirements, overall implementation approach, and architecture.

- `requirements.md`: Defines the project requirements and features to be implemented.
- `Currency_System_Implementation_Overview.md`: Outlines the overall implementation approach and development direction.
- `Architecture_Design.md`: Provides detailed class designs and specifications.

#### 2. Class Implementation and Task Assignments

A total of eight new classes are planned. The following three classes have been assigned as the initial implementation tasks.

| Class | Assignee |
| --- | --- |
| `CurrencyBalance` | Joshua |
| `InventoryManager` | Issac |
| `PlayerAssetsState` | Tuugy |

**Responsibilities**

- Implement the assigned class.
- Write unit tests using JUnit 5 and verify functionality.
- Create a Pull Request (PR) after implementation.

If writing unit tests or setting up JUnit 5 is difficult, developers may prioritize completing the class implementation and creating a PR first.

#### 3. PR Workflow and CI Verification

The following workflow will be used to validate implementations before merging.

**Step 1. Create a PR for CI verification**

- Create a Draft PR from the feature branch to `ci`.
- Example: `feature/example` → `ci`
- This PR is intended only for CI verification and should not be merged into `ci`.
- Draft mode is recommended to prevent accidental merges.

**Step 2. Run automated CI checks**

- The CI pipeline automatically runs build checks and unit tests when the PR is created.

**Step 3. Review CI results**

- If all checks pass, proceed with creating the final PR targeting `main`.
- If checks fail, review the errors, fix the issues, commit the changes, and push again.
- New commits automatically trigger CI checks as long as the CI PR remains open.

**Step 4. Create the final PR**

- Once all CI checks pass, create a PR from `feature/example` → `main`.

#### 4. Development Timeline and Deadline

- Estimated effective development period: Approximately two weeks
- Initial goal: Complete the assigned class implementation and create a PR
- **Deadline: Saturday, October 10, 11:59 PM (KST)**
- All assigned developers should create their PRs targeting `main` by the deadline.

Given the limited development timeline, developers are encouraged to begin implementation as soon as possible.

#### 5. Questions and Collaboration

- Contact Hyunseung with any questions regarding the documentation or implementation.
- Share issues early to avoid unnecessary development delays.

**Attachments**

- `Architecture_Design.md`
- `Currency_System_Implementation_Overview.md`
- `requirements.md`

[Open the original Notion page to access the attachments](https://app.notion.com/p/9-6-Meeting-Minutes-Writer-Yeo-minkyung-40d96cde0801806dbddfec4c2b420c9f)