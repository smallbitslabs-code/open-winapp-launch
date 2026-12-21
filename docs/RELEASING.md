# First-time setup and Windows releases

## 1. Understand the model

This project uses one long-lived branch, **main**. Short-lived `feature/...`,
`fix/...`, and `release/...` branches merge through pull requests. There is no
`develop` branch to keep synchronized. A release is an immutable tag on a commit
already merged into `main`, such as `v0.1.0`.

`Cargo.toml` holds `MAJOR.MINOR.PATCH`; the tag must be exactly `v` plus that
version. Increase PATCH for compatible fixes, MINOR for new functionality, and
MAJOR for incompatible changes. Before 1.0, document incompatible changes
explicitly. This workflow supports stable releases only, not prerelease suffixes.

Release notes live in [CHANGELOG.md](../CHANGELOG.md) under a
`## [MAJOR.MINOR.PATCH] - YYYY-MM-DD` heading. Add entries under `## [Unreleased]`
as you work and rename it to the version when preparing a release.

| Event | Result |
|---|---|
| Pull request | `checks.yml`: rustfmt, Clippy, and tests on Windows; `cargo audit`; GitHub dependency review (blocks new dependencies with moderate+ advisories) |
| Weekly schedule (Monday) | `checks.yml`: `cargo audit` of `main` for newly published advisories |
| Manual run only (**Actions > Build > Run workflow**) | `build.yml`: optional smoke-test build. Builds the Windows x64 release executable and uploads it as the `open-winapp-launcher-windows-x64` workflow artifact (kept 3 days). Nothing else uses this artifact. |
| Push of a `vMAJOR.MINOR.PATCH` tag | `release.yml`: validate the tag, run format/test/Clippy/audit, build, package, and publish a GitHub Release with the CHANGELOG notes |

`release.yml` always builds its own binaries from the tagged commit; it does not
reuse a `build.yml` artifact. Pushes to `main` do not build automatically, because
pull requests are already built and tested by `checks.yml` before merge.

Neither workflow signs binaries; Authenticode signing is handled in a separate
repository.

Builds run on `windows-latest` (a Windows Server CI image), targeting
`x86_64-pc-windows-msvc`. This produces Windows x64 binaries; it does **not** prove
Windows 11 UI compatibility. Test on a real Windows 11 machine or VM before
publishing. ARM64-native and 32-bit Windows are not release targets.


## 2. Protect publishing permissions in GitHub

These are server settings, not things a YAML file or local branch can enforce.

- **Settings > Actions > General**: enable Actions; use read-only workflow token
  permissions by default; keep approval of fork workflows enabled and do not
  expose secrets to fork PRs. Permit only required actions.
- **Settings > Rules > Rulesets** (or branch protection): target `main`; require
  pull requests, resolved discussions, and the passing `Format, Clippy, and tests`,
  `Security audit (cargo audit)`, and `Dependency review` checks from `Checks`.
  Select checks after their first run. Dependency review requires the dependency
  graph (**Settings > Code security**), which is on by default for public repositories.
  Require review by another maintainer when one is available. Block force pushes
  and branch deletion; keep the bypass list as small as possible.

## 3. Pinning
The repository pins every action by full commit SHA. Review Dependabot action
updates, including what upstream commit is being trusted. Rust itself is pinned
in `rust-toolchain.toml`; update it through a normal reviewed PR. Audit and license
tools are also pinned by version and installed with locked dependency resolution.
They still execute third-party code, as do Cargo build scripts.

Never use `pull_request_target` to build PR code, and do not change a release job
to execute untrusted artifacts with a write token.

## 4. Make changes and prepare a version

Release steps in short (details below):

1. Bump `version` in `Cargo.toml` and add a matching `## [X.Y.Z] - YYYY-MM-DD`
   section to `CHANGELOG.md`.
2. Open a PR and merge it to `main` after CI and review.
3. Tag the merged commit on `main` and push the tag. This runs `release.yml`,
   which publishes the GitHub Release:

   ```powershell
   git tag -a v0.1.1 -m "Open WinApp Launch 0.1.1"
   git push origin v0.1.1
   ```

Start with a clean checkout:

```powershell
git switch main
git pull --ff-only
git switch -c release/0.1.1
```

Edit `Cargo.toml` to `version = "0.1.1"`, rename the `## [Unreleased]` section of
`CHANGELOG.md` to `## [0.1.1] - YYYY-MM-DD` (add a fresh empty `## [Unreleased]`
above it and update the comparison links at the bottom), update user
documentation, then:

```powershell
cargo check
cargo fmt --all -- --check
cargo test --locked --all-targets
cargo clippy --locked --all-targets -- -D warnings
git add Cargo.toml Cargo.lock CHANGELOG.md README.md
git diff --cached
git commit -m "Prepare version 0.1.1"
git push -u origin release/0.1.1
gh pr create --base main --title "Prepare version 0.1.1" --body "Version bump and release preparation."
```

If using WSL:
```
wsl.exe --exec bash -lc 'cd /mnt/c/Users/username/path/open-winapp-launch && cargo check'
```

Stage any other intentional documentation/code changes too. `cargo check`
refreshes the package version in `Cargo.lock`; review both together. Merge the PR
only after CI and review. The first public release is `0.1.1`; its notes are
already in `CHANGELOG.md`, so skip the version bump and tag `v0.1.1`.

## 5. Tag the merged commit

```powershell
git switch main
git pull --ff-only
git status --short
git tag -a v0.1.1 -m "Open WinApp Launch 0.1.1"
git push origin v0.1.1
```

The working tree should be clean before tagging. Push the tag explicitly; avoid
`git push --tags`, which can publish unrelated tags.

Pushing the tag runs `release.yml`. It fails unless the tag is a stable
`vMAJOR.MINOR.PATCH` equal to the `Cargo.toml` version, the commit is on `main`,
and `CHANGELOG.md` has a matching section. It then runs format, test, Clippy, and
`cargo audit`, installs a pinned Inno Setup, runs `scripts\package.ps1`, and
publishes the GitHub Release with the changelog section as its notes. Creating a
release for an existing tag fails rather than replacing assets. A release
consists of these unsigned assets:

- `open-winapp-launcher-setup-VERSION.exe`: per-user installer, Windows 11 minimum.
- `open-winapp-launcher-VERSION-windows-x64.zip`: portable executable, docs, examples,
  GPL text, original dependency notices, and generated dependency license inventory.
- `open-winapp-launcher-VERSION-source.zip`: corresponding committed source, vendored
  Cargo dependencies, and an offline Cargo source configuration.
- `THIRD_PARTY_LICENSES.json` and `SHA256SUMS.txt`.

The full source bundle includes inactive-platform dependencies too, so it can be
substantially larger than the binary. Retain the source asset alongside binaries.

### Re-point a tag that was never pushed

If a local tag with the release name already exists (check `git tag`) but points
to an older commit, the release workflow would build that older commit and use
its workflow files. Pushing the tag is what publishes it, so before the first
push you can safely move it to the current `main`. First confirm it is not on
GitHub; the following command must print nothing:

```powershell
git ls-remote --tags origin v0.1.1
```

Then move and push it:

```powershell
git fetch origin
git tag -f v0.1.1 origin/main
git push origin v0.1.1
```

`origin/main` must already contain the matching `Cargo.toml` version and
`## [0.1.1]` CHANGELOG section. Never move a tag that has been pushed; release a
new version instead (section 6).

## 6. Verify the published release

The release is published immediately, so test the release candidate **before**
tagging: on **Actions > Build**, choose **Run workflow** on `main` (or package
locally, section 7), then download and smoke-test that executable. This smoke-test
build is not what gets published: `release.yml` rebuilds from the tag, using the
same source, lockfile, and toolchain. After publishing, review the tag's **Actions** run logs
and download assets from the release itself, not an unrelated local build.

On a clean Windows 11 x64 VM using a standard user:

- Verify file hashes against the accompanying checksum file.
- Install without an administrator prompt; confirm shortcuts and uninstall work.
- Start the portable executable normally. Check tray, hotkey, paging, config
  reload, and errors for missing programs.
- Launch `%SystemRoot%\System32\notepad.exe` with an argument containing spaces.
  Confirm bare `notepad.exe`, a relative `.exe`, `.cmd`/`.bat`, UNC executables,
  and network working directories are rejected.
- Test **Edit config** and malformed configuration. Existing users with bare
  executable names must migrate their config; see the README.
- Enable startup in Settings and sign out/in; `--background` should stay in the
  tray. Disable it and confirm the registry entry is removed.
- Explicitly run as administrator and confirm startup is refused with a message.
  Also verify ordinary double-click and non-elevated startup still succeed.
- Review `THIRD_PARTY_LICENSES.json` and the original files in
  `THIRD_PARTY_NOTICES`; the detector has `NOT FOUND` entries even for some
  packages with included license files. Resolve any genuinely missing notices.
  Check the
  corresponding source ZIP includes project files, `vendor`, and
  `.cargo\config.toml`; extract it and confirm an offline build with the Windows
  prerequisites works.

See [SECURITY.md](../SECURITY.md) for current dependency warning rationale.
Warnings are not automatically waived by a green audit: the default audit policy
blocks vulnerability-class advisories, not maintenance warnings.

Write the `CHANGELOG.md` section describing changes, migration requirements,
Windows support, and known issues. Do not describe the build as signed or
externally audited. Users find downloads under **Releases > Assets**; the app
does not automatically update.

If a job fails, inspect the first failing step. A build failure can be re-run for
the same tag if the source is unchanged. If publication succeeded, re-running
publication intentionally fails rather than silently replacing release assets.
For a source fix, merge a new version and create a new tag. Never move a public
tag or overwrite public binaries; if a release is bad, mark it as such in its
notes or delete the release and publish a new version.

## 7. Build packages locally

Install the native Windows build prerequisites from the README, Inno Setup 6,
and the pinned license tool:

```powershell
cargo install cargo-bundle-licenses --version 5.0.0 --locked
cargo build --locked --release --target x86_64-pc-windows-msvc
.\scripts\package.ps1
```

Commit release inputs first. Packaging refuses a dirty checkout or an existing
`dist` directory to avoid mixing source or artifacts. Move the old `dist`
elsewhere before rebuilding. Failed partial output must also be moved before
retrying. Do not rely on an old executable after changing source: rebuild first.
The script checks every external tool's exit status and fails on errors.

## 8. Signing, trust, and maintenance

These executables and installer are **unsigned**. Windows SmartScreen may show
an unknown-publisher warning. Checksums alongside a download detect corruption
but do not authenticate the publisher if the repository/account is compromised.
Do not instruct users to disable security features globally.

Authenticode signing is a separate future setup requiring a publisher identity,
certificate or managed signing service, protected signing credentials, and
timestamping. It is not configured by these workflows. If added, sign the app
**before** packaging, sign the installer **after** compiling it, then compute
checksums from the final signed assets. Never store private keys in Git.

Review scheduled audit results and dependency PRs. Do not auto-merge dependency,
workflow, or toolchain updates solely because tests pass. Maintain private
vulnerability reporting and release maintainer access. GPL distribution and
third-party notice obligations apply to every release, including fixes.
