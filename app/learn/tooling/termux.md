<!-- ramani: app/learn/tooling/termux.md -->
⬅️ [Back to Tooling Notes](README.md)

---

## Setting Up a Programming Environment in Termux + Kali NetHunter

---

### Table of Contents

1. [Install Termux](#1-install-termux)
2. [Install Required Termux Packages](#2-install-required-termux-packages)
3. [Install Kali NetHunter Rootless](#3-install-kali-nethunter-rootless)
4. [Fix Half-Configured Packages (Advanced)](#4-fix-half-configured-packages-advanced)
5. [Update Kali Packages](#5-update-kali-packages)
6. [Install Development Dependencies](#6-install-development-dependencies)
7. [Install uv](#7-install-uv)
8. [Configure GitHub & SSH Authentication](#8-configure-github--ssh-authentication)
9. [Bash Aliases](#9-bash-aliases)
10. [Verify the Environment](#10-verify-the-environment)
11. [Result](#11-result)

---

<!-- ================================================================
     1. INSTALL TERMUX
     ================================================================ -->

### 1. Install Termux

[↑ Back to Table of Contents](#table-of-contents)

- Install [Termux from F-Droid](https://f-droid.org/packages/com.termux/)
- (Optional) Install [Unexpected Keyboard](https://github.com/Julow/Unexpected-Keyboard.git)

Avoid the Play Store version — it is outdated and lacks important updates.

#### Configure Android Permissions

Give Termux the following permissions/settings:

- Allow storage access
- Disable battery/background restrictions
- Allow unrestricted battery usage
- Enable "All files access" if available
- Enable "Disable child processes restrictions" in Developer Options if available

These help prevent Termux from being killed in the background and improve filesystem access.

#### Pre-install extra package repositories and update

```sh
pkg install root-repo x11-repo
```

```sh
pkg update && pkg upgrade -y -o Dpkg::Options::="--force-confnew"
```

---

<!-- ================================================================
     2. INSTALL REQUIRED TERMUX PACKAGES
     ================================================================ -->

### 2. Install Required Termux Packages

[↑ Back to Table of Contents](#table-of-contents)

Enable Android storage access:

```sh
termux-setup-storage
```

Install the tools needed for the NetHunter environment:

```sh
pkg i mandoc proot wget
```

---

<!-- ================================================================
     3. INSTALL KALI NETHUNTER ROOTLESS
     ================================================================ -->

### 3. Install Kali NetHunter Rootless

[↑ Back to Table of Contents](#table-of-contents)

Download the installer:

```sh
wget -O install-nethunter-termux https://offs.ec/2MceZWr
```

Make it executable:

```sh
chmod +x install-nethunter-termux
```

Run the installer:

```sh
./install-nethunter-termux
```

During installation choose:

- Option `2` → Minimal installation
- `N` when asked to delete the existing rootfs

#### Start Kali NetHunter

Enter the Kali environment:

```sh
nh
```

_(Note: If you are prompted for a password for the `kali` user, the default password is `kali`.)_

#### Fix DNS Resolution

Edit `/etc/resolv.conf`:

```sh
echo "nameserver 213.186.33.99" | sudo tee /etc/resolv.conf
echo "nameserver 1.1.1.1"       | sudo tee -a /etc/resolv.conf
echo "nameserver 8.8.8.8"       | sudo tee -a /etc/resolv.conf
echo "nameserver 8.8.4.4"       | sudo tee -a /etc/resolv.conf
```

This helps fix internet and DNS issues inside the proot container.

#### Prevent systemd/dpkg post-install errors

Because NetHunter runs inside a proot environment without real systemd support, updating systemd-related packages can cause breakages. Place the problematic packages on hold to prevent them from updating:

```sh
sudo apt-mark hold systemd systemd-sysv libsystemd0 udev
```

---

<!-- ================================================================
     4. FIX HALF-CONFIGURED PACKAGES (ADVANCED)
     ================================================================ -->

### 4. Fix Half-Configured Packages (Advanced)

[↑ Back to Table of Contents](#table-of-contents)

If you still encounter `postinst` errors for other packages (like `openssh-client`, `dhcpcd-base`, `udev`, etc.) after updating, use `dpkg-divert` to cleanly bypass their broken setup scripts without destructive file operations.

For fixing known problematic packages:

```sh
for pkg in systemd openssh-client systemd-timesyncd udev dhcpcd-base cron-daemon-common openssh-server; do
  sudo dpkg-divert --local --rename --add /var/lib/dpkg/info/${pkg}.postinst
  echo '#!/bin/sh' | sudo tee /var/lib/dpkg/info/${pkg}.postinst
  sudo chmod +x /var/lib/dpkg/info/${pkg}.postinst
done

sudo dpkg --configure -a
sudo apt install -f -y
```

If there are many unconfigured packages, use this bulk diversion snippet to catch any remaining half-configured packages automatically:

```sh
dpkg -l | grep "^iH\|^iU" | awk '{print $2}' | while read -r pkg; do
  sudo dpkg-divert --local --rename --add /var/lib/dpkg/info/${pkg}.postinst 2>/dev/null
  echo '#!/bin/sh' | sudo tee /var/lib/dpkg/info/${pkg}.postinst > /dev/null
  sudo chmod +x /var/lib/dpkg/info/${pkg}.postinst
done

sudo dpkg --configure -a
sudo apt install -f -y
```

---

<!-- ================================================================
     5. UPDATE KALI PACKAGES
     ================================================================ -->

### 5. Update Kali Packages

[↑ Back to Table of Contents](#table-of-contents)

Update package lists:

```sh
sudo apt update
```

Upgrade packages safely:

```sh
sudo apt upgrade -y \
    -o Dpkg::Options::="--force-confnew" \
    -o Dpkg::Options::="--force-confdef"
```

Fix broken packages and clean up:

```sh
sudo apt --fix-broken install -y \
    -o Dpkg::Options::="--force-confnew"

sudo apt autoremove -y
```

---

<!-- ================================================================
     6. INSTALL DEVELOPMENT DEPENDENCIES
     ================================================================ -->

### 6. Install Development Dependencies

[↑ Back to Table of Contents](#table-of-contents)

Install common build tools and development headers:

```sh
sudo apt install -y \
    ninja-build gettext cmake wget curl build-essential snapd git \
    libffi-dev python3-dev \
    libsqlite3-dev sqlite3 \
    ripgrep neovim
```

---

<!-- ================================================================
     7. INSTALL UV
     ================================================================ -->

### 7. Install uv

[↑ Back to Table of Contents](#table-of-contents)

Install [uv by Astral](https://docs.astral.sh/uv/):

```sh
curl -LsSf https://astral.sh/uv/install.sh | sh
mkdir -p ~/.config/uv
echo 'link-mode = "copy"' >> ~/.config/uv/uv.toml
```

Android and proot filesystems often do not support hardlinks correctly. Configuring `uv` to use copies instead prevents errors such as:

```
failed to hardlink file ... Operation not permitted
```

---

<!-- ================================================================
     8. CONFIGURE GITHUB & SSH AUTHENTICATION
     ================================================================ -->

### 8. Configure GitHub & SSH Authentication

[↑ Back to Table of Contents](#table-of-contents)

Generate an SSH key:

```sh
ssh-keygen -t ed25519 -C "your-email@example.com"
```

View the public key:

```sh
cat ~/.ssh/id_ed25519.pub
```

Copy the output and add it to [GitHub SSH Keys Settings](https://github.com/settings/keys) under **New SSH Key**.

Configure your global Git settings:

```sh
git config --global user.name "Your Name"
git config --global user.email "your-email@example.com"
git config --global init.defaultBranch main
```

---

<!-- ================================================================
     9. BASH ALIASES
     ================================================================ -->

### 9. Bash Aliases

[↑ Back to Table of Contents](#table-of-contents)

Add convenient short commands to speed up your workflow:

```sh
cat > ~/.bash_aliases << 'EOF'
alias update="sudo apt update && sudo apt upgrade -y && sudo apt autoremove -y"
alias la="ls -a"
alias repos="mkdir -p ~/repos && cd repos"
alias refresh="source ~/.bashrc"
alias editaliases="nvim ~/.bash_aliases"
alias showaliases="cat ~/.bash_aliases"
alias activatevenv="source .venv/bin/activate"
EOF
```

Activate the aliases by sourcing your `.bashrc` file (which automatically loads `.bash_aliases`):

```sh
source ~/.bashrc
```

---

<!-- ================================================================
     10. VERIFY THE ENVIRONMENT
     ================================================================ -->

### 10. Verify the Environment

[↑ Back to Table of Contents](#table-of-contents)

Check installed tools:

```sh
python --version
gcc --version
g++ --version
git --version
uv --version
```

---

<!-- ================================================================
     11. RESULT
     ================================================================ -->

### 11. Result

[↑ Back to Table of Contents](#table-of-contents)

You now have a mobile Linux development environment with:

- Python
- GCC/build tools
- uv
- Git + SSH authentication
- Kali userspace inside Termux
- Neovim for editing

Suitable for:

- Backend development
- Python scripting
- CLI tooling
- Cybersecurity workflows
- Lightweight DevOps tasks
- Learning Linux from Android devices

[↑ Back to Table of Contents](#table-of-contents)
