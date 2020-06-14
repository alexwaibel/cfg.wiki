## Prerequisites

* [Zsh](https://www.zsh.org/)
* [Oh My Zsh](https://github.com/ohmyzsh/ohmyzsh)
* [Pure](https://github.com/sindresorhus/pure)

## Provisioning New System

Define the `config` alias to in current shell scope

```sh
alias config='/usr/bin/git --git-dir=$HOME/.cfg/ --work-tree=$HOME' 
```

Clone this repository into a bare repository

```sh
git clone --bare git@github.com:alexwaibel/cfg.git $HOME/.cfg
```

Checkout the content from the bare repo

```sh
config checkout
```

Set the `showUntrackedFiles` flag to `no` for the local config repository

```sh
config config --local status.showUntrackedFiles no
```