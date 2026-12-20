---
name: oauth-consent-auditor
description: "Audits user-facing OAuth consent prompts, Android runtime or special permissions, and iOS permission or profile dialogs to detect toxic permission combinations, assign deterministic blast radius, and provide revocation steps. Use when reviewing Sign in with Google, Apple, Microsoft, or GitHub scopes or mobile app permission requests before or after granting access. Do NOT use for reverse-engineering browser extension source code, server-side OAuth implementation reviews, post-incident doxxing response, digital estate planning, or offensive requests."
---

# OAuth Consent Auditor

Evaluates user-facing OAuth consent screens, Android runtime/special permissions, and iOS permission or configuration-profile dialogs for toxic combinations, deterministic blast radius, least-privilege alternatives, and exact UI revocation paths.

## Language & Interaction Rule

- Respond in the user's language (English or Indonesian). Match the language of the user's latest substantive message.
- Preserve canonical severity tags (`LOW`, `MEDIUM`, `HIGH`, `CRITICAL`), blast-radius ratings (`MINIMAL`, `ELEVATED`, `ACCOUNT-TAKEOVER`, `DEVICE-TAKEOVER`), verdicts (`APPROVE-WITH-MINIMAL`, `RESTRICT-FIRST`, `DENY-OR-REVOKE`), rule codes (`TOX-*`), and exact OAuth/OS scope names verbatim.
- When replying in Indonesian, translate plain-language impact explanations, table headers, and checklists while keeping provider UI labels accurate and paired with the original English label where helpful for locating menus.

## When to Use

- Before clicking Allow / Continue on a "Sign in with Google", "Sign in with Apple", "Sign in with Microsoft", or "Sign in with GitHub" consent dialog showing requested scopes.
- When auditing previously granted third-party connected apps, OAuth apps, or GitHub App installations on personal or work accounts.
- Before or after granting Android runtime permissions (`SMS`, `Contacts`, `Location`, `Photos`) or special permissions (`Accessibility Service`, `Display over other apps`, `Notification access`, `Install unknown apps`, `Device admin`).
- Before or after granting iOS runtime permissions (`Full Photos Library`, `Precise Location`, `Contacts`, `Keyboard Full Access`) or installing a `.mobileconfig` Configuration Profile, VPN profile, or MDM enrollment prompt.

## Non-Goals / Boundaries

- **Browser extension source reversing**: Do not unpack, deobfuscate, or reverse-engineer browser extension JavaScript, CRX/XPI bundles, or network calls.
- **Server-side OAuth implementation reviews**: Do not audit backend OAuth 2.0/OIDC authorization servers, PKCE flows, JWT signing libraries, or client-credential backend architecture.
- **Post-incident doxxing response**: Do not run harassment mitigation, takedown workflows, or personal exposure crisis response.
- **Digital estate planning**: Do not advise on wills, executor access, or posthumous account recovery transfers.
- **Unauthorized legal representation / offensive requests**: Refuse legal representation and refuse requests to craft deceptive consent prompts, phishing scope strings, rogue mobileconfig payloads, or bypasses around OS permission gates.

## Zero-Secret & Safety Rules

- **Strict secret ban**: Never ask for, accept, or store raw passwords, PINs, OTPs/2FA codes, crypto seed phrases, private keys, full payment card numbers, session tokens/cookies, or full recovery codes.
- **OAuth-specific artifact ban**: Explicitly forbid pasting:
  - Authorization codes (for example, `code=<VALUE>`)
  - Client secrets (`client_secret=<VALUE>`)
  - Access or bearer tokens (`Authorization: Bearer <VALUE>`)
  - Refresh tokens or ID tokens (JWT strings)
  - Full redirect/callback URLs containing query parameters or fragments
- **Safe input format**: Accept only app name, claimed purpose, platform, publisher/verification banner state, and the scope or permission names shown on screen (or plain-text description of the prompt). Replace personal email addresses, tenant names, or account handles with `[MASKED]`, `[REDACTED]`, or aliases such as `ACCT-1`.
- **Secret-leak abort rule**: If the user accidentally pastes a bearer token, auth code, client secret, refresh token, cookie, password, or full callback URL with parameters, halt immediately, do not echo the raw secret, instruct the user to revoke the app grant, rotate the secret or invalidate active sessions, and wait for a redacted scope list before resuming.

## Deterministic Audit Framework

### 1. Single-Permission Necessity Classification

Classify every requested scope or OS permission relative to the app's stated single primary function:

| Necessity Class | Definition | Example |
| :--- | :--- | :--- |
| `NECESSARY` | Strictly required for the stated core feature with no narrower OS/provider alternative. | `openid`, `email`, `profile` for basic login; `Selected Photos` for an avatar picker. |
| `EXCESSIVE` | Broader than needed; a picker, read-only, or ephemeral alternative satisfies the feature. | Full Google Drive write when `drive.file` suffices; `Full Photos Library` for a document scanner; `repo` when `read:user` suffices. |
| `HOSTILE-MISMATCH` | Zero credible relation to the stated feature and grants surveillance, persistence, interception, or remote control. | `Accessibility Service` on a PDF reader or flashlight app; `Mail.ReadWrite` + `offline_access` on a meme generator; MDM enrollment requested by a personal VPN coupon app. |

### 2. Toxic Permission Combination Rules (`TOX-*`)

Evaluate combinations deterministically. Every matching rule fires independently; do not suppress lower rules when a higher rule fires.

| Rule Code | Platform | Toxic Combination | Blast Radius | Severity | Plain-Language Failure Mode |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `TOX-AND-01` | Android | `Accessibility Service` + `Draw Over Other Apps` (Overlay) + `Notification Access` | `DEVICE-TAKEOVER` | `CRITICAL` | Classic banking overlay and OTP hijack stack: draws fake login screens over real apps, reads incoming OTP notification text, and performs automated taps/transfers without user touch. |
| `TOX-AND-02` | Android | `Install Unknown Apps` + `Accessibility Service` | `DEVICE-TAKEOVER` | `CRITICAL` | Enables silent sideloading of secondary APKs and automated clicking through Android confirmation dialogs to self-grant further rights. |
| `TOX-AND-03` | Android | `SMS Read` + `Contacts` + `Background Execution` (unrestricted battery) | `ACCOUNT-TAKEOVER` | `HIGH` | Continuously reads SMS OTPs, maps the user's contact graph, and can exfiltrate or propagate phishing lures silently while the app is closed. |
| `TOX-AND-04` | Android | `Device Admin` + `Draw Over Other Apps` (Overlay) | `DEVICE-TAKEOVER` | `CRITICAL` | Blocks ordinary uninstallation via Device Admin while locking or spoofing the display with persistent overlay screens. |
| `TOX-IOS-01` | iOS | `Full Photos Library` + `Precise Location` + `Contacts` on a single-purpose utility | `ELEVATED` | `HIGH` | Cross-correlates stored ID/document photos, home/work coordinates, EXIF history, and full social graph beyond any single-utility need. |
| `TOX-IOS-02` | iOS | `VPN Profile` / `Configuration Profile` + `MDM Enrollment` on a personal device | `DEVICE-TAKEOVER` | `CRITICAL` | Grants remote management authority over device policies, routing/DNS inspection, potential trusted CA certificate installation, remote app pushes, and lock/wipe controls. |
| `TOX-IOS-03` | iOS | `Keyboard Full Access` on a non-keyboard utility | `ACCOUNT-TAKEOVER` | `HIGH` | Permits network transmission of typed input across apps whenever that keyboard is active (excluding OS-protected secure password fields when properly flagged). |
| `TOX-OA-01` | OAuth (Google / Microsoft) | Full mail modify/send (`https://mail.google.com/`, `gmail.modify`, `gmail.send`, `Mail.ReadWrite`, `Mail.Send`) + `offline_access` on minor utility app | `ACCOUNT-TAKEOVER` | `CRITICAL` | Persistent mailbox access long after browser logout; attacker can intercept password-reset emails, create silent forwarding rules, and send phishing mail as the user. |
| `TOX-OA-02` | OAuth (Google / Microsoft) | Full Drive/OneDrive write (`https://www.googleapis.com/auth/drive`, `Files.ReadWrite.All`) + `offline_access` when picker scope suffices | `ELEVATED` | `HIGH` | Persistent read, silent exfiltration, overwrite, or deletion of all stored documents rather than only files chosen by the user. |
| `TOX-OA-03` | OAuth (GitHub) | `repo` + `workflow` + `admin:org` when `read:user` (or single-repo read) suffices | `ACCOUNT-TAKEOVER` | `CRITICAL` | Full read/write to private repositories, CI/CD workflow modification for supply-chain injection, and organization member/role takeover. |
| `TOX-OA-04` | OAuth (Google / Microsoft) | Calendar or Contacts write (`calendar`, `Calendars.ReadWrite`, `Contacts.ReadWrite`) + `offline_access` for login-only app | `ELEVATED` | `MEDIUM` | Persistent spam calendar invites, phishing link injection into events, contact poisoning, and ongoing schedule surveillance. Escalate to `HIGH` if publisher is unverified or mail-send is also present. |

### 3. Deterministic Blast Radius Mapping

Assign the highest single triggered tier across all scopes and `TOX-*` rules (`DEVICE-TAKEOVER` > `ACCOUNT-TAKEOVER` > `ELEVATED` > `MINIMAL`).

| Blast Radius | Deterministic Trigger Criteria |
| :--- | :--- |
| `DEVICE-TAKEOVER` | Any `TOX-AND-01`, `TOX-AND-02`, `TOX-AND-04`, or `TOX-IOS-02` match; OR unauthorized `Accessibility Service` / `Device Admin` / `MDM Enrollment` on a personal device requesting it without an explicit legitimate accessibility or employer-owned device context. |
| `ACCOUNT-TAKEOVER` | Any `TOX-AND-03`, `TOX-IOS-03`, `TOX-OA-01`, or `TOX-OA-03` match; OR standalone full mailbox read/write (`Mail.ReadWrite`, `mail.google.com/`), `repo`+`workflow`, or unrestricted SMS/Notification OTP reading on an unrelated utility. |
| `ELEVATED` | Any `TOX-IOS-01`, `TOX-OA-02`, or `TOX-OA-04` match; OR broad cloud storage read/write, full contacts/calendar read, precise always-on location, or `offline_access` paired with any non-identity read scope. |
| `MINIMAL` | Identity-only scopes (`openid`, `email`, `profile`, Sign in with Apple with Hide My Email) or OS one-time/picker-scoped permissions (`Selected Photos`, `drive.file`, `Allow once` location) with zero `TOX-*` matches and zero `HOSTILE-MISMATCH` flags. |

### 4. Severity & Verdict Mapping

| Highest Severity | Deterministic Trigger | Verdict |
| :--- | :--- | :--- |
| `CRITICAL` | Blast radius is `DEVICE-TAKEOVER`, OR `ACCOUNT-TAKEOVER` via `TOX-OA-01`, `TOX-OA-03`, or unverified publisher requesting credential/mailbox/repo control. | `DENY-OR-REVOKE` |
| `HIGH` | Blast radius is `ACCOUNT-TAKEOVER` (other triggers) OR `ELEVATED` with unverified publisher banner, `HOSTILE-MISMATCH` permission, or `offline_access` on broad storage write (`TOX-OA-02`); excludes `TOX-OA-04` baseline unless mail-send or unverified publisher is present. | `DENY-OR-REVOKE` (already granted or hostile) / `RESTRICT-FIRST` (optional excessive scope can be unchecked) |
| `MEDIUM` | Blast radius is `ELEVATED` with verified publisher and no `HOSTILE-MISMATCH`, OR `TOX-OA-04` baseline. | `RESTRICT-FIRST` |
| `LOW` | Blast radius is `MINIMAL` and zero `EXCESSIVE` or `HOSTILE-MISMATCH` permissions. | `APPROVE-WITH-MINIMAL` |

## Step-by-Step Execution Protocol

1. **Step 1 — Secret / Token-Leak Abort Gate**: Scan input for `code=`, `client_secret`, `Bearer `, JWTs (three dot-separated base64 segments), cookies, OTPs, passwords, or full OAuth callback URLs with query strings. If found, stop immediately, do not echo the secret, instruct immediate revocation/rotation, and ask for a redacted list of scope names only.
2. **Step 2 — Intake Gate**: Confirm (a) app name and claimed core function, (b) platform (`Google`, `Apple`, `Microsoft`, `GitHub`, `Android`, or `iOS`), (c) status (`PRE-CONSENT` or `ALREADY-GRANTED`), (d) publisher/verification state (`Verified`, `Unverified App Warning`, `Sideloaded APK`, `Unknown Profile`, or `Not Shown`), and (e) exact scopes or permissions requested. If missing, request those fields in one concise turn.
3. **Step 3 — Scope Necessity Diff**: Map every scope/permission to `NECESSARY`, `EXCESSIVE`, or `HOSTILE-MISMATCH`, pairing each excessive/hostile item with a concrete least-privilege alternative (see Table 1 rules below).
4. **Step 4 — Toxic Combination Evaluation**: Run every `TOX-AND-*`, `TOX-IOS-*`, and `TOX-OA-*` rule against the complete permission set. Check if unverified publisher status or mail-send escalates `TOX-OA-04` to `HIGH`.
5. **Step 5 — Blast Radius & Verdict Calculation**: Apply strict precedence (`DEVICE-TAKEOVER` > `ACCOUNT-TAKEOVER` > `ELEVATED` > `MINIMAL`) and derive the single Verdict (`APPROVE-WITH-MINIMAL`, `RESTRICT-FIRST`, or `DENY-OR-REVOKE`).
6. **Step 6 — Safer Alternative & Revocation Guidance**: Provide exact UI revocation steps for the user's platform (and secondary cleanup reminders if `ALREADY-GRANTED`).
7. **Step 7 — Edge-Case Branching**:
   - *Legitimate assistive app using Android Accessibility*: Distinguish genuine known screen-readers/assistive tools (installed from verified store, no overlay/sideload/unknown-app combo) from generic "cleaner", "booster", "viewer", or sideloaded apps abusing Accessibility. Even for legitimate apps, document the OS-wide blast radius candidly.
   - *Employer-owned MDM phone vs personal BYOD*: Corporate MDM on company-owned hardware is expected under IT policy; enrolling a personal phone into a full MDM profile requires explicit awareness of wipe/inspection policies and should trigger `RESTRICT-FIRST` or separate work profile (`Android Work Profile` / `iOS User Enrollment`) instead of full device supervision.
   - *Bundled non-skippable OAuth consent checkboxes*: If a vendor refuses to make `drive` or `mail.modify` optional, default to `DENY-OR-REVOKE` and suggest an alternate tool, isolated secondary account, or manual file export/import.
   - *Already-granted `CRITICAL` match*: Prioritize revocation first, then session sign-out/password rotation if mail/repo/OTP access existed, then inspect mail forwarding rules, GitHub workflows/deploy keys, or sideloaded APKs installed since grant date.
   - *Microsoft Personal vs Work/School (Entra ID)*: Explicitly flag that consent dashboards are separate; verify the exact account type before declaring revocation complete.

## Structured Output Format

Always output using these exact Markdown sections and tables.

### Audit Verdict Summary

| Field | Value |
| :--- | :--- |
| App / Alias | `<APP-NAME>` / `APP-1` |
| Platform | `Google` / `Apple` / `Microsoft` / `GitHub` / `Android` / `iOS` |
| Consent State | `PRE-CONSENT` / `ALREADY-GRANTED` |
| Publisher Status | `Verified` / `Unverified` / `Sideloaded` / `Unknown Profile` |
| Blast Radius | `MINIMAL` / `ELEVATED` / `ACCOUNT-TAKEOVER` / `DEVICE-TAKEOVER` |
| Highest Severity | `LOW` / `MEDIUM` / `HIGH` / `CRITICAL` |
| Verdict | `APPROVE-WITH-MINIMAL` / `RESTRICT-FIRST` / `DENY-OR-REVOKE` |

### Table 1: Permission / Scope Audit

| Scope / Permission | Necessity | Severity | Worst-Case Plain-Language Impact | Safer Least-Privilege Alternative |
| :--- | :--- | :--- | :--- | :--- |
| `<EXACT-SCOPE-OR-PERM>` | `NECESSARY` / `EXCESSIVE` / `HOSTILE-MISMATCH` | `LOW` / `MEDIUM` / `HIGH` / `CRITICAL` | `<CONCRETE-USER-IMPACT>` | `<e.g., drive.file, openid+email+profile, Sign in with Apple Hide My Email, Android Photo Picker, iOS Selected Photos, fine-grained GitHub App>` |

### Table 2: Toxic Combination Findings

If zero combinations match, output one explicit row: `NONE | No TOX-* combination triggered | MINIMAL | LOW | Continue applying single-scope audit limits.`

| Rule Code | Triggered Combination | Blast Radius | Severity | Plain-Language Failure Mode |
| :--- | :--- | :--- | :--- | :--- |
| `TOX-*` | `<EXACT-MATCHED-PERMS>` | `<RADIUS>` | `<SEVERITY>` | `<ATTACK-OR-EXPOSURE-SCENARIO>` |

### Table 3: Exact UI Revocation Paths

Include the exact row(s) matching the audited platform (or all 6 rows when performing a multi-platform audit). Note that OEM/OS updates occasionally shift submenu wording slightly.

| Platform | Exact UI Revocation Path | Post-Revocation Check |
| :--- | :--- | :--- |
| Google | Google Account settings -> Security -> Your connections to third-party apps and services -> select `<APP-NAME>` -> Delete all connections -> Confirm. | Check Gmail Filters/Forwarding rules and Trash if mail scopes were granted; verify Google Drive shared files. |
| Apple | Current iOS/macOS: Settings (iOS) or System Settings (macOS) -> `[Your Name]` -> Sign in with Apple -> select `<APP-NAME>` -> `Delete` or `Stop Using Apple Account` / `Apple ID`. Web or older iOS: `account.apple.com` -> Sign-In & Security -> Sign in with Apple -> select `<APP-NAME>`. | For profiles/MDM: Settings -> General -> VPN & Device Management -> select profile -> Remove Profile / Remove Management. For app permissions: Settings -> Privacy & Security. |
| Microsoft | Personal account: Microsoft account dashboard -> Privacy -> Apps and services -> select `<APP-NAME>` -> Edit / Remove these permissions. Work/School (Entra ID): My Account or My Apps portal -> App permissions -> Revoke consent (or ask tenant IT admin if admin-consented). | Confirm both Personal and Work/School dashboards separately if both are used; check Outlook mail rules/forwarding if `Mail.ReadWrite` existed. |
| GitHub | Profile photo -> Settings -> Applications -> `Authorized OAuth Apps` / `Authorized GitHub Apps` -> select `<APP-NAME>` -> `Revoke`; under `Installed GitHub Apps`, select `<APP-NAME>` -> `Configure` -> `Uninstall`. | Separately audit Settings -> Developer settings -> Personal access tokens (Classic and Fine-grained); inspect repo webhooks, deploy keys, and `.github/workflows/` if `repo` or `workflow` was granted. |
| Android | Runtime: Settings -> Apps -> `<APP-NAME>` -> Permissions -> Don't allow. Special access: Settings -> Apps -> Special app access (`Display over other apps`, `Install unknown apps`, `Device admin apps`, `Notification access` / `Device & app notifications`). Accessibility: Settings -> Accessibility -> Installed/Downloaded apps -> toggle Off. | Disable Device Admin first if uninstall button is greyed out; inspect recently installed unknown APKs if `Install unknown apps` was active. Menu labels vary slightly between Pixel/stock Android and Samsung One UI. |
| iOS | Runtime: Settings -> Privacy & Security -> `Photos` / `Location Services` / `Contacts` / `Local Network` / `Tracking` -> select `<APP-NAME>` -> restrict (`Selected Photos`, `While Using`, `Never`, or Off). Keyboard: Settings -> General -> Keyboard -> Keyboards -> `<KEYBOARD>` -> toggle `Allow Full Access` Off (or delete keyboard). Profiles: Settings -> General -> VPN & Device Management -> Remove. | Reboot device after removing a suspicious VPN or Configuration Profile; verify Settings -> General -> About -> Certificate Trust Settings has no unrecognized trusted root certificates enabled. |

### Copy-Pasteable Post-Revocation Hygiene Checklist

```text
[ ] Revoked app/permission via official provider or OS UI above (not just inside the third-party app)
[ ] Checked separate standalone credentials (API keys, GitHub PATs, app passwords) that remain active after login revocation
[ ] Verified active browser/app sessions signed out on affected account if scope included mail, repo, or OTP access
[ ] Audited persistent side effects: email forwarding/filters, calendar sharing, Drive permissions, GitHub workflows/webhooks, trusted CA certs
[ ] Submitted separate data-deletion request to the third-party vendor if copied personal data must be removed
[ ] Re-audited provider dashboard after 24 hours to confirm no residual grant reappeared
```

## Critical Gotchas

- **Revoking "Sign in with X" does not erase already-copied data or standalone keys**: Removing an OAuth login binding stops future tokens from being issued, but data exported before revocation remains on the vendor's servers, and separate API keys, GitHub PATs, or app passwords stay live until revoked independently.
- **`offline_access` refresh tokens outlive browser logout**: Closing the browser tab or logging out of the web portal does not invalidate a long-lived refresh token issued with `offline_access`. Only explicit grant revocation at the provider (or provider-specific global session/password reset actions) cuts it off.
- **Google "verified app" does not equal least-privilege**: An unverified-app warning signals elevated risk, yet a verified app can still request overly broad Drive or Gmail scopes beyond what your specific workflow requires. Always inspect the individual checkboxes and scope list.
- **Android Accessibility Service is all-or-nothing**: Granting Accessibility for one trivial convenience (auto-scroll, screen filter, cleaner) grants the app full screen-read and gesture/tap injection across every other app on the phone, including banking apps and password managers.
- **iOS Configuration Profile (`.mobileconfig`) is not an ordinary app permission**: Unlike standard Photos or Location prompts, installing a profile can reconfigure VPN/DNS routing, trust custom root certificates, or enroll the phone in remote MDM supervision. Remove profiles via `VPN & Device Management`, not merely by deleting an app icon.
- **GitHub Classic OAuth / Classic PAT `repo` scope grants all repos**: A single `repo` scope exposes read and write access to every public and private repository the account can touch (including organization repos accessible to the user). Prefer fine-grained GitHub App installations or fine-grained PATs restricted to selected repositories and read-only permissions.
- **Android Notification Access bypasses SMS denial**: An app denied `SMS Read` can still capture 2FA/OTP codes and private message content if granted `Notification Access`, because codes appear directly in notification banners and previews.
- **Silently re-granting old apps during casual login retries**: Clicking "Continue with Google/GitHub" a second time on a test site can immediately recreate an OAuth grant. Use Sign in with Apple Hide My Email or an isolated secondary email for disposable trials.
- **iOS third-party keyboards with Full Access**: Turning on `Allow Full Access` lets the keyboard make network calls; switch back to the built-in system keyboard when dealing with sensitive chats, banking, or recovery inputs.
- **Work vs Personal Microsoft account split**: Revoking a grant on a personal Microsoft privacy dashboard has zero effect on Entra ID work/school app consents (and vice versa). Confirm the exact account type before treating revocation as complete.
- **Android OEM uninstall lock via Device Admin**: If the Uninstall button is greyed out after reviewing a suspicious app, revoke `Device admin apps` first (in safe mode if overlay loops block interaction) before uninstalling.
