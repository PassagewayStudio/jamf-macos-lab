# Build Checklist

Rule: check an item only when it works and you have evidence (screenshot, command output, or exported file) saved in the repo.

## Phase 0: Prep
- [ ] Create the GitLab repo `jamf-macos-lab`; add README, CHECKLIST, `.gitignore` (block secrets, `.env`, `*.p12`, `*.pem`, API creds)
- [ ] Confirm free disk space on the Mac (each macOS VM needs roughly 40-60GB)
- [ ] Choose VM tool: UTM or Tart. Note the choice in `docs/enrollment.md`
- [ ] Have your Okta dev tenant login ready (needed in Phase 8)

## Phase 1: Jamf Pro tenant
- [ ] Sign up for a Jamf Pro trial. Note the trial end date in your calendar
- [ ] Create an admin account and turn on MFA
- [ ] Record (without secrets) the tenant setup steps in `docs/`
- [ ] Time budget: aim to finish Phases 2-8 well before the trial ends

## Phase 2: VM and enrollment
- [ ] Create a macOS VM and complete initial setup
- [ ] Take a snapshot or clone of the clean VM before enrolling
- [ ] Enroll through the user-initiated enrollment URL
- [ ] Approve the MDM profile when prompted
- [ ] Device appears in Jamf Pro inventory with the correct OS version
- [ ] Document steps and any gotchas in `docs/enrollment.md`
- Evidence: inventory screenshot (redacted), enrollment doc

## Phase 3: Configuration profiles
- [ ] FileVault enabled by profile; verify with `fdesetup status`
- [ ] Firewall enabled; verify with `socketfilterfw --getglobalstate`
- [ ] Passcode policy; verify a weak passcode is rejected
- [ ] Gatekeeper enforced; verify with `spctl --status`
- [ ] Export each profile into `profiles/` (strip identifiers/secrets)
- Evidence: command output for each control

## Phase 4: Smart groups and policies
- [ ] Smart group: macOS version below target
- [ ] Smart group: FileVault not enabled
- [ ] Smart group: no check-in in 7+ days
- [ ] Policy to install an app, scoped to a group, offered in Self Service
- [ ] Verify the app installs from Self Service on the VM
- Evidence: policy settings documented in `policies/`

## Phase 5: Scripts and extension attributes
- [ ] Write one script used by a policy (for example, a setup or cleanup task); store in `scripts/`
- [ ] Write one extension attribute that reports useful state (for example, battery cycle count or FileVault status)
- [ ] Use the extension attribute to drive a smart group
- [ ] Add comments and error handling to each script
- Evidence: script in repo, policy log or output screenshot

## Phase 6: Patch management
- [ ] Configure patch tracking for one managed app
- [ ] Create a patch policy and confirm it reports status
- [ ] Document macOS update handling approach (what you can and cannot enforce on the VM)

## Phase 7: Compliance baseline
- [ ] Pick a small set of benchmark items (4-8) from CIS or mSCP
- [ ] Map each to a profile or script
- [ ] Run a check and record pass/fail in `compliance/`
- [ ] Remediate at least one failure and re-test

## Phase 8: SSO
- [ ] Configure Okta SAML app for Jamf Pro
- [ ] Log in to Jamf Pro through Okta with a test admin
- [ ] Keep one non-SSO break-glass admin and note it in `docs/sso-okta.md`
- Evidence: redacted login flow screenshots, config notes without secrets

## Phase 9: Break/fix write-ups
- [ ] Reproduce a profile that will not apply; diagnose; write a runbook
- [ ] Reproduce a policy that will not run on an in-scope device; diagnose; write a runbook
- [ ] Each runbook: symptom, reproduction, diagnosis, root cause, fix, prevention
- Evidence: files in `runbooks/`

## Phase 10: Wrap-up
- [ ] Update README status table to match what is actually done
- [ ] Fill in "What I learned"
- [ ] Scan the repo for secrets and tenant identifiers before making it visible
- [ ] Add a resume bullet that matches only completed, evidenced work and states scope accurately (user-initiated enrollment, VM-based)
- [ ] Practice a 2-minute walkthrough: what you built, one thing that broke, how you fixed it
