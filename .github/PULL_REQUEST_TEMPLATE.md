## Summary
- Target Submodule / Repository: `Kdacones94/MNT-0801.001-journald-retention-watchdog`
- Taxonomy ID (`[ACTION]-[SUBSYSTEM][TASK].[VARIANT]`): `MNT-0801.001`

## Checklist
- [ ] Script is idempotent and safe to re-run non-interactively
- [ ] `README.md` includes `category` and `script number` at the top and a `## Package Dependencies` section
- [ ] Required Debian packages are listed in `# Depends:` and `metadata/manifest.json`
- [ ] ShellCheck (`shellcheck -x bin/MNT-0801.001-journald-retention-watchdog.sh scripts/hooks/post-commit`) and `bats tests/` pass
- [ ] `metadata/MANIFEST.sha256` is updated if tracked script or unit files changed
