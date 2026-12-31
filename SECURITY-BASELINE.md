# Verify repository security

## Before the first merge

- Confirm project visibility and the default branch. A GitHub template copies files. It does not install branch rules, enable scanning or copy credentials.
- Use the [bootstrap tool](https://github.com/dannysheehan/security-standards#new-repositories) to preview the default branch rule and enable supported security features. Require only jobs that have passed under the expected GitHub Actions identity.
- Review the caller's SHA against the signed upstream commit. Configure dependency updates and test changes through a pull request.
- Keep project-specific checks, especially release authorization, above the common minimum. Review changes to workflows and security policy before merging.

## Weekly review

From Actions, open Shared repository security on the default branch. Download the most recent successful audit artifact. Unpack it into an empty directory and run the following in Zsh.

```zsh
shasum -a 256 -c SHA256SUMS
jq '{repository,observed_default_commit,exported_at,run}' provenance.json
```

Compare the repository, observed commit and run URL with the corresponding GitHub run. Compare the archive SHA-256 against the artifact digest in GitHub. The export records the current dependency graph and may lag recent commits. Keep private dependency inventories out of public reports.

If the audit fails, review the active repository rules and check names before changing the baseline. An expired artifact requires a fresh export. Never bypass failing checks to refresh evidence.
