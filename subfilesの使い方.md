まず、統合する方の LATEX ファイル(今回は main.tex)のプリアンプル

`\usepackage{subfiles}`

を書き、本文の挿入したい位置に

`\subfile{自分のフォルダ/自分のファイル}`

を加えます。

そして自分の LATEX ファイルのプリアンプルは
`\documentclass[../main]{subfiles}`

だけにしておきます。

必要なプリアンプルは`main.tex`のプリアンプルに書いておいてください(独自設定を使いすぎるとconflictが起こるので気をつけてください)。

mainブランチの`main.tex`と`introduction`フォルダの`introduction.tex`に具体例があります。参考にしてください。