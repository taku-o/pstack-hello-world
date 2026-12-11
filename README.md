# pstack-hello-world


## プラグインをインストールする
```markdown prompt
/plugin marketplace add cursor/plugins
/plugin install pstack@cursor-plugins
```

## まずは軽く動作確認する
```markdown prompt
/pstack:poteto-help
```

## モデルと推論予算を設定する
```markdown prompt
/pstack:setup-pstack
```

* smallで設定。設定後、いったんClaude Codeから抜ける。

## `/pstack:poteto-mode` でHello Worldを動かす

```markdown prompt
/pstack:poteto-mode カレントディレクトリに "Hello, pstack!" と出力する最小スクリプトを作って実行して。完了条件は実行結果に "Hello, pstack!" が出ること。
```

## pstack自信に説明資料を書かせる

```markdown prompt
/pstack:poteto-mode
docsディレクトリに"pstackでの開発の進め方"の資料を作成してください。
資料は日本語で、pstack初心者向けで、ソフトウエア開発者向けの資料を書きます。
promptの例も欲しいです。これも日本語で書きます。

進め方のパターンとしては、
- 簡単なもの
- 設計を指示して開発する時のやりかた
- 要件を詰めながら開発する時のやりかた
が欲しいです。

それぞれの進め方のパターン毎に別のファイルを生成して、
ファイル一覧ページも別にdocsディレクトリに用意する。

完了条件はdocsディレクトリ資料を作成するまでです。
```

