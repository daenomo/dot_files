# dot_files

個人用のドットファイル（設定ファイル）リポジトリです。

## 概要

このリポジトリには、ターミナル環境の設定ファイルが含まれています。

## ファイル一覧

### `.tmux.conf`
tmux（ターミナルマルチプレクサ）の設定ファイル。

**主な機能:**
- **Vim 風のキーバインディング**: ペイン移動・リサイズが Vim と同じ操作で可能
- **マウスサポート**: ウィンドウ・ペイン操作とスクロールをマウスで実行可能
- **256色 + TrueColor**: 高品質な色表示対応
- **大容量履歴**: 100,000 行の履歴を保持
- **自動ウィンドウ名変更**: アクティブなプロセスに応じてウィンドウ名を自動更新

**主なキーバインディング:**
- `Ctrl-H/J/K/L`: ペイン移動（左/下/上/右）
- `Shift-H/J/K/L`: ペインサイズ調整
- `|`: ウィンドウを水平分割
- `-`: ウィンドウを垂直分割
- `r`: 設定ファイルをリロード
- コピーモード: `v` で選択開始、`y` でコピー

### `.zshrc`
Zsh シェルの設定ファイル。mise、fzf、zoxide、Starship、FCITX5 を統合します。

**含まれる設定:**
- **mise**: 開発ツールとランタイムの管理・有効化
- **fzf**: シェル履歴検索やファイル検索。`fd` による検索と `bat` のプレビューに対応
- **zoxide**: ディレクトリ移動の履歴管理
- **Starship**: 高速なカスタムプロンプト
- **FCITX5**: 日本語入力サポート（GTK・Qt アプリ対応）
- **便利なコマンド・Git エイリアス**: `eza`、`bat`、`lazygit`、Git 操作、親ディレクトリへの移動など

**主な特徴:**
- セクション化された設定で保守性を向上
- 日本語コメント付きで設定内容を明確化
- `$HOME` 変数を使用した相対パスで移植性を確保

### `starship.toml`
Starship プロンプトの設定ファイルです。

**主な特徴:**
- ディレクトリと Git ブランチ・ステータスを表示
- Solarized Dark カラーを使用
- 成功時は緑、失敗時は赤のプロンプト記号を表示

### `.config/mise/config.toml`
mise の設定ファイルです。実験的機能を有効にし、リリースから 24 時間の待機期間（Node.js、jq、GHC、Copilot CLI を除く）、asdf/vfox バックエンドの無効化、npm の Bun 利用、uvx の設定を管理します。

**管理対象ツール:**
- **言語・ランタイム**: Go、GHC、Java (Corretto)、Node.js (LTS)、Rust
- **開発・パッケージ管理**: Bun、GitHub CLI、Copilot CLI、pnpm、uv
- **検索・ナビゲーション**: fzf、ripgrep、fd、zoxide
- **ファイル・Git・システム操作**: bat、eza、yq、delta、lazygit、bottom、jq、Starship

## インストール方法

```bash
# リポジトリをクローン
git clone https://github.com/daenomo/dot_files.git ~/dot_files

# tmux 設定をホームディレクトリにシンボリックリンク
ln -s ~/dot_files/.tmux.conf ~/.tmux.conf

# Starship 設定をホームディレクトリの設定場所にシンボリックリンク
mkdir -p ~/.config
ln -s ~/dot_files/starship.toml ~/.config/starship.toml

# mise 設定をホームディレクトリの設定場所にシンボリックリンク
mkdir -p ~/.config/mise
ln -s ~/dot_files/.config/mise/config.toml ~/.config/mise/config.toml

# tmux を起動（既存の tmux セッションを使用している場合は設定をリロード）
tmux
# または既存セッション内で Ctrl-b + r
```

## 設定の変更

`.tmux.conf` を編集した後、tmux セッション内で以下を実行して設定をリロード：

```
Ctrl-b + r
```

またはコマンドラインから：

```bash
tmux source-file ~/.tmux.conf
```

## ライセンス

このリポジトリのコンテンツは自由に使用・改変できます。

## 関連リンク

- [tmux 公式ドキュメント](https://github.com/tmux/tmux/wiki)
- [.tmux.conf サンプル集](https://github.com/tmux/tmux/wiki/Getting-Started)
