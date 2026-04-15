# Code Workspace Overview

This folder collects the repos and tooling used to develop OverarchingProject Mobile
(iOS/macOS/Android) and related services. It is not a single git repo; each
subfolder is its own project or utility.

## Bootstrap a fresh workspace

Clone this workspace repo and run `INSTALL.sh` to clone/update all required
repositories.

```bash
git clone git@gitlab.example.com:example/mobile/mobile-workspace.git
cd mobile-workspace
./INSTALL.sh
```

Implementation note: the full installer lives at
`bin/setup_example_development.sh` so it can sit alongside other workspace helper
commands.

Optional: provide a custom target root directory.

```bash
./INSTALL.sh "/path/to/Mobile Workspace"
```

What the script does:

- Clones each missing repository into a fixed folder name.
- Uses shallow history with the latest 200 commits (`--depth 200`).
- Updates existing repositories with `git fetch --depth 200` +
  `git pull --ff-only`.
- If a remote does not support shallow operations, installer retries with full
  history for that repository.
- Uses each repository's current branch when available; otherwise it uses the
  remote default branch (no forced `main`/`master`).
- Prints a per-repo status table (`CLONED`, `UPDATED`, `SKIPPED`, `FAILED`).
- Exits with a non-zero status if one or more repositories fail.

Expected result: the top-level folders in the `Top-level directory map` section
are present after bootstrap (except optional/generated content such as
`Localisation-output/` when access is not available).

Authentication/access notes:

- You need SSH/HTTPS access to `gitlab.example.com` and GitHub (for
  `example-esnacc`).
- If a repo has local uncommitted changes or branch divergence, it is marked as
  `SKIPPED` to avoid destructive updates.

## /etc/hosts setup

Some local workflows rely on host aliases. A template is provided at
`etc/hosts`.

Review and apply it on macOS:

```bash
cat etc/hosts
sudo cp /etc/hosts /etc/hosts.backup
sudo sh -c 'cat etc/hosts >> /etc/hosts'
```

After updating, flush DNS cache:

```bash
sudo dscacheutil -flushcache
sudo killall -HUP mDNSResponder
```

The helper command `examplehosts` reads target hosts from `etc/hosts`.
`exampleonall` and `exampleinfo` both use `examplehosts`.

Host comments can mark CI usage:

- `ci:mac` for mac/iOS TeamCity agents
- `ci:android` for Android TeamCity agents

By default, `examplehosts`, `exampleonall`, and `exampleinfo` now target only
CI-tagged hosts to avoid waiting on offline/non-CI machines.

Examples:

```bash
examplehosts                 # CI hosts only (default)
examplehosts --ci-mac        # only mac/iOS CI hosts
examplehosts --ci-android    # only Android CI hosts
examplehosts --all           # all hosts from etc/hosts

exampleinfo --all
exampleonall --ci-mac uname -a
```

## Add `bin/` to your shell PATH

To run workspace commands from anywhere (`examplehosts`, `exampleonall`,
`exampleinfo`, `setup_example_development.sh`), add `bin/` to PATH.

For `zsh`:

```bash
echo 'export PATH="$HOME/Projects/Mobile Workspace/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc
```

For `bash`:

```bash
echo 'export PATH="$HOME/Projects/Mobile Workspace/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
```

## Where to start (primary entry points)

- `OverarchingProject-iOS/README.md` - Main iOS + macOS app repo and architecture guide.
- `Backend-Services/README.md` - backend services monorepo (TypeScript).
- `Localization/README.md` - Localization pipeline scripts (Perl).
- `Localisation-input/README.md` - Localization input strings repo.
- `deployment/README.md` - backend Ansible deployment playbooks.

## Agents overview

- Workspace-wide guidance: `OverarchingProject-iOS/AGENTS.md` (shared rules and iOS/macOS scope)
- Android guidance: `OverarchingProject-Android/AGENTS.md`
- Localization guidance: `Localization/AGENTS.md`

## Top-level directory map

- `OverarchingProject-iOS/` - Main iOS/macOS app and shared code (primary development).
- `OverarchingProject-Android/` - Android-related assets/resources (localization, docs).
- `Backend-Services/` - backend services monorepo (pnpm + nx).
- `deployment/` - Ansible deployment for backend.
- `Localization/` - Localization scripts and Perl libraries.
- `Localisation-input/` - Localization input strings for translators.
- `Localisation-output/` - Generated localization output (if present).
- `example-esnacc/` - ASN.1 compiler (C/C++/TS/Swift targets).
- `asn1/` - ASN.1 specification sources.
- `asn1test/` - ASN.1 test fixtures and small helper code.
- `asn1decoder/` - Swift ASN.1 DER/X.509 decoder package.
- `web-app/` - Example Web App build (React, env-driven builds).
- `Ansible/` - Additional Ansible-related utilities (see README if present).

## OverarchingProject iOS workflow notes

- Primary architecture and manager patterns are documented in
  `OverarchingProject-iOS/README.md`. Start there before making changes.
- Generated ASN.1 Swift sources live under
  `OverarchingProject-iOS/Packages/example-spms/Sources/ExampleAsn1/Generated/`.
- Common scripts for builds, tests, and ASN.1 regeneration are under
  `OverarchingProject-iOS/CommonScripts/`.

## Quick tips for coding agents

- Treat each folder as an independent repo with its own tooling and
  conventions.
- Prefer reading the local `README.md` inside a folder before changes.
- Avoid committing secrets (keys, vault files, or credentials) from
  deployment folders.

## TeamCity MCP scope (agents)

Only use the following TeamCity projects when interacting with CI from agents:

- `Example Mac & iOS` (project id: `ExampleApple`)
- `Example Android` (project id: `ExampleAndroid`)
- `Example Localization` (project id: `ExampleLocalization`)
