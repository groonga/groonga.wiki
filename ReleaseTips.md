## For Vimmer

### news作成の便利かもコマンド

```
:r! git log --reverse v8.01.. --pretty=\%s | sed -e 's/^/* /'
```

### .rstのリアルタイムプレビュー

https://github.com/clear-code/vim.d/commit/d4fceab903d384891c3069d8a39acaa4c5557704

### .rstと.poを切り替えるやつ

https://github.com/clear-code/vim.d/commit/1ad89698e474d2b7a04bbabe3426ef9b448968e7

### 開いているファイルをPoeditで開く

```
:! poedit % &
```