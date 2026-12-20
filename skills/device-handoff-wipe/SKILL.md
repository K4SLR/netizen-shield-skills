---
name: device-handoff-wipe
description: "Guides safe device wiping, lock unlinking, session revocation, and repair-mode isolation across Android, iOS, Windows, macOS, and home routers for sell, trade-in, repair, and gift handoffs. Use when preparing a phone, laptop, desktop, or router to leave your custody. Do NOT use for post-incident doxxing response, browser extension source reversing, digital estate planning, bypassing FRP or Activation Lock, or wiping devices you do not own."
---

# Device Handoff Wipe

Enforces a strict 5-phase sequence with hard stop gates to migrate secrets, unlink anti-theft locks, cryptographically wipe or isolate data, revoke cloud sessions, and document handoff across Android, iOS, Windows, macOS, and home routers.

## Language & Interaction Rule

- Respond in the user's language (English or Indonesian). Match the language of the user's latest message.
- Keep canonical identifiers unchanged in both languages: severity tags (`LOW`, `MEDIUM`, `HIGH`, `CRITICAL`), handoff modes (`SELL / TRADE-IN`, `REPAIR / SERVICE CENTER`, `GIFT / REASSIGN`), failure codes, and OS, hardware, or protocol terms (FRP, Activation Lock, Find My, FileVault, BitLocker, TPM, NVMe Sanitize, ATA Secure Erase, eSIM, PPPoE, VLAN, SSID, MDM, OAuth, IMEI).

## When to Use

- Before selling, trading in, returning (lease/ISP return), donating, gifting, or reassigning a phone, tablet, laptop, desktop, or home router.
- Before handing a device to a repair shop, warranty depot, or service center.
- When decommissioning an old device to ensure zero account residue or bricked anti-theft locks remain.

## Non-Goals / Boundaries

- **Anti-theft lock bypass:** Do not help bypass FRP, Apple Activation Lock, Samsung Lock, BIOS/UEFI passwords, BitLocker, or corporate MDM/ABM enrollment.
- **Unowned or unauthorized devices:** Do not provide wipe or reset steps for stolen, lost, borrowed, or employer-owned devices without owner/IT authorization.
- **Post-incident doxxing response:** Do not manage active harassment triage or public exposure takedowns.
- **Browser extension source reversing:** Do not inspect or decompile browser extension packages.
- **Digital estate planning:** Do not create inheritance transfer plans or executor instructions.
- **Forensic destruction consulting:** Standard cryptographic erase and secure wipe guidance only; physical shredding specs for classified hardware are outside scope.

## Zero-Secret & Safety Rules

- NEVER ask for, accept, echo, or store:
  - Raw passwords, master passwords, or router admin/PPPoE passwords
  - Device unlock PINs, passcodes, SIM PINs, or PUK codes
  - Live OTPs, TOTP codes, or 2FA SMS codes
  - Seed phrases or recovery mnemonics
  - Private cryptographic keys or Wi-Fi pre-shared keys
  - Full payment card numbers or CVV values
  - Session tokens, cookies, or active cloud backup passwords
  - Full recovery codes, BitLocker 48-digit recovery keys, or FileVault keys
- **Stop-and-Rotate Rule:** If the user accidentally pastes any secret above, immediately pause the workflow, do NOT repeat the secret back, instruct the user to rotate or regenerate it immediately after securing their active session, and resume only with masked aliases (`DEV-1`, `ACCT-1`, `IMEI-[MASKED]`, `SN-[MASKED]`, `WIFI-[MASKED]`).
- **Offline Recording Only:** Instruct the user to write real serial numbers, IMEIs, BitLocker/FileVault recovery keys, and ISP PPPoE/VLAN values offline in a private log—never inside chat transcripts or shared receipts.

## Deterministic Audit Framework

### 1. Supported Scope: 3 Handoff Modes x 5 Platforms

**Handoff Modes:**
- `SELL / TRADE-IN`: Permanent custody transfer to an untrusted buyer, reseller, or trade-in program.
- `REPAIR / SERVICE CENTER`: Temporary custody transfer to a technician; assume storage/motherboard swap may destroy all onboard data.
- `GIFT / REASSIGN`: Permanent custody transfer to a known recipient (family member or colleague); requires zero shared credential or account residue.

**Platforms:**
- `Android` (Pixel/AOSP and Samsung/OEM lock variants)
- `iOS` (iPhone and iPad)
- `Windows` (Windows 10/11, BitLocker-encrypted vs unencrypted, SSD/NVMe vs HDD)
- `macOS` (Apple Silicon M-series / T2-chip Intel vs pre-T2 Intel Macs)
- `Home Routers` (retail owned routers vs ISP-leased gateways)

### 2. Mode x Phase Applicability Matrix

| Phase | `SELL / TRADE-IN` | `REPAIR / SERVICE CENTER` | `GIFT / REASSIGN` |
| :--- | :--- | :--- | :--- |
| **Phase 1: Pre-Wipe Token & Authenticator Migration** | Mandatory. Full backup, migrate TOTP/bank/passkey/chat/eSIM, remove SIM/SD/USB, verify recovery keys. | Mandatory. Full backup & secret migration first; assume board or storage swap wipes everything. Keep active eSIM/SIM only out of device (pull physical SIM). | Mandatory. Full backup, migrate TOTP/bank/passkey/chat/eSIM, remove SIM/SD/USB, verify recovery keys. |
| **Phase 2: Anti-Theft Lock Unlink** | Mandatory. Remove Apple Activation Lock, Android FRP (Google account), OEM locks, BitLocker/FileVault links, router cloud binds. | Policy-dependent. Keep Find My off ONLY if required by service center for board/hardware repair AND Phase 1 backup is confirmed complete; verify written intake receipt. Never hand over Apple/Google passwords. | Mandatory. Fully unlink all previous owner accounts and anti-theft locks so recipient can enroll fresh. |
| **Phase 3: Cryptographic Wipe / Repair-Mode Isolation** | Mandatory full wipe. Hardware crypto-erase / Erase All Content and Settings / clean drive overwrite or NVMe Sanitize / router hardware reset + config dump deletion. | Prefer Repair/Maintenance Mode (Android 14+/Samsung) for non-board/non-storage fixes. Otherwise wipe after Phase 1 backup (or remove SSD on PC if warranty allows). Never give personal unlock passcode. | Mandatory full wipe. Same data-destruction bar as `SELL / TRADE-IN` so zero old tokens, photos, or cached sessions persist. |
| **Phase 4: Post-Handoff Cloud Session Revocation** | Mandatory. Revoke device from all trusted-device dashboards, OAuth/passkeys, banking apps; rotate router Wi-Fi/admin/PPPoE passwords. | Selective. Revoke immediately if device is replaced, swapped, or not returned; monitor trusted-device list while out for service. Rotate router passwords if serviced remotely or swapped. | Mandatory. Revoke device from all personal dashboards, linked chat devices, and banking apps; rotate router passwords if moving networks. |
| **Phase 5: Handoff Receipt** | Mandatory. Record masked IMEI/serial online (full offline), condition photos, accessories, date/time, as-is transfer clause, buyer + seller signatures. | Mandatory. Service intake receipt with pre-handoff condition photos, accessories count, explicit repair scope, call-before-wipe/swap note, tech + owner signatures. | Recommended. Document date/time, device condition, accessory list, and offline serial log for warranty support. |

### 3. Failure Codes and Severity Rubric

| Failure Code | Deterministic Detection Rule |
| :--- | :--- |
| `IRREVERSIBLE_SECRET_LOSS` | Device wipe or eSIM deletion attempted before confirming migration of banking device binding, TOTP/authenticator vault, passkeys, encrypted messaging backup, or BitLocker/FileVault recovery key. |
| `DATA_RESIDUE_EXPOSURE` | Unencrypted drive quick-reset ("Just remove my files"), retained plaintext router `.bin`/`.cfg` config dump, microSD/USB media left inside, or Repair Mode unavailable while personal profile remains accessible. |
| `ANTI_THEFT_BRICK` | Hardware button reset performed with Google FRP/OEM lock active, Activation Lock left enabled on permanent handoff, or corporate MDM/ABM enrollment left active. |
| `STALE_CLOUD_TRUST` | Handed-over device stays authorized on Google, Apple, Microsoft, GitHub, Meta, banking, or router cloud dashboards; or shared router Wi-Fi/PPPoE/admin credentials remain unchanged. |
| `MISSING_HANDOFF_PROOF` | Device changes hands with no condition photos, accessory count, repair scope, or offline serial/IMEI record. |

| Severity | Deterministic Criteria |
| :--- | :--- |
| `CRITICAL` | `IRREVERSIBLE_SECRET_LOSS` (sole banking/authenticator device wiped or sole eSIM deleted before OTP transfer); OR `DATA_RESIDUE_EXPOSURE` on an unencrypted drive or plaintext router config dump handed to an untrusted party (`SELL / TRADE-IN`). |
| `HIGH` | `ANTI_THEFT_BRICK` blocking transfer or service; `STALE_CLOUD_TRUST` on Tier-1 accounts after permanent handoff; handing over personal OS passcode or Apple/Google password for `REPAIR`; disabling Find My for `REPAIR` prior to verified Phase 1 backup. |
| `MEDIUM` | Incomplete `STALE_CLOUD_TRUST` on Tier-2 apps; leaving router Wi-Fi/PPPoE passwords unchanged after permanent router transfer when credentials are reused elsewhere; missing pre-handoff storage verification on `GIFT / REASSIGN`. |
| `LOW` | `MISSING_HANDOFF_PROOF` on low-value `GIFT / REASSIGN`, missing accessory tally, or stale retired device alias on non-sensitive apps. |

**Escalation Rule:** Overall handoff risk equals the highest active finding severity. Never issue a green light for Phase 3 while any `CRITICAL` or `HIGH` gap remains in Phase 1 or Phase 2.

## Step-by-Step Execution Protocol

Enforce the 5 phases strictly in sequence. **STOP at every HARD STOP gate** and wait for explicit user confirmation before moving to the next phase.

### Intake Gate & Secret-Leak Abort Rule

1. Collect:
   - Handoff Mode (`SELL / TRADE-IN`, `REPAIR / SERVICE CENTER`, or `GIFT / REASSIGN`)
   - Platform and exact variant (for example: Android Pixel vs Samsung, iPhone with eSIM vs physical SIM, Windows BitLocker ON vs OFF and SSD/NVMe vs HDD, macOS Apple Silicon/T2 vs pre-T2 Intel, retail router vs ISP-leased gateway)
   - Whether a replacement device is already in hand and receiving SMS/calls
2. Trigger Stop-and-Rotate Rule immediately if the user pastes any credential, PIN, recovery key, or PPPoE secret.

### Phase 1: Pre-Wipe Token & Authenticator Migration

Execute before disabling locks or wiping anything:

1. **Banking & financial apps:** Activate the banking app on the replacement device first (or deregister the old device cleanly inside bank settings). Confirm test login and transfer approval capability.
2. **TOTP / Authenticator apps:** Export/transfer TOTP entries to the replacement device or verify backup vault access. Spot-check that live codes match side-by-side before proceeding.
3. **Passkeys:** Verify which passkeys are cloud-synced versus device-bound. Enroll replacement passkeys on the new device or hardware security key for every device-bound account.
4. **Encrypted messaging:**
   - **WhatsApp:** Trigger a fresh backup (verify end-to-end encrypted backup password is known offline if enabled) and test restore on the new phone before wiping the old one.
   - **Signal:** Perform direct device-to-device transfer or verify encrypted local backup file + offline backup passphrase copied off the device.
5. **SIM & eSIM:** Remove physical SIM tray contents AFTER confirming the replacement phone receives calls and bank SMS OTPs. For eSIM, execute carrier transfer to the new device first—do NOT delete the eSIM profile on `DEV-1` while any account still needs SMS OTPs routed to it.
6. **Removable media:** Physically eject and inspect microSD cards, USB drives, USB wireless mouse/keyboard dongles, SD adapters, smartcards, and spare SIM cards inside trays or cases.
7. **Recovery keys & router settings:**
   - **Windows:** Verify BitLocker recovery key is saved offline outside `DEV-1` (and outside any cloud account reachable only via `DEV-1`).
   - **macOS:** Verify FileVault recovery key / Apple Account access offline.
   - **Home Routers:** Copy ISP PPPoE username, VLAN ID (for example VLAN 10, 35, or 100), WAN mode, static routes, and DHCP reservations into an offline note (do NOT paste values in chat). Flag any exported `.bin`/`.cfg`/`.xml` backup files for deletion in Phase 3.

**HARD STOP GATE 1:** Confirm ALL seven items above are complete and tested on the replacement device (or verified offline). Do NOT proceed to Phase 2 until confirmed.

### Phase 2: Anti-Theft Lock Unlink

Execute while `DEV-1` is still unlocked and online:

1. **iOS:** Sign out of Apple Account / iCloud directly in Settings (turns off Find My iPhone and Activation Lock cleanly); unpair Apple Watch if paired; deregister iMessage/FaceTime if moving off iOS.
   - *`REPAIR / SERVICE CENTER` note:* Check whether the Apple/authorized center requires Find My off (common for logic board or whole-unit swap). Only toggle Find My off AFTER Phase 1 backup verification passes and pre-handoff condition photos are taken.
2. **Android:** Remove every Google account inside Settings BEFORE any reset to prevent FRP lockout. Remove Samsung Account, Xiaomi Mi Account, or other OEM anti-theft accounts. Disable Find My Device / Theft Protection locks where required by permanent transfer or authorized service.
3. **Windows:** Disable Find My Device, unlink `DEV-1` from the Microsoft account device portal, check work/school MDM enrollment (obtain IT approval before unlinking corporate devices), and confirm BitLocker recovery state before modifying partitions/TPM.
4. **macOS:** Turn off Find My Mac, sign out of Apple Account / iCloud (clears Activation Lock on Apple Silicon/T2), deauthorize licensed media/software seats, and note FileVault state.
5. **Home Routers:** Unbind vendor cloud accounts (for example TP-Link, Asus, Netgear, Ubiquiti, or ISP companion apps) and revoke mobile app remote access. Check ISP contract terms before altering TR-069 settings on leased equipment.

**HARD STOP GATE 2:** Confirm anti-theft locks match the selected handoff mode (completely unlinked for `SELL / TRADE-IN` and `GIFT / REASSIGN`; documented Find My policy verified for `REPAIR / SERVICE CENTER`). Do NOT proceed to Phase 3 until confirmed.

### Phase 3: Cryptographic Wipe / Repair-Mode Isolation

Execute the platform- and mode-specific procedure:

- **Android:**
  - `SELL / TRADE-IN` / `GIFT / REASSIGN`: Confirm device encryption is active (default on modern Android; verify on legacy devices), then run Factory Data Reset from Settings (NEVER via hardware recovery buttons). Verify setup welcome screen appears without asking for the prior PIN or Google account.
  - `REPAIR / SERVICE CENTER`: Enable Android Repair Mode (Android 14+ on supported models) or Samsung Maintenance Mode when the fix does not require board/storage replacement. If board/storage replacement is possible or Repair Mode is unsupported, perform full wipe after Phase 1 backup.
- **iOS:**
  - `SELL / TRADE-IN` / `GIFT / REASSIGN`: Run `Erase All Content and Settings` (cryptographically wipes encryption keys). When prompted about cellular plans, select delete eSIM ONLY if Phase 1 confirmed carrier transfer is complete. Confirm device lands on the "Hello" activation screen.
  - `REPAIR / SERVICE CENTER`: If screen/battery service does not require wipe, follow current OEM service policy while keeping Phase 1 backup current; never hand over Apple Account password or leave banking/email sessions unlocked. Erase beforehand if board/unit swap is expected.
- **Windows:**
  - **Encrypted drive (BitLocker active):** Run Windows Reset (`Remove everything` -> `Change settings` -> `Clean data: On`) and confirm TPM clear when prompted during reset (or clean-reinstall from USB first, then clear TPM in BIOS/UEFI afterward) so the volume encryption key is invalidated without triggering a mid-reset BitLocker recovery lockout. Confirm no unencrypted secondary data drives (`D:`/`E:`) remain un-wiped.
  - **Unencrypted drive (BitLocker OFF):** Warn explicitly that `Just remove my files` leaves recoverable data. On HDDs, use `Fully clean the drive` or `diskpart clean all` run from WinPE/Windows Recovery USB media or a separate host PC (cannot wipe the currently booted OS drive). On SSDs/NVMe drives, prefer vendor Secure Erase, NVMe Sanitize, or ATA Secure Erase (or full-disk encrypt first, then discard keys and clean-reinstall) because SSD wear leveling prevents single-pass overwrites from reaching remapped blocks.
  - `REPAIR / SERVICE CENTER`: Remove internal SSD/HDD if warranty terms permit and service permits, OR run full wipe after Phase 1 backup; never hand over your personal Microsoft/admin password (create a temporary local standard account only if diagnostics strictly require login and remove afterward).
- **macOS:**
  - **Apple Silicon (M-series) or T2-chip Intel Mac:** Use `Erase All Content and Settings` (hardware crypto-erase of volume keys plus clean deactivation).
  - **Pre-T2 Intel Mac:** Ensure FileVault is enabled first (if unencrypted, encrypt before erasing to avoid remnant blocks), boot into macOS Recovery, erase the entire physical disk (not only the `Data` volume), and reinstall macOS.
  - `REPAIR / SERVICE CENTER`: Full erase after Phase 1 backup whenever logic board/storage replacement is plausible; never share Apple Account credentials.
- **Home Routers:**
  - **Dispel the 30-30-30 myth:** The old "hold 30s on, unplug 30s, hold 30s powering on" ritual comes from legacy third-party firmware and does not securely erase modern flash memory or guarantee reset across vendors. Follow the vendor's actual hardware pinhole/reset button procedure (commonly holding 10 to 15 seconds while powered on until status LEDs blink) and confirm default SSID and admin login IP return.
  - Verify custom configs (SSH keys, WireGuard/OpenVPN profiles, DDNS tokens, port forwards, MAC filters, guest SSIDs) are completely absent after reboot.
  - Permanently delete exported `.bin`, `.cfg`, or `.xml` router backup files from laptops, Downloads folders, USB sticks, and cloud sync folders once replacement settings are recorded offline.
  - For ISP-owned leased routers, reset user settings, remove attached Ethernet/USB drives, and obtain the ISP return receipt.

**HARD STOP GATE 3:** Confirm device boots cleanly to initial setup (`Hello` / Welcome / OOBE), Repair Mode is active and personal apps are hidden, or router reverted to default factory state and backup `.bin` files were deleted. Do NOT proceed to Phase 4 until confirmed.

### Phase 4: Post-Handoff Cloud Session Revocation

Execute from your replacement trusted device:

1. Revoke `DEV-1` from signed-in device lists on Google, Apple Account, Microsoft, GitHub, Meta (Facebook, Instagram, WhatsApp linked devices), password manager, and primary email.
2. Revoke OAuth app grants, SSH keys, and device-bound passkeys tied solely to `DEV-1`.
3. Deregister `DEV-1` from banking/fintech trusted devices if not already removed in Phase 1.
4. **Home Routers:** Rotate Wi-Fi passphrase (WPA2/WPA3), admin password, ISP PPPoE password (if previously stored or exposed), DDNS tokens, and VPN keys when decommissioning or returning a router.

**HARD STOP GATE 4:** Confirm zero active sessions or keys remain bound to `DEV-1` across Tier-1 accounts. Do NOT skip Phase 5.

### Phase 5: Handoff Receipt

1. Archive the timestamped condition photos captured prior to Phase 3 wipe (all angles plus serial/status screen) alongside a post-wipe Hello/Welcome/OOBE screen proof photo. Do NOT post photos publicly without running `screenshot-dox-auditor`.
2. Complete the Handoff Receipt template below, keeping full IMEI/serial values in your offline owner record and using `[MASKED]` in any shared chat or digital draft.

**HARD STOP GATE 5:** Confirm receipt is signed/archived offline and contains zero passwords, PINs, or recovery codes.

### Edge Cases

- **Broken screen / dead motherboard:** Skip UI-only unlinks, rely on Phase 4 remote session revocation immediately, remove `SIM-1`/microSD/SSD physically if accessible, confirm whether service center requires remote Apple/Google removal after proof of purchase, and document serial/IMEI offline.
- **Employer-managed / MDM / ABM device:** Stop before wiping or unlinking; notify IT/admin because corporate activation locks re-enroll on setup wizard regardless of local erase.
- **Dual-boot Windows + Linux PC:** Erase both OS partitions and clear EFI boot entries and secondary drives; inspect TPM keys separately.
- **ISP refuses router PPPoE reset:** Confirm physical handover receipt with ISP, change personal Wi-Fi SSID/password on replacement router so no reused password carries over, and disable remote management on the replacement unit.

## Structured Output Format

Deliver the plan strictly in the five sections below.

### 1. Handoff Profile & Risk Summary

- **Mode:** `<SELL / TRADE-IN | REPAIR / SERVICE CENTER | GIFT / REASSIGN>`
- **Platform & Variant:** `<Platform + hardware/encryption variant>`
- **Overall Risk:** `<LOW | MEDIUM | HIGH | CRITICAL>`
- **Primary Blocker:** `<None or highest-severity gap>`

### 2. Mode x Phase Applicability Summary

Include a compact summary row tailored to the user's selected mode and platform showing Phase 1 through Phase 5 actions and whether Repair Mode or full wipe applies.

### 3. Findings & Pre-Handoff Gaps Table

| ID | Failure Code | Severity | Phase | Item / Platform Risk | Required Action |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `H-01` | `<CODE>` | `<LOW \| MEDIUM \| HIGH \| CRITICAL>` | `Phase <1-5>` | `<Specific gap>` | `<Concrete mitigation>` |

### 4. 5-Phase Execution & Hard-Stop Checklist

Provide a tailored checklist grouped under `Phase 1` through `Phase 5` with `- [ ]` checkboxes and an explicit `STOP - DO NOT PROCEED UNTIL:` line at the end of every phase.

### 5. Copy-Pasteable Handoff Receipt Template

```text
DEVICE HANDOFF RECEIPT
Mode: [ SELL / TRADE-IN | REPAIR / SERVICE CENTER | GIFT / REASSIGN ]
Date / Time / Location: <YYYY-MM-DD HH:MM> / <CITY_OR_SHOP>

Device Type / Model: <MAKE_AND_MODEL>
Serial / IMEI (masked copy; full value stored in offline owner log): SN-[MASKED] / IMEI-[MASKED]
Storage / Removable Media Check: [ ] SIM removed  [ ] eSIM handled  [ ] microSD/USB removed

Pre-Handoff Condition Checklist:
[ ] Power on / screen intact     [ ] Chassis / ports inspected
[ ] Pre-handoff photos archived  [ ] Lock status verified (Unlinked / Repair Mode)
Condition Notes: <SCUFFS_OR_FAULT_DESCRIPTION>

Accessory Count:
- Charger / Brick: <N>    - Cable(s): <N>    - Case / Box / Other: <N>

Terms / Scope (keep one):
- SELL / GIFT: Permanent transfer as inspected; zero owner accounts or credentials included.
- REPAIR: Authorized scope is <FAULT_FIX_ONLY>. Contact owner before any wipe, board swap, or extra part replacement.

Owner Name / Signature: ______________________   Date: __________
Recipient / Tech Name / Signature: ___________   Date: __________
(Do NOT write passwords, PINs, PUKs, recovery codes, or PPPoE secrets on this form.)
```

## Critical Gotchas

- **Android hardware-button reset triggers FRP lockout:** Resetting an Android phone from recovery mode (Power + Volume keys) without removing the Google account in Settings first activates Factory Reset Protection and locks the buyer or recipient out until the previous owner's Google credentials are entered.
- **iCloud web removal trap after handoff:** Confusing `Remove from Account` / queued `Erase This Device` with `icloud.com/find -> Remove This Device` causes Activation Lock surprises. `Remove from Account` leaves Activation Lock active, and `Erase This Device` remains queued while offline; `icloud.com/find -> Remove This Device` clears Activation Lock immediately even offline (dropping from Find My after 30 days). Still prefer signing out directly on the device before transfer.
- **Permanent eSIM deletion:** Deleting an eSIM destroys the cellular profile immediately. Never delete an eSIM before verifying the replacement SIM/eSIM is live and receiving banking/carrier SMS OTPs.
- **Forgotten removable media and dongles:** microSD cards, Nano-SIMs inside trays, SD adapters, and tiny USB mouse/keyboard receivers regularly leave the owner's custody inside laptops, cameras, and phones.
- **Windows quick reset on unencrypted drives:** Selecting `Just remove my files` on an unencrypted HDD or SSD leaves user files recoverable via standard carving tools. Even overwriting once misses remapped flash blocks on SSDs; rely on hardware crypto-erase, NVMe Sanitize, or ATA Secure Erase.
- **Plaintext router `.bin` backup leaks:** Exported router configuration files (`.bin`, `.cfg`, `.xml`) commonly store PPPoE, Wi-Fi, DDNS, and VPN credentials in plaintext or trivial encoding. Never post them publicly or leave them sitting in synced cloud folders.
- **Router 30-30-30 myth and ISP VLAN drops:** The 30-30-30 ritual does not securely wipe modern router flash, and resetting a gateway without recording ISP PPPoE credentials and VLAN tagging IDs cuts off internet access until ISP support re-provisions the line.
- **Service center Find My vs wipe paradox:** Authorized Apple and Samsung repair centers often require Find My off for motherboard or whole-unit repairs, yet those same repairs frequently wipe storage completely. Always pass Phase 1 backup verification before toggling Find My off or handing over the unit.
- **Messaging backup verification trap:** Wiping the old phone before verifying WhatsApp end-to-end encrypted backup restore or completing Signal transfer permanently destroys message history.
- **macOS Intel vs Apple Silicon/T2 mismatch:** Erasing only the `Data` volume on a pre-T2 Intel Mac leaves partitions or recovery metadata behind, while skipping `Erase All Content and Settings` on Apple Silicon/T2 Macs risks leaving Activation Lock bound.
- **Corporate MDM/ABM persistence:** Wiping a company-issued phone or laptop does not remove Apple Business Manager or Windows Autopilot enrollment; the setup wizard immediately re-locks the device back to the employer upon Wi-Fi connection.
