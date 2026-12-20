# netizen-shield-skills

Ten pure-Markdown defensive security, privacy, hardware-handoff, network-hardening, and continuity skills for consumer accounts, messages, devices, and home routers. Works with Antigravity, Claude Code, Cursor, Gemini CLI, Codex, and OpenCode.

Every skill replies in English or Indonesian to match your latest message while keeping canonical severity tags (`LOW`, `MEDIUM`, `HIGH`, `CRITICAL`), verdicts, rule codes, and OS or protocol terms verbatim.

## Install

Install all 10 skills in one command:

```sh
npx skills add K4SLR/netizen-shield-skills
```

On Windows PowerShell, use `npx.cmd`:

```powershell
npx.cmd skills add K4SLR/netizen-shield-skills
```

Install an individual skill with `--skill <slug>`:

```sh
# Batch 1: Pioneer Core
npx skills add K4SLR/netizen-shield-skills --skill 2fa-deadlock-auditor
npx skills add K4SLR/netizen-shield-skills --skill screenshot-dox-auditor
npx skills add K4SLR/netizen-shield-skills --skill device-handoff-wipe
npx skills add K4SLR/netizen-shield-skills --skill rma-handoff-enforcer
npx skills add K4SLR/netizen-shield-skills --skill oauth-consent-auditor

# Batch 2: Extended Defense
npx skills add K4SLR/netizen-shield-skills --skill phishing-invoice-triage
npx skills add K4SLR/netizen-shield-skills --skill account-breach-containment
npx skills add K4SLR/netizen-shield-skills --skill secondhand-device-inspector
npx skills add K4SLR/netizen-shield-skills --skill home-router-hardening
npx skills add K4SLR/netizen-shield-skills --skill digital-estate-recovery-kit
```

## Skills

### Batch 1: Pioneer Core

| Skill | Purpose | Key Output | Zero-Secret Guarantee |
| :--- | :--- | :--- | :--- |
| [2fa-deadlock-auditor](skills/2fa-deadlock-auditor/SKILL.md) | Detects circular recovery lockouts, single-device SPOFs, SMS-only recovery, and missing offline break-glass paths. | Risk Verdict with Cold-Start Survival verdict (`PASS`, `FAIL`, `PARTIAL`), fault codes (`CIRCULAR_LOCKOUT`, `SINGLE_DEVICE_SPOF`, `SMS_ONLY_RECOVERY`, `NO_OFFLINE_BREAKGLASS`), Node Inventory table, and ASCII Dependency Map. | Refuses passwords, PINs, OTPs, `otpauth://` URIs, seeds, recovery codes, national IDs, tokens, and card data; uses aliases such as `EMAIL-PRIMARY` and `SIM-1`. |
| [screenshot-dox-auditor](skills/screenshot-dox-auditor/SKILL.md) | Checks screenshots, documents, and photos across 10 OPSEC vectors before public posting. | `POST-SAFE`, `REDACT-FIRST`, or `DO-NOT-POST` verdict (plus description-only recheck label), `V01`-`V10` coverage matrix, element-level redaction table, and destructive flattening steps. | Never asks for unredacted credentials, IDs, or private images; supports `TEXT-DESCRIPTION` audits when pixels are withheld. |
| [device-handoff-wipe](skills/device-handoff-wipe/SKILL.md) | Guides 5-phase wipe, lock-unlink, session-revocation, and repair-isolation steps across Android, iOS, Windows, macOS, and routers. | Mode verdict (`SELL / TRADE-IN`, `REPAIR / SERVICE CENTER`, `GIFT / REASSIGN`), failure codes (`IRREVERSIBLE_SECRET_LOSS`, `DATA_RESIDUE_EXPOSURE`, `ANTI_THEFT_BRICK`, `STALE_CLOUD_TRUST`, `MISSING_HANDOFF_PROOF`), ordered steps, and handoff receipt. | Refuses passwords, PINs, BitLocker/FileVault recovery keys, OTPs, and Wi-Fi secrets; masks serial and IMEI values. |
| [rma-handoff-enforcer](skills/rma-handoff-enforcer/SKILL.md) | Builds pre-handoff proof and evaluates disputed physical-damage or CID warranty denials. | Handoff Gate (`READY`, `INCOMPLETE`, `HIGH-CID-RISK`), `EVD-*` and `REJ-*` ranked findings, and neutral escalation dossier template. | Refuses credentials, payment cards, and tokens; masks personal IDs, addresses, and full serials for public shares. |
| [oauth-consent-auditor](skills/oauth-consent-auditor/SKILL.md) | Audits OAuth grants, mobile permission pairs, and configuration or MDM profiles before or after consent. | Verdict (`APPROVE-WITH-MINIMAL`, `RESTRICT-FIRST`, `DENY-OR-REVOKE`), blast radius (`MINIMAL`, `ELEVATED`, `ACCOUNT-TAKEOVER`, `DEVICE-TAKEOVER`), `TOX-*` combination table, and provider UI revocation paths. | Forbids authorization codes, client secrets, bearer or refresh tokens, cookies, passwords, and callback URLs with query strings. |

### Batch 2: Extended Defense

| Skill | Purpose | Key Output | Zero-Secret Guarantee |
| :--- | :--- | :--- | :--- |
| [phishing-invoice-triage](skills/phishing-invoice-triage/SKILL.md) | Triages suspicious emails, chats, SMS messages, invoices, QR codes, and attachments before or after exposure. | Verdict (`SAFE`, `SUSPICIOUS`, `HIGH-RISK MALICIOUS`), active branch (`BRANCH-A (NOT-CLICKED)` or `BRANCH-B (EXPOSED)`), exposure depth, and defanged `PH-URL`, `PH-ATT`, `PH-SOC`, and `PH-HDR` breakdown. | Refuses passwords, OTPs, tokens, full IDs, and card data; defangs every URL, domain, IP, and email in backticks. |
| [account-breach-containment](skills/account-breach-containment/SKILL.md) | Runs first-60-minute containment for compromised consumer accounts, evicting persistence before password resets. | Containment state (`DEVICE-HOSTILE`, `LOCKED-OUT`, `CONTAINING`, `STABILIZED`), `PHASE-1` to `PHASE-4` priority order, and `RE-SESS`, `RE-OAUTH`, `RE-MAIL`, `RE-REC`, `RE-CRED`, `RE-DEV`, and `RE-SIM` re-entry checks. | Refuses live passwords, OTPs, recovery codes, session cookies, tokens, IDs, and payment credentials; uses aliases such as `INC-1` and `ACCT-1`. |
| [secondhand-device-inspector](skills/secondhand-device-inspector/SKILL.md) | Guides buyers through live COD and online-unboxing checks for used phones, laptops, desktops, GPUs, monitors, and routers. | Purchase verdict (`BUY-SAFE`, `CONDITIONAL-NEGOTIATE`, `WALK-AWAY`), `INSP-EVID`, `INSP-LOCK`, `INSP-HYG`, and `INSP-HW` checklist, instant walk-away red flags, and safe first-boot hardening steps. | Refuses passwords, BIOS/router credentials, Wi-Fi PSKs, OTPs, IDs, and card data; blocks personal sign-in until clean reset completes. |
| [home-router-hardening](skills/home-router-hardening/SKILL.md) | Audits and hardens owner-controlled consumer Wi-Fi routers, ONTs, and mesh nodes with anti-lockout rollback steps. | Verdict (`EXPOSED`, `NEEDS-HARDENING`, `HARDENED`), anti-lockout readiness (`READY` or `BLOCKED`), and `NET-GUARD`, `NET-PERIM`, `NET-WIFI`, and `NET-DNSFW` findings. | Refuses router admin, PPPoE, and Wi-Fi passwords, OTPs, tokens, and full MAC or ISP account data; masks topology with aliases like `RTR-MAIN`. |
| [digital-estate-recovery-kit](skills/digital-estate-recovery-kit/SKILL.md) | Designs a zero-secret pointer map, legacy contacts, split-storage envelopes, and annual drills for trusted-person recovery. | Readiness verdict (`READY`, `PARTIAL`, `SINGLE-FAILURE-RISK`), `EST-MAP`, `EST-LEGACY`, `EST-SPLIT`, and `EST-DRILL` plan, and `PRESERVE`, `TRANSFER`, or `CLOSE` asset intent map. | Never stores passwords, seeds, OTPs, recovery codes, or raw keys; uses alias pointers such as `TRUSTED-1`, `LOC-SAFE-A`, and `SHARE-A`. |

## Cross-Skill Routing Map

```mermaid
flowchart LR
    msg["Suspicious message or invoice"] --> phish["phishing-invoice-triage"]
    phish -->|"clicked / submitted / APK installed"| breach["account-breach-containment"]
    breach --> oauth["oauth-consent-auditor"]
    breach --> lock["2fa-deadlock-auditor"]
    breach --> wipe["device-handoff-wipe"]

    lock -->|"trusted-person break-glass later"| estate["digital-estate-recovery-kit"]

    hw["Hardware lifecycle"] -->|"buying used"| inspect["secondhand-device-inspector"]
    hw -->|"warranty or CID dispute"| rma["rma-handoff-enforcer"]
    hw -->|"selling, repair, or gifting"| wipe

    net["Home network perimeter"] --> router["home-router-hardening"]
    router -->|"resale or return"| wipe
    inspect -->|"used router bought"| router

    share["Public capture, receipt, or warning"] --> dox["screenshot-dox-auditor"]
```

### Routing Matrix

| Scenario | Start With | Handoff / Boundary |
| :--- | :--- | :--- |
| Unfamiliar invoice, link, QR code, or APK received | `phishing-invoice-triage` | If clicked, submitted, or installed, hand off to `account-breach-containment`. |
| Active takeover alert, hijack, or unauthorized 2FA change | `account-breach-containment` | Follow up with `oauth-consent-auditor`, `2fa-deadlock-auditor`, and `device-handoff-wipe` if malware is suspected. |
| Self-lockout risk when losing a phone or SIM today | `2fa-deadlock-auditor` | Pair with `digital-estate-recovery-kit` for incapacity or inheritance recovery by a trusted person. |
| Granting or revoking OAuth scopes, mobile permissions, or MDM | `oauth-consent-auditor` | Escalate to `account-breach-containment` if an attacker already holds an active session or token. |
| Buying a used phone, laptop, GPU, monitor, or router | `secondhand-device-inspector` | For a used router you decide to keep, run `home-router-hardening` after clean reset. |
| Warranty claim, transit proof, or CID rejection dispute | `rma-handoff-enforcer` | Prepare device data isolation and account sign-out with `device-handoff-wipe` first. |
| Selling, trading in, gifting, or sending a device for repair | `device-handoff-wipe` | Covers phones, laptops, desktops, and routers; use `rma-handoff-enforcer` if warranty proof is disputed. |
| Securing an ISP ONT, Wi-Fi router, or home mesh | `home-router-hardening` | Use `secondhand-device-inspector` when buying used and `device-handoff-wipe` before return or resale. |
| Sharing screenshots, receipts, or scam warnings publicly | `screenshot-dox-auditor` | Run before posting outputs from any other skill, listing, or dispute. |

## Test Prompts

Every prompt below uses aliases and redacted data only. Paste any prompt into Antigravity, Claude Code, Cursor, Gemini CLI, Codex, or OpenCode after installing the skill.

### Batch 1: Pioneer Core

- **2fa-deadlock-auditor**

  ```text
  Use 2fa-deadlock-auditor to audit my account recovery graph using aliases only.
  DEV-PHONE hosts SIM-1, AUTH-1 (cloud-synced to EMAIL-PRIMARY), PM-1, and BANK-1.
  DEV-LAPTOP hosts EMAIL-PRIMARY and PM-1.
  CARRIER-ACCT sends 2FA codes by SMS to SIM-1.
  EMAIL-PRIMARY uses AUTH-1 for 2FA and EMAIL-REC for recovery.
  I have no offline backup codes printed and no hardware security keys.
  Give me the risk verdict, fault codes, ASCII map, and safe remediation order.
  ```

- **screenshot-dox-auditor**

  ```text
  Use screenshot-dox-auditor in TEXT-DESCRIPTION mode for a Public forum post.
  I want to share a cropped browser screenshot of a router dashboard error dialog.
  Visible areas: browser tab bar with two work SaaS tabs, address bar showing a local RFC1918 IP, an error box naming a local OS username path, and a partial Wi-Fi QR sticker reflected in the monitor bezel.
  No image is attached. Give me the verdict, V01-V10 matrix, and redaction steps.
  ```

- **device-handoff-wipe**

  ```text
  Use device-handoff-wipe in SELL / TRADE-IN mode for DEV-PHONE (Android smartphone, eSIM active, screen-lock PIN enabled, authenticator app with cloud backup off) and DEV-LAPTOP (Windows laptop, BitLocker enabled).
  List the 5-phase sequence, stop gates, platform risks, and handoff receipt template without asking for any passwords, PINs, or recovery keys.
  ```

- **rma-handoff-enforcer**

  ```text
  Use rma-handoff-enforcer in REJECTION-DISPUTE mode for DEV-1 (GPU, courier shipping).
  The service center denied warranty claiming CID due to a broken backplate sticker, even though my uncut drop-off video shows intact fins, straight PCB, and matched S/N-LAST4-9K2M inside anti-static packaging.
  Evaluate the rejection, check jurisdiction caveats, and draft a neutral escalation dossier.
  ```

- **oauth-consent-auditor**

  ```text
  Use oauth-consent-auditor on a PRE-CONSENT prompt for APP-1 (Unverified third-party productivity tool on Google).
  Requested scopes: openid, email, Gmail full read/write/send, Google Drive full access, and Contacts read/write.
  Give me the blast radius, verdict, TOX-* findings, minimal scope alternatives, and revocation path if already granted.
  ```

### Batch 2: Extended Defense

- **phishing-invoice-triage**

  ```text
  Use phishing-invoice-triage for MSG-1 received via Email (NOT-CLICKED).
  Display name claims to be Vendor Billing, sender domain fails DMARC and uses xn-- lookalike spelling, subject demands urgent wire transfer in 2 hours for an overdue invoice, and the body links to hxxps://inv-check[.]example[.]invalid/pay with a PDF attachment named invoice_2026_urgent.pdf.
  Give me the verdict banner, defanged evidence breakdown, and Branch A steps.
  ```

- **account-breach-containment**

  ```text
  Use account-breach-containment for INC-1 affecting EMAIL-PRIMARY and SOCIAL-1.
  Status: I still have access on a clean DEV-LAPTOP, but contacts reported scam links sent from SOCIAL-1 and I see an unknown login alert from another country on EMAIL-PRIMARY.
  I have not changed my passwords yet. Walk me through containment priority and persistence eviction before rotation.
  ```

- **secondhand-device-inspector**

  ```text
  Use secondhand-device-inspector in COD-IN-PERSON mode for DEV-1 (used laptop from SELLER-1).
  The seller says the battery is healthy and Windows is freshly installed, but wants to skip BIOS inspection and asks me to sign into my primary cloud account to test Wi-Fi.
  Give me the inspection checklist, instant walk-away red flags, and safe first-boot hardening steps.
  ```

- **home-router-hardening**

  ```text
  Use home-router-hardening for my owner-controlled home network: ONT-ISP in bridge mode connected to RTR-MAIN and MESH-1.
  Current state: remote WAN management may be enabled, WPS is on, UPnP is on, guest Wi-Fi is off, and firmware has not been checked in two years.
  I have wired LAN access and no config backup yet. Give me the risk summary, anti-lockout checklist, and hardening plan.
  ```

- **digital-estate-recovery-kit**

  ```text
  Use digital-estate-recovery-kit to build a zero-secret continuity plan for TRUSTED-1 and EXECUTOR-1.
  Key assets by alias: EMAIL-PRIMARY, PM-1, KEY-1, CLOUD-APPLE, CLOUD-GOOGLE, BANK-1, DOMAIN-1, and DEV-LAPTOP.
  Storage options: LOC-SAFE-A (home safe) and LOC-OFFSITE-B (separate offsite location).
  Give me the readiness verdict, pointer map with PRESERVE/TRANSFER/CLOSE intents, legacy contact setup, split-storage design, and annual drill plan.
  ```

## Why Pure Markdown?

All files under `skills/` are strictly Markdown (`.md`):

- **Zero executable scripts**: No shell scripts, Python helpers, JavaScript hooks, or binaries exist inside `skills/`.
- **Zero third-party dependencies**: No external runtime packages or build toolchains are required to use any of the 10 skills.
- **Zero network calls**: The instructions make no HTTP requests, send no telemetry, and load no remote payloads.
- **Human-auditable by default**: Every rule, threshold, and revocation path can be read in plain text before adding it to an agent workflow.
- **CI-enforced invariants**: `.github/workflows/validate.yml` checks on every push and pull request that `skills/` contains only non-symlink, non-executable `.md` files with valid frontmatter (`name` matching directory, `description` under 1024 chars containing `Use when` and `Do NOT use for`), zero placeholder markers, and zero secret patterns across `skills/` and `README.md`.

## Layout

```text
netizen-shield-skills/
|-- .github/
|   `-- workflows/
|       `-- validate.yml
|-- skills/
|   |-- 2fa-deadlock-auditor/
|   |   `-- SKILL.md
|   |-- account-breach-containment/
|   |   `-- SKILL.md
|   |-- device-handoff-wipe/
|   |   `-- SKILL.md
|   |-- digital-estate-recovery-kit/
|   |   `-- SKILL.md
|   |-- home-router-hardening/
|   |   `-- SKILL.md
|   |-- oauth-consent-auditor/
|   |   `-- SKILL.md
|   |-- phishing-invoice-triage/
|   |   `-- SKILL.md
|   |-- rma-handoff-enforcer/
|   |   `-- SKILL.md
|   |-- screenshot-dox-auditor/
|   |   `-- SKILL.md
|   `-- secondhand-device-inspector/
|       `-- SKILL.md
|-- .gitignore
|-- LICENSE
`-- README.md
```

## License

MIT License. Copyright (c) 2026 K4SLR. See [LICENSE](LICENSE).
