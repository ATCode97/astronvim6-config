# Personal AstroNvim Configuration

**NOTE:** This is for AstroNvim v6+

Personal configuration for [AstroNvim](https://github.com/AstroNvim/AstroNvim).

## 🛠️ Installation

#### Set up personal GitHub access on a new laptop

This repository belongs to **ATCode97**. Use the `github-personal` SSH alias below
so Git selects the personal account when fetching and pushing, even when another
GitHub account is configured on the laptop.

Make your existing personal SSH key available at `~/.ssh/id_github_personal`, or
create a new key if that file does not already exist:

```shell
ssh-keygen -t ed25519 -f ~/.ssh/id_github_personal -C "ATCode97"
```

For a new key, add the contents of `~/.ssh/id_github_personal.pub` to
[the ATCode97 account's SSH keys](https://github.com/settings/ssh/new), while signed
in as **ATCode97**.

Add this block near the top of `~/.ssh/config`, before any `Host *` block. If
`Host github-personal` already exists, update that block instead of adding a duplicate:

```sshconfig
Host github-personal
    HostName github.com
    User git
    IdentityFile ~/.ssh/id_github_personal
    IdentitiesOnly yes
```

Verify the account before cloning:

```shell
ssh -T git@github-personal
```

The response should start with `Hi ATCode97!`. GitHub also says it does not provide
shell access and exits with status 1; that is expected after successful authentication.

The SSH configuration and keys are local to each laptop. The repository's remote
URL is stored locally in `.git/config`; cloning with the alias below sets it correctly.
For a checkout that was already cloned, run this inside that checkout:

```shell
git remote set-url origin git@github-personal:ATCode97/astronvim6-config.git
git push --dry-run origin main
```

#### Make a backup of your current nvim and shared folder

```shell
mv ~/.config/nvim ~/.config/nvim.bak
mv ~/.local/share/nvim ~/.local/share/nvim.bak
mv ~/.local/state/nvim ~/.local/state/nvim.bak
mv ~/.cache/nvim ~/.cache/nvim.bak
```

#### Clone the repository

```shell
git clone git@github-personal:ATCode97/astronvim6-config.git ~/.config/nvim
```

#### Start Neovim

```shell
nvim
```
