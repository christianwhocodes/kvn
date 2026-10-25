<!-- ramani: app/learn/tooling/windows.md -->
⬅️ [Back to Tooling Notes](README.md)

---

## Setting Up a Programming Environment in Windows

---

### Table of Contents

1. [Create a Dev Drive](#1-create-a-dev-drive)
2. [uv Environment Variables](#2-uv-environment-variables)
3. [npm Environment Variables](#3-npm-environment-variables)
4. [Install winget Packages](#4-install-winget-packages)

---

<!-- ================================================================
     1. CREATE A DEV DRIVE
     ================================================================ -->

### 1. Create a Dev Drive

[↑ Back to Table of Contents](#table-of-contents)

Settings → System → Storage → Disks & volumes → Create Dev Drive.

- Keep **projects, package caches and tool installs on the Dev Drive** (here `D:\`).
- Package managers that hardlink from a cache (uv) fall back to slow full copies if the cache and the install target are on different drives.

All the variables below are set **before** the winget installs, in normal (non-admin) PowerShell. `"User"` scopes them to your account and persists across restarts. Reopen the terminal for them to take effect.

---

<!-- ================================================================
     2. UV ENVIRONMENT VARIABLES
     ================================================================ -->

### 2. uv Environment Variables

[↑ Back to Table of Contents](#table-of-contents)

| Variable | Purpose |
| --- | --- |
| `UV_CACHE_DIR` | Package cache |
| `UV_PYTHON_INSTALL_DIR` | uv-managed Python installs |
| `UV_TOOL_DIR` | Environments for `uv tool install` |

```powershell
[Environment]::SetEnvironmentVariable("UV_PYTHON_INSTALL_DIR", "D:\.packages\uv\python", "User")
[Environment]::SetEnvironmentVariable("UV_CACHE_DIR", "D:\.packages\uv\cache", "User")
[Environment]::SetEnvironmentVariable("UV_TOOL_DIR", "D:\.packages\uv\tools", "User")
```

Set these **before** creating projects or installing tools. Existing venvs and tools point at the old paths and must be recreated if moved.

**Why all three on the Dev Drive:** uv hardlinks packages from the cache into `.venv` and tool environments. Cache and targets on different drives trigger the hardlink warning. `UV_PYTHON_INSTALL_DIR` isn't needed for the warning, but keeps Pythons off `C:`.

**After installing uv**, verify in a new terminal:

```powershell
uv cache dir
uv python dir
uv tool dir
```

If `uv` isn't found on PATH:

```powershell
uv tool update-shell
```

**Fallback:** if cache and projects can't share a drive, silence the warning with `link-mode = "copy"` in `%APPDATA%\uv\uv.toml` (user-level config). Slower than hardlinks, so skip it when everything is on one drive.

---

<!-- ================================================================
     3. NPM ENVIRONMENT VARIABLES
     ================================================================ -->

### 3. npm Environment Variables

[↑ Back to Table of Contents](#table-of-contents)

npm maps any `npm_config_<setting>` variable to the matching config setting.

| Variable | Purpose | Default on Windows |
| --- | --- | --- |
| `npm_config_cache` | Package cache | `%AppData%\npm-cache` |
| `npm_config_prefix` | Global installs (`npm i -g`) | `%AppData%\npm` |

```powershell
[Environment]::SetEnvironmentVariable("npm_config_cache", "D:\.packages\npm\cache", "User")
[Environment]::SetEnvironmentVariable("npm_config_prefix", "D:\.packages\npm\global", "User")
```

Add the prefix folder to PATH (global executables are linked directly into it on Windows):

```powershell
$p = [Environment]::GetEnvironmentVariable("Path", "User")
[Environment]::SetEnvironmentVariable("Path", "$p;D:\.packages\npm\global", "User")
```

Set the prefix **before** installing any global packages, or reinstall them afterwards.

**After installing Node**, verify in a new terminal:

```powershell
npm config get cache
npm config get prefix
```

Notes:

- Env vars override `.npmrc`. Equivalent: `npm config set cache "<path>" --global`.
- npm copies packages into `node_modules` (no hardlinks), so there's no cross-drive warning. The main speed win is keeping **projects** on the Dev Drive.
- The old cache isn't moved. Delete `%AppData%\npm-cache` once the new one works.
- pnpm (if used later) hardlinks from its store, so keep its `store-dir` on the Dev Drive too.

---

<!-- ================================================================
     4. INSTALL WINGET PACKAGES
     ================================================================ -->

### 4. Install winget Packages

[↑ Back to Table of Contents](#table-of-contents)

Install all tools via [winget](https://learn.microsoft.com/en-us/windows/package-manager/winget/). Do this **after** setting the variables above so uv and npm use the Dev Drive from the start:

```sh
winget install --source winget --id Microsoft.WindowsTerminal
winget install --source winget --id Microsoft.PowerShell
winget install --source winget --id Microsoft.Edge
winget install --source winget --id BurntSushi.ripgrep.MSVC
winget install --source winget --id Neovim.Neovim
winget install --source winget --id Git.Git
winget install --source winget --id astral-sh.uv
winget install --source winget --id OpenJS.NodeJS
winget install --source winget --id TailwindLabs.TailwindCSS
winget install --source winget --id PostgreSQL.PostgreSQL.18
winget install --source winget --id nginxinc.nginx
```

`astral-sh.uv` and `OpenJS.NodeJS` have extra setup in sections [2](#2-uv-environment-variables) and [3](#3-npm-environment-variables).

[↑ Back to Table of Contents](#table-of-contents)
