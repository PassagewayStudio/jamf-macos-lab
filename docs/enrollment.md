# Enrollment

How the lab VM was built and enrolled in Jamf Pro. Steps marked TBD are filled in as they are completed and verified.

## Environment

| Item | Value |
|---|---|
| Host | MacBook Pro (Apple Silicon, 32GB) |
| VM tool | Tart |
| Base image | `ghcr.io/cirruslabs/macos-tahoe-vanilla:latest` |
| Guest macOS | 26.6.2 (build 25G83), from `sw_vers` |
| VM CPU / memory / disk | 4 / 8192 / 80 |
| MDM | Jamf Pro trial tenant (trial end date: TBD) |
| Enrollment type | User-initiated enrollment (no Apple Business Manager / ADE) |

## VM build

1. Installed Homebrew, then Tart:
   ```
   brew install openai/tools/tart
   ```
2. Pulled the base image and created the base VM:
   ```
   tart clone ghcr.io/cirruslabs/macos-tahoe-vanilla:latest tahoe-vanilla
   ```
3. Set resources before first boot (see `tart set --help` for flags). Values: TBD.
4. Booted the VM, logged in with the image's default admin account, and changed the default password. The new password is stored in a password manager, not in this repo.
5. Verified Safari loads a page, and recorded the OS version with `sw_vers`.
6. Shut the VM down from the Apple menu, then made a clean reset point and a working copy:
   ```
   tart clone tahoe-vanilla jamf-clean
   tart clone jamf-clean jamf-01
   tart list
   ```
   `tart list` showed 3 local VMs (`tahoe-vanilla`, `jamf-clean`, `jamf-01`) and 2 OCI cache entries.

## Reset procedure

If the working VM breaks or needs a fresh start:
```
tart delete jamf-01
tart clone jamf-clean jamf-01
tart run jamf-01
```
`jamf-clean` is never enrolled or modified.

## Jamf Pro enrollment

TBD, to be filled in after the tenant is created:

- [ ] Open the tenant's user-initiated enrollment page in Safari inside `jamf-01`
- [ ] Download and install the enrollment profile, and approve it in System Settings
- [ ] Confirm the device appears in Jamf Pro inventory with macOS 26.6.2
- [ ] Record check-in time and any warnings

## Gotchas

Add as encountered. Known constraints so far:

- Apple limits macOS VMs to 2 running at once on one host.
- Apple Account sign-in inside the VM is unreliable and is not needed for this lab.
- Automated Device Enrollment requires Apple Business Manager and real hardware, so it is not tested here.
- If running a second VM, make sure it presents a different serial number to Jamf (check `tart set --help` for a serial option).

## Evidence

Store redacted screenshots in `docs/screenshots/`:
- [ ] `tart list` output
- [ ] VM desktop showing `sw_vers`
- [ ] Jamf inventory record for `jamf-01` (redact tenant URL and serial)
