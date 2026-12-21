# Security policy

## Reporting a vulnerability
Do not post exploit details, private configuration, credentials, or personal paths in public issues. Use this repository's **Security > Advisories > Report a vulnerability** when private vulnerability reporting is enabled. If it is not available, ask the repository owner for a private reporting channel without disclosing the vulnerability publicly.

Maintainers: enable private vulnerability reporting before public launch. No response-time guarantee or external security certification is implied. Only the latest stable release is maintained. Update to the latest release before reporting an issue.

## Security controls

This is a user-controlled program launcher, not a sandbox, application allowlist,
or privilege broker. It has no network command listener, update downloader, script
engine, or elevation request. It uses `std::process::Command` with a separate
argument vector, not a constructed shell command. Explicitly configuring a shell
such as PowerShell is still possible: its arguments are executable code.

- **Least privilege**: The Windows app refuses an elevated process token **before** reading config or loading icons. Failure to inspect the token also stops startup. The installer installs per-user with `PrivilegesRequired=lowest`.
- **Full paths required for executable**: Executables require full drive-letter paths ending in `.exe`. Launch rejects
  relative names, PATH search, UNC/device paths, alternate data streams, scripts,
  and ambiguous dot/space components. It resolves paths and rejects UNC targets
  and mapped network drives before spawning. The editor uses the system directory
  returned by Windows rather than searching for `notepad.exe`.
- **Full paths required for icons and work dir**: Configured working directories and icons must also use full drive-letter
  paths. Icons are still parsed by image decoders or Windows Shell; they are not
  safe untrusted input. Resource limits reduce, but do not eliminate, parser risk.
- `%APPDATA%\AppLauncher\config.yaml`, its directory, the executable directory, configured executables/icons, working directories, environment variables, and DLL search locations are trusted **per-user** state. Keep them out of shared writable folders. Do not copy configurations from unknown sources.
- Another process running as the same user can replace this state or executable, race path checks, or launch programs directly. Canonicalization does not create an atomic filesystem security boundary. A drive-letter mapping alone also does not establish filesystem trust. The app does not defend an already-compromised account, administrator, kernel, or malicious installed Shell extension.
- Child processes normally inherit the launcher's standard-user token. Windows itself or a child application can still offer UAC elevation. This launcher cannot guarantee that a chosen child program will never elevate.

Do not use compatibility settings or scheduled tasks that run this app as
administrator. Double-click and ordinary sign-in startup require no special setup.

## Dependency advisory exceptions
[`deny.toml`](deny.toml) evaluates only the shipped `x86_64-pc-windows-msvc`
target. `cargo audit` checks every platform in `Cargo.lock`, so it also reports
Linux/BSD-only crates (for example `glib`, `zvariant`, `zbus_names`) that are
not compiled into the Windows app. The following advisories apply to the Windows
build and are accepted. Each exception is limited to the crate that pulls it in
today, so a new dependent still fails `cargo deny check`.

| Advisory | Crate | Pulled in by | Decision |
|---|---|---|---|
| [RUSTSEC-2026-0543](https://rustsec.org/advisories/RUSTSEC-2026-0543) (unmaintained) | `chrono` | Slint (`i-slint-core`) | Accepted. It is a required dependency of the UI toolkit with no replacement we can select. It handles date/time formatting for the UI, not configuration or launch input. Remove the exception when Slint drops it. |
| [RUSTSEC-2024-0449](https://rustsec.org/advisories/RUSTSEC-2024-0449) (unmaintained) | `unsafe-libyaml` | `serde_yaml_ng` (direct) | Accepted. It parses only the user's own config, which is already trusted per-user state (see above) and is size-capped before parsing. Replacing it means changing the YAML library, which needs config-compatibility testing. Re-evaluate if a vulnerability is published or a maintained parser becomes a drop-in replacement. |
| [RUSTSEC-2026-0441](https://rustsec.org/advisories/RUSTSEC-2026-0441) (unmaintained) | `pin-utils` | Slint build tooling (`spin_on`) | Accepted. It runs only at compile time and is not part of the shipped binary. |

These are maintenance warnings, not known vulnerabilities. Any vulnerability
advisory still fails both `cargo audit` and `cargo deny check`.

## Release controls
Action implementations are pinned to immutable commits. Build jobs have a
read-only token and do not persist checkout credentials. The separate release publication job gets write access but never executes the built executable or checks out application code. This reduces exposure; it does not protect against a malicious maintainer, compromised dependency/compiler, or improperly configured repository permissions. See [release setup](docs/RELEASING.md) for branch/tag rules, dependency review, and signing limitations.
