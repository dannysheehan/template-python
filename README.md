# Python project

Replace this introduction with the project purpose, prerequisites and test commands.

## First setup

1. Update the name, review visibility, and replace example identifiers before releasing anything.
2. Review the [shared standard](https://github.com/dannysheehan/security-standards). From its checkout, preview `python3 scripts/bootstrap.py OWNER/REPO --profile python` before enabling features with `--apply`.
3. Review the first pull request. After it passes, run the same command with `--enforce PR_NUMBER` and verify the rules on the default branch.
4. Run the audit manually and verify the SHA-256 in the uploaded SPDX artifact. For private repositories remove public dependency review from the expected checks if unavailable. Do not grant write access to the workflow.

Changes to the reusable workflow arrive via reviewed SHA updates. Keep project-specific tests alongside it.

Update the project name and run `uv lock`. Commit the lockfile. Use `uv sync --locked` and `uv run --locked python -m unittest discover` for local verification.
