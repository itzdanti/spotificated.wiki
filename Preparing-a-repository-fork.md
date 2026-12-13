
## To start with Spotificated, you need to first make a fork of this repository.

<details>
<summary>Fork using <code>git</code> and <code>gh</code> (GitHub CLI)</summary>

### Fork using our script

This is the easiest and most practical way to set up **Spotificated**.
It requires a quick setup before you start.

**1. Download Git**

Download Git for Windows from [https://git-scm.com](https://git-scm.com).
Most modern Linux distributions come with Git preinstalled.

<details>
<summary>Installation commands for Linux distributions</summary>

**Debian-based distributions (Debian, Ubuntu, Linux Mint)**
- Linux Mint and modern Ubuntu Desktop: `sudo apt install git`
- Ubuntu Server, older Ubuntu versions, and Debian: `sudo apt-get install git`

**Arch-based distributions (Arch Linux, SteamOS, ArchBang, Manjaro)**
- `sudo pacman -S git`

**openSUSE:** `sudo zypper install git`
**Gentoo:** `sudo emerge --ask --verbose dev-vcs/git`
**NixOS:** `nix-env -i git`

You can find the full list of supported distributions on the [Git Linux install page](https://git-scm.com/install/linux).
If your distribution is not listed, you can [build Git from source](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git) using [Git's kernel.org repository](https://git.kernel.org/pub/scm/git/git.git) or [Git's GitHub mirror](https://github.com/git/git).

Note: To build Git from source, follow the "Installing from Source" section.
</details>

Even though macOS includes a stub binary at `/usr/bin/git`, **it is not a working copy of Git.**
The first time you run `git`, macOS prompts you to download and install Apple's Xcode Command Line Tools.

<details>
<summary>How to install or activate Git on macOS</summary>

1. Open Terminal and run `git --version`. If the Command Line Tools (CLT) are already installed, it prints an `Apple Git` version string.
2. If the tools are missing, running `git --version` opens a popup asking to install Command Line Developer Tools. You can also trigger that prompt directly with `xcode-select --install`.

***(Optional) Update Git to the latest upstream release***
Apple's build often trails upstream Git releases. You can install a newer upstream build separately using the [Git macOS Install Guide](https://git-scm.com/install/mac).
- Install with Homebrew: `brew install git` *(recommended)*
- Install with MacPorts: `sudo port install git`
- Check which binary runs: `which -a git` to see every installed copy and verify your `PATH` picks the newer one first.
</details>

**2. Download gh (GitHub CLI)**

Download GitHub CLI from [https://cli.github.com](https://cli.github.com), or install it with a package manager:
- **Windows (WinGet):** `winget install --id GitHub.cli --source winget`
- **macOS (Homebrew):** `brew install gh` *(or `sudo port install gh` with MacPorts)*
- **Arch Linux:** `sudo pacman -S github-cli`
- **Debian, Ubuntu, Fedora, and openSUSE:** Follow the official repository steps in the [cli/cli GitHub repository](https://github.com/cli/cli).

**3. Log in**

Authenticate with GitHub:
```sh
gh auth login
```
When prompted:
- Choose **GitHub.com**.
- Select **HTTPS** as your preferred protocol for Git operations.
- Pick **Login with a web browser** and complete the one-time code prompt in your browser.
- Enter **Y** to authenticate Git with your GitHub credentials.

**4. Start the script**

**macOS / Linux / Windows (Git Bash):**
```bash
curl -sSL https://raw.githubusercontent.com/itzdanti/scripts/main/spotificated/setup.sh | bash
```

**Windows (PowerShell):**
```powershell
irm https://raw.githubusercontent.com/itzdanti/scripts/main/spotificated/setup.ps1.txt | iex
```

</details>