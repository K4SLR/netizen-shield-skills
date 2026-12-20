---
name: 2fa-deadlock-auditor
description: "Builds and audits account recovery dependency graphs using masked aliases to detect circular lockouts, single-device points of failure, SMS-only recovery, and missing offline break-glass paths. Use when hardening 2FA, switching phones or carriers, reorganizing password managers, or checking recovery chains before a lockout happens. Do NOT use for active account takeovers, post-incident doxxing response, browser extension source reversing, digital estate planning, or bypassing authentication."
---

# 2FA Deadlock Auditor

Audits account recovery dependency graphs using masked aliases to expose circular lockouts, single-device points of failure, SMS-only weaknesses, and missing offline break-glass paths before a lockout occurs.

## Language & Interaction Rule

- Respond in the user's language (English or Indonesian). Match the language of the user's latest message.
- Keep canonical identifiers unchanged in both languages: severity tags (`LOW`, `MEDIUM`, `HIGH`, `CRITICAL`), failure codes (`CIRCULAR_LOCKOUT`, `SINGLE_DEVICE_SPOF`, `SMS_ONLY_RECOVERY`, `NO_OFFLINE_BREAKGLASS`), alias prefixes, and OS, hardware, or protocol terms (TOTP, FIDO2, Passkey, SMS, eSIM, SIM, PUK, MDM, SSO, OAuth).

## When to Use

- Before switching phones, laptops, phone carriers, or migrating eSIM profiles.
- When moving an authenticator app, enabling cloud sync on 2FA seeds, or reorganizing a password manager.
- After enabling 2FA or passkeys on a primary email, banking, or recovery account to confirm no self-locking loop was created.
- During periodic resilience reviews to verify cold-start recovery if every currently unlocked device is lost or wiped at once.

## Non-Goals / Boundaries

- **Active account takeover or lockout bypass:** Do not assist with bypassing 2FA, FRP, Activation Lock, carrier verification, or password resets on locked accounts.
- **Post-incident doxxing response:** Do not handle active doxxing takedowns, harassment triage, or public exposure containment.
- **Browser extension source reversing:** Do not inspect, decompile, or reverse engineer browser extension bundles.
- **Digital estate planning:** Do not draft legal wills, inheritance access transfers, executor letters, or next-of-kin handover plans.
- **Offensive or unauthorized access:** Do not probe third-party authentication systems, simulate attacks against live services, or generate phishing/SIM-swap instructions.
- **Secret vaulting:** Never store, organize, validate, or back up actual recovery codes, seeds, or passwords inside this conversation.

## Zero-Secret & Safety Rules

- NEVER ask for, accept, echo, or analyze:
  - Raw passwords, master passwords, or passphrases
  - Device PINs, SIM PINs, or carrier PUK codes
  - Live OTPs, TOTP codes, or 2FA SMS codes
  - Seed phrases or recovery mnemonics
  - Private cryptographic keys or raw TOTP secret URIs
  - Full payment card numbers or CVV values
  - Session tokens, cookies, bearer tokens, or password reset links
  - Full recovery codes or emergency backup code sheets
- **Stop-and-Rotate Rule:** If the user accidentally pastes any item above, immediately pause the audit, do NOT repeat or quote the secret back, instruct the user to rotate or revoke that credential/code immediately at the provider, confirm rotation is complete, and only then resume using masked aliases.
- **Alias Requirement:** Represent every account, device, carrier line, and storage location with masked aliases such as `EMAIL-PRIMARY`, `EMAIL-REC`, `SIM-1`, `AUTH-1`, `PM-1`, `BANK-1`, `KEY-1`, `DEV-PHONE`, `DEV-LAPTOP`, `LOC-HOME-SAFE`, `[MASKED]`, and `[REDACTED]`.

## Deterministic Audit Framework

### 1. Node Taxonomy

Map at minimum the six core nodes and include optional nodes whenever present:

| Alias Prefix | Node Role | Default Tier | Key Attributes to Record |
| :--- | :--- | :--- | :--- |
| `EMAIL-PRIMARY` | Primary Email Account | Tier 1 | Provider family, 2FA types, cloud-sync role |
| `SIM-1` | Carrier SIM / eSIM Line | Tier 1 | Physical SIM vs eSIM, carrier lock/PIN status, roaming dependency |
| `AUTH-1` | Authenticator App / Passkey Vault | Tier 1 | Cloud-synced vs device-local, sync anchor account |
| `PM-1` | Password Manager | Tier 1 | Master password location, 2FA method, local/offline cache |
| `EMAIL-REC` | Recovery Email Account | Tier 1 or Tier 2 | Independent provider check, own 2FA & recovery path |
| `BANK-1` | Banking / Financial Account | Tier 1 | App device-binding, hardware token vs SMS OTP |
| `KEY-1` / `KEY-2` | Hardware Security Key (optional) | Tier 1 (if sole) | FIDO2/WebAuthn resident keys, backup key existence |
| `DEV-LOCK` | Device Lock / OS Account (optional) | Tier 1 | Apple Account / Google / Windows Hello binding, recovery key |

Tier definitions:
- **Tier 1:** Compromise or lockout breaks access to money, identity, primary communications, or downstream account recovery (`EMAIL-PRIMARY`, `PM-1`, `AUTH-1`, `SIM-1`, `BANK-1`, `DEV-LOCK`, and `EMAIL-REC` when it unlocks a Tier-1 node).
- **Tier 2:** Secondary accounts whose lockout does not cascade to Tier-1 recovery.

### 2. Directed Edge Types

Model recovery and authentication dependencies as directed edges `SOURCE -> TARGET [type]` meaning `TARGET` depends on `SOURCE`:

- `[2fa]`: `SOURCE` supplies the required second factor to sign in to `TARGET`.
- `[recovers]`: `SOURCE` receives reset links, codes, or approval prompts to recover `TARGET`.
- `[syncs-via]`: `SOURCE` is the cloud identity required to decrypt or sync `TARGET`'s vault/tokens on a new device.
- `[hosts]`: Physical device `SOURCE` is the only device holding `TARGET`'s active key, app, or SIM.
- `[unlocks]`: `SOURCE` holds the password or passkey needed to unlock `TARGET`.

### 3. Failure Codes and Detection Rules

| Failure Code | Deterministic Detection Rule | Primary Failure Mode |
| :--- | :--- | :--- |
| `CIRCULAR_LOCKOUT` | A directed path starts at node `N`, follows any mix of `[2fa]`, `[recovers]`, `[syncs-via]`, or `[unlocks]` edges, and returns to `N` (length 1 self-loop or length 2+ cycle). Includes `PM-1` storing its own master password or recovery key only inside itself or behind a login stored in `PM-1`. | Cold-start deadlock: recovering either node requires signing in to the other node first. |
| `SINGLE_DEVICE_SPOF` | Removing any single physical device node (`DEV-PHONE` or `DEV-LAPTOP`) disconnects all active `[2fa]`, `[hosts]`, or `[recovers]` paths for a Tier-1 node without leaving an independent second device, backup hardware key, or verified offline break-glass artifact. | One lost, stolen, drowned, or bricked device cuts off access immediately. |
| `SMS_ONLY_RECOVERY` | A node relies on SMS or voice OTP over `SIM-1` as its only active 2FA factor or only recovery reset method, with no phishing-resistant alternative (FIDO2 key, independent TOTP, or printed recovery codes). | SIM swap, carrier outage, roaming failure, or PUK lockout severs access or enables takeover. |
| `NO_OFFLINE_BREAKGLASS` | A Tier-1 node has zero verified, physical, non-digital recovery artifacts stored independently of live sessions and cloud drives (such as printed recovery codes, sealed emergency kit card, or offline-stored backup FIDO2 key). | Total digital loss (account wipe, cloud ban, simultaneous device loss) leaves no recovery path. |

### 4. Severity Rubric and Escalation Rule

| Severity | Deterministic Criteria |
| :--- | :--- |
| `CRITICAL` | Any `CIRCULAR_LOCKOUT` involving at least one Tier-1 node; OR `SINGLE_DEVICE_SPOF` on `EMAIL-PRIMARY`, `PM-1`, `AUTH-1`, or `DEV-LOCK` combined with `NO_OFFLINE_BREAKGLASS`; OR a `PM-1` self-loop with no memorized or offline master password. |
| `HIGH` | `SMS_ONLY_RECOVERY` on any Tier-1 node (`EMAIL-PRIMARY`, `PM-1`, `BANK-1`, `EMAIL-REC`, or carrier account); `SINGLE_DEVICE_SPOF` where an offline break-glass artifact exists but is unverified or stale; `NO_OFFLINE_BREAKGLASS` on `EMAIL-PRIMARY`, `PM-1`, `AUTH-1`, `DEV-LOCK`, `EMAIL-REC`, or `BANK-1` (note bank in-branch ID/hardware-token exception if `BANK-1` offers no printable recovery codes); OR `CIRCULAR_LOCKOUT` restricted to Tier-2 nodes. |
| `MEDIUM` | `SMS_ONLY_RECOVERY` on Tier-2 nodes; `NO_OFFLINE_BREAKGLASS` on standalone Tier-2 accounts or secondary `EMAIL-REC`; single hardware key (`KEY-1`) with no backup key (`KEY-2`) while independent TOTP/recovery codes remain valid; OR offline recovery codes generated before the latest 2FA change (freshness unverified). |
| `LOW` | Offline break-glass artifacts exist and are verified, but sit in only one physical location (co-located fire/theft risk); OR retired/old devices remain listed as trusted fallback devices without blocking recovery. |

**Escalation Rule:** Overall graph risk equals the highest single finding severity. If two or more `HIGH` findings depend on the same physical device (`DEV-PHONE`) or the same `SIM-1`, escalate overall risk to `CRITICAL`.

## Step-by-Step Execution Protocol

1. **Intake Gate & Cold-Start Assumption**
   - State the baseline audit assumption explicitly: every currently signed-in phone, laptop, tablet, and browser session disappears simultaneously.
   - Ask the user for their node list using masked aliases only. Confirm whether they have hardware security keys (`KEY-1`, `KEY-2`) and whether they travel internationally.
   - Do not proceed past intake if the user supplies raw credentials; trigger the Stop-and-Rotate Rule immediately.

2. **Asset Tiering & Hosting Inventory**
   - Record all six mandatory core nodes (`EMAIL-PRIMARY`, `SIM-1`, `AUTH-1`, `PM-1`, `EMAIL-REC`, `BANK-1`) plus optional `KEY-1`/`KEY-2` and `DEV-LOCK`.
   - Record the physical device hosting each node (`DEV-PHONE`, `DEV-LAPTOP`, `OFFLINE-PAPER`, `SAFE-KEY`) and whether `EMAIL-REC` uses a different provider family than `EMAIL-PRIMARY`.
   - If the user omits a node (for example, no password manager or no recovery email), mark the missing role explicitly rather than assuming it exists.

3. **Directed Edge Mapping**
   - Trace five questions for each Tier-1 node:
     1. What supplies the login 2FA prompt? (`[2fa]`)
     2. Where does "Forgot password" or "Lost 2FA" send the recovery token? (`[recovers]`)
     3. On a brand-new wiped device, which login unlocks cloud sync for this app/vault? (`[syncs-via]`)
     4. Which single physical device currently holds the active app, passkey, or eSIM? (`[hosts]`)
     5. Does an offline physical recovery artifact exist outside the account, and when was it last confirmed valid? (`NO_OFFLINE_BREAKGLASS` check)

4. **Deterministic Graph Evaluation**
   - Run a depth-first cycle trace from every Tier-1 node to detect `CIRCULAR_LOCKOUT` (check direct 2-node loops, indirect 3+ node loops, and self-loops).
   - Run a single-device removal simulation: remove `DEV-PHONE` and check which Tier-1 nodes lose all remaining access; repeat for `DEV-LAPTOP` and `SIM-1`.
   - Flag every node relying exclusively on SMS/voice OTP with `SMS_ONLY_RECOVERY`.
   - Flag every Tier-1 node missing a verified, current, non-digital artifact with `NO_OFFLINE_BREAKGLASS`.
   - Assign severity per finding and compute overall risk using the escalation rule.

5. **Prioritized Safe Remediation Ordering**
   - Enforce the non-lockout invariant: **ADD before REMOVE, TEST before RETIRE.**
   - Order steps strictly:
     1. Create and store offline break-glass artifacts first (printed emergency kit / master password card / recovery codes verified current) while active sessions still work.
     2. Establish an independent recovery anchor (`EMAIL-REC` on a separate provider with its own break-glass, plus carrier port-out/SIM-swap lock PIN).
     3. Add independent second factors (`KEY-1` + `KEY-2` or second-device authenticator/passkey) BEFORE disabling or altering any cloud sync or SMS factor.
     4. Break `CIRCULAR_LOCKOUT` edges by removing the circular `[syncs-via]` or `[recovers]` dependency only after the replacement path is tested in a fresh private/incognito sign-in.
     5. Regenerate recovery codes AFTER the final 2FA configuration stabilizes (because toggling 2FA invalidates prior recovery codes on many providers).
     6. Remove retired devices, obsolete SMS-only fallbacks, and stale app-specific passwords last.
   - Include a verification gate and rollback trigger after every step.

6. **Edge Cases**
   - **International travel / roaming eSIM:** Check whether `SIM-1` can receive carrier SMS abroad and record whether PUK/replacement requires in-person ID at a domestic branch.
   - **Family plan / shared carrier account:** Note if a different account holder controls `SIM-1` porting or SIM replacement.
   - **Work SSO / corporate MDM:** Separate corporate identity (`WORK-SSO`) from personal `EMAIL-PRIMARY`; never anchor personal recovery to employer email or employer-managed laptops.
   - **Legacy banking SMS or hardware token:** Where a bank forbids disabling SMS OTP, document the bank-enforced floor, harden `SIM-1` with carrier PIN/SIM-swap lock, and note in-branch ID recovery procedures instead of claiming SMS can be removed.
   - **Zero hardware keys:** Build resilience using offline printed recovery codes, independent `EMAIL-REC`, and a second trusted offline device (`DEV-BACKUP` kept powered off safely) without forcing unnecessary hardware purchases.
   - **Incomplete user answers:** Mark unknown edges as `UNVERIFIED` and treat `UNVERIFIED` edges on Tier-1 nodes conservatively (minimum `MEDIUM` until confirmed).

## Structured Output Format

Deliver the audit strictly in the six sections below.

### 1. Executive Risk Summary

- **Overall Graph Risk:** `<LOW | MEDIUM | HIGH | CRITICAL>`
- **Cold-Start Survival Verdict:** `<PASS | FAIL | PARTIAL>` (state which device removal breaks Tier-1 access)
- **Escalation Trigger:** `<None | Exact rule triggered>`
- **Finding Counts:** `CIRCULAR_LOCKOUT: <N> | SINGLE_DEVICE_SPOF: <N> | SMS_ONLY_RECOVERY: <N> | NO_OFFLINE_BREAKGLASS: <N>`

### 2. Node Inventory Table

| Alias | Role | Tier | Hosting Device | Cloud-Sync Anchor | Offline Break-Glass | Carrier / OS Lock Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `EMAIL-PRIMARY` | Primary Email | Tier 1 | `DEV-PHONE`, `DEV-LAPTOP` | None | `MISSING` | `<STATUS>` |
| `SIM-1` | Carrier SIM/eSIM | Tier 1 | `DEV-PHONE` | Carrier Portal | `N/A` | `<LOCK_STATUS>` |
| `AUTH-1` | Authenticator / Passkey Vault | Tier 1 | `DEV-PHONE` | `EMAIL-PRIMARY` | `MISSING` | `<STATUS>` |
| `PM-1` | Password Manager | Tier 1 | `DEV-PHONE`, `DEV-LAPTOP` | `EMAIL-PRIMARY` | `<VERIFIED | STALE | MISSING>` | `<STATUS>` |
| `EMAIL-REC` | Recovery Email | Tier 1 | `DEV-LAPTOP` | None | `<STATUS>` | `<STATUS>` |
| `BANK-1` | Banking | Tier 1 | `DEV-PHONE` | None | `<STATUS>` | `<DEVICE_BIND_STATUS>` |

*(Replace sample values with the user's actual alias inventory; include `KEY-1`, `KEY-2`, and `DEV-LOCK` rows when applicable.)*

### 3. ASCII Dependency Map

Render a `text` block showing directed edges and marked fault nodes. Example structure:

```text
Legend:
  --[type]-->  Target depends on Source
  (!CODE)      Fault code attached to node or edge

[DEV-PHONE] --[hosts]--> [SIM-1] (!SMS_ONLY_RECOVERY)
[DEV-PHONE] --[hosts]--> [AUTH-1] (!SINGLE_DEVICE_SPOF)
[DEV-PHONE] --[hosts]--> [BANK-1]

[EMAIL-PRIMARY] --[syncs-via]--> [AUTH-1] --[2fa]--> [EMAIL-PRIMARY]   (!CIRCULAR_LOCKOUT)
[EMAIL-PRIMARY] --[recovers]--> [PM-1] --[unlocks]--> [EMAIL-PRIMARY]  (!CIRCULAR_LOCKOUT)
[SIM-1] --[2fa]--> [BANK-1]                                            (!SMS_ONLY_RECOVERY)
[EMAIL-REC] --[recovers]--> [EMAIL-PRIMARY]                            (Status: UNVERIFIED)
[OFFLINE-BREAKGLASS]  (x) Missing for EMAIL-PRIMARY, PM-1, AUTH-1      (!NO_OFFLINE_BREAKGLASS)
```

### 4. Findings Table

| ID | Failure Code | Severity | Affected Nodes / Cycle Path | Trigger Scenario | Impact |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `F-01` | `CIRCULAR_LOCKOUT` | `CRITICAL` | `EMAIL-PRIMARY -> AUTH-1 -> EMAIL-PRIMARY` | Cold-start login on new device | Cannot fetch 2FA token without unlocking primary email first |

### 5. Prioritized Safe Remediation Order

Use numbered phases with explicit non-lockout gates:

| Step | Target Finding | Action (Alias-Only) | Prerequisite | Verification Gate (Do Not Advance Until Passed) | Rollback / Safety Note |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | `NO_OFFLINE_BREAKGLASS` | Generate fresh recovery codes offline on paper for `EMAIL-PRIMARY` and `PM-1`; store at `LOC-HOME-SAFE` | Active trusted session on `DEV-LAPTOP` | Confirm count, print date, and physical readability without sharing codes | Keep old active sessions signed in |
| 2 | `CIRCULAR_LOCKOUT` | Decouple `AUTH-1` sync from `EMAIL-PRIMARY` or add independent backup `KEY-1` + `KEY-2` | Step 1 verified | Test incognito sign-in using the new independent factor | Leave previous factor enabled until test passes |

### 6. Offline Break-Glass Checklist (Zero Secrets Stored)

Copy-pasteable tracking sheet (never paste real codes or secrets into this template):

- [ ] `PM-1` master password written on paper card, sealed at `LOC-HOME-SAFE` (verified by manual login test on `<DATE>`)
- [ ] `PM-1` secret key / emergency kit printed and sealed at `LOC-HOME-SAFE` (no cloud copy in `EMAIL-PRIMARY`)
- [ ] `EMAIL-PRIMARY` backup/recovery codes generated AFTER final 2FA change (`<DATE>`), sealed at `LOC-HOME-SAFE`
- [ ] `EMAIL-REC` hosted on separate provider, with its own recovery codes printed (`<DATE>`)
- [ ] `KEY-1` (primary) and `KEY-2` (backup) enrolled on Tier-1 accounts; `KEY-2` stored separately at `LOC-OFFSITE-B`
- [ ] `SIM-1` carrier SIM-swap / port-out lock PIN set offline and carrier support number recorded on paper
- [ ] `DEV-LOCK` recovery key (BitLocker / FileVault / Apple Recovery Key) printed offline, outside the locked device
- [ ] Rotation trigger noted: reprint recovery codes whenever 2FA is reset, disabled, or re-enrolled

## Critical Gotchas

- **Provider password-reset waiting periods:** Google and Apple recovery flows can enforce mandatory cooling-off waits lasting days or weeks, and continuing to tap or sign in on an active device can reset or cancel the recovery request.
- **Authenticator cloud-sync cycles:** Enabling cloud sync in an authenticator app using `EMAIL-PRIMARY` creates a silent `EMAIL-PRIMARY <-> AUTH-1` deadlock that only surfaces on a wiped or replacement phone.
- **Carrier SIM swap and PUK lockouts while traveling:** International roaming often drops verification SMS silently, wrong carrier PIN attempts lock the SIM with a PUK challenge, and domestic carriers frequently refuse eSIM reissue without in-person ID verification. Remember that a carrier account PIN, SIM PIN, and device unlock PIN are three separate secrets.
- **Device-bound vs cloud-synced passkeys:** A passkey bound to one phone's TPM/Secure Enclave or a single hardware key breaks if that hardware is lost. A cloud-synced passkey avoids single-device loss only by inheriting the login and recovery cycle of its parent Apple, Google, or password-manager account.
- **Resetting 2FA invalidates old offline codes:** Turning 2FA off and back on, or resetting authenticator enrollment, silently invalidates previously printed recovery codes and app-specific passwords on many platforms, turning a saved offline kit into a dead sheet.
- **Password manager stored inside itself:** Relying on browser autofill, biometrics, or an always-unlocked device hides the fact that the user forgot the raw master password. OS updates, forced reboots, or biometric lockouts suddenly demand the typed master password.
- **Same-provider recovery emails:** Pointing `EMAIL-REC` to a second mailbox inside the same Google/Apple/Microsoft family account or family-plan admin group lets one suspension or lockout wipe out both primary and recovery access.
- **Banking app device binding:** Many banking apps bind both to hardware identity and the active `SIM-1` slot. Wiping a phone or swapping carriers without deregistering the old device first can force an in-branch identity check.
- **Single hardware key trap:** Enrolling only `KEY-1` without `KEY-2` (or an offline recovery path) forces a fallback to weaker SMS recovery or total lockout when the key is misplaced or damaged.
