[:us:](https://github.com/ryotako/fish-completion-generator) :jp:

# fish-completion-generator

[![Build Status][travis-badge]][travis-link]
[![Slack Room][slack-badge]][slack-link]
[![fish2.7.0](https://img.shields.io/badge/fish-2.7.0-brightgreen.svg)](https://github.com/fish-shell/fish-shell)

コマンドの`--help`オプションの出力から，fish shellの補完設定を生成します．

## インストール

[fisherman]を使う場合

```
fisher ryotako/fish-completion-generator
```

## 使い方

```fish
名前:
    gencomp - fish-shellのための補完生成器

使い方:
    gencomp [オプション] [コマンド名...]

OPTIONS:
    -d, --dry-run      補完を実行せず，補完設定を出力します．
                       確認用や，詳細な自作補完設定の雛形にどうぞ．
    --edit             生成した補完設定ファイルをエディタで開きます．
    --erase            生成した補完設定ファイルを消去します．
    -l, --list         生成した補完設定の一覧を表示します．
    -r, --root         補完設定ファイルの保存先ディレクトリを表示します．
    -S, --subcommands  このオプションが指定されると，コマンドのサブコマンドについても補完を試みます．
    -u, --use          コマンドのヘルプメッセージを表示する方法を指定します．
　　　　　　　　　　　　　--helpオプションが存在しないコマンドについて有用です．
                       オプション引数に与えられた文字列中の``{}''がコマンド名に置き換えられます．
    -w, --wraps        既存のコマンドの補完設定を引き継ぎます．
    -h, --help         このヘルプを表示します．

変数:
    gencomp_dir        補完設定を保存するためのディレクトリです．
                       デフォルトは~/.config/fish/generated_completionsです．

例:
    gencomp peco
    gencomp ghq --subcommands
    gencomp bd --use '{} -h' # {}がbdで置き換えられます
    gencomp my-git --wraps git
```


[travis-link]: https://travis-ci.org/ryotako/fish-completion-generator
[travis-badge]: https://img.shields.io/travis/ryotako/fish-completion-generator.svg
[slack-link]: https://fisherman-wharf.herokuapp.com
[slack-badge]: https://fisherman-wharf.herokuapp.com/badge.svg
[fisherman]: https://github.com/fisherman/fisherman
