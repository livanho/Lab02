# Lab: Black-Box Testing

## Step 1: Selected Website

- **Website:** GitHub
- **URL:** https://github.com
- **Features tested:**
  1. **Account sign-up form** – the username and password fields (equivalence partitioning and decision table testing)
  2. **Pull requests** – the pull request lifecycle (state transition testing)

All tests are designed from GitHub's published rules and the website's visible behavior. The website's source code was not viewed.

### Requirements Used (from the sign-up form and GitHub Docs)

**Username**

- A username may only contain alphanumeric characters or single hyphens.
- A username cannot begin or end with a hyphen.
- A username can be at most 39 characters.
- A username must not already be taken.

**Password**

- A password must be **at least 15 characters**, **or** at least **8 characters including a number and a lowercase letter**.

**Pull requests**

- A pull request can be opened as a draft or as ready for review.
- A draft can be marked ready for review, and an open pull request can be converted back to a draft.
- A draft pull request cannot be merged.
- An open pull request can be merged or closed.
- A closed (unmerged) pull request can be reopened.
- A merged pull request cannot be reopened, closed, or changed back to a draft.

---

## Step 2: Equivalence Partitioning – Sign-up Username

**Feature:** The username field on the GitHub sign-up page.
**Setup:** All other sign-up fields (email, password, country) contain valid values.

### Partitions

| Classification       | Partition                  | Range or Condition                                 | Representative Value         | Expected Result                                         |
| -------------------- | -------------------------- | -------------------------------------------------- | ---------------------------- | ------------------------------------------------------- |
| Length               | Invalid, empty             | 0 characters                                       | *(blank)*                    | Rejected; the form shows the username is required       |
| Length               | Valid                      | 1–39 characters                                    | `livtest2026` (11 chars)     | Accepted (if available)                                 |
| Length               | Invalid, too long          | More than 39 characters                            | `a` × 40 (40 chars)          | Rejected; username is too long                          |
| Characters           | Valid, letters and numbers | Only `a–z`, `A–Z`, `0–9`                           | `livtest2026`                | Accepted (if available)                                 |
| Characters           | Valid, single hyphens      | Alphanumeric with single hyphens inside the name   | `liv-test-2026`              | Accepted (if available)                                 |
| Characters           | Invalid, special character | Contains a character other than letters, numbers, or `-` | `liv_test` | Rejected; only alphanumeric characters or single hyphens are allowed |
| Characters           | Invalid, double hyphen     | Contains two or more hyphens in a row              | `liv--test`                  | Rejected; only single hyphens are allowed               |
| Characters           | Invalid, leading hyphen    | Begins with a hyphen                               | `-livtest`                   | Rejected; cannot begin or end with a hyphen             |
| Characters           | Invalid, trailing hyphen   | Ends with a hyphen                                 | `livtest-`                   | Rejected; cannot begin or end with a hyphen             |
| Availability         | Valid, available           | No existing account uses the name                  | `livtest-bbt-2026`           | Accepted; the form shows the username is available      |
| Availability         | Invalid, taken             | An existing account already uses the name          | `github`                     | Rejected; the form shows the username is not available  |

### Equivalence Partitioning Test Cases

| Test ID | Classification | Partition                  | Input                | Expected Result                                   |
| ------- | -------------- | -------------------------- | -------------------- | ------------------------------------------------- |
| EP01    | Length         | Invalid, empty             | *(blank)*            | Username rejected; cannot continue                |
| EP02    | Length         | Valid                      | `livtest2026`        | Username accepted                                 |
| EP03    | Length         | Invalid, too long          | 40 × `a`             | Username rejected; cannot continue                |
| EP04    | Characters     | Valid, letters and numbers | `livtest2026`        | Username accepted                                 |
| EP05    | Characters     | Valid, single hyphens      | `liv-test-2026`      | Username accepted                                 |
| EP06    | Characters     | Invalid, special character | `liv_test`           | Username rejected with the allowed-characters message |
| EP07    | Characters     | Invalid, double hyphen     | `liv--test`          | Username rejected with the allowed-characters message |
| EP08    | Characters     | Invalid, leading hyphen    | `-livtest`           | Username rejected with the hyphen message         |
| EP09    | Characters     | Invalid, trailing hyphen   | `livtest-`           | Username rejected with the hyphen message         |
| EP10    | Availability   | Valid, available           | `livtest-bbt-2026`   | Username accepted as available                    |
| EP11    | Availability   | Invalid, taken             | `github`             | Username rejected as not available                |

---

## Step 3: Decision Table Testing – Sign-up Password

**Feature:** The password field on the GitHub sign-up page.
**Assumption:** Test passwords are not on a list of known compromised passwords, so only the length and character rules affect the result.

### Conditions

| ID | Condition                                 |
| -- | ----------------------------------------- |
| C1 | Password is at least 15 characters        |
| C2 | Password is at least 8 characters         |
| C3 | Password contains a number                |
| C4 | Password contains a lowercase letter      |

### Actions

| ID | Action                                                         |
| -- | -------------------------------------------------------------- |
| A1 | Accept the password and allow the user to continue             |
| A2 | Reject the password and show the password requirement message  |
| A3 | Indicate that the password is too short                        |
| A4 | Indicate that a number is missing                              |
| A5 | Indicate that a lowercase letter is missing                    |

### Decision Table

| Conditions and Actions                 | Rule 1 | Rule 2 | Rule 3 | Rule 4 | Rule 5 | Rule 6 |
| -------------------------------------- | :----: | :----: | :----: | :----: | :----: | :----: |
| At least 15 characters                 |   T    |   F    |   F    |   F    |   F    |   F    |
| At least 8 characters                  |   -    |   T    |   T    |   T    |   T    |   F    |
| Contains a number                      |   -    |   T    |   F    |   T    |   F    |   -    |
| Contains a lowercase letter            |   -    |   T    |   T    |   F    |   F    |   -    |
| **Accept password**                    |   X    |   X    |        |        |        |        |
| **Reject password**                    |        |        |   X    |   X    |   X    |   X    |
| **Indicate too short**                 |        |        |        |        |        |   X    |
| **Indicate missing number**            |        |        |   X    |        |   X    |        |
| **Indicate missing lowercase letter**  |        |        |        |   X    |   X    |        |

- **Rule 1:** A password of 15 or more characters is accepted no matter what characters it contains.
- **Rule 2:** A password of 8–14 characters with a number and a lowercase letter is accepted.
- **Rule 3:** A password of 8–14 characters with no number is rejected.
- **Rule 4:** A password of 8–14 characters with no lowercase letter is rejected.
- **Rule 5:** A password of 8–14 characters with neither a number nor a lowercase letter is rejected.
- **Rule 6:** A password shorter than 8 characters is rejected, whatever it contains.

### Decision Table Test Cases

#### DT01: Long Password With Any Characters (Rule 1)

- **Conditions:** ≥ 15 characters = T
- **Input:** `QUIETORANGEBICYCLE` (18 characters, uppercase only)
- **Expected Action:** The password is accepted and the user can continue.

#### DT02: 8–14 Characters With Number and Lowercase (Rule 2)

- **Conditions:** ≥ 15 = F, ≥ 8 = T, number = T, lowercase = T
- **Input:** `trail42wolf` (11 characters)
- **Expected Action:** The password is accepted and the user can continue.

#### DT03: 8–14 Characters Without a Number (Rule 3)

- **Conditions:** ≥ 15 = F, ≥ 8 = T, number = F, lowercase = T
- **Input:** `trailwolfmoss` (13 characters)
- **Expected Action:** The password is rejected, and the requirement message shows that a number is needed.

#### DT04: 8–14 Characters Without a Lowercase Letter (Rule 4)

- **Conditions:** ≥ 15 = F, ≥ 8 = T, number = T, lowercase = F
- **Input:** `TRAIL42WOLF` (11 characters)
- **Expected Action:** The password is rejected, and the requirement message shows that a lowercase letter is needed.

#### DT05: 8–14 Characters With Neither a Number nor a Lowercase Letter (Rule 5)

- **Conditions:** ≥ 15 = F, ≥ 8 = T, number = F, lowercase = F
- **Input:** `TRAIL!WOLF#` (11 characters)
- **Expected Action:** The password is rejected, and the requirement message shows that a number and a lowercase letter are needed.

#### DT06: Fewer Than 8 Characters (Rule 6)

- **Conditions:** ≥ 15 = F, ≥ 8 = F
- **Input:** `wolf42` (6 characters)
- **Expected Action:** The password is rejected, and the requirement message shows that it is too short.

| Test ID | Rule | Input                 | Length | Number | Lowercase | Expected Result |
| ------- | :--: | --------------------- | :----: | :----: | :-------: | --------------- |
| DT01    |  1   | `QUIETORANGEBICYCLE`  |   18   |   No   |    No     | Accepted        |
| DT02    |  2   | `trail42wolf`         |   11   |  Yes   |    Yes    | Accepted        |
| DT03    |  3   | `trailwolfmoss`       |   13   |   No   |    Yes    | Rejected        |
| DT04    |  4   | `TRAIL42WOLF`         |   11   |  Yes   |    No     | Rejected        |
| DT05    |  5   | `TRAIL!WOLF#`         |   11   |   No   |    No     | Rejected        |
| DT06    |  6   | `wolf42`              |   6    |  Yes   |    Yes    | Rejected        |

---

## Step 4: State Transition Testing – Pull Requests

**Feature:** The lifecycle of a pull request in a public GitHub repository.
**Setup:** A public repository with a `main` branch and a feature branch that has at least one new commit and no merge conflicts.

### States

| State    | Description                                                         |
| -------- | ------------------------------------------------------------------- |
| `Draft`  | The pull request is open but marked as a work in progress.          |
| `Open`   | The pull request is open and ready for review.                      |
| `Merged` | The changes were merged into the base branch. This is a final state. |
| `Closed` | The pull request was closed without merging.                        |

### Events

| Event                   | Description                                               |
| ----------------------- | --------------------------------------------------------- |
| Create draft PR         | The user selects **Create draft pull request**.           |
| Create PR               | The user selects **Create pull request**.                 |
| Mark ready for review   | The user selects **Ready for review** on a draft.         |
| Convert to draft        | The user selects **Convert to draft** on an open PR.      |
| Merge                   | The user merges the pull request.                         |
| Close                   | The user selects **Close pull request**.                  |
| Reopen                  | The user selects **Reopen pull request**.                 |

### State Transition Table

| #   | Current State | Event                 | Expected State | Expected Result                                                    | Type    |
| --- | ------------- | --------------------- | -------------- | ------------------------------------------------------------------ | ------- |
| T1  | *(none)*      | Create draft PR       | Draft          | A draft pull request is created.                                   | Valid   |
| T2  | *(none)*      | Create PR             | Open           | An open pull request is created and ready for review.              | Valid   |
| T3  | Draft         | Mark ready for review | Open           | The pull request is ready for review.                              | Valid   |
| T4  | Open          | Convert to draft      | Draft          | The pull request is marked as a draft again.                       | Valid   |
| T5  | Open          | Merge                 | Merged         | The changes are merged into `main`.                                | Valid   |
| T6  | Open          | Close                 | Closed         | The pull request is closed without merging.                        | Valid   |
| T7  | Closed        | Reopen                | Open           | The pull request is open again.                                    | Valid   |
| T8  | Draft         | Merge                 | Draft          | Not allowed; merging is blocked until the PR is ready for review.  | Invalid |
| T9  | Merged        | Reopen                | Merged         | Not allowed; no reopen option is available.                        | Invalid |
| T10 | Merged        | Close                 | Merged         | Not allowed; no close option is available.                         | Invalid |
| T11 | Merged        | Convert to draft      | Merged         | Not allowed; no convert-to-draft option is available.              | Invalid |
| T12 | Closed        | Merge                 | Closed         | Not allowed; no merge option is available.                         | Invalid |

**Totals:** 7 valid transitions and 5 invalid transitions.

### State Transition Test Cases

| Test ID | Starting State | Event                    | Expected State | Expected Result                                      | Transition Type |
| ------- | -------------- | ------------------------ | -------------- | ---------------------------------------------------- | --------------- |
| ST01    | *(none)*       | Create draft PR          | Draft          | The PR shows the **Draft** label.                    | Valid           |
| ST02    | *(none)*       | Create PR                | Open           | The PR shows the **Open** label.                     | Valid           |
| ST03    | Draft          | Mark ready for review    | Open           | The **Draft** label changes to **Open**.             | Valid           |
| ST04    | Open           | Convert to draft         | Draft          | The **Open** label changes to **Draft**.             | Valid           |
| ST05    | Open           | Merge                    | Merged         | The PR shows **Merged** and the commit is on `main`. | Valid           |
| ST06    | Open           | Close                    | Closed         | The PR shows **Closed**; nothing is merged.          | Valid           |
| ST07    | Closed         | Reopen                   | Open           | The PR shows **Open** again.                         | Valid           |
| ST08    | Draft          | Attempt to merge         | Draft          | The merge button is unavailable; the PR stays a draft. | Invalid       |
| ST09    | Merged         | Attempt to reopen        | Merged         | No reopen button is shown; the PR stays merged.      | Invalid         |
| ST10    | Merged         | Attempt to close         | Merged         | No close button is shown; the PR stays merged.       | Invalid         |
| ST11    | Merged         | Attempt to convert to draft | Merged      | No convert-to-draft option is shown; the PR stays merged. | Invalid    |
| ST12    | Closed         | Attempt to merge         | Closed         | No merge button is shown; the PR stays closed.       | Invalid         |

#### ST13: Complete Sequence (Draft to Merged)

- **Events:** Create draft PR → Mark ready for review → Merge → Attempt to reopen
- **Expected States:** `Draft` → `Open` → `Merged` → `Merged`
- **Expected Result:** Each valid step succeeds, the changes appear on `main`, and the reopen attempt is not available.

#### ST14: Close and Reopen Sequence

- **Events:** Create PR → Close → Reopen → Merge
- **Expected States:** `Open` → `Closed` → `Open` → `Merged`
- **Expected Result:** The PR can be closed and reopened before merging, and it is merged at the end.

## References

GitHub Docs. (n.d.). _Creating a strong password_. https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/creating-a-strong-password

GitHub Docs. (n.d.). _About pull requests_. https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-pull-requests

## AI Transparency

AI was used to clean up this file.
