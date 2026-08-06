# dotfiles

設定方法

```bash
$ ln -s /Users/taguchimakoto/code/dotfiles/.zshrc ~/.zshrc

$ ln -s /Users/taguchimakoto/code/dotfiles/.codex/AGENTS.md ~/.codex/AGENTS.md

$ ln -s /Users/taguchimakoto/code/dotfiles/.config/starship.toml ~/.config/starship.toml

$ ln -s /Users/taguchimakoto/code/dotfiles/.gitconfig ~/.gitconfig
```

zsh-autosuggestions（`.zshrc` から `~/.zsh/zsh-autosuggestions` を source しているため別途配置が必要）

```bash
$ mkdir -p ~/.zsh
$ git clone https://github.com/zsh-users/zsh-autosuggestions /tmp/zsh-autosuggestions
$ cp /tmp/zsh-autosuggestions/zsh-autosuggestions.zsh ~/.zsh/zsh-autosuggestions
```

