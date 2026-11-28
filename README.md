# jamf-macos-lab

A hands-on macOS endpoint management lab built on Jamf Pro. It covers enrollment, configuration profiles, scripted policies, patching, compliance checks, and break/fix troubleshooting, using disposable macOS VMs as managed devices.

> **Status:** In progress. Items are checked off in [CHECKLIST.md](CHECKLIST.md) only after they work and have evidence in this repo.

## Goals

- Practice day-to-day MDM administration for macOS: enroll, configure, deploy, patch, report.
- Build and document repeatable configurations instead of one-off clicks.
- Practice diagnosing common failures (profile not applying, enrollment problems, policy not running) and write them up as short runbooks.

## Scope

**In scope**
- Jamf Pro (cloud trial tenant) managing macOS VMs via user-initiated enrollment
- Configuration profiles, smart groups, policies, Self Service, scripts, extension attributes
- Patch management and a baseline compliance check
- SSO for Jamf Pro admin logins (Okta SAML)

**Out of scope / not tested**
- Automated Device Enrollment (Apple Business Manager / zero-touch). It requires ABM and real hardware, so it is not covered here.
- Large-scale fleet behavior. This lab uses 1-2 VMs.
- iOS/iPadOS management

## Environment

| Component | Detail |
|---|---|
| Host | MacBook Pro (Apple Silicon, 32GB) |
| Managed devices | macOS VMs (UTM or Tart), max 2 running at once (Apple licensing limit) |
| MDM | Jamf Pro trial tenant (cloud-hosted) |
| Identity | Okta developer tenant (SAML SSO for Jamf Pro admins) |
| Source control | GitLab (configs, scripts, docs) |

## Repository layout

```
jamf-macos-lab/
├── README.md
├── CHECKLIST.md
├── profiles/          # exported configuration profiles (.mobileconfig), redacted
├── scripts/           # shell scripts used in policies and extension attributes
├── extension-attributes/
├── smart-groups/      # screenshots or exported criteria
├── policies/          # policy settings documented as markdown
├── compliance/        # baseline mapping and results
├── runbooks/          # break/fix write-ups
├── docs/
│   ├── enrollment.md
│   ├── sso-okta.md
│   └── screenshots/   # redacted
└── .gitignore
```

## What gets built

| Area | Deliverable | Status |
|---|---|---|
| Enrollment | VM enrolled via user-initiated enrollment, documented steps | Planned |
| Profiles | FileVault, firewall, passcode, Gatekeeper | Planned |
| Grouping | Smart groups (OS version, FileVault status, last check-in) | Planned |
| Deployment | App install policy delivered through Self Service | Planned |
| Automation | Scripts plus an extension attribute that reports useful state | Planned |
| Patching | Patch policy and reporting for a managed app and macOS | Planned |
| Compliance | Baseline check against CIS or macOS Security Compliance Project (mSCP) items | Planned |
| SSO | Okta SAML login to Jamf Pro | Planned |
| Troubleshooting | 2+ break/fix scenarios with root cause and fix | Planned |

## Baseline controls

Document each control as you implement it.

| Control | How it is enforced | Verified how | Result |
|---|---|---|---|
| Disk encryption (FileVault) | Config profile | `fdesetup status` on the VM | TBD |
| Firewall on | Config profile | `socketfilterfw --getglobalstate` | TBD |
| Passcode policy | Config profile | Attempt a weak passcode | TBD |
| Gatekeeper enabled | Config profile | `spctl --status` | TBD |

## Break/fix scenarios

Each gets a file in `runbooks/` with: symptom, how it was reproduced, diagnosis steps, root cause, fix, and how to prevent it.

1. TBD (example: a configuration profile shows as pending and never applies)
2. TBD (example: a policy does not run on a device that is in scope)

## How to reproduce

1. Create a Jamf Pro trial tenant.
2. Create a macOS VM (UTM or Tart) and install the current macOS.
3. Enroll it using the user-initiated enrollment URL from your tenant.
4. Follow [CHECKLIST.md](CHECKLIST.md) in order.

Details live in `docs/enrollment.md` once written.

## Security notes

- No tenant URLs, API credentials, client secrets, or certificates are committed. See `.gitignore`.
- Screenshots are redacted before being added to `docs/screenshots/`.
- This is a throwaway lab tenant. Nothing here should be copied into production without review.

## What I learned

Fill this in at the end: what surprised me, what broke, what I would do differently.

## References

- Jamf Pro documentation (Jamf's official docs site)
- Apple Platform Deployment guide
- macOS Security Compliance Project (mSCP)
- CIS macOS Benchmarks
