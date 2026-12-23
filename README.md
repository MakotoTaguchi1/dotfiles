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

アプリ（`Brewfile`）

```bash
$ brew bundle --file ~/code/dotfiles/Brewfile
```

VS Code と Karabiner-Elements（アプリが設定ファイルを書き換えるため、リンクではなくコピーする）

```bash
$ cp ~/code/dotfiles/vscode/settings.json ~/Library/Application\ Support/Code/User/settings.json
$ mkdir -p ~/.config/karabiner
$ cp ~/code/dotfiles/.config/karabiner/karabiner.json ~/.config/karabiner/karabiner.json
```
