git bashのコンソールで以下の項目を設定する。

```
//改行文字の自動変更機能のOFF
git config core.autocrlf=false

//ファイル名を表示する際にマルチバイト文字のエスケープをOFF
git config core.quotepath=false

//logコマンドやdiffコマンド時のpagerの設定(lessコマンド+文字セット(UTF-8))
git config --global core.pager "LESSCHARSET=utf-8 less"
```