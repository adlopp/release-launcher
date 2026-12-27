# Release Launcher

A small self-updating launcher for Windows, written in C# / .NET 8 (WinForms).
It keeps a program up to date from its GitHub Releases and then opens it.

The interface is in Spanish. It started as the updater of a non-profit fan game
and was later made generic: point `launcher_config.json` at any public GitHub
repository that publishes release `.zip` files.

## What it does

1. Reads `version.txt` next to `Launcher.exe` (the installed version).
2. Asks GitHub for the latest release of the configured repository.
3. If there is a newer version, shows the release notes and an update button.
4. Downloads the update, verifies its SHA-256 (when a `manifest.json` provides
   it), extracts it and copies only the files that differ.
5. Writes the new `version.txt` and opens the program.

If GitHub cannot be reached, the installed version can still be opened.

### Partial updates

A release can include a delta `.zip` with only the files that changed since a
base version. It is used when the installed version is that base or newer. After
applying it, the launcher checks the installation against `files.json`; if
anything does not match, it falls back to the full package.

### Updating itself

A new `Launcher.exe` is saved as `Launcher.exe.new` and swapped in the next time
the launcher starts, because a running single-file executable cannot be replaced
safely.

### Files it never overwrites

`version.txt`, `launcher_config.json` and `launcher.log`.

## Configuration

`launcher_config.json` sits next to `Launcher.exe` (`//` comments are allowed):

| Key | Purpose |
|---|---|
| `repoOwner`, `repoName` | GitHub repository that publishes the releases. Required. |
| `appName` | Name shown in the window title. |
| `appExe` | Program to open. |
| `assetPattern` | Which `.zip` to download when there is no `manifest.json`. |
| `manifestAsset` | Name of the optional manifest. |
| `includePrereleases` | Also consider pre-releases. |
| `autoLaunchWhenUpToDate` | Open the program straight away if it is up to date. |
| `allowSkipUpdate` | Allow opening the program without updating. |
| `apiBaseUrl` | GitHub API address. Optional; for GitHub Enterprise or local testing. |

If a `.zip` contains a single top-level folder, its contents are treated as the
program's root.

## Optional `manifest.json`

Attach it to the release to enable hash checks, deletions and partial updates:

```json
{
  "version": "1.1.0",
  "mandatory": false,
  "notes": "- What changed",
  "package": { "asset": "MyApp-1.1.0.zip", "sha256": "...", "size": 123 },
  "delete": ["old/file.txt"],
  "delta": { "fromVersion": "1.0.0", "asset": "MyApp-1.1.0-delta.zip", "sha256": "...", "size": 12 },
  "files": { "asset": "files.json", "sha256": "...", "size": 34 }
}
```

`files.json` lists every file of the new version:

```json
{
  "version": "1.1.0",
  "files": { "data/a.txt": { "sha256": "...", "size": 10 } },
  "deleted": ["data/old.txt"]
}
```

## Security

- Never asks for administrator rights (see [`app.manifest`](app.manifest)), so
  the program must live in a folder the user can write to.
- Paths in the deletion lists that point outside the program folder are ignored.
- No telemetry and no registry access.

## Build

Requires the .NET 8 SDK (`winget install Microsoft.DotNet.SDK.8`):

```powershell
.\build.ps1        # -> dist\Launcher.exe   (self-contained, single file, win-x64)
```

[`build-sign.yml`](.github/workflows/build-sign.yml) is a template for signing
builds with [SignPath](https://signpath.org). It needs your own SignPath details
before it can run.

## License

MIT. See [LICENSE](LICENSE).
