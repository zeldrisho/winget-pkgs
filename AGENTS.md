# Repository Guidelines

This is a shallow, sparse fork of `microsoft/winget-pkgs`. Never expand it to a full clone, never scan `manifests/` recursively, and bound any history query by path and count.

## Project Structure

- `manifests/<letter>/<Publisher>/<App>/`: upstream manifests. Each tracked package also has a fork-only `autoupdate.yaml` that `syncManifests.yml` never restores.
- `.github/scripts/`: all updater logic (`resolve-package-updates.sh`, `submit-package-updates.sh`, `generate-update-matrix.sh`, `autoupdate-checks.yq`).
- `.github/workflows/`: `syncManifests.yml` (daily upstream sync) and `updatePackages.yml` (version checks, Komac submission, branch cleanup).
- `doc/Authoring.md`, `schemas/JSON/`, `CONTRIBUTING.md`: upstream references.

## Build, Test, and Development Commands

There is no build. Use targeted local checks, and prefer CI over worktrees or full validation.

- Build the matrix: `yq -o=json -I=0 --from-file .github/scripts/autoupdate-checks.yq $(git ls-files ':(glob)manifests/**/autoupdate.yaml') | GITHUB_OUTPUT=/dev/stdout .github/scripts/generate-update-matrix.sh`
- Resolve one package: `PACKAGES_JSON='[<check + identifier>]' GH_TOKEN="$(gh auth token)" GITHUB_OUTPUT=/dev/stdout .github/scripts/resolve-package-updates.sh`
- Dry-run a submission: `komac update <Identifier> --version <v> --urls <url>... --dry-run --token "$(gh auth token)"`

Local `yq` must be mikefarah v4 (apt's is incompatible). Local Komac needs the token flag because headless Linux has no Secret Service.

## Coding Style & Naming Conventions

Bash scripts use `set -euo pipefail`. Pin every action to a commit hash with a version comment, and do not use Homebrew in CI. Komac is the latest upstream release binary, downloaded with `gh release download`. Keep updater logic in the scripts, not inline in workflows, and preserve identifier grouping, three-package batches, and concurrent checks.

## Autoupdate Configs

Path: `manifests/<lowercase-first-letter>/<Identifier with dots as slashes>/autoupdate.yaml`. See `manifests/u/UniKey/UniKey/autoupdate.yaml` for the `checks:` form.

- The latest stable `*.installer.yaml` is the source of truth for version format, URLs, architectures, types, and installer count.
- Regexes run through `grep -oP`: first match wins, so print only the value with `\K` or lookahead. Headers and the final URL are searched before the body.
- Keep publisher-replaced URLs unchanged and never put hashes in the config.
- Verify the check URL, regex, resolved version, and every generated URL locally.

## Testing Guidelines

Verify by running the resolve script on the changed package, then dry-run Komac. A failed check is skipped, not fatal: the script sets `failed=1`, the rest of the batch still submits, and the workflow only warns. Do not create version manifests by hand, because Komac CI submits them.

## Commit & Pull Request Guidelines

Use conventional commits such as `ci: ...` or `chore(sync): ...`. Fix generated Komac PRs with a follow-up commit and never force-push, except the CI amend step. In PR descriptions, say which package or workflow changed and how you verified it. `secrets.KOMAC_TOKEN` is a classic token with `public_repo` scope.
