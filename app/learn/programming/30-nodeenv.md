<!-- ramani: app/learn/programming/30-nodeenv.md -->
⬅️ [Back to Tooling Notes](README.md)

---

# nodeenv — Node.js Virtual Environments

## Contents

- [What Is nodeenv?](#what-is-nodeenv)
- [Why Use nodeenv?](#why-use-nodeenv)
- [Installation](#installation)
  - [Global Installation](#global-installation)
  - [Inside a Python Virtual Environment](#inside-a-python-virtual-environment)
  - [From Source](#from-source)
- [Basic Usage](#basic-usage)
  - [Create an Environment](#create-an-environment)
  - [Activate and Deactivate](#activate-and-deactivate)
  - [List Available Node.js Versions](#list-available-nodejs-versions)
- [Advanced Usage](#advanced-usage)
  - [Installing a Specific Node.js Version](#installing-a-specific-nodejs-version)
  - [Using the Latest LTS Release](#using-the-latest-lts-release)
  - [Using the System-Wide Node.js](#using-the-system-wide-nodejs)
  - [Installing from Source vs Prebuilt](#installing-from-source-vs-prebuilt)
  - [Installing from a Mirror](#installing-from-a-mirror)
  - [Integration with Python virtualenv](#integration-with-python-virtualenv)
  - [Requirements Files](#requirements-files)
  - [Freezing Installed Packages](#freezing-installed-packages)
  - [Updating an Existing Environment](#updating-an-existing-environment)
  - [Force-Overwriting an Existing Environment](#force-overwriting-an-existing-environment)
  - [Custom Prompt Prefix](#custom-prompt-prefix)
  - [Calling Node Without Activating](#calling-node-without-activating)
- [Command Line Options Reference](#command-line-options-reference)
- [Configuration File](#configuration-file)
- [Alternatives Comparison](#alternatives-comparison)
- [Quick Reference](#quick-reference)
- [References](#references)

---

## What Is nodeenv?

`nodeenv` is a Python tool that creates isolated Node.js environments — the Node.js equivalent of Python's `virtualenv`. Each environment:

- Has its own Node.js installation and version
- Has its own `npm` and globally installed packages
- Does not share anything with other nodeenv environments or the system Node.js
- Can optionally be embedded inside an existing Python `virtualenv`

```
System
├── Python virtualenv (venv)          ← isolates Python packages
└── nodeenv environment               ← isolates Node.js + npm packages
     ├── node (specific version)
     ├── npm (specific version)
     └── global npm packages (express, typescript, etc.)
```

[↑ Back to Contents](#contents)

---

## Why Use nodeenv?

- **Version pinning** — run a project against a specific Node.js version without touching your system Node
- **Isolation** — different projects can have different global npm packages without conflicts
- **Reproducibility** — requirements files let you recreate an environment exactly
- **Python interop** — integrates cleanly with `virtualenv` so one `activate` handles both Python and Node.js
- **No root required** — everything installs in a local directory you own

[↑ Back to Contents](#contents)

---

## Installation

### Global Installation

```bash
pip install nodeenv
```

Verify:

```bash
nodeenv --version
```

### Inside a Python Virtual Environment

The most common pattern — install nodeenv into a Python virtual environment, then layer a Node.js environment on top of it:

```bash
# Create and activate a Python virtual environment
python -m venv env
source env/bin/activate          # Linux/macOS
# env\Scripts\activate           # Windows

# Install nodeenv inside it
pip install nodeenv

# Confirm
nodeenv --version
```

### From Source

If you need the latest unreleased version:

```bash
git clone https://github.com/ekalinin/nodeenv.git
cd nodeenv
pip install -e .
```

Or install directly from GitHub with pip:

```bash
pip install -e git+https://github.com/ekalinin/nodeenv.git#egg=nodeenv
```

[↑ Back to Contents](#contents)

---

## Basic Usage

### Create an Environment

```bash
nodeenv env
```

This creates a directory called `env` containing a full Node.js installation. The name `env` is just a convention — use any name you like.

### Activate and Deactivate

```bash
# Activate
source env/bin/activate          # Linux/macOS
# env\Scripts\activate           # Windows

# Verify versions
(env) $ node -v
(env) $ npm -v

# Deactivate — note: different command from Python's deactivate
(env) $ deactivate_node
```

When active, `node`, `npm`, and all globally installed npm packages inside the environment take priority over any system-level ones.

### List Available Node.js Versions

```bash
nodeenv --list
```

This fetches and displays all versions available from the Node.js release server.

[↑ Back to Contents](#contents)

---

## Advanced Usage

### Installing a Specific Node.js Version

```bash
nodeenv --node=22.11.0 env
```

You can look up available versions with `nodeenv --list` first.

### Using the Latest LTS Release

```bash
nodeenv --node=lts env
```

`lts` always resolves to the current Long-Term Support version — the safest choice for production use.

### Using the System-Wide Node.js

If you already have Node.js installed globally and just want npm isolation:

```bash
nodeenv --node=system env
```

This wraps the system Node.js rather than downloading a new one, so activation gives you isolated npm packages without a separate Node.js installation.

### Installing from Source vs Prebuilt

By default, nodeenv installs a **prebuilt binary** (much faster):

```bash
nodeenv --node=22.11.0 --prebuilt env    # default — downloads a compiled binary
nodeenv --node=22.11.0 --source env      # compiles from source (Unix only)
```

Build time comparison for the same version:

```
Prebuilt:  ~7 seconds
Source:    ~4 minutes
```

Compiling from source is only necessary when you need non-standard build options (e.g., `--without-ssl`, `--debug`, `--profile`).

### Installing from a Mirror

Useful in restricted network environments:

```bash
nodeenv --node=22.11.0 --mirror=https://npm.taobao.org/mirrors/node env
```

The mirror URL should serve the same directory structure as `https://nodejs.org/dist/`.

### Integration with Python virtualenv

nodeenv can be layered into an existing Python virtual environment so that a single `activate` sets up both Python and Node.js:

```bash
# Create and activate a Python virtualenv
python -m venv my_env
source my_env/bin/activate

# Integrate nodeenv INTO the active Python virtualenv
(my_env) $ nodeenv -p

# Now both Python and Node.js are available
(my_env) $ python --version
(my_env) $ node --version
(my_env) $ npm install -g typescript
```

The `-p` / `--python-virtualenv` flag tells nodeenv to use the currently active Python environment as its target rather than creating a new directory.

### Requirements Files

Requirements files list npm packages (with optional pinned versions) that should be installed into the environment:

```
# requirements.txt
express@4.18.2
typescript@5.3.3
nodemon@3.0.2
```

Install from a requirements file during environment creation:

```bash
nodeenv --node=22.11.0 --requirements=requirements.txt env
```

Or install into an existing activated environment:

```bash
source env/bin/activate
(env) $ npm install -g express typescript nodemon
```

### Freezing Installed Packages

Generate a requirements file from the currently installed global npm packages:

```bash
source env/bin/activate

# Freeze globally installed packages
(env) $ freeze requirements.txt

# Freeze locally installed packages (in the current directory)
(env) $ freeze -l requirements.txt
```

This is the nodeenv equivalent of `pip freeze > requirements.txt`.

### Updating an Existing Environment

Install or update packages in an already-activated environment without reinstalling Node.js:

```bash
source env/bin/activate
(env) $ nodeenv --requirements=requirements.txt --update env
```

`--update` skips re-downloading Node.js and only processes the requirements file.

### Force-Overwriting an Existing Environment

If the target directory already exists and you want to overwrite it:

```bash
nodeenv --node=22.11.0 --requirements=requirements.txt --force env
```

Without `--force`, nodeenv will refuse to install into a non-empty directory.

### Custom Prompt Prefix

Change the shell prompt prefix shown when the environment is active:

```bash
nodeenv --node=22.11.0 --prompt="(myproject)" env
# shell prompt becomes: (myproject) $
```

### Calling Node Without Activating

Each nodeenv environment includes a shim script so you can call node directly without activating:

```bash
./env/bin/shim --version      # runs node from inside the environment
./env/bin/shim app.js         # runs app.js using the environment's node
```

Useful in scripts and CI pipelines where you don't want to source an activate script.

[↑ Back to Contents](#contents)

---

## Command Line Options Reference

### Basic Options

| Option                           | Description                                                                                           |
| -------------------------------- | ----------------------------------------------------------------------------------------------------- |
| `-n VERSION`, `--node=VERSION`   | Node.js version to install. Accepts a version number, `latest`, `lts`, or `system`. Default: `latest` |
| `-l`, `--list`                   | List all available Node.js versions                                                                   |
| `-p`, `--python-virtualenv`      | Install into the currently active Python virtualenv                                                   |
| `-r FILE`, `--requirements=FILE` | Install npm packages listed in the given file                                                         |
| `--prompt=PROMPT`                | Custom shell prompt prefix when environment is active                                                 |
| `--force`                        | Allow installation into a pre-existing directory                                                      |
| `--update`                       | Update npm packages without reinstalling Node.js                                                      |

### Installation Options

| Option              | Description                                                     |
| ------------------- | --------------------------------------------------------------- |
| `--prebuilt`        | Install Node.js from a prebuilt binary. Default and recommended |
| `--source`          | Compile Node.js from source (Unix only)                         |
| `--mirror=URL`      | Download from an alternative mirror instead of nodejs.org       |
| `-c`, `--clean-src` | Delete the `src/` directory after a source build                |

### NPM Options

| Option           | Description                                                                                           |
| ---------------- | ----------------------------------------------------------------------------------------------------- |
| `--npm=VERSION`  | npm version to use. Default: `latest`                                                                 |
| `--with-npm`     | Install npm into the environment. Required for Node.js < 0.6.3; modern Node bundles npm automatically |
| `--no-npm-clean` | Skip the npm 0.x cleanup step                                                                         |

### Compilation Options (Unix Only)

| Option                   | Description                                                 |
| ------------------------ | ----------------------------------------------------------- |
| `-j N`, `--jobs=N`       | Number of parallel make jobs during compilation. Default: 2 |
| `--load-average=LOAD`    | Maximum load average for parallel compilation               |
| `-m PATH`, `--make=PATH` | Path to the `make` binary                                   |
| `--without-ssl`          | Build Node.js without SSL support                           |
| `--debug`                | Build a debug variant of Node.js                            |
| `--profile`              | Enable profiling in the Node.js build                       |

### Other Options

| Option                          | Description                                                         |
| ------------------------------- | ------------------------------------------------------------------- |
| `-v`, `--verbose`               | Verbose output                                                      |
| `-q`, `--quiet`                 | Suppress all output                                                 |
| `-C FILE`, `--config-file=FILE` | Load an alternative config file. Pass `""` to ignore `~/.nodeenvrc` |
| `--ignore_ssl_certs`            | Ignore SSL certificate errors when downloading. **Unsafe**          |
| `--version`                     | Show nodeenv version and exit                                       |

[↑ Back to Contents](#contents)

---

## Configuration File

You can persist default options in `~/.nodeenvrc` so you don't have to repeat common flags. The file uses INI format:

```ini
[nodeenv]
node = lts
npm = latest
with_npm = False
jobs = 4
without_ssl = False
debug = False
profile = False
make = make
prebuilt = True
ignore_ssl_certs = False
mirror = None
```

Any option set here becomes the new default. Command-line flags always override the config file.

To ignore the config file for a single run:

```bash
nodeenv -C "" env
```

[↑ Back to Contents](#contents)

---

## Alternatives Comparison

| Tool        | Where envs are stored    | Windows support       | Per-project isolation             | Python interop                   |
| ----------- | ------------------------ | --------------------- | --------------------------------- | -------------------------------- |
| **nodeenv** | Any directory you choose | Yes                   | Yes                               | Yes (integrates with virtualenv) |
| **nvm**     | `~/.nvm/`                | No (POSIX shell only) | No (per-version, not per-project) | No                               |
| **nave**    | `~/.nave/`               | No (POSIX shell only) | Partial (per version + name)      | No                               |
| **volta**   | `~/.volta/`              | Yes                   | Yes (via `package.json`)          | No                               |
| **fnm**     | `~/.fnm/`                | Yes                   | Yes (via `.node-version`)         | No                               |

**When to choose nodeenv:**

- You are already using Python `virtualenv` and want a single environment for both stacks
- You need Windows support
- You want the environment directory to live alongside your project files (not in a global store)
- You need to pin and reproduce exact npm package versions via a requirements file

[↑ Back to Contents](#contents)

---

## Quick Reference

### Common workflow — standalone Node.js environment

```bash
# Create and activate
nodeenv --node=lts env
source env/bin/activate

# Install packages
(env) $ npm install -g typescript nodemon

# Save the package list
(env) $ freeze requirements.txt

# Deactivate
(env) $ deactivate_node

# Recreate later from requirements
nodeenv --node=lts --requirements=requirements.txt env-copy
```

### Common workflow — Python + Node.js together

```bash
# Create Python virtualenv
python -m venv env
source env/bin/activate

# Install Python deps
(env) $ pip install -r requirements.txt

# Layer nodeenv into the same environment
(env) $ pip install nodeenv
(env) $ nodeenv -p --node=lts

# Both Python and Node.js are now available in one activation
(env) $ python --version
(env) $ node --version
(env) $ npm install -g typescript
```

### Common mistakes

| Mistake                                                        | Why It's Wrong                                    | Correct Approach                                                  |
| -------------------------------------------------------------- | ------------------------------------------------- | ----------------------------------------------------------------- |
| Using `deactivate` to exit nodeenv                             | nodeenv uses a different command                  | Use `deactivate_node`                                             |
| Expecting `source env/bin/activate` to work on Windows         | Bash syntax, not PowerShell                       | Use `env\Scripts\activate` on Windows                             |
| Installing into a non-empty directory without `--force`        | nodeenv will refuse                               | Pass `--force` to overwrite                                       |
| Assuming npm packages persist after recreating the environment | Each new environment starts empty                 | Use `freeze` + `--requirements` to restore them                   |
| Using `--source` when `--prebuilt` is available                | Source compilation takes ~4 minutes vs ~7 seconds | Use `--prebuilt` (the default) unless you need custom build flags |
| Forgetting `-p` when integrating with Python virtualenv        | Creates a separate directory instead of merging   | Always pass `-p` when a Python virtualenv is already active       |
| Using `--ignore_ssl_certs` in production                       | Disables SSL verification                         | Fix certificate issues properly; never disable SSL in production  |

[↑ Back to Contents](#contents)

---

## References

- https://github.com/ekalinin/nodeenv
- https://ekalinin.github.io/nodeenv/
- https://pypi.org/project/nodeenv/
- https://nodejs.org/en/about/previous-releases (Node.js release schedule — for choosing LTS vs current)
