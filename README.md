# dotfiles

~~[@omhnc](https://twitter.com/omhnc)~~  
[@onodai145@misskey.omhnc.net](https://misskey.omhnc.net/@onodai145)

## 必要なソフトウェア

Arch Linux のパッケージ名で記載しています。デスクトップやアプリのパッケージは、使う機能に合わせて導入してください。

### dotfiles とシェル

| 用途 | ソフトウェア |
| --- | --- |
| 設定の取得・適用 | `git`、`chezmoi` |
| Zsh の起動とプラグイン | `zsh`、`sheldon` |
| 既定エディター（`EDITOR=vim`） | `vim` または `gvim` |
| プロンプト・補完・開発ツール・端末多重化 | `starship`、`fzf`、`mise`、`tmux` |
| SSH 接続と補完 | `openssh` |

初回は `chezmoi init https://git.omhnc.net/onodai145/dotfiles.git` で取得し、`chezmoi diff` で確認してから `chezmoi apply` を実行します。

### Vim と tmux のプラグイン

[Vim の設定](dot_config/vim/vimrc) は [vim-plug](https://github.com/junegunn/vim-plug) を使います。Arch Linux では AUR の `vim-plug` を導入し、設定適用後に Vim の `:PlugInstall` を実行します。Tokyo Night、lightline、Fern などが入り、再起動後に使えます。

[tmux の設定](dot_config/tmux/tmux.conf) は PATH 上の [tpack](https://github.com/tmuxpack/tpack)（AUR の `tpack` または `tpack-bin`）を優先します。[TPM](https://github.com/tmux-plugins/tpm) を選ぶ場合は AUR の `tmux-plugin-manager` を導入するか、次のパスにクローンします。

```sh
git clone https://github.com/tmux-plugins/tpm "$HOME/.config/tmux/plugins/tpm"
```

設定適用後に tmux を起動します。起動済みの場合は `tmux source-file "${XDG_CONFIG_HOME:-$HOME/.config}/tmux/tmux.conf"` で読み込み直します。tmux 内でプレフィックス（既定は `Ctrl+b`）を押してから大文字の `I` を押すと、設定済みのプラグインを導入できます。

### Claude Code のステータスライン

[ccstatusline](https://github.com/sirmalloc/ccstatusline) は、Claude Code が `npx -y ccstatusline@latest` で起動します。Arch Linux では `nodejs` と `npm` を導入し、`npx` を PATH から実行できるようにします。表示内容は [ccstatusline の設定](dot_config/ccstatusline/settings.json) で管理しています。

AUR パッケージの [`ccstatusline`](https://aur.archlinux.org/packages/ccstatusline) を使う場合は、導入後に [chezmoi の Claude Code 設定](.chezmoidata/claude.json) の `claudeSettings.statusLine.command` を `ccstatusline` に変更して適用します。

### デスクトップ

| 用途 | ソフトウェア |
| --- | --- |
| Hyprland セッション | Lua 設定に対応する `hyprland`（確認環境は 0.57.2）、`uwsm` |
| Niri セッション | `niri`。Rofi からのアプリ起動には `uwsm` も使います |
| デスクトップシェル・アイドル管理 | `noctalia`、`hypridle` |
| 壁紙・ログアウトメニュー | `waypaper-engine`（AUR、`waypaper-daemon` を提供）、`wlogout`（AUR） |
| ターミナル・ファイルマネージャー・ランチャー | `alacritty`、`thunar`、`rofi`。現在の設定が参照するテーマとフォントは `tokyonight-rofi-theme-git` と `ttf-cica`（どちらも AUR） |
| クリップボード履歴 | `wl-clipboard`、`cliphist` |
| スクリーンショット | Hyprland は `grim`、`slurp`、`satty`。Niri は内蔵機能で撮影し、編集に `satty` を使います |
| 音声・メディアキー | `pipewire`、`wireplumber`（`wpctl` を提供）、`playerctl`。PulseAudio・ALSA・JACK 互換が必要ならそれぞれ `pipewire-pulse`、`pipewire-alsa`、`pipewire-jack` |
| 輝度キー・日本語入力 | `brightnessctl`、`fcitx5`、`fcitx5-mozc` |

### Hyprstretch（Hyprland の複数画面表示）

`Super+G` には [Hyprstretch](https://github.com/rparker2003/hyprstretch) が必要です。`hyprpm` とビルド用の `base-devel`、`cpio`、`cmake`、`meson` を用意し、Hyprland セッション内で実行します。

```sh
hyprpm update
hyprpm add https://github.com/rparker2003/hyprstretch
hyprpm enable hyprstretch
hyprpm reload
```

`Super+Shift+G` のモニターピッカーには、`python`、`python-gobject`、`gtk4` と、上流の `tools/picker.py` が必要です。上流をクローンしたディレクトリで次を実行します。

```sh
install -Dm755 tools/picker.py "$HOME/.local/bin/hyprstretch-picker"
```

`Super+G` の対象は `DP-1` と `DP-2` です。別のPCでは [Hyprland 設定](dot_config/hypr/hyprland.lua) のモニター名を実機に合わせてください。
