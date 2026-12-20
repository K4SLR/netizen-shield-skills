---
name: rma-handoff-enforcer
description: "Pre-handoff warranty claim evidence builder, CID rejection evaluator, and escalation dossier generator for consumer electronics and PC hardware (phones, laptops, GPUs, monitors, motherboards, peripherals). Use when preparing hardware for RMA, courier shipment, or service-center drop-off, or contesting disputed warranty rejections. Do NOT use for post-incident doxxing response, browser extension source reversing, digital estate planning, unauthorized legal representation, or offensive requests."
---

# RMA Handoff Enforcer

Builds tamper-resistant pre-handoff evidence packs, evaluates disputed warranty rejections against deterministic counter-evidence criteria, and drafts neutral escalation dossiers for consumer electronics and PC hardware.

## Language & Interaction Rule

- Respond in the user's language (English or Indonesian). Match the language of the user's latest substantive message.
- Preserve canonical severity tags (`LOW`, `MEDIUM`, `HIGH`, `CRITICAL`), rule/artifact codes (`EVD-*`, `REJ-*`), readiness verdicts (`READY`, `INCOMPLETE`, `HIGH-CID-RISK`), and standard hardware/RMA terms (`RMA`, `CID`, `DOA`, `S/N`, `IMEI`, `PCB`, `PCIe`, `VRAM`, `VRM`, `ESD`, `VESA`, `LCI`, `HDMI`, `DP`, `USB-C`, `NVMe`, `M.2`) verbatim.
- When replying in Indonesian, translate explanatory prose, table headers, and escalation letter body text naturally while retaining canonical codes and exact statutory disclaimers.

## When to Use

- Before handing over a phone, laptop, GPU, monitor, motherboard, or peripheral (mouse, keyboard, headset, controller, dock, PSU-external adapter) to a courier, retail counter, or authorized service center for warranty repair, RMA replacement, or inspection.
- After receiving a warranty refusal citing physical damage, Customer Induced Damage (`CID`), void-seal stickers, missing retail box, third-party RAM/SSD upgrade, unverified moisture/corrosion, or unrelated cosmetic wear.
- When caught in a repeat-failure repair loop, repeated "no fault found" bounce-backs, or parts-backorder delays past a reasonable repair window.
- When preparing a structured factual dossier for a brand principal, national distributor, or consumer dispute body (for example, Badan Penyelesaian Sengketa Konsumen / BPSK in Indonesia, or the equivalent local consumer protection agency elsewhere).

## Non-Goals / Boundaries

- **Post-incident doxxing response**: Do not provide personal crisis containment, takedown campaigns, or harassment response workflows.
- **Browser extension source reversing**: Do not inspect, deobfuscate, or reverse-engineer browser extension packages or scripts.
- **Digital estate planning**: Do not advise on inheritance, wills, executor handoffs, or posthumous account access.
- **Unauthorized legal representation**: Do not act as a licensed attorney, issue binding legal opinions, draft court pleadings, or fabricate statutory section numbers, case law, regulatory URLs, or guaranteed payout outcomes.
- **Offensive or fraudulent requests**: Refuse requests to fabricate fault videos, alter serial labels, forge purchase invoices, conceal actual user-caused damage, or induce hidden hardware defects to trigger warranty replacement.
- **Device wiping execution**: For step-by-step data backup, anti-theft unlink, and factory wipe procedures on phones or laptops prior to service drop-off, defer to `device-handoff-wipe` and enforce its pre-wipe backup sequence before clearing local storage.

## Zero-Secret & Safety Rules

- **Strict secret ban**: Never ask for, accept, or store raw passwords, device PINs, screen-lock patterns, OTPs/2FA codes, crypto seed phrases, private keys, full payment card numbers, session tokens/cookies, or full recovery codes.
- **Service-center lock rule**: Never tell the user to write a device passcode or account password on a paper ticket or public chat. Prefer approved repair/maintenance mode, temporary wipe after backup, or explicit in-person verification.
- **Public-share PII masking**: Warn the user before posting photos, receipts, tracking screenshots, or escalation drafts publicly to mask personal ID numbers (KTP/NIK, passport, SSN), full home address, phone number, email address, tax ID, payment card digits, and full serial/IMEI/MAC strings. Use explicit placeholders such as `[MASKED]`, `[REDACTED]`, `DEV-1`, or `SN-LAST4-<VALUE>`.
- **Private dossier vs public share distinction**: Full serial/IMEI and invoice numbers belong only in direct private filings with the vendor, authorized distributor, or official dispute body, never in public forum posts or social threads.
- **Secret-leak abort rule**: If the user accidentally pastes a password, PIN, OTP, recovery code, card number, session token, or unredacted national ID, stop immediately, do not repeat the value, instruct the user to rotate the credential or delete the exposed message, and wait for a redacted replacement before continuing.

## Deterministic Audit Framework

### 1. Pre-Handoff Evidence Pack Taxonomy (`EVD-*`)

Every artifact below targets a specific false-rejection vector. Record originals at full resolution and keep untouched master copies outside the device being serviced.

| Code | Artifact | Mandatory Capture Standard | Missing Risk |
| :--- | :--- | :--- | :--- |
| `EVD-SN-MACRO` | Serial / IMEI / part-number macro photo | Crisp raking-light shot showing full printed sticker and chassis laser/etched ID (no glare, no crop cutting digits). | `CRITICAL` |
| `EVD-6FACE-PHOTO` | All 6 faces and corners photo set | Top, bottom, left, right, front, back, plus diagonal corner shots under diffused bright light against a plain neutral surface. | `HIGH` |
| `EVD-CLASS-MACRO` | Device-class inspection macro shots | Targeted close-ups defined in the Device-Class Inspection Table below (pins, fingers, screws, ports, LCI, display grid). | `CRITICAL` |
| `EVD-FAULT-CLIP` | Fault reproduction uncut video | Single continuous clip showing current date/time anchor (separate screen or paper note), serial label, power-on, and fault occurring live. No cuts or splices. | `HIGH` |
| `EVD-PACK-ESD` | ESD containment and cushioning clip | Continuous clip showing unit entering anti-static/ESD shielding bag (when bare PCB/component), rigid inner padding, outer double-wall box, zero rattle shake test, and tape seal. | `HIGH` |
| `EVD-SEAL-HANDOFF` | Courier pickup or counter handoff proof | Sealed box with visible tracking/waybill label and weight on scale (shipping) OR photo of signed Service Condition Report listing accessories and cosmetic state (walk-in). | `CRITICAL` |
| `EVD-DOC-PROOF` | Purchase and warranty proof bundle | Invoice/receipt PDF, order confirmation, prior ticket numbers, and distributor warranty card saved to external storage/cloud before wipe. | `HIGH` |
| `EVD-DISPLAY-GRID` | Panel uniformity / pixel test set | Fixed-exposure photos on solid white, black, red, green, and blue screens in dim ambient light (applicable to monitors, laptops, phones). | `MEDIUM` |

### 2. Device-Class Inspection Table

Capture every macro shot required for the target hardware class before sealing the box or releasing the item at the service counter.

| Device Class | Required Macro Inspection Points | Lighting / Framing Rule | Primary CID Trap Blocked |
| :--- | :--- | :--- | :--- |
| Motherboard | CPU socket pins (4 angled sweeps), plastic socket protective cover seated after photo, PCB front and rear around standoff holes, VRM heatsinks, PCIe/RAM latches, rear I/O ports, M.2 screw standoffs. | Low-angle raking light across pins; shoot straight down on standoff rings. | Bent socket pins, screwdriver slip marks, chipped rear solder traces. |
| GPU | PCIe gold fingers and retention notch (both sides), rear backplate and VRAM-side screw heads, heatsink fins and heatpipes, PCB corners near PCIe slot, power connector pins (8-pin or 12V-2x6), I/O bracket straightness and DisplayPort/HDMI ports. | Bright diffused light; perpendicular macro of power connector plastic housing for melt/discoloration check. | Torn screw head marks, cracked PCB corner, alleged unauthorized repaste, melted connector blame. |
| Monitor | Panel surface under angled light (scratches/pressure spots), all 4 bezel seams, rear VESA mount threads, stand lock/hinge mechanism, power/HDMI/DP/USB ports, solid-color uniformity and dead-pixel grid. | Turn off overhead glare for panel grid; angled lamp sweep for hairline scratches. | Pressure-crack blame, stripped VESA thread refusal, post-transit bezel separation. |
| Phone | SIM tray removed to photograph Liquid Contact Indicator (`LCI`) if visible, USB-C/Lightning port interior pins, all 4 frame corners, camera lens rings, screen glass reflections, back glass, flat-edge side profile for battery swelling. | Macro focus with torch angled slightly off-axis so port pins and LCI color remain readable. | False moisture/liquid damage claim, bent frame allegation, lint/pin-damage blame. |
| Laptop | Display hinges through full open/close sweep in video, screen glass and bezel, keyboard caps and trackpad surface, bottom cover screw heads and chassis seams, side I/O and charging ports, flat bottom check for swelling. | Capture screw heads straight-on at high focus; record hinge audio/flex during video sweep. | Stripped screw claim, cracked hinge misclassified as drop impact, panel flex blame. |
| Peripherals | Cable strain-relief boots at both ends, USB/TRRS/power plug pins, switch/keycap/scroll-wheel macro, wireless receiver/dongle and storage cavity, outer housing seams, underside skates/feet. | Plain matte backdrop; inspect coiled or braided cables stretched lightly straight. | Cable-yank CID claim, missing dongle dispute, worn skate misattribution. |

### 3. Illegitimate Warranty Rejection Evaluation (`REJ-*`)

Evaluate only written rejection statements or official service reports. Never classify legitimate verified impact damage, missing serial labels with tampering, or admitted liquid spills as illegitimate.

| Code | Rejection Excuse Pattern | Deterministic Classification | Default Severity | Counter-Evidence Required | Jurisdiction / Legal Caution |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `REJ-VOID-SEAL` | Denial solely because a "void if removed" or warranty-seal sticker is broken or punctured, with no technical defect link. | `DISPUTABLE-OVERREACH` | `HIGH` | Macro photos proving intact underlying PCB/components, invoice, fault clip unrelated to seal area, written refusal quoting the seal as sole reason. | Anti-tying rules vary by country (for example, the US Magnuson-Moss warranty framework restricts tying warranty to unbroken stickers/branded parts; EU and other national consumer laws apply different statutory rules). Do not fabricate section numbers; verify current local statute text before formal citation. |
| `REJ-MISSING-BOX` | Denial for missing retail cardboard box, promotional sleeve, manual, or unrelated cosmetic accessory. | `DISPUTABLE-OVERREACH` | `MEDIUM` | Proof of purchase, matching chassis `S/N` macro, inventory photo of core unit sent, written denial demanding retail packaging. | Unless the vendor's published return-for-refund policy explicitly governs a short commercial return window (not statutory defect warranty), core hardware defects generally hinge on proof of purchase and valid serial. Verify local consumer-law text and published warranty terms. |
| `REJ-THIRD-PARTY-UPGRADE` | Denial citing third-party RAM, SSD, thermal paste, or prior non-brand routine maintenance without proving a causal link to the fault. | `DISPUTABLE-CAUSALITY-GAP` | `HIGH` | Photos showing upgrade removed cleanly or undamaged nearby slots, fault isolated to unrelated subsystem (for example, Wi-Fi card, display hinge, GPU fan bearing), demand for written technical root-cause report. | Many jurisdictions reject blanket voiding without evidence the third-party part or service caused the reported failure. Require the service center to produce a written fault-causation finding, not a policy slogan. Verify current local statute text. |
| `REJ-REPAIR-LOOP` | Repeated identical failure after prior service return, consecutive "no fault found" bounce-backs, or parts backorder exceeding a reasonable/statutory repair window. | `ESCALATE-FAILURE-OF-REMEDY` | `CRITICAL` | Complete chronological log of all ticket IDs, intake/return dates, uncut fault clips after each return, written delay notices showing total days out of service. | Remedy thresholds (number of attempts, days elapsed, replacement vs refund entitlement) differ sharply by jurisdiction and commercial policy. Verify exact local statutory timeframe before demanding a specific legal remedy. |
| `REJ-UNVERIFIED-CID` | Denial citing unverified moisture/corrosion, internal micro-scratch, or unrelated outer scuff with no timestamped macro proof linking it to the defect. | `DISPUTABLE-UNSUBSTANTIATED-CID` | `CRITICAL` | Side-by-side comparison of pre-handoff `EVD-6FACE-PHOTO` / `EVD-CLASS-MACRO` / `EVD-PACK-ESD` against service-center intake photos; formal demand for high-resolution timestamped inspection photo showing the cited damage and matching serial in the same frame. | Always check whether the alleged mark appears on the unit matching your exact `S/N`. Request raw uncropped inspection images with visible date metadata if disputed. |

### 4. Severity & Handoff Readiness Rubric

Assign the highest severity triggered across all missing evidence items and active rejection codes (highest rule wins; never average downward).

| Level | Deterministic Trigger | Meaning |
| :--- | :--- | :--- |
| `CRITICAL` | Missing `EVD-SN-MACRO`, missing `EVD-CLASS-MACRO`, or missing `EVD-SEAL-HANDOFF` before dispatch; OR active `REJ-REPAIR-LOOP` / `REJ-UNVERIFIED-CID`. | High probability of irreversible warranty loss or unprovable transit damage. Block dispatch until fixed, or escalate formally immediately. |
| `HIGH` | Missing `EVD-6FACE-PHOTO`, `EVD-FAULT-CLIP`, `EVD-PACK-ESD`, or `EVD-DOC-PROOF`; OR active `REJ-VOID-SEAL` / `REJ-THIRD-PARTY-UPGRADE`. | Major evidentiary gap or policy-overreach denial requiring immediate capture or written technical rebuttal. |
| `MEDIUM` | Missing `EVD-DISPLAY-GRID` (on screen devices), missing honest pre-existing wear note, or active `REJ-MISSING-BOX`. | Moderate dispute friction; resolve before closing handoff or contesting refusal. |
| `LOW` | Complete evidence pack archived externally, written ticket obtained, zero active rejections, only minor convenience items missing (for example, secondary copy of outer shipping invoice sleeve). | Minimal dispute exposure. Proceed with tracking and follow-up dates. |

Readiness Gate mapping:
- `READY`: Zero `CRITICAL` and zero `HIGH` gaps before handoff.
- `INCOMPLETE`: One or more `HIGH` gaps, zero `CRITICAL` gaps.
- `HIGH-CID-RISK`: One or more `CRITICAL` gaps (stop shipment or counter drop-off until resolved).

## Step-by-Step Execution Protocol

1. **Step 1 — Secret-Leak & PII Abort Gate**: Inspect user input immediately for passwords, PINs, OTPs, recovery codes, card numbers, session tokens, or unredacted national ID numbers. If present, halt analysis, do not echo the raw value, direct rotation/deletion, and resume only with redacted data (`[MASKED]`).
2. **Step 2 — Intake Gate**: Determine operating mode (`PRE-HANDOFF` or `REJECTION-DISPUTE`) and confirm minimum required fields: device class (one of the 6 classes), brand/model alias, country/jurisdiction (for dispute-body naming only, never to fabricate statutes), channel (courier shipping vs walk-in counter), symptom summary, purchase/warranty status, and exact written refusal text (if in dispute mode). If core facts are missing, ask one concise batch of questions; do not invent missing dates or ticket IDs.
3. **Step 3 — Pre-Handoff Evidence Pack Audit**: Score all 8 `EVD-*` items and every device-class macro point for the specified hardware. Mark each item `COMPLETE`, `MISSING`, or `N/A` (for example, `EVD-DISPLAY-GRID` is `N/A` on a motherboard). Compute Readiness Gate (`READY` / `INCOMPLETE` / `HIGH-CID-RISK`).
4. **Step 4 — Backup & Storage Hygiene Check**: For phones, laptops, or devices containing user storage, explicitly direct the user to back up purchase receipts, warranty cards, order emails, and all pre-handoff media externally FIRST, then follow `device-handoff-wipe` (including anti-theft lock policies for service centers) before surrendering the unit.
5. **Step 5 — Written Refusal Audit (if `REJECTION-DISPUTE`)**: Map each sentence of the vendor's written rejection to `REJ-*` codes. Separate unsupported policy slogans from verifiable physical defects. If evidence shows real user-caused damage matching the fault path, state that candidly and do not generate a bad-faith contestation letter.
6. **Step 6 — Escalation Dossier Generation**: Produce a neutral, chronological Escalation Dossier template addressed sequentially to (a) Brand Principal / Authorized Distributor escalation desk and (b) relevant consumer protection body (for example, BPSK in Indonesia, or the user's local consumer dispute agency). Include a strict statutory verification prompt instructing the user to confirm current local law text and filing deadlines before submission.
7. **Step 7 — Edge-Case Branching**:
   - *Motherboard without plastic CPU socket cover*: Flag `CRITICAL` immediately; instruct obtaining a replacement plastic socket cover before shipping, or walk-in counter drop-off with written socket-pin condition sign-off.
   - *Grey-market / parallel import*: Note brand principal regional warranty may be void by valid territory rules; shift escalation focus to seller contractual invoice warranty.
   - *Marketplace third-party seller vs authorized distributor*: Record exact seller entity from invoice alongside distributor sticker; escalate both in parallel with order ID masked in public copies.
   - *Pre-existing unrelated wear (dent on corner, hairline scuff)*: Explicitly record and photograph it transparently in `EVD-6FACE-PHOTO` and the counter Condition Report so it cannot later be claimed as newly hidden impact damage.
   - *Dead-on-Arrival (`DOA`) vs mid-term failure*: Highlight exact elapsed hours/days from courier delivery proof, as short DOA windows often require rapid written notice.
   - *Missing paper invoice*: Advise substituting bank/marketplace order record, tax receipt, or serial-based distributor warranty registration record while redacting card/bank numbers.
   - *Courier refuses open-box inspection*: Film packing, sealing, weight scale, and courier pickup scan uncut; keep the package sealed on camera until courier assumes custody and ensure full-value declared insurance is printed on the waybill.

## Structured Output Format

Always present outputs using these exact Markdown sections and tables (omitting `Table 3` only when mode is `PRE-HANDOFF` with zero rejection claims).

### Readiness & Audit Summary

| Field | Value |
| :--- | :--- |
| Mode | `PRE-HANDOFF` or `REJECTION-DISPUTE` |
| Device Class / Alias | `<DEVICE-CLASS>` / `DEV-1` |
| Channel | Courier / Walk-In Counter |
| Jurisdiction Note | `<COUNTRY>` (verify local statute text) |
| Highest Severity | `LOW` / `MEDIUM` / `HIGH` / `CRITICAL` |
| Handoff Gate | `READY` / `INCOMPLETE` / `HIGH-CID-RISK` |

### Table 1: Pre-Handoff Evidence Pack Checklist

| Code | Artifact | Capture Requirement | Status | Severity if Missing | Failure Prevented |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `EVD-SN-MACRO` | Serial / IMEI macro | Uncropped raking-light shot showing full printed and etched ID | `COMPLETE` / `MISSING` | `CRITICAL` | Unit swap or "unreadable serial" denial |
| `EVD-6FACE-PHOTO` | 6-face and corner photos | All faces and corners under diffused bright light | `COMPLETE` / `MISSING` | `HIGH` | Post-intake dent/crack attribution |
| `EVD-CLASS-MACRO` | Class-specific macros | Device-class points from Table 2 | `COMPLETE` / `MISSING` | `CRITICAL` | Bent-pin, screw-mark, LCI, or port-damage claim |
| `EVD-FAULT-CLIP` | Fault reproduction clip | Uncut continuous clip with date anchor, serial, and live fault | `COMPLETE` / `MISSING` | `HIGH` | "No fault found" bounce-back |
| `EVD-PACK-ESD` | ESD and cushioning clip | Uncut clip of ESD bag, inner/outer padding, shake test, tape seal | `COMPLETE` / `MISSING` | `HIGH` | "Inadequate packing" transit denial |
| `EVD-SEAL-HANDOFF` | Courier/counter proof | Waybill + scale photo OR signed Condition Report | `COMPLETE` / `MISSING` | `CRITICAL` | Missing item or altered intake condition |
| `EVD-DOC-PROOF` | Purchase/warranty archive | Invoice, order confirmation, prior tickets stored externally | `COMPLETE` / `MISSING` | `HIGH` | Missing proof after reset or dispute delay |
| `EVD-DISPLAY-GRID` | Panel uniformity grid | Solid W/B/R/G/B fixed-exposure shots (screen devices only) | `COMPLETE` / `MISSING` / `N/A` | `MEDIUM` | Disputed dead-pixel or backlight-bleed claim |

### Table 2: Device-Class Inspection Macro Shots

Include only the row(s) matching the user's device class (or all 6 rows when generating a general reference pack), listing each macro point as a checkable item (`[ ]`).

### Table 3: Rejection Evaluation Matrix (Dispute Mode)

| Refusal Claim (Verbatim Summary) | Code | Classification | Severity | Required Counter-Evidence | Caveat |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `<SHORT-QUOTE-FROM-WRITTEN-REPORT>` | `REJ-*` | `<CLASSIFICATION>` | `LOW` / `MEDIUM` / `HIGH` / `CRITICAL` | `<SPECIFIC-EVIDENCE-ITEMS>` | Verify current local statute text before citing formally |

### Copy-Pasteable Escalation Dossier Template

```text
SUBJECT: Formal Warranty Escalation - [BRAND / MODEL] - Ticket [TICKET-ID] - Serial [MASKED-IN-PUBLIC / FULL-IN-PRIVATE]

TO:
- Brand Principal / Authorized Distributor Customer Escalation Desk: [ENTITY-NAME]
- Copy (if unresolved by deadline): [LOCAL-CONSUMER-BODY, e.g., BPSK in Indonesia or equivalent regional agency]

1. CLAIMANT & DEVICE SUMMARY (Redact PII before any public post)
- Claimant Name / Contact: [MASKED]
- Product / Model: [MODEL]
- Serial / IMEI: [FULL-PRIVATE-ONLY-OR-LAST4]
- Purchase Date / Seller: [YYYY-MM-DD] / [SELLER-ENTITY]
- Invoice / Order Ref: [ORDER-REF]
- Warranty Coverage Statement: [TERM-FROM-INVOICE-OR-WARRANTY-CARD]

2. FACTUAL CHRONOLOGY
- [YYYY-MM-DD]: Purchased unit from [SELLER-ENTITY].
- [YYYY-MM-DD]: Fault observed: [OBJECTIVE-SYMPTOM-WITHOUT-SPECULATION].
- [YYYY-MM-DD]: Recorded continuous pre-handoff evidence pack (EVD-SN-MACRO through EVD-SEAL-HANDOFF).
- [YYYY-MM-DD]: Handed unit via [COURIER-OR-COUNTER]; Ticket/Waybill: [REF].
- [YYYY-MM-DD]: Received written response stating: "[VERBATIM-EXCERPT]".
- [YYYY-MM-DD]: Prior repair cycles (if repeat failure): [COUNT] cycles, total [DAYS] days out of service.

3. EVIDENCE INDEX
- [EVD-01] Serial/IMEI macro photo ([YYYY-MM-DD], untouched original)
- [EVD-02] Six-face/corner photos and device-class macro set ([YYYY-MM-DD])
- [EVD-03] Uncut fault reproduction video showing serial and timestamp ([DURATION])
- [EVD-04] ESD/packing video and waybill/scale photo OR signed Condition Report
- [EVD-05] Invoice/warranty card copy (payment card digits redacted)
- [EVD-06] Prior service tickets and written denial excerpt(s)

4. DISPUTED BASIS & TECHNICAL REQUEST
- The stated refusal ("<SUMMARY>") lacks timestamped macro evidence linking the condition to the reported fault [OR: relies on a void-seal/missing-box/upgrade claim without demonstrated technical causality / OR: follows repeated failed repairs].
- Please provide within [RESPONSE-WINDOW, e.g., 7 business days]:
  (a) High-resolution uncropped intake/inspection photos showing the matching serial number and cited area in the same frame; and
  (b) Written technical root-cause report explaining the causal link to the reported fault.

5. REQUESTED REMEDY (select one primary, one fallback)
- Primary: [Repair under warranty / Like-for-like replacement / Full refund]
- Fallback: [Replacement or refund if parts/repair remain unavailable beyond statutory/reasonable window]

6. STATUTORY VERIFICATION NOTICE (FOR CLAIMANT - REMOVE BEFORE SENDING)
- Before citing any national consumer-protection statute, warranty anti-tying law, or repair-day limit, verify the exact current statutory text and filing procedures with the local consumer agency or qualified legal counsel.
```

### Copy-Pasteable Counter Drop-Off / Courier Handover Checklist

```text
[ ] Core device matches invoice serial/IMEI (`EVD-SN-MACRO` captured)
[ ] All accessories listed individually by count and type (charger, cable, dongle, SIM tray, stylus, mount)
[ ] Existing minor wear accurately noted in writing (no blank "damaged" checkboxes accepted)
[ ] Non-essential personal media removed (microSD, physical SIM, aftermarket SSD/RAM if permitted by policy)
[ ] Receipts/serial photos backed up externally before storage wipe (`device-handoff-wipe` reviewed)
[ ] Walk-in: Signed Service Condition Report photo taken BEFORE leaving the counter
[ ] Courier: Uncut packing/ESD/shake-test clip recorded, waybill printed with FULL-VALUE declared insurance, weight verified
[ ] Original untouched media stored in read-only backup (never overwrite with compressed chat-app copies)
```

## Critical Gotchas

- **Shipping without full-value declared insurance**: Standard base courier liability frequently caps payout at a fraction of hardware value (or by parcel weight). Confirm printed declared value matches invoice value and retain the pickup scale photo before release.
- **Handing over a GPU without PCB corner and screw-head macros**: Backplate screw tool marks and hairline cracks near the PCIe retention latch are among the top blanket `CID` denial triggers. Capture straight-on, high-focus shots of every screw head and PCB corner beforehand.
- **Shipping a motherboard without the CPU socket plastic cover**: Even minor transit movement or ESD-bag snagging bends LGA pins. A missing socket cover practically guarantees an uncontestable `CID` rejection.
- **Accepting verbal counter assurances**: Statements like "we will note internally that the bezel is clean" carry zero evidentiary weight after intake. Require the clerk to write exact cosmetic state, included accessories, and serial/IMEI on the signed Ticket/Condition Report—or note "customer provided pre-handoff photo set."
- **Wiping storage before exporting receipt/warranty evidence**: Users frequently reset phones or laptops at the counter and lose invoice PDFs, order-confirmation emails, and pre-handoff photos trapped on the device. Back up evidence externally first, then follow `device-handoff-wipe`.
- **Re-sending master videos through chat apps before archiving**: Messaging platforms strip metadata and heavily compress macro frames, blurring bent pins, hairline cracks, and timestamp text. Archive untouched originals locally/cloud and submit lossless links or files when disputing.
- **Wrapping bare PCBs directly in ordinary bubble wrap or foam**: Standard plastic wrap and styrofoam accumulate static discharge. Place bare motherboards/GPUs inside an anti-static ESD shielding bag first, then surround with cushioning inside a double-wall box.
- **Spliced or cut fault reproduction videos**: Any jump cut between showing the serial label and reproducing the defect invites an allegation that two different units were filmed. Capture one continuous uncut take.
- **Leaving removable items unaccounted for**: SIM trays, microSD cards, USB wireless dongles, proprietary cable adapters, and aftermarket M.2 drives vanish frequently during swap-based RMAs. Remove non-essential items or document each one explicitly on the intake receipt.
- **Dark overhead lighting and screen glare**: Warm dim lighting hides corrosion absence and dead pixels while adding harsh flash glare. Use diffused daylight or angled raking light for physical surfaces and fixed exposure in a dim room for display uniformity tests.
- **Citing foreign statutes as binding local law**: Quoting US Magnuson-Moss terms directly to a distributor in Indonesia, Singapore, or the EU weakens credibility. Present objective technical evidence and written warranty breach first, and verify current local consumer-law wording (for example, through BPSK guidance or local official publications) before adding statutory references.
- **Ignoring the courier unboxing video on return**: False damage can occur on the return leg as well. Record a continuous uncut unboxing clip showing the sealed return box, waybill, serial number, and immediate power-on test whenever receiving a repaired or replacement unit.
