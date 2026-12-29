# Dotfiles

### Installation

#### Quick start (recommended)

```bash
git clone git@github.com:LarsEckart/dotfiles.git ~/.dotfiles
cd ~/.dotfiles
./install.sh
```

This bootstrap script is idempotent and will:
- install Homebrew if needed
- install/update packages from `Brewfile`
- run `make install`

For a full new-machine checklist, see [SETUP.md](./SETUP.md).

#### Manual install

```bash
git clone git@github.com:LarsEckart/dotfiles.git ~/.dotfiles
mkdir -p ~/.dotfiles/backups

# Backup existing files
mv ~/.gitconfig ~/.dotfiles/backups/ 2>/dev/null || true

# Shell configuration (ZSH)
ln -s ~/.dotfiles/shell/.zshenv ~/.zshenv
ln -s ~/.dotfiles/shell/.zshrc ~/.zshrc
ln -s ~/.dotfiles/shell/.zsh_exports ~/.zsh_exports
ln -s ~/.dotfiles/shell/.zsh_functions ~/.zsh_functions
ln -s ~/.dotfiles/shell/.aliases ~/.aliases

# Git configuration
ln -s ~/.dotfiles/git/.gitconfig ~/.gitconfig
ln -s ~/.dotfiles/git/.gitattributes ~/.gitattributes
ln -s ~/.dotfiles/git/.gitignore_global ~/.gitignore_global

# Zed configuration
mkdir -p ~/.config/zed/themes
ln -s ~/.dotfiles/zed/settings.json ~/.config/zed/settings.json
ln -s ~/.dotfiles/zed/themes/Casablanca.json ~/.config/zed/themes/Casablanca.json
ln -s ~/.dotfiles/zed/themes/NeoSolarized.json ~/.config/zed/themes/NeoSolarized.json
ln -s ~/.dotfiles/zed/themes/Github\ Theme.json ~/.config/zed/themes/Github\ Theme.json
ln -s ~/.dotfiles/zed/themes/macOS\ Classic.json ~/.config/zed/themes/macOS\ Classic.json

# Ghostty configuration
mkdir -p ~/.config/ghostty
ln -s ~/.dotfiles/ghostty/ghostty.conf ~/.config/ghostty/config

# Herdr configuration
mkdir -p ~/.config/herdr
ln -s ~/.dotfiles/herdr/config.toml ~/.config/herdr/config.toml

# tmux configuration
mkdir -p ~/.config/tmux
ln -s ~/.dotfiles/tmux/tmux.conf ~/.config/tmux/tmux.conf

# Other dotfiles
ln -s ~/.dotfiles/.hushlogin ~/.hushlogin
ln -s ~/.dotfiles/.vimrc ~/.vimrc
```

Or use the Makefile:

```bash
make install          # Install all configurations
make setup-macos      # Run macOS defaults setup
make brew-install     # Install Homebrew packages from Brewfile
```

Setup for multiple git identities is also described [here](https://garrit.xyz/posts/2023-10-13-organizing-multiple-git-identities).

### Fonts

* JetBrains Mono

### Handy scripts

* `free-space` — clean NuGet, Homebrew, npm, Gradle, uv and Bun caches, then ask before emptying Finder Trash. Stop builds first. Preview with `free-space --dry-run`.

* `gi` — initialize a git repo, make an empty initial commit, then add a starter `.gitignore`
* `chars` — list files under a path sorted by character count
* `commit "scope of changes"` — ask Pi to safely inspect and commit the described changes, then exit
* `git-pace` — monthly commit activity as a left-to-right sparkline
* `who-reviews [base]` — suggest reviewers by blaming the lines your current diff changes, or your last commit if nothing is uncommitted (`who-reviews main` for the whole branch)
* `merged-pr-pace` — average monthly merged PRs per engineer from GitHub
* `pull-all` — safely fast-forward each clean Git repo one level below the current directory
* `move-github-receipts` — move downloaded GitHub receipt PDFs into yearly expenses folders
* `reserve` — reserve Eden meeting rooms from the terminal; Eden URLs/location IDs are read from `EDEN_RESERVE_*` variables in `shell/.secrets`

### Others

* [Generate a ssh key](https://docs.github.com/en/github/authenticating-to-github/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent)
* Generate gpg key (update gpg and install pinentry-mac through brew, [do after install](https://www.reddit.com/r/emacs/comments/fe165f/pinentry_problems_in_osx/fjlpkqv/?utm_source=reddit&utm_medium=web2x&context=3) do `gpgconf --kill gpg-agent` at the very end
* Paste and match style: https://twitter.com/_overment/status/1627917465295507456
