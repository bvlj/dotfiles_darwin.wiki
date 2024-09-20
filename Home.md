# Setup

```bash
export DOTFILES_REPO="this://repository/url"
# export DOTFILES_REPO="git@github.com:bvlj/dotfiles_darwin.git"
git clone --bare $DOTFILES_REPO $HOME/.dotfiles

function dotfiles { git --git-dir=$HOME/.dotfiles/ --work-tree=$HOME $@ }

dotfiles config status.showUntrackedFiles no
dotfiles checkout main

# Setup nix
# https://determinate.systems/nix/
# ...

cd .config/nix-darwin
make $TARGET
```