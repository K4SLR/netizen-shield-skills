# netizen-shield-skills

Pure-Markdown defensive security, privacy, and hardware-handoff audit skills for consumer accounts, screenshots, devices, RMA claims, and OAuth/mobile permissions.

Every skill responds in the user's language (English or Indonesian) while preserving canonical severity tags (`LOW`, `MEDIUM`, `HIGH`, `CRITICAL`), rule codes, OAuth/OS scope names, and hardware/protocol terminology verbatim.

## Install

Install all skills in one command:

```sh
npx skills add K4SLR/netizen-shield-skills
```

Install an individual skill:

```sh
npx skills add K4SLR/netizen-shield-skills --skill 2fa-deadlock-auditor
npx skills add K4SLR/netizen-shield-skills --skill screenshot-dox-auditor
npx skills add K4SLR/netizen-shield-skills --skill device-handoff-wipe
npx skills add K4SLR/netizen-shield-skills --skill rma-handoff-enforcer
npx skills add K4SLR/netizen-shield-skills --skill oauth-consent-auditor
```

## Skills

| Skill | Problem Solved | Key Output | Zero-Secret Guarantee |
| :--- | :--- | :--- | :--- |
| `2fa-deadlock-auditor` | Circular recovery lockouts, single-device SPOFs, SMS-only recovery, and missing offline break-glass paths. | Account Recovery Dependency Graph (ASCII), fault codes (`CIRCULAR_LOCKOUT`, `SINGLE_DEVICE_SPOF`, `SMS_ONLY_RECOVERY`, `NO_OFFLINE_BREAKGLASS`), safe remediation order, and offline break-glass checklist. | Refuses raw passwords, OTPs, recovery codes, seed phrases, and private keys; uses aliases such as `ACCT-1` and `[MASKED]`. |
| `screenshot-dox-auditor` | Accidental OPSEC, token, metadata, barcode, and weak-redaction leaks in screenshots or photos before public posting. | `POST-SAFE` / `REDACT-FIRST` / `DO-NOT-POST` verdict, 10-vector element-level redaction table, and destructive flattening steps. | Never requests unredacted credentials, tokens, or private images; supports checklist and text-description audits when pixels are withheld. |
| `device-handoff-wipe` | Data residue, FRP/Activation Lock errors, lost authenticators, or missing handoff records during resale, repair, or reassignment. | Irreversible 5-phase sequence with stop gates across Android, iOS, Windows, macOS, and home routers (`SELL`, `REPAIR`, `GIFT` modes), plus handoff receipt template. | Refuses passwords, PINs, BitLocker/recovery keys, and OTPs; records serial/IMEI masked or offline only. |
| `rma-handoff-enforcer` | False physical-damage/CID warranty denials, missing transit proof, and repeat-repair loops for phones, laptops, GPUs, monitors, motherboards, and peripherals. | Pre-Handoff Evidence Pack checklist, 6-class macro inspection table, `REJ-*` rejection evaluation matrix, and neutral escalation dossier template. | Refuses credentials, payment card numbers, and tokens; masks personal IDs, home addresses, and full serials for public shares. |
| `oauth-consent-auditor` | Overprivileged OAuth grants, Android/iOS toxic permission combinations, and invasive configuration or MDM profiles. | `TOX-*` combination table, deterministic blast radius (`MINIMAL`, `ELEVATED`, `ACCOUNT-TAKEOVER`, `DEVICE-TAKEOVER`), safer scope alternatives, and exact UI revocation paths. | Forbids authorization codes, client secrets, bearer/refresh tokens, cookies, passwords, and full callback URLs with query strings. |

## Why Pure Markdown?

All files under `skills/` are strictly Markdown (`.md`):

- **Zero executable scripts**: No shell scripts, Python helpers, JavaScript hooks, or binaries exist inside `skills/`.
- **Zero third-party dependencies**: No external runtime packages or build toolchains are required to use the skills.
- **Zero network calls**: The instructions make no HTTP requests, send no telemetry, and load no remote payloads.
- **Human-auditable by default**: Every rule, threshold, and revocation path can be read in plain text before adding it to an agent workflow.
- **CI-enforced invariants**: `.github/workflows/validate.yml` verifies on every push and pull request that `skills/` contains only non-symlink, non-executable `.md` files with valid frontmatter, zero placeholder markers, and zero secret patterns.

## Layout

```text
netizen-shield-skills/
├── .github/
│   └── workflows/
│       └── validate.yml
├── skills/
│   ├── 2fa-deadlock-auditor/
│   │   └── SKILL.md
│   ├── device-handoff-wipe/
│   │   └── SKILL.md
│   ├── oauth-consent-auditor/
│   │   └── SKILL.md
│   ├── rma-handoff-enforcer/
│   │   └── SKILL.md
│   └── screenshot-dox-auditor/
│       └── SKILL.md
├── .gitignore
├── LICENSE
└── README.md
```

## License

MIT License. Copyright (c) 2026 K4SLR. See [LICENSE](LICENSE).
