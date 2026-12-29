<!--
Purpose: Explain how to install Git on common Linux distributions and set basic user configuration.
Maintenance: Check distribution-specific package commands when updating this page.
-->

# Installing Git and Basic Configuration

Install Git using your Linux distribution's package manager. The command depends on your distribution.

## Check whether Git is installed

```bash
git --version
```

If Git is installed, this prints its version. If the command is not found, install Git using the instructions for your distribution.

## Install Git on Linux

### Debian or Ubuntu

```bash
sudo apt-get install git
```

### Fedora

```bash
sudo dnf install git
```

### Arch Linux

```bash
sudo pacman -S git
```

### openSUSE

```bash
sudo zypper install git
```

After installation, check that Git is available:

```bash
git --version
```

The exact version depends on your distribution and its package repositories.

## Set your commit identity

Git records a name and email address in new commits. Set your default identity with:

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

Replace the example values with the name and email address you want recorded in your commits.

Verify the configured values:

```bash
git config --global --get user.name
git config --global --get user.email
```

The `--global` option sets defaults for your user account. For a different identity in one repository, run the same commands from inside that repository and omit `--global`.

## Related

- [Fundamentals overview](index.md)
- [What Is Git?](what-is-git.md)
