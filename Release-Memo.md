## For Vimmer

### news作成の便利かもコマンド

```
:r! git log --reverse v8.01.. --pretty=\%s | sed -e 's/^/* /'
```