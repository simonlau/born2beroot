# Handoff — Born2beRoot

## Project

- Root: `D:\code\born2beroot`
- Subject: `docs/born2beroot.pdf` (Born2beRoot v5.2)

## Work completed

1. **Wiki ingest**
   - Source transcription: `raw/system-administration/2026-11-30-born2beroot.md`
   - Compiled article: `wiki/system-administration/born2beroot.md`
   - Index and ingest log updated: `wiki/index.md`, `wiki/log.md`
   - Evidence check reported no evidence errors or unreferenced raw files. Its `5.2` fidelity candidate was verified against the raw source.

2. **Guided setup wizard**
   - Script: `born2beroot-wizard.sh`
   - Target path: Debian + VirtualBox
   - Contains 17 stages covering VM preparation, encrypted LVM installation, account and password policy, sudo, AppArmor, SSH/UFW, monitoring and cron, README, evaluation checks, disk signature, and optional bonus work.
   - Displays Debian commands, configuration file paths, parameter explanations, and validation commands. It guides a human; it does not run guest commands.
   - The login is held only in memory. Passwords are not collected. The disk SHA-1 is written to the project-root `signature.txt` after confirmation if replacing an existing file.

## Verification and caveats

- Static stage-count check: 17 `stage` calls and `TOTAL_STAGES=17`; the template example was removed.
- `bash -n`, ShellCheck, and `chmod +x` were not run because Bash, WSL, and ShellCheck were unavailable in the Windows environment. Run a syntax check before relying on the wizard.
- To launch from the project root in a Bash environment: `bash born2beroot-wizard.sh`. The script expects `docs/born2beroot.pdf` in the current project root (or `B2BR_PROJECT_ROOT` set to that root).
- The password-policy guidance uses PAM `difok=7` for password changes. PAM defines this as a count of changes (insertions, removals, or replacements), which is not identical to the brief's plain-language wording. The wizard calls out this nuance and notes root is not prompted for the old password, so that comparison is not performed for root.
- Verify the final encrypted LVM layout against the evaluator's interpretation; the subject's written requirement and example diagram may need careful explanation. The wizard suggests checking with `lsblk -f`, `pvs`, `vgs`, and `lvs`.
- The wizard's instructions are a learning guide, not an unattended installer or a substitute for understanding the configuration. The subject explicitly expects the student to explain and modify their work.
