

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
# pstack-hello-world
# pstack-hello-world
