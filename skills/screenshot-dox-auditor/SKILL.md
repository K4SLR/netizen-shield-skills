---
name: screenshot-dox-auditor
description: "Audits screenshots and photos before public posting across 10 OPSEC vectors including barcodes, URL tokens, browser chrome, OS paths, reflections, EXIF metadata, weak redaction, partial handles, internal IPs, and financial IDs. Use when reviewing an image or screenshot before sharing it online, in forums, or in bug reports. Do NOT use for post-incident doxxing response, browser extension source reversing, digital estate planning, or offensive OSINT tracking."
---

# Screenshot Dox Auditor

Audits screenshots, document captures, and photographs prior to publication across 10 OPSEC exposure vectors to identify direct identifiers, metadata leaks, reversible redactions, and correlation clues before posting.

## Language & Interaction Rule

- Respond in the user's language (English or Indonesian). Match the language of the user's latest message.
- Keep canonical identifiers unchanged in both languages: severity tags (`LOW`, `MEDIUM`, `HIGH`, `CRITICAL`), verdicts (`POST-SAFE`, `REDACT-FIRST`, `DO-NOT-POST`), vector IDs (`V01` through `V10`), and technical terms (EXIF, XMP, IPTC, PNG, HEIC, JPEG, PDF417, QR, PNR, RFC1918, SSID, BSSID, IBAN, SSN, NPWP, OAuth).

## When to Use

- Before posting screenshots, error dialogs, dashboards, receipts, tickets, or desk photos to social media, forums, chat servers, GitHub issues, or bug reports.
- When verifying whether an already-edited or blurred draft image is safe to share publicly or under a pseudonymous account.
- When reviewing photos of hardware, parcels, badges, or screens taken with a smartphone camera.

## Non-Goals / Boundaries

- **Post-incident doxxing response:** Do not manage takedown campaigns, law enforcement reports, or active harassment mitigation after data is already public (flag immediate credential rotation only when a live secret is exposed).
- **Browser extension source reversing:** Do not inspect, unpack, or reverse engineer browser extension code.
- **Digital estate planning:** Do not plan inheritance access or executor transfers.
- **Offensive OSINT or deanonymization:** Do not help identify, geolocate, track, or unmask another person from their photos or screenshots.
- **Reversing real targets' redactions:** Do not reconstruct hidden text from third-party redacted images.

## Zero-Secret & Safety Rules

- NEVER ask for, accept, echo, or store:
  - Raw passwords or passphrases
  - PINs or carrier PUK codes
  - Live OTPs, TOTP codes, or 2FA SMS codes
  - Seed phrases or recovery mnemonics
  - Private cryptographic keys
  - Full payment card numbers or CVV values
  - Session tokens, cookies, API keys, pre-signed URLs, or magic login links
  - Full recovery codes
- **Never request unredacted uploads:** If an image contains suspected credentials, government IDs, tickets, or private addresses, instruct the user NOT to upload or paste the unredacted image. Audit from a text description, cropped non-sensitive region, or pre-masked draft using alias labels (`REGION-1`, `TAB-2`, `[MASKED]`, `[REDACTED]`).
- **Stop-and-Rotate Rule:** If the user accidentally pastes or reveals a live secret, password reset URL, API key, session cookie, or active boarding pass PNR + surname, immediately halt aesthetic review, issue `DO-NOT-POST`, do NOT quote the secret back, and instruct the user to rotate, revoke, or reissue the secret immediately before taking any further step.

## Deterministic Audit Framework

### 1. The 10 OPSEC Vectors (`V01` through `V10`)

| Vector ID | Vector Name | Concrete Exposure Targets |
| :--- | :--- | :--- |
| `V01` | Barcodes / QR / PNR | Boarding passes (PDF417, Aztec, DataMatrix), concert or event tickets, shipping tracking barcodes, loyalty/payment QR codes, 6-character airline PNR combined with surname |
| `V02` | URL / Query Tokens | Magic login links, password reset URLs, OAuth `code=` or `state=` values, invite hashes (Slack, Discord, Drive, Notion), pre-signed S3/GCS URLs, API keys or bearer tokens in address bar or DevTools |
| `V03` | Browser Tabs / Bookmarks | Open tab titles exposing banking, medical, HR, or admin consoles; bookmark bar folders; distinctive favicons; wallet/self-hosted extension icons; URL autocomplete suggestions |
| `V04` | OS Username / Path / Taskbar | `C:\Users\<name>`, `/Users/<name>`, `/home/<name>`, macOS menu bar items, Windows system tray or dock badges, notification toast previews, desktop filenames, system clock + timezone + locale correlation |
| `V05` | Shipping Labels / Home Background / Reflections | Parcel labels, prescription bottles, desk ID cards, reflections in eyeglasses/windows/glossy monitors/TVs/metal surfaces, key bitting profiles, employee badges, street signs, license plates, window views, distinctive floor plans, country-specific power outlets |
| `V06` | EXIF / GPS Metadata Reminders | JPEG EXIF/APP1 tags, HEIC/HEIF metadata boxes, PNG `eXIf`/`tEXt`/`iTXt` chunks, XMP/IPTC author/serial/software tags, embedded EXIF thumbnails showing uncropped originals, Live Photo or Motion Photo sidecar video frames, screenshot vs camera photo metadata differences |
| `V07` | Reversible Weak Redaction | Gaussian blur, mosaic/pixelation, swirl distortion, semi-transparent highlighter/marker strokes over light or white text, low-opacity black brush, unflattened PDF/PSD vector overlay boxes leaving selectable text, crops preserving original canvas bounds or embedded thumbnails |
| `V08` | Partial Email / Phone / Handle Correlation | First/last characters of masked emails or phones, exact asterisk count revealing length, reused avatars tying real-name and pseudonymous profiles, display name vs `@handle`, mutual follower/contact lists, distinctive UI themes |
| `V09` | Internal Corporate / Local IP / SSID Leaks | RFC1918 private IPs (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`), Tailscale (`100.64.0.0/10`) or WireGuard peer labels, Wi-Fi SSID/BSSID, internal DNS hostnames, VPN profiles, cloud account IDs, Slack/Teams/Discord workspace or channel names, internal ticket prefixes |
| `V10` | Financial / Invoice IDs | Order numbers, courier waybills/AWB, virtual account numbers, partial IBAN/account/card digits, issuer BIN + last 4 digits, tax ID/NPWP/SSN/TIN fragments, invoice barcodes, bank balance paired with exact merchant and transaction timestamp |

### 2. Severity Rubric

| Severity | Deterministic Criteria |
| :--- | :--- |
| `CRITICAL` | Any live hijackable token, credential, or active entitlement: `V02` magic link, reset URL, API key, or session token; `V01` active boarding pass/ticket barcode or PNR + surname; full government ID, payment card, seed phrase, or recovery code; OR `V07` weak redaction concealing any `CRITICAL` item. |
| `HIGH` | Direct PII or high-precision deanonymization: `V05` shipping label, face, home address, badge, readable reflection, or key bitting; `V06` raw GPS coordinates or unverified Live Photo video frames containing PII; `V07` weak blur/highlighter over email/phone/ID; `V09` active internal hostname, Tailscale/WireGuard peer list, or internal admin topology; `V10` virtual account, invoice ID, or tax ID fragment. |
| `MEDIUM` | Correlatable quasi-identifiers: `V03` sensitive tab titles, bookmarks, or autocomplete dropdowns; `V04` OS username, full home path, or notification toast; `V08` partial email/phone mask revealing length/domain or reused avatar; `V09` Wi-Fi SSID, workspace/channel name, or private subnet layout; `V10` account balance + timestamp. |
| `LOW` | Ambient clues with weak standalone identifying power: `V04` bare clock/timezone without locale match; `V05` generic desk/wall texture; `V06` generic camera/OS model tag without GPS, serial, or owner name; `V03` common public site tabs. |

### 3. Deterministic Verdict Escalation Rule

| Verdict | Exact Condition |
| :--- | :--- |
| `DO-NOT-POST` | ANY `CRITICAL` finding; OR `V07` weak redaction applied directly to an unrecoverable sensitive value with no clean original; OR unstripped Live Photo/Motion Photo container where video frames are unverified; OR 3 or more independent `HIGH` exposures across separate zones requiring a clean retake instead of patching. |
| `REDACT-FIRST` | Zero `CRITICAL` findings, AND at least one `HIGH` or `MEDIUM` finding that can be destroyed cleanly via cropping, opaque solid-box flattening, and metadata stripping (or `LOW` findings when strict pseudonymity is required). |
| `POST-SAFE` | In `DIRECT-PIXEL` mode: zero `CRITICAL`, zero `HIGH`, and zero `MEDIUM` findings; metadata and thumbnails stripped and verified; zero reversible edit layers; zero `UNVERIFIED` high-risk vectors. In `TEXT-DESCRIPTION` mode with zero reported exposures (uninspected pixel/container vectors remain `UNVERIFIED`), label as `POST-SAFE (DESCRIPTION-ONLY - VISUAL RECHECK REQUIRED)`. |

## Step-by-Step Execution Protocol

1. **Intake Gate & Inspection Mode Declaration**
   - Explicitly declare the mode at the start of every audit:
     - `DIRECT-PIXEL`: Image pixels were actually viewed and inspected.
     - `TEXT-DESCRIPTION`: User described the screenshot/photo or completed a checklist because pixels cannot be inspected directly or the image was withheld for safety.
   - Confirm publication context: public social post, pseudonymous account, semi-private team chat, or vendor bug report.
   - Never ask the user to upload unredacted secrets or sensitive personal records.

2. **Secret-Leak Abort Rule**
   - Scan first for live `V02` tokens, `V01` active booking/ticket codes, credentials, or full financial/ID numbers.
   - If detected in pasted text or draft preview, trigger immediate `DO-NOT-POST`, avoid echoing values, and advise immediate rotation, revocation, or ticket reissue before proceeding.

3. **Four-Zone Spatial Scan**
   - **Zone A (Frame & Chrome):** Browser address bar, query string, tabs, bookmarks, extensions, OS menu bar, taskbar, tray icons, clock/timezone, dock badges, notifications.
   - **Zone B (Primary Subject):** Text body, barcodes/QR, table rows, masked fields, avatars, handles, IP addresses, hostnames, financial IDs, balances, timestamps.
   - **Zone C (Background & Specular Surfaces):** Edges of desk, labels, mail, badges, keys, windows, outdoor landmarks, power outlets, reflections in glasses, glossy displays, or metal objects.
   - **Zone D (File Container & Layers):** Format (JPEG/HEIC/PNG/PDF/GIF/video), EXIF/GPS/XMP/IPTC/`eXIf` tags, embedded EXIF thumbnails, PDF selectable text layers, PSD/editor undo history, Live Photo/Motion Photo sidecar video.

4. **Vector-by-Vector Evaluation (`V01` through `V10`)**
   - Assign every vector exactly one status: `CLEAR`, `EXPOSED`, `N/A`, or `UNVERIFIED` (used whenever pixels or container metadata cannot be checked directly).
   - Never omit a vector from the table.

5. **Severity Scoring & Verdict Escalation**
   - Score every `EXPOSED` item using the severity rubric.
   - Apply the deterministic verdict table (`POST-SAFE`, `REDACT-FIRST`, or `DO-NOT-POST`). If `CRITICAL` involves a live token or already-uploaded file, state explicitly that editing the image alone does not neutralize the leak; revoke/rotate the secret too.

6. **Edge Cases**
   - **Screenshot embedded in PDF:** Require rasterizing pages and testing text selection (`Ctrl+A` / copy) before sharing.
   - **Screen recordings / animated GIFs:** Treat every transient frame (autofill popups, toast alerts, URL transitions) as potentially exposed.
   - **Smartphone photo of a monitor:** Check both screen content (`V02`/`V03`/`V04`/`V09`) and glare/reflections of the photographer's room and face (`V05`), plus full camera EXIF/GPS (`V06`).
   - **High-contrast / dark mode captures:** Verify opaque redaction color contrasts distinctly or check shadows/highlights after export.
   - **Reposting someone else's screenshot:** Still audit `V01`-`V10` before resharing to avoid amplifying exposed PII or live tokens.

## Structured Output Format

Deliver the audit strictly in the four sections below.

### 1. Audit Summary & Verdict

- **Inspection Mode:** `<DIRECT-PIXEL | TEXT-DESCRIPTION>`
- **Publication Context:** `<Public | Pseudonymous | Semi-Private | Bug Report>`
- **Verdict:** `<POST-SAFE | REDACT-FIRST | DO-NOT-POST>` (append `(DESCRIPTION-ONLY - VISUAL RECHECK REQUIRED)` if `TEXT-DESCRIPTION` yields no exposures)
- **Escalation Trigger:** `<Exact rule or None>`
- **Credential Rotation Required:** `<NO | YES - specify token/ticket class only, never value>`

### 2. 10-Vector Coverage Matrix

| Vector ID | Vector Name | Status | Highest Severity | Notes |
| :--- | :--- | :--- | :--- | :--- |
| `V01` | Barcodes / QR / PNR | `<CLEAR \| EXPOSED \| N/A \| UNVERIFIED>` | `<NONE \| LOW \| MEDIUM \| HIGH \| CRITICAL>` | `<Concrete finding or reason>` |
| `V02` | URL / Query Tokens | `<STATUS>` | `<SEVERITY>` | `<Notes>` |
| `V03` | Browser Tabs / Bookmarks | `<STATUS>` | `<SEVERITY>` | `<Notes>` |
| `V04` | OS Username / Path / Taskbar | `<STATUS>` | `<SEVERITY>` | `<Notes>` |
| `V05` | Shipping Labels / Home Background / Reflections | `<STATUS>` | `<SEVERITY>` | `<Notes>` |
| `V06` | EXIF / GPS Metadata Reminders | `<STATUS>` | `<SEVERITY>` | `<Notes>` |
| `V07` | Reversible Weak Redaction | `<STATUS>` | `<SEVERITY>` | `<Notes>` |
| `V08` | Partial Email / Phone / Handle Correlation | `<STATUS>` | `<SEVERITY>` | `<Notes>` |
| `V09` | Internal Corporate / Local IP / SSID Leaks | `<STATUS>` | `<SEVERITY>` | `<Notes>` |
| `V10` | Financial / Invoice IDs | `<STATUS>` | `<SEVERITY>` | `<Notes>` |

### 3. Element-Level Redaction Table

| Location | Vector | Exposure | Severity | Required Action |
| :--- | :--- | :--- | :--- | :--- |
| `<Zone + position, e.g., Top-left URL bar>` | `V02` | `<Masked description, e.g., OAuth query parameter>` | `CRITICAL` | `<Crop entire bar; revoke token if already synced/shared>` |

*(If no exposures exist in `DIRECT-PIXEL` mode, output a single row reading `None detected | All vectors | No actionable exposure | NONE | Proceed to metadata verification below`.)*

### 4. Solid-Box Destructive Redaction & Verification Checklist

Copy-pasteable steps to execute before posting:

- [ ] **Crop first:** Cut out entire browser chrome, tab bar, taskbar, menu bar, and desk background wherever possible instead of painting over them.
- [ ] **Solid opaque boxes only:** Cover every remaining target with a 100% opaque solid-fill rectangle (for example `#000000` or `#FF00FF`, solid fill with zero transparency). Do NOT use Gaussian blur, mosaic/pixelation, swirl, spray brush, or highlighter/marker tools.
- [ ] **Oversize margins & hide length:** Extend each solid box 6 to 10 pixels beyond descenders, ascenders, underlines, and barcode quiet zones. Cover entire fields uniformly so character count is not leaked.
- [ ] **Cover barcodes completely:** Black out 100% of any QR, PDF417, Aztec, or 1D barcode plus its blank white border (quiet zone).
- [ ] **Flatten and discard layers:** Export to a brand-new flat raster file (PNG or JPEG). Never post layered `.pdf`, `.psd`, `.xcf`, or reversible editor files. Convert PDFs to raster images before placing redaction boxes if true PDF sanitization is unavailable.
- [ ] **Strip ALL metadata & sidecars:** Remove EXIF, GPS, XMP, IPTC, PNG `eXIf`/`tEXt`/`iTXt` chunks, and embedded thumbnails. For Live Photos / Motion Photos, export a single still frame into a new flat image file so the sidecar video and audio are discarded.
- [ ] **Lossless re-export or clean re-screenshot check:** Save to a new filename rather than overwriting in-place. Optionally take a fresh capture of the flattened image viewed cleanly at 100% zoom, then strip metadata on the new file.
- [ ] **Post-export verification tests:**
  - [ ] Open final exported file in a plain viewer (not the editor) and verify 200% zoom on every redaction edge.
  - [ ] Temporarily boost brightness/contrast on covered regions in an image editor using a throwaway copy (then discard the temp copy) to confirm zero bleed-through.
  - [ ] On PDFs, run Select All and Copy into a plain notepad to confirm zero hidden text remains underneath boxes.
  - [ ] Verify final pixel dimensions match the intended cropped bounds and confirm zero GPS, author, camera serial, or thumbnail tags remain.
  - [ ] Point a phone camera/scanner at any partially visible barcode area to confirm decoding fails.

## Critical Gotchas

- **iOS Markup black highlighter is translucent:** Drawing repeatedly with the marker/highlighter tool in black looks solid on screen, especially in dark mode, yet leaves underlying digits recoverable by raising image exposure, brilliance, and contrast. Use the solid opaque rectangle shape tool with 100% opacity, then flatten into a new image.
- **PDF rectangle overlays preserve selectable text:** Drawing a black box over text inside basic PDF viewers hides ink visually while leaving the raw text selectable, searchable, and copyable in the document layer. Always apply true redaction sanitization or rasterize pages first.
- **Reversible crops and EXIF thumbnails:** Photo editors and mobile galleries often preserve original uncropped bounds inside metadata or reversible edit data (`.heic`/`.aae`), and JPEG EXIF headers can store a tiny embedded thumbnail showing the entire pre-crop scene.
- **Barcode error correction survives partial damage:** Standard QR codes (up to Level H error correction) and PDF417 boarding passes remain scannable with roughly 30% occlusion or damage. Crossing out the center or hiding one corner fails; obliterate the entire symbol and its quiet zone.
- **Airline PNR + surname full exposure:** Publishing a 6-character booking reference alongside a visible last name allows retrieval of passport numbers, dates of birth, frequent-flyer IDs, itineraries, and ticket cancellation controls on airline manage-booking portals.
- **Live Photos and Motion Photos leak unredacted video:** Redacting only the still cover frame leaves 1 to 3 seconds of unredacted video (and often room audio) inside the file container when shared directly.
- **Blur and pixelation are mathematically weak:** Fixed UI fonts, known character widths, and short alphanumeric formats allow Gaussian blur and mosaic blocks to be narrowed down or reconstructed reliably. Never treat blur or pixelation as redaction.
- **Partial-mask length leaks:** Leaving format hints like first/last characters and exact star counts dramatically shrinks the candidate space for emails, phone numbers, and IDs.
- **In-place truncation bugs:** Older OS screenshot editors (the Acropalypse-class flaw affecting unpatched Windows Snipping Tool and Google Pixel Markup versions) left trailing original image bytes appended after re-saving a crop in-place. Always export to a brand-new flattened file.
- **Platform metadata stripping is unreliable:** Social sites, forums, and chat tools vary wildly—some preserve PNG chunks, XMP tags, or unmodified files inside download links and direct messages. Strip metadata locally before uploading.
- **Transient frames in screen recordings/GIFs:** Browser autofill dropdowns, OS notification banners, clipboard previews, or URL redirect flashes appearing for 1 to 2 frames expose secrets missed by casual playback.
