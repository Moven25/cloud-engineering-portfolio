# Guided Ubuntu Server deployment and SSH hardening

Date: 2026-11-30. Local training VM, guided execution; not independent competency or production work.

## Verified milestones
- Installed Ubuntu Server 24.04 LTS ARM64 in UTM on Apple Silicon; updated packages and rebooted.
- Inspected systemd SSH socket activation, verified server host fingerprint and established remote login from macOS.
- Generated an Ed25519 key pair, installed the public key and successfully tested login with password and keyboard-interactive authentication disabled on the client.
- Inspected effective server settings and existing cloud-init configuration. Created a separate early-loading hardening configuration requesting public-key authentication and disabling password and keyboard-interactive authentication.

## Pending validation
Run sudo sshd -t; inspect effective settings with sudo sshd -T; only after successful validation reload the active SSH service. Keep existing sessions and VM console available. Test a fresh key-only login and confirm password authentication is unavailable. Roll back the new drop-in if necessary. Private key was generated without a passphrase for the local exercise; add passphrase protection and verify access. No final hardening or broader security assessment claimed.

## Business reasoning
Illustrative scenario: 40 idle employees at $35/hour, three hours onsite versus half an hour remote. Potential avoided idle labor cost = $3,500, not realized cash savings. Remote access reduces response delay when network and SSH remain available.

No credentials, host identifiers, raw screenshots or private grades published. Formal LAB-007 and LAB-009 remain in progress; independent administration and broader hardening/logging still required.


## Verified SSH exercise completion — 2026-11-30
Supersedes pending SSH validation above. Learner screenshots confirm syntax validation without errors, effective public-key yes/password no/keyboard-interactive no, successful service reload, fresh public-key login, password-only attempt rejected (Permission denied (publickey)), private-key passphrase set and fresh login with agent disabled and explicit identity after passphrase prompt. Guided exercise complete; broader LAB-007 and LAB-009 remain in progress. One standard security update now reported available; review and apply during maintenance. No credentials or screenshots published. Next coursework: delayed independent terminology recall, then Video 5 Mobile Device Management when ready.


## Mandatory explanation-first instruction — approved 2026-12-02
For every unfamiliar technology across all 124 labs and five major projects: explain purpose, business use, prerequisites and component interactions before execution; visualize where helpful. Demonstrate and explain commands, arguments, expected output, privileges, risks and recovery before learner execution. Ask one manageable prediction or teach-back question at a time; correct prerequisite misunderstandings before proceeding. Move from demonstration to guided practice, limited hints, independent equivalent task and unfamiliar fault recovery; use delayed recall at existing review intervals. Never equate copied commands or successful guided output with understanding or independent proficiency. Record assistance and actual evidence separately; keep private assessments private. Use existing interactive lesson blocks, preserve all objectives, IDs, vendor integration and certification order. Adjust lesson duration when needed; February Security+ target remains conditional, not a reason to skip comprehension. No new labs or spending. Resume delayed vocabulary recall then MDM; revisit SSH concepts during networking/Linux foundations.

SSH checkpoint clarification: learner reports following commands without understanding. Guided configuration and verification evidence remains valid; conceptual understanding, independent configuration and troubleshooting are outstanding. LAB-007 and LAB-009 remain in progress. No mastery or score inferred. Revisit client/server, IP/port, encryption, key authentication, service configuration, safe reload and verification before independent repeat.
