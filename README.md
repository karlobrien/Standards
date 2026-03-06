# Standards

Shared standards submodule for .NET projects. Contains:

| File | Purpose |
|---|---|
| `CLAUDE.md` | Claude Code instructions — coding conventions, build commands, workflow rules |
| `.editorconfig` | Editor formatting rules and Roslyn analyzer severity overrides |
| `Directory.Build.props` | MSBuild properties: nullable, warnings-as-errors, deterministic builds |
| `global.json` | .NET SDK version pin with roll-forward policy |
| `nuget.config` | NuGet package sources and source mapping |

---

## Adding to a project

```bash
# From the root of your consuming repo
git submodule add <this-repo-url> standards
git submodule update --init --recursive
```

This creates a `standards/` folder tracked as a submodule.

---

## Wiring up the files

Each file needs to be referenced or symlinked from the repo root so that tools pick it up automatically.

### CLAUDE.md

Symlink or copy to your repo root:

```bash
# Linux / macOS
ln -s standards/CLAUDE.md CLAUDE.md

# Windows (PowerShell, run as admin or with Developer Mode enabled)
New-Item -ItemType SymbolicLink -Path CLAUDE.md -Target standards\CLAUDE.md
```

Claude Code reads `CLAUDE.md` from the project root automatically.

### .editorconfig

Symlink to your repo root so IDEs and `dotnet format` pick it up:

```bash
# Linux / macOS
ln -s standards/.editorconfig .editorconfig

# Windows (PowerShell)
New-Item -ItemType SymbolicLink -Path .editorconfig -Target standards\.editorconfig
```

If your project already has an `.editorconfig`, merge the relevant sections or replace it with a symlink.

### Directory.Build.props

Symlink to your repo root so MSBuild picks it up for every project in the tree:

```bash
# Linux / macOS
ln -s standards/Directory.Build.props Directory.Build.props

# Windows (PowerShell)
New-Item -ItemType SymbolicLink -Path Directory.Build.props -Target standards\Directory.Build.props
```

If your repo already has a `Directory.Build.props`, import the shared one from it:

```xml
<Project>
  <Import Project="standards/Directory.Build.props" />

  <!-- repo-specific overrides below -->
</Project>
```

### global.json

Symlink to your repo root:

```bash
# Linux / macOS
ln -s standards/global.json global.json

# Windows (PowerShell)
New-Item -ItemType SymbolicLink -Path global.json -Target standards\global.json
```

Update the `version` field to the SDK your projects require. The `rollForward: latestMinor`
policy means any newer minor SDK in the same major band is accepted.

### nuget.config

Symlink to your repo root:

```bash
# Linux / macOS
ln -s standards/nuget.config nuget.config

# Windows (PowerShell)
New-Item -ItemType SymbolicLink -Path nuget.config -Target standards\nuget.config
```

Uncomment the internal feed blocks if your organisation uses a private NuGet feed.

---

## Updating the submodule

To pull the latest standards into a consuming repo:

```bash
git submodule update --remote --merge standards
git add standards
git commit -m "chore: update standards submodule"
```

To pin a specific commit instead of tracking `main`:

```bash
cd standards
git checkout <commit-sha>
cd ..
git add standards
git commit -m "chore: pin standards to <commit-sha>"
```

---

## Cloning a repo that uses this submodule

```bash
git clone --recurse-submodules <repo-url>

# Or if already cloned without --recurse-submodules:
git submodule update --init --recursive
```
