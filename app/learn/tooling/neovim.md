<!-- ramani: app/learn/tooling/neovim.md -->
⬅️ [Back to Tooling Notes](README.md)

---

## Neovim Reference Notes

A comprehensive beginner's guide to Neovim — covering everything from first launch to a full Python/HTML/CSS/Markdown/SQL IDE setup.

---

### The Big Idea — Why Neovim?

Neovim is a **keyboard-driven** text editor. The core idea: your hands never leave the home row. Instead of reaching for a mouse or memorising GUI menus, every action — moving, selecting, editing, searching, file management — is a keypress.

The learning curve is real, but it pays off. Once the key bindings are muscle memory, editing feels faster than anything you've used before.

> **VSCode vs Neovim mindset:** In VSCode you _click_ where you want to go. In Neovim you _describe_ where you want to go. `3w` means "move forward 3 words". `diw` means "delete inside word". `ci"` means "change inside quotes". It reads almost like English.

---

### Table of Contents

1. [Installation](#1-installation)
2. [How to Open and Exit Neovim](#2-how-to-open-and-exit-neovim)
3. [The Four Modes](#3-the-four-modes)
4. [Moving Around (Navigation)](#4-moving-around-navigation)
5. [Editing Text](#5-editing-text)
6. [Selecting Text (Visual Mode)](#6-selecting-text-visual-mode)
7. [Searching and Replacing](#7-searching-and-replacing)
8. [Working with Files and Buffers](#8-working-with-files-and-buffers)
9. [Working with Windows and Splits](#9-working-with-windows-and-splits)
10. [The Command Line Mode](#10-the-command-line-mode)
11. [Undo, Redo, and Registers](#11-undo-redo-and-registers)
12. [Configuring Neovim (init.lua)](#12-configuring-neovim-initlua)
13. [Plugin Manager — lazy.nvim](#13-plugin-manager--lazynvim)
14. [Essential Plugins](#14-essential-plugins)
15. [LSP — Language Server Protocol](#15-lsp--language-server-protocol)
16. [Setting Up Your Languages](#16-setting-up-your-languages)
17. [VSCode Features and Their Neovim Equivalents](#17-vscode-features-and-their-neovim-equivalents)
18. [Useful Neovim-Specific Habits](#18-useful-neovim-specific-habits)
19. [Quick Reference Cheatsheet](#19-quick-reference-cheatsheet)

---

<!-- ================================================================
     1. INSTALLATION
     ================================================================ -->

### 1. Installation

[↑ Back to Table of Contents](#table-of-contents)

#### Prerequisites

> **Important:** The prerequisites below are only needed if you are **building Neovim from source**. If you are installing via `winget` (Windows) or `apt` (Linux/Kali) as shown below, no prerequisites are required — you are installing a pre-built binary.

| Prerequisite | Windows (source build only)                                      | Linux/Kali (source build only) |
| ------------ | ---------------------------------------------------------------- | ------------------------------ |
| C compiler   | Visual Studio 2017+ with "Desktop development with C++" workload | `gcc` (via `build-essential`)  |
| Build tools  | CMake, Ninja (bundled with VS)                                   | `cmake`, `ninja-build`         |
| Other        | —                                                                | `gettext`, `curl`, `git`       |

#### Installation commands

| Step           | Windows (PowerShell)                                | Linux / Kali (Bash)           |
| -------------- | --------------------------------------------------- | ----------------------------- |
| Install Neovim | `winget install --id Neovim.Neovim --source winget` | `sudo apt-get install neovim` |
| Verify install | `nvim --version`                                    | `nvim --version`              |

---

<!-- ================================================================
     2. HOW TO OPEN AND EXIT NEOVIM
     ================================================================ -->

### 2. How to Open and Exit Neovim

[↑ Back to Table of Contents](#table-of-contents)

#### Opening Neovim

```sh
# Open Neovim with no file
nvim

# Open a specific file
nvim index.html

# Open a specific file at a line number
nvim +42 main.py

# Open the current directory (file explorer)
nvim .
```

#### Exiting Neovim

This is famously the first thing beginners get stuck on. These are typed in **Normal mode** (press `Esc` first if unsure):

| Command | What it does                                      |
| ------- | ------------------------------------------------- |
| `:q`    | Quit (only works if there are no unsaved changes) |
| `:wq`   | Save (write) and quit                             |
| `:w`    | Save without quitting                             |
| `:q!`   | Force quit — discard all unsaved changes          |
| `:wqa`  | Save all open files and quit                      |
| `ZZ`    | Shortcut for `:wq` — save and quit                |
| `ZQ`    | Shortcut for `:q!` — quit without saving          |

> **Tip:** If you're ever stuck or something looks broken, press `Esc` a couple of times and then `:q!` to exit safely. You can always reopen the file.

---

<!-- ================================================================
     2. THE FOUR MODES
     ================================================================ -->

### 3. The Four Modes

[↑ Back to Table of Contents](#table-of-contents)

This is the single most important concept in Neovim. Unlike a normal editor, Neovim has **modes**. The same key does different things depending on the mode you're in.

| Mode        | What it's for                                        | How to enter              | Indicator         |
| ----------- | ---------------------------------------------------- | ------------------------- | ----------------- |
| **Normal**  | Moving around and giving commands                    | `Esc` from any other mode | `-- NORMAL --`    |
| **Insert**  | Typing text, just like a regular editor              | `i`, `a`, `o`, etc.       | `-- INSERT --`    |
| **Visual**  | Selecting text                                       | `v`, `V`, or `Ctrl+v`     | `-- VISUAL --`    |
| **Command** | Running editor commands (save, quit, search/replace) | `:` from Normal mode      | `:` at the bottom |

#### The Golden Rule

**Always know what mode you're in.** The mode is shown at the bottom-left of the screen. When in doubt, press `Esc` to get back to Normal mode.

#### Entering Insert Mode — multiple ways

| Key | Where it places the cursor before typing          |
| --- | ------------------------------------------------- |
| `i` | Before the cursor (insert here)                   |
| `a` | After the cursor (append)                         |
| `I` | At the start of the current line                  |
| `A` | At the end of the current line                    |
| `o` | On a new line below the current line              |
| `O` | On a new line above the current line              |
| `s` | Deletes the character under cursor, enters Insert |
| `S` | Deletes the whole line, enters Insert             |

> **Practical habit:** The most common keys to enter Insert mode are `i` (insert here), `a` (append after), `o` (open new line below), and `A` (append at end of line). You'll use all four constantly.

---

<!-- ================================================================
     3. MOVING AROUND (NAVIGATION)
     ================================================================ -->

### 4. Moving Around (Navigation)

[↑ Back to Table of Contents](#table-of-contents)

All movement is done in **Normal mode**. This is where Neovim really shines — you can navigate a file without touching the mouse.

#### Basic movement

| Key         | Movement                                   |
| ----------- | ------------------------------------------ |
| `h`         | Left one character                         |
| `l`         | Right one character                        |
| `j`         | Down one line                              |
| `k`         | Up one line                                |
| `w`         | Forward to the start of the next **w**ord  |
| `b`         | **B**ack to the start of the previous word |
| `e`         | Forward to the **e**nd of the current word |
| `0`         | Start of the line                          |
| `^`         | First non-blank character of the line      |
| `$`         | End of the line                            |
| `gg`        | Go to the first line of the file           |
| `G`         | Go to the last line of the file            |
| `:<number>` | Go to a specific line e.g. `:42`           |

> **Tip:** Arrow keys also work in Neovim, but training yourself to use `hjkl` means your hands never leave the home row. Most Neovim users disable arrow keys deliberately during learning.

#### Faster movement

| Key      | Movement                                              |
| -------- | ----------------------------------------------------- |
| `Ctrl+d` | Scroll down half a page                               |
| `Ctrl+u` | Scroll up half a page                                 |
| `Ctrl+f` | Scroll down a full page                               |
| `Ctrl+b` | Scroll up a full page                                 |
| `zz`     | Centre the screen on the current line                 |
| `zt`     | Move current line to the top of the screen            |
| `zb`     | Move current line to the bottom of the screen         |
| `%`      | Jump to the matching bracket/parenthesis              |
| `{`      | Jump to the previous empty line (paragraph)           |
| `}`      | Jump to the next empty line (paragraph)               |
| `H`      | Jump to the top of the visible screen (**H**igh)      |
| `M`      | Jump to the middle of the visible screen (**M**iddle) |
| `L`      | Jump to the bottom of the visible screen (**L**ow)    |

#### Jump navigation

| Key      | What it does                                            |
| -------- | ------------------------------------------------------- |
| `Ctrl+o` | Jump back to where you were (previous position)         |
| `Ctrl+i` | Jump forward (undo a `Ctrl+o`)                          |
| `''`     | (Two single quotes) Jump to where you last jumped from  |
| `fx`     | Jump **f**orward to the next occurrence of character x  |
| `Fx`     | Jump backward to the previous occurrence of character x |
| `tx`     | Jump to just before the next occurrence of x            |
| `Tx`     | Jump to just after the previous occurrence of x         |
| `;`      | Repeat the last `f`, `F`, `t`, or `T` motion            |
| `,`      | Repeat the last motion in the opposite direction        |

#### Counts (multipliers)

Any movement can be preceded by a number to repeat it:

```
5j     → move down 5 lines
3w     → jump forward 3 words
10k    → move up 10 lines
2}     → jump forward 2 paragraphs
```

---

<!-- ================================================================
     4. EDITING TEXT
     ================================================================ -->

### 5. Editing Text

[↑ Back to Table of Contents](#table-of-contents)

All editing commands are used in **Normal mode** (except actually typing text, which is Insert mode).

#### Deleting

| Command | What it deletes                                                |
| ------- | -------------------------------------------------------------- |
| `x`     | Deletes the character under the cursor                         |
| `dd`    | Deletes the entire current line                                |
| `dw`    | Deletes from cursor to the end of the word                     |
| `d$`    | Deletes from cursor to the end of the line                     |
| `d0`    | Deletes from cursor to the start of the line                   |
| `dG`    | Deletes from the current line to the end of the file           |
| `dgg`   | Deletes from the current line to the top of the file           |
| `diw`   | Deletes the word under cursor (**d**elete **i**nside **w**ord) |
| `di"`   | Deletes everything inside the nearest `"..."` quotes           |
| `di(`   | Deletes everything inside the nearest `(...)`                  |
| `di{`   | Deletes everything inside the nearest `{...}`                  |
| `3dd`   | Deletes 3 lines                                                |

#### Changing (delete + enter Insert mode)

`c` works just like `d` but drops you into Insert mode after:

| Command | What it does                                  |
| ------- | --------------------------------------------- |
| `cc`    | Deletes the whole line and enters Insert      |
| `cw`    | Deletes to the end of the word, enters Insert |
| `c$`    | Deletes to the end of the line, enters Insert |
| `ciw`   | Deletes the word under cursor, enters Insert  |
| `ci"`   | Deletes inside quotes, enters Insert          |
| `ci(`   | Deletes inside parentheses, enters Insert     |

#### Copying (yanking) and Pasting

In Neovim, "yank" means copy. The clipboard-like storage is called a **register**.

| Command | What it does                             |
| ------- | ---------------------------------------- |
| `yy`    | Yanks (copies) the entire current line   |
| `yw`    | Yanks from cursor to the end of the word |
| `yiw`   | Yanks the word under cursor              |
| `y$`    | Yanks from cursor to the end of the line |
| `3yy`   | Yanks 3 lines                            |
| `p`     | Pastes after the cursor                  |
| `P`     | Pastes before the cursor                 |

#### Copying, cutting, and pasting with the system clipboard

By default, Neovim's yank/delete/paste uses its own internal registers — separate from your OS clipboard. To interact with the system clipboard (so you can paste into a browser, VSCode, etc.), prefix the command with `"+`:

| Command | VSCode equivalent | What it does                                |
| ------- | ----------------- | ------------------------------------------- |
| `"+y`   | `Ctrl+C`          | Copy selection / motion to system clipboard |
| `"+yy`  | `Ctrl+C` (line)   | Copy entire line to system clipboard        |
| `"+d`   | `Ctrl+X`          | Cut to system clipboard                     |
| `"+dd`  | `Ctrl+X` (line)   | Cut entire line to system clipboard         |
| `"+p`   | `Ctrl+V`          | Paste from system clipboard                 |

> **With `clipboard = "unnamedplus"` in your `init.lua`** (which is in the starter config in section 11), plain `y`, `d`, and `p` already use the system clipboard by default — so you won't need the `"+` prefix at all. The `"+` commands are only needed if you're on a machine without that config set.

#### Other common edits

| Command  | What it does                                               |
| -------- | ---------------------------------------------------------- |
| `u`      | Undo                                                       |
| `Ctrl+r` | Redo                                                       |
| `r`      | Replace a single character (type the new character)        |
| `R`      | Enter Replace mode — overwrites characters as you type     |
| `~`      | Toggle the case of the character under cursor              |
| `guu`    | Lowercase the entire line                                  |
| `gUU`    | Uppercase the entire line                                  |
| `J`      | Join the current line with the line below                  |
| `.`      | **Repeat the last change** — one of the most powerful keys |

> **The dot command `.`** is incredibly powerful. If you just did `ciw` and typed a new word, pressing `.` on another word will do the exact same replacement. It lets you apply the same edit across a file rapidly.

#### Text objects — the secret of efficient editing

Text objects are used with `d`, `c`, `y` and let you operate on logical chunks:

| Object | Meaning                             | Example                       |
| ------ | ----------------------------------- | ----------------------------- |
| `iw`   | Inside word                         | `diw` → delete word           |
| `aw`   | A word (includes surrounding space) | `daw` → delete word + space   |
| `i"`   | Inside double quotes                | `ci"` → change inside quotes  |
| `i'`   | Inside single quotes                | `yi'` → copy inside quotes    |
| `i(`   | Inside parentheses                  | `di(` → delete inside `()`    |
| `i{`   | Inside curly braces                 | `ci{` → change inside `{}`    |
| `i[`   | Inside square brackets              | `yi[` → copy inside `[]`      |
| `it`   | Inside HTML/XML tag                 | `dit` → delete inside `<tag>` |
| `ip`   | Inside paragraph                    | `yip` → copy whole paragraph  |
| `is`   | Inside sentence                     | `dis` → delete sentence       |

> `i` = **i**nside (excludes the surrounding characters), `a` = **a**round (includes them).

---

<!-- ================================================================
     5. SELECTING TEXT (VISUAL MODE)
     ================================================================ -->

### 6. Selecting Text (Visual Mode)

[↑ Back to Table of Contents](#table-of-contents)

#### Three visual modes

| Key      | Mode             | What it selects             |
| -------- | ---------------- | --------------------------- |
| `v`      | Character visual | Character by character      |
| `V`      | Line visual      | Whole lines                 |
| `Ctrl+v` | Block visual     | A rectangular block of text |

#### Using visual mode

1. Press `v`, `V`, or `Ctrl+v` to enter Visual mode
2. Move the cursor to expand the selection (all normal movement keys work)
3. Apply an action:

| Key after selecting | Action                                |
| ------------------- | ------------------------------------- |
| `d`                 | Delete selection                      |
| `y`                 | Yank (copy) selection                 |
| `c`                 | Change (delete and enter Insert mode) |
| `>`                 | Indent selection to the right         |
| `<`                 | Unindent selection to the left        |
| `~`                 | Toggle case of selection              |
| `u`                 | Lowercase selection                   |
| `U`                 | Uppercase selection                   |

#### Block visual — powerful for multi-line edits

```
Ctrl+v  → select a column/block
I       → insert text at the start of every selected line
A       → append text at the end of every selected line
d       → delete the block
```

Example: add `# ` to the beginning of 5 lines to comment them out:

1. `Ctrl+v` → select the first character of each line (use `j` to expand down)
2. `I` → enter Insert mode
3. Type `# `
4. `Esc` → the text appears on all selected lines

---

<!-- ================================================================
     6. SEARCHING AND REPLACING
     ================================================================ -->

### 7. Searching and Replacing

[↑ Back to Table of Contents](#table-of-contents)

#### Searching

| Command    | What it does                                    |
| ---------- | ----------------------------------------------- |
| `/pattern` | Search forward for `pattern`                    |
| `?pattern` | Search backward for `pattern`                   |
| `n`        | Jump to the next match                          |
| `N`        | Jump to the previous match                      |
| `*`        | Search for the word under the cursor (forward)  |
| `#`        | Search for the word under the cursor (backward) |
| `:noh`     | Clear the search highlight                      |

> After typing `/` or `?`, press `Enter` to search, then `n`/`N` to cycle through matches.

#### Search and Replace

The format is: `:%s/find/replace/flags`

| Command             | What it does                                            |
| ------------------- | ------------------------------------------------------- |
| `:%s/old/new/g`     | Replace all occurrences of `old` with `new` in the file |
| `:%s/old/new/gc`    | Replace all, but **c**onfirm each one                   |
| `:%s/old/new/gi`    | Replace all, case-**i**nsensitive                       |
| `:s/old/new/g`      | Replace on the current line only                        |
| `:'<,'>s/old/new/g` | Replace within a visual selection (auto-inserted)       |
| `:%s/old/new/gI`    | Replace all, case-sensitive (capital I)                 |

> **Tip:** The `%` means the whole file. The `g` flag means "all occurrences on each line" (without it, only the first match per line is replaced).

---

<!-- ================================================================
     7. WORKING WITH FILES AND BUFFERS
     ================================================================ -->

### 8. Working with Files and Buffers

[↑ Back to Table of Contents](#table-of-contents)

#### What is a buffer?

In Neovim, every open file is a **buffer**. You can have many buffers open at once — they don't all need to be visible.

| Command             | What it does                                    |
| ------------------- | ----------------------------------------------- |
| `:e filename`       | Open (edit) a file into a new buffer            |
| `:ls` or `:buffers` | List all open buffers                           |
| `:bn`               | Go to the **n**ext buffer                       |
| `:bp`               | Go to the **p**revious buffer                   |
| `:b <name>`         | Jump to buffer by filename (tab-complete works) |
| `:b2`               | Jump to buffer number 2                         |
| `:bd`               | **D**elete (close) the current buffer           |
| `:bd!`              | Force-close a buffer with unsaved changes       |

#### File explorer — Netrw (built-in)

Neovim has a built-in file explorer called **Netrw**. Open it with:

```sh
nvim .          # open the current directory in Netrw
```

Or from inside Neovim:

```
:Ex             # open Netrw in the current window (Explore)
:Sex            # open Netrw in a horizontal split
:Vex            # open Netrw in a vertical split
```

Inside Netrw:

| Key     | Action                        |
| ------- | ----------------------------- |
| `Enter` | Open file or directory        |
| `-`     | Go up to the parent directory |
| `d`     | Create a new directory        |
| `%`     | Create a new file             |
| `R`     | Rename a file                 |
| `D`     | Delete a file                 |

> **Note:** Most Neovim users replace Netrw with a plugin like **neo-tree** or **nvim-tree**. See [Essential Plugins](#13-essential-plugins).

---

<!-- ================================================================
     8. WORKING WITH WINDOWS AND SPLITS
     ================================================================ -->

### 9. Working with Windows and Splits

[↑ Back to Table of Contents](#table-of-contents)

Neovim supports splitting your screen into multiple **windows** — similar to split-screen in VSCode.

#### Opening splits

| Command         | What it does                            |
| --------------- | --------------------------------------- |
| `:sp`           | Horizontal split (current file)         |
| `:vsp`          | Vertical split (current file)           |
| `:sp filename`  | Horizontal split, open a different file |
| `:vsp filename` | Vertical split, open a different file   |
| `Ctrl+w s`      | Shortcut: horizontal split              |
| `Ctrl+w v`      | Shortcut: vertical split                |

#### Navigating between splits

All window commands start with `Ctrl+w`:

| Key        | Movement                            |
| ---------- | ----------------------------------- |
| `Ctrl+w h` | Move to the window on the **left**  |
| `Ctrl+w l` | Move to the window on the **right** |
| `Ctrl+w j` | Move to the window **below**        |
| `Ctrl+w k` | Move to the window **above**        |
| `Ctrl+w w` | Cycle to the next window            |

#### Resizing splits

| Key        | Action                      |
| ---------- | --------------------------- |
| `Ctrl+w +` | Increase height             |
| `Ctrl+w -` | Decrease height             |
| `Ctrl+w >` | Increase width              |
| `Ctrl+w <` | Decrease width              |
| `Ctrl+w =` | Make all windows equal size |

#### Closing windows

| Command    | Action                                              |
| ---------- | --------------------------------------------------- |
| `:q`       | Close the current window                            |
| `Ctrl+w q` | Close the current window                            |
| `Ctrl+w o` | Close all other windows (keep only the current one) |

> **Tabs also exist** in Neovim (`:tabnew`, `gt`/`gT` to switch), but most modern Neovim setups use a bufferline plugin instead, which feels more like VSCode tabs.

---

<!-- ================================================================
     9. THE COMMAND LINE MODE
     ================================================================ -->

### 10. The Command Line Mode

[↑ Back to Table of Contents](#table-of-contents)

Press `:` in Normal mode to enter Command mode. A `:` appears at the bottom of the screen.

| Command         | What it does                                        |
| --------------- | --------------------------------------------------- |
| `:w`            | Save the file                                       |
| `:w filename`   | Save as a new filename                              |
| `:q`            | Quit                                                |
| `:wq`           | Save and quit                                       |
| `:q!`           | Quit without saving                                 |
| `:e!`           | Reload the file from disk (discard unsaved changes) |
| `:set number`   | Show line numbers                                   |
| `:set nonumber` | Hide line numbers                                   |
| `:set wrap`     | Enable line wrapping                                |
| `:set nowrap`   | Disable line wrapping                               |
| `:syntax on`    | Enable syntax highlighting                          |
| `:%y`           | Yank (copy) the entire file                         |
| `:!<cmd>`       | Run a shell command (e.g. `:!python3 main.py`)      |
| `:help <topic>` | Open Neovim's built-in help (e.g. `:help dd`)       |

> **Tab-completion** works in command mode — type part of a command and press `Tab` to see options. This is very useful when opening files with `:e`.

---

<!-- ================================================================
     10. UNDO, REDO, AND REGISTERS
     ================================================================ -->

### 11. Undo, Redo, and Registers

[↑ Back to Table of Contents](#table-of-contents)

#### Undo and redo

| Key      | Action                  |
| -------- | ----------------------- |
| `u`      | Undo the last change    |
| `Ctrl+r` | Redo (undo an undo)     |
| `5u`     | Undo the last 5 changes |
| `:u5`    | Undo to change number 5 |

> Neovim keeps a full **undo tree** — if you undo several steps and then make a new edit, both branches of history are preserved. The plugin `undotree` can visualise this.

#### Registers — Neovim's clipboard system

When you `d`, `y`, or `c` something, it goes into a **register**. By default it's the unnamed register `"`.

| Command | What it does                                                   |
| ------- | -------------------------------------------------------------- |
| `"ay`   | Yank into register `a`                                         |
| `"ap`   | Paste from register `a`                                        |
| `"+y`   | Yank to the **system clipboard** (share with OS)               |
| `"+p`   | Paste from the **system clipboard**                            |
| `"0p`   | Paste the last yanked text (register 0, unaffected by deletes) |
| `:reg`  | Show all current registers and their contents                  |

> **Common issue:** You yank some text, then delete something else, and your yank is gone. This happens because `d` also writes to the unnamed register. Solution: yank into a named register with `"ay`, then paste with `"ap`. Or use `"0p` to paste the last pure yank (register 0 is only written by `y`, not by `d`).

---

<!-- ================================================================
     11. CONFIGURING NEOVIM (init.lua)
     ================================================================ -->

### 12. Configuring Neovim (init.lua)

[↑ Back to Table of Contents](#table-of-contents)

Neovim is configured through a file called `init.lua` (or the older `init.vim`). This file lives at:

- **Linux / macOS / Android (Kali):** `~/.config/nvim/init.lua`
- **Windows:** `%LOCALAPPDATA%\nvim\init.lua`

#### Important Neovim paths

| Purpose      | Windows                          | Linux                  |
| ------------ | -------------------------------- | ---------------------- |
| Config       | `%LOCALAPPDATA%\nvim\`           | `~/.config/nvim/`      |
| Data/plugins | `%LOCALAPPDATA%\nvim-data\`      | `~/.local/share/nvim/` |
| State        | `%LOCALAPPDATA%\nvim-data\`      | `~/.local/state/nvim/` |
| Cache        | `%LOCALAPPDATA%\Temp\nvim-data\` | `~/.cache/nvim/`       |

You can verify any of these from inside Neovim:

```
:echo stdpath("config")
:echo stdpath("data")
:echo stdpath("cache")
:echo stdpath("state")
```

Create the config folder and file:

| Platform             | Command                                                                                                |
| -------------------- | ------------------------------------------------------------------------------------------------------ |
| Windows (PowerShell) | `New-Item -ItemType Directory -Force "$env:LOCALAPPDATA\nvim"; nvim "$env:LOCALAPPDATA\nvim\init.lua"` |
| Linux / macOS / Kali | `mkdir -p ~/.config/nvim && nvim ~/.config/nvim/init.lua`                                              |

#### Recommended starter configuration

Paste this into your `init.lua` as a starting point:

```lua
-- ─────────────────────────────────────────────────
-- Basic Settings
-- ─────────────────────────────────────────────────

vim.opt.number         = true       -- show line numbers
vim.opt.relativenumber = true       -- show relative line numbers
vim.opt.tabstop        = 4          -- tab = 4 spaces
vim.opt.shiftwidth     = 4          -- indent = 4 spaces
vim.opt.expandtab      = true       -- use spaces instead of tabs
vim.opt.smartindent    = true       -- auto-indent new lines
vim.opt.wrap           = false      -- don't wrap long lines
vim.opt.ignorecase     = true       -- case-insensitive search
vim.opt.smartcase      = true       -- ...unless you type uppercase
vim.opt.hlsearch       = false      -- don't highlight search after done
vim.opt.incsearch      = true       -- highlight as you type a search
vim.opt.termguicolors  = true       -- enable full colour support
vim.opt.scrolloff      = 8          -- keep 8 lines visible above/below cursor
vim.opt.signcolumn     = "yes"      -- always show the sign column (for LSP icons)
vim.opt.updatetime     = 50         -- faster completion responses
vim.opt.clipboard      = "unnamedplus"  -- use system clipboard

-- ─────────────────────────────────────────────────
-- Key Mappings
-- ─────────────────────────────────────────────────

-- Set the leader key to Space (most common choice)
vim.g.mapleader = " "

-- Quick save
vim.keymap.set("n", "<leader>w", ":w<CR>", { desc = "Save file" })

-- Quick quit
vim.keymap.set("n", "<leader>q", ":q<CR>", { desc = "Quit" })

-- Clear search highlight with Escape
vim.keymap.set("n", "<Esc>", ":noh<CR>", { silent = true })

-- Move between splits with Ctrl+hjkl (easier than Ctrl+w+hjkl)
vim.keymap.set("n", "<C-h>", "<C-w>h")
vim.keymap.set("n", "<C-l>", "<C-w>l")
vim.keymap.set("n", "<C-j>", "<C-w>j")
vim.keymap.set("n", "<C-k>", "<C-w>k")

-- Move selected lines up/down in Visual mode
vim.keymap.set("v", "J", ":m '>+1<CR>gv=gv")
vim.keymap.set("v", "K", ":m '<-2<CR>gv=gv")

-- Stay in the middle when scrolling
vim.keymap.set("n", "<C-d>", "<C-d>zz")
vim.keymap.set("n", "<C-u>", "<C-u>zz")

-- Paste without overwriting clipboard
vim.keymap.set("v", "<leader>p", '"_dP', { desc = "Paste without losing clipboard" })
```

#### Understanding the leader key

The **leader key** is a prefix for custom shortcuts. Set to `Space`, it means:

- `<leader>w` = press Space then w → save file
- `<leader>ff` = press Space then ff → (later) find files

You can set it to anything, but `Space` is by far the most popular choice in the community.

#### Relative line numbers explained

With `relativenumber = true`, the current line shows its absolute number, but other lines show their distance from the cursor. This makes count-based commands intuitive:

- `5j` to jump down 5 lines — you can see "5" next to the target line.

---

<!-- ================================================================
     12. PLUGIN MANAGER — LAZY.NVIM
     ================================================================ -->

### 13. Plugin Manager — lazy.nvim

[↑ Back to Table of Contents](#table-of-contents)

Neovim's power comes from plugins. **lazy.nvim** is the most popular plugin manager — it's fast, modern, and easy to configure.

#### Installing lazy.nvim

Add this to the top of your `init.lua`:

```lua
-- Bootstrap lazy.nvim (auto-installs itself if not present)
local lazypath = vim.fn.stdpath("data") .. "/lazy/lazy.nvim"
if not vim.loop.fs_stat(lazypath) then
  vim.fn.system({
    "git", "clone", "--filter=blob:none",
    "https://github.com/folke/lazy.nvim.git",
    "--branch=stable", lazypath,
  })
end
vim.opt.rtp:prepend(lazypath)

-- Plugin list
require("lazy").setup({
  -- plugins go here
})
```

#### Adding plugins

Inside `require("lazy").setup({})`, add plugins by their GitHub shorthand (`"username/repo"`):

```lua
require("lazy").setup({
  "nvim-treesitter/nvim-treesitter",   -- syntax highlighting
  "nvim-telescope/telescope.nvim",     -- fuzzy finder
  "neovim/nvim-lspconfig",             -- LSP support
  -- ... more plugins
})
```

#### Lazy commands

| Command         | What it does                           |
| --------------- | -------------------------------------- |
| `:Lazy`         | Open the plugin manager UI             |
| `:Lazy update`  | Update all plugins                     |
| `:Lazy install` | Install any missing plugins            |
| `:Lazy clean`   | Remove unused plugins                  |
| `:Lazy sync`    | Install, update, and clean in one step |

---

<!-- ================================================================
     13. ESSENTIAL PLUGINS
     ================================================================ -->

### 14. Essential Plugins

[↑ Back to Table of Contents](#table-of-contents)

These plugins together give you a VSCode-like experience.

#### Complete plugin setup

Add all of these inside your `require("lazy").setup({ ... })`:

```lua
require("lazy").setup({

  -- ── Colour theme ─────────────────────────────────────────────────
  {
    "catppuccin/nvim",
    name = "catppuccin",
    priority = 1000,
    config = function()
      vim.cmd("colorscheme catppuccin-mocha")
    end,
  },

  -- ── Syntax highlighting ───────────────────────────────────────────
  {
    "nvim-treesitter/nvim-treesitter",
    build = ":TSUpdate",
    config = function()
      require("nvim-treesitter.configs").setup({
        ensure_installed = { "python", "html", "css", "sql", "markdown", "lua", "bash" },
        highlight = { enable = true },
        indent    = { enable = true },
      })
    end,
  },

  -- ── Fuzzy finder (like VSCode Ctrl+P) ────────────────────────────
  {
    "nvim-telescope/telescope.nvim",
    dependencies = { "nvim-lua/plenary.nvim" },
    config = function()
      local builtin = require("telescope.builtin")
      vim.keymap.set("n", "<leader>ff", builtin.find_files,  { desc = "Find files" })
      vim.keymap.set("n", "<leader>fg", builtin.live_grep,   { desc = "Search in files" })
      vim.keymap.set("n", "<leader>fb", builtin.buffers,     { desc = "Open buffers" })
    end,
  },

  -- ── File tree (like VSCode Explorer sidebar) ─────────────────────
  {
    "nvim-tree/nvim-tree.lua",
    dependencies = { "nvim-tree/nvim-web-devicons" },
    config = function()
      require("nvim-tree").setup()
      vim.keymap.set("n", "<leader>e", ":NvimTreeToggle<CR>", { desc = "Toggle file tree" })
    end,
  },

  -- ── Status bar ────────────────────────────────────────────────────
  {
    "nvim-lualine/lualine.nvim",
    dependencies = { "nvim-tree/nvim-web-devicons" },
    config = function()
      require("lualine").setup({ options = { theme = "catppuccin" } })
    end,
  },

  -- ── Buffer tabs (like VSCode tabs) ───────────────────────────────
  {
    "akinsho/bufferline.nvim",
    dependencies = { "nvim-tree/nvim-web-devicons" },
    config = function()
      require("bufferline").setup()
      vim.keymap.set("n", "<Tab>",   ":BufferLineCycleNext<CR>")
      vim.keymap.set("n", "<S-Tab>", ":BufferLineCyclePrev<CR>")
    end,
  },

  -- ── Auto-pairs (auto-close brackets, quotes) ─────────────────────
  {
    "windwp/nvim-autopairs",
    config = function() require("nvim-autopairs").setup() end,
  },

  -- ── Comment toggling (gc to toggle comment) ──────────────────────
  {
    "numToStr/Comment.nvim",
    config = function() require("Comment").setup() end,
  },

  -- ── Indent guides ─────────────────────────────────────────────────
  {
    "lukas-reineke/indent-blankline.nvim",
    main = "ibl",
    config = function() require("ibl").setup() end,
  },

  -- ── Git signs in the gutter ───────────────────────────────────────
  {
    "lewis6991/gitsigns.nvim",
    config = function() require("gitsigns").setup() end,
  },

  -- ── LSP + Completion (installed separately below) ─────────────────
  "neovim/nvim-lspconfig",
  "williamboman/mason.nvim",
  "williamboman/mason-lspconfig.nvim",
  "hrsh7th/nvim-cmp",
  "hrsh7th/cmp-nvim-lsp",
  "hrsh7th/cmp-buffer",
  "hrsh7th/cmp-path",
  "L3MON4D3/LuaSnip",
  "saadparwaiz1/cmp_luasnip",

})
```

#### What each plugin does

| Plugin            | VSCode equivalent                           |
| ----------------- | ------------------------------------------- |
| catppuccin        | Colour theme                                |
| nvim-treesitter   | Semantic syntax highlighting                |
| telescope.nvim    | `Ctrl+P` file finder, `Ctrl+Shift+F` search |
| nvim-tree         | Explorer sidebar (toggle with `<leader>e`)  |
| lualine           | Status bar at the bottom                    |
| bufferline        | File tabs at the top                        |
| nvim-autopairs    | Auto-close `(`, `{`, `[`, `"` etc.          |
| Comment.nvim      | `Ctrl+/` comment toggling                   |
| indent-blankline  | Indentation guide lines                     |
| gitsigns          | Git diff markers in the gutter              |
| mason + lspconfig | LSP server installer + configuration        |
| nvim-cmp          | Autocomplete dropdown                       |
| LuaSnip           | Snippets                                    |

---

<!-- ================================================================
     14. LSP — LANGUAGE SERVER PROTOCOL
     ================================================================ -->

### 15. LSP — Language Server Protocol

[↑ Back to Table of Contents](#table-of-contents)

**LSP** is what gives you autocomplete, go-to-definition, error highlighting, and hover documentation — the same features VSCode's IntelliSense provides.

How it works:

1. A **language server** runs in the background (a separate program for each language)
2. Neovim talks to it via the LSP protocol
3. You get IDE features — completions, errors, refactoring

#### Installing language servers with Mason

**Mason** is a package manager for language servers. Add this after your lazy setup:

```lua
-- In init.lua, after require("lazy").setup(...)

require("mason").setup()
require("mason-lspconfig").setup({
  ensure_installed = {
    "pyright",       -- Python
    "html",          -- HTML
    "cssls",         -- CSS
    "sqlls",         -- SQL
  },
  automatic_installation = true,
})
```

Open Neovim and run `:Mason` to see and manage installed servers.

#### LSP configuration

```lua
local lspconfig = require("lspconfig")
local capabilities = require("cmp_nvim_lsp").default_capabilities()

-- Connect each server
local servers = { "pyright", "html", "cssls", "sqlls" }
for _, server in ipairs(servers) do
  lspconfig[server].setup({ capabilities = capabilities })
end

-- LSP key mappings (active when an LSP attaches to a buffer)
vim.api.nvim_create_autocmd("LspAttach", {
  callback = function(event)
    local opts = { buffer = event.buf }
    vim.keymap.set("n", "gd",         vim.lsp.buf.definition,      opts)  -- go to definition
    vim.keymap.set("n", "gr",         vim.lsp.buf.references,       opts)  -- find references
    vim.keymap.set("n", "K",          vim.lsp.buf.hover,            opts)  -- hover docs
    vim.keymap.set("n", "<leader>rn", vim.lsp.buf.rename,           opts)  -- rename symbol
    vim.keymap.set("n", "<leader>ca", vim.lsp.buf.code_action,      opts)  -- code actions
    vim.keymap.set("n", "<leader>d",  vim.diagnostic.open_float,    opts)  -- show error
    vim.keymap.set("n", "[d",         vim.diagnostic.goto_prev,     opts)  -- prev error
    vim.keymap.set("n", "]d",         vim.diagnostic.goto_next,     opts)  -- next error
  end,
})
```

#### Autocomplete setup (nvim-cmp)

```lua
local cmp = require("cmp")
local luasnip = require("luasnip")

cmp.setup({
  snippet = {
    expand = function(args) luasnip.lsp_expand(args.body) end,
  },
  mapping = cmp.mapping.preset.insert({
    ["<C-Space>"] = cmp.mapping.complete(),       -- trigger completion
    ["<CR>"]      = cmp.mapping.confirm({ select = true }), -- confirm selection
    ["<Tab>"]     = cmp.mapping(function(fallback)
      if cmp.visible() then cmp.select_next_item()
      elseif luasnip.expand_or_jumpable() then luasnip.expand_or_jump()
      else fallback() end
    end, { "i", "s" }),
    ["<S-Tab>"]   = cmp.mapping(function(fallback)
      if cmp.visible() then cmp.select_prev_item()
      elseif luasnip.jumpable(-1) then luasnip.jump(-1)
      else fallback() end
    end, { "i", "s" }),
  }),
  sources = cmp.config.sources({
    { name = "nvim_lsp" },
    { name = "luasnip"  },
    { name = "buffer"   },
    { name = "path"     },
  }),
})
```

---

<!-- ================================================================
     15. SETTING UP YOUR LANGUAGES
     ================================================================ -->

### 16. Setting Up Your Languages

[↑ Back to Table of Contents](#table-of-contents)

#### Python

Language server: **Pyright** (installed by Mason)

Pyright provides:

- Type checking
- Autocomplete
- Go-to-definition
- Import resolution

For running Python files directly from Neovim:

| Platform     | Mapping to add to `init.lua`                                                        |
| ------------ | ----------------------------------------------------------------------------------- |
| Windows      | `vim.keymap.set("n", "<leader>r", ":!python %<CR>", { desc = "Run Python file" })`  |
| Linux / Kali | `vim.keymap.set("n", "<leader>r", ":!python3 %<CR>", { desc = "Run Python file" })` |

For a better Python experience, also install the **black** formatter via Mason (`:Mason`, search for `black`) and add:

```lua
-- Format on save (Python)
vim.api.nvim_create_autocmd("BufWritePre", {
  pattern = "*.py",
  callback = function() vim.lsp.buf.format() end,
})
```

#### HTML and CSS

Language servers: **html** and **cssls** (installed by Mason)

These provide autocomplete for tags, attributes, CSS properties, and values.

For HTML, also install **Emmet** for fast tag expansion. Add to lazy plugins:

```lua
{
  "mattn/emmet-vim",
  config = function()
    vim.g.user_emmet_leader_key = ","  -- type ,, to expand
  end,
},
```

Example: type `div.container>ul>li*3` then press `,,` → expands to full HTML.

#### Markdown

Neovim's Treesitter handles Markdown highlighting. For a live preview in a browser:

```lua
{
  "iamcco/markdown-preview.nvim",
  build = "cd app && npm install",
  config = function()
    vim.keymap.set("n", "<leader>mp", ":MarkdownPreviewToggle<CR>", { desc = "Markdown preview" })
  end,
},
```

> Requires Node.js and npm to be installed.

For nicer Markdown rendering inside Neovim itself:

```lua
{ "MeanderingProgrammer/render-markdown.nvim" },
```

#### SQL

Language server: **sqlls** (installed by Mason)

For executing SQL queries inside Neovim, add:

```lua
{
  "tpope/vim-dadbod",
  dependencies = {
    "kristijanhusak/vim-dadbod-ui",
    "kristijanhusak/vim-dadbod-completion",
  },
  config = function()
    vim.keymap.set("n", "<leader>db", ":DBUI<CR>", { desc = "Open database UI" })
  end,
},
```

This gives you a full database UI — connect to PostgreSQL, SQLite, MySQL, and others.

---

<!-- ================================================================
     16. VSCODE FEATURES AND THEIR NEOVIM EQUIVALENTS
     ================================================================ -->

### 17. VSCode Features and Their Neovim Equivalents

[↑ Back to Table of Contents](#table-of-contents)

| VSCode action            | VSCode shortcut         | Neovim equivalent                                   |
| ------------------------ | ----------------------- | --------------------------------------------------- |
| Open file                | `Ctrl+P`                | `<leader>ff` (Telescope find files)                 |
| Search in files          | `Ctrl+Shift+F`          | `<leader>fg` (Telescope live grep)                  |
| Save                     | `Ctrl+S`                | `:w` or `<leader>w`                                 |
| Undo                     | `Ctrl+Z`                | `u`                                                 |
| Redo                     | `Ctrl+Y`                | `Ctrl+r`                                            |
| Cut line                 | `Ctrl+X`                | `dd`                                                |
| Copy line                | `Ctrl+C`                | `yy`                                                |
| Paste                    | `Ctrl+V`                | `p`                                                 |
| Select all               | `Ctrl+A`                | `ggVG`                                              |
| Go to definition         | `F12`                   | `gd` (LSP)                                          |
| Find references          | `Shift+F12`             | `gr` (LSP)                                          |
| Hover documentation      | hover with mouse        | `K` (LSP)                                           |
| Rename symbol            | `F2`                    | `<leader>rn` (LSP)                                  |
| Format document          | `Shift+Alt+F`           | `:lua vim.lsp.buf.format()`                         |
| Toggle comment           | `Ctrl+/`                | `gcc` (line) / `gc` (selection) — Comment.nvim      |
| Toggle file explorer     | `Ctrl+B`                | `<leader>e` (nvim-tree)                             |
| Split editor right       | `Ctrl+\`                | `:vsp`                                              |
| Close tab                | `Ctrl+W`                | `:bd`                                               |
| Next tab                 | `Ctrl+Tab`              | `<Tab>` (bufferline)                                |
| Terminal                 | `` Ctrl+` ``            | `:term` or `<leader>t` (add a mapping)              |
| Multi-cursor select word | `Ctrl+D`                | `*` to select, then `cgn` to change each occurrence |
| Indent right             | `Tab` (selection)       | `>` (visual mode)                                   |
| Indent left              | `Shift+Tab` (selection) | `<` (visual mode)                                   |
| Move line down           | `Alt+Down`              | `:m .+1<CR>==` or the visual mode `J` mapping       |
| Command palette          | `Ctrl+Shift+P`          | `:` (command mode) + tab completion                 |

---

<!-- ================================================================
     17. USEFUL NEOVIM-SPECIFIC HABITS
     ================================================================ -->

### 18. Useful Neovim-Specific Habits

[↑ Back to Table of Contents](#table-of-contents)

#### The `cgn` pattern — multi-cursor-like workflow

1. Search for a word: `/myVar`
2. Press `n` to land on it
3. Press `cgn` → changes the current match and drops you into Insert mode
4. Type the replacement
5. Press `Esc`, then press `.` to apply the same change to the next match
6. Press `n` to skip a match, `.` to apply it — works like VSCode's `Ctrl+D`

#### Macros — recording keystrokes

Macros let you record a sequence of commands and replay it:

1. `q<letter>` — start recording into register (e.g. `qa`)
2. Perform your edits
3. `q` — stop recording
4. `@a` — replay the macro
5. `100@a` — replay 100 times

Example: record adding a semicolon to the end of every line, then replay it on 50 lines at once.

#### Marks — bookmarks within a file

| Command  | Action                                  |
| -------- | --------------------------------------- |
| `ma`     | Set mark `a` at the current position    |
| `'a`     | Jump to the line of mark `a`            |
| `` `a `` | Jump to the exact position of mark `a`  |
| `''`     | Jump back to where you last jumped from |

Capital marks (`mA`) are global — they work across files.

#### Opening a terminal inside Neovim

```
:term                      -- open a terminal in the current window
:sp | term                 -- open a terminal in a horizontal split
:vsp | term                -- open a terminal in a vertical split
```

Inside the terminal, `Ctrl+\` then `Ctrl+n` exits terminal insert mode so you can navigate again.

Add a convenient shortcut to your `init.lua`:

```lua
vim.keymap.set("n", "<leader>t", ":sp | term<CR>", { desc = "Open terminal split" })
```

#### Spell checking

```
:set spell            -- enable spell checking
:set spelllang=en_gb  -- set to British English
]s                    -- jump to next misspelled word
[s                    -- jump to previous misspelled word
z=                    -- show suggestions for word under cursor
zg                    -- add word to dictionary (good word)
```

---

<!-- ================================================================
     18. QUICK REFERENCE CHEATSHEET
     ================================================================ -->

### 19. Quick Reference Cheatsheet

[↑ Back to Table of Contents](#table-of-contents)

#### Modes

| Key      | Mode entered            |
| -------- | ----------------------- |
| `Esc`    | Normal (always safe)    |
| `i`      | Insert (before cursor)  |
| `a`      | Insert (after cursor)   |
| `o`      | Insert (new line below) |
| `v`      | Visual (characters)     |
| `V`      | Visual (lines)          |
| `Ctrl+v` | Visual (block)          |
| `:`      | Command                 |

#### Navigation

| Key        | Action                   |
| ---------- | ------------------------ |
| `hjkl`     | Left / down / up / right |
| `w` / `b`  | Next / previous word     |
| `0` / `$`  | Start / end of line      |
| `gg` / `G` | Top / bottom of file     |
| `Ctrl+d/u` | Half page down / up      |
| `%`        | Jump to matching bracket |
| `Ctrl+o/i` | Jump back / forward      |

#### Editing

| Key      | Action                        |
| -------- | ----------------------------- |
| `dd`     | Delete line                   |
| `yy`     | Copy line                     |
| `p`      | Paste after                   |
| `u`      | Undo                          |
| `Ctrl+r` | Redo                          |
| `ciw`    | Change word under cursor      |
| `ci"`    | Change inside quotes          |
| `.`      | Repeat last change            |
| `gcc`    | Toggle comment (Comment.nvim) |

#### LSP shortcuts (from config)

| Key          | Action                |
| ------------ | --------------------- |
| `gd`         | Go to definition      |
| `gr`         | Find references       |
| `K`          | Hover documentation   |
| `<leader>rn` | Rename symbol         |
| `<leader>ca` | Code action           |
| `[d` / `]d`  | Previous / next error |

#### Custom leader shortcuts (from config)

| Key          | Action                  |
| ------------ | ----------------------- |
| `<leader>w`  | Save file               |
| `<leader>q`  | Quit                    |
| `<leader>e`  | Toggle file tree        |
| `<leader>ff` | Find files (Telescope)  |
| `<leader>fg` | Search in files         |
| `<leader>fb` | Open buffers            |
| `<leader>r`  | Run Python file         |
| `<leader>mp` | Toggle Markdown preview |
| `<leader>t`  | Open terminal split     |
| `<leader>db` | Open database UI        |

#### Saving and quitting

| Command | Action                         |
| ------- | ------------------------------ |
| `:w`    | Save                           |
| `:wq`   | Save and quit                  |
| `:q!`   | Quit without saving            |
| `ZZ`    | Save and quit (shortcut)       |
| `ZQ`    | Quit without saving (shortcut) |

---

### Learning Path — From Beginner to Daily Driver

**Week 1 — Survival skills**
Focus only on: modes, `hjkl` movement, `i`/`a`/`o` to insert, `:wq` to save/quit, `u` to undo.

**Week 2 — Efficient movement**
Add: `w`/`b`/`e`, `0`/`$`, `gg`/`G`, `Ctrl+d`/`Ctrl+u`, `/` to search, `*` to search under cursor.

**Week 3 — Editing without reaching for the mouse**
Add: `dd`/`yy`/`p`, `ciw`/`ci"`/`ci(`, `.` to repeat, `V` + `>`/`<` for indenting, `gc` to comment.

**Week 4 — IDE setup**
Set up `lazy.nvim`, install plugins, configure Mason and LSP for your languages. Start using `gd`, `gr`, and `K`.

**Month 2 onwards — Power user**
Explore macros, marks, Telescope, the `cgn` pattern, splits and windows, terminal inside Neovim.

> **Tip:** Use `vimtutor` for interactive practice. Run it from any terminal — it's a built-in 30-minute tutorial that teaches the basics hands-on.

```sh
vimtutor
```

[↑ Back to Table of Contents](#table-of-contents)
