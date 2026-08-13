# Installing Git

> Git is installed differently depending on the operating system, but the result is always the same: a `git` binary available on the command line.

## Overview

Git ships as a standalone executable with no runtime dependencies beyond the operating system's standard libraries. Installation methods differ by platform, but all lead to the same command-line interface described throughout this repository.

## Why It Matters

A correct installation, with the right version and a working PATH configuration, is a prerequisite for everything else in this repository. Version matters in practice: some features referenced later (`git switch`, `git restore`, certain rebase flags) require Git 2.23 or newer. Confirming the installed version avoids confusing errors caused by missing commands on an outdated install.

## Core Concepts

- **Git for Windows** — a Windows-specific distribution that bundles Git with Git Bash (a Unix-like shell) and optional GUI tools.
- **Xcode Command Line Tools** — the standard way to obtain Git on macOS, since Apple bundles a Git build with its developer tools.
- **Package managers** — the standard installation path on Linux (`apt`, `dnf`, `pacman`) and an alternative on macOS (`brew`) and Windows (`winget`, `choco`).

## How It Works

Regardless of platform, installing Git places a `git` executable in a directory included in the system's PATH, allowing it to be invoked from any terminal session.

**Windows**: Download and run the installer from [git-scm.com](https://git-scm.com/download/win), which installs Git for Windows along with Git Bash. Accept the default options unless there is a specific reason to change them (line-ending handling is the one setting worth reviewing — see [05-Git-Configuration.md](05-Git-Configuration.md)).

**macOS**: Run `git --version` in Terminal; if Git is not already installed, macOS will prompt to install the Xcode Command Line Tools, which include Git. Alternatively, install via Homebrew for a more current version.

**Linux**: Install via the distribution's package manager. Debian/Ubuntu-based systems typically ship a slightly older Git version than the latest release; if a newer version is required, the official Git PPA or a manual build is necessary.

## Commands / Syntax

```bash
# Verify installation
git --version

# Debian / Ubuntu
sudo apt update && sudo apt install git

# Fedora
sudo dnf install git

# Arch
sudo pacman -S git

# macOS (Homebrew)
brew install git

# Windows (winget)
winget install --id Git.Git -e --source winget
```

Related topics: [05-Git-Configuration.md](05-Git-Configuration.md)