
    # gr/Reakfileのバージョンを更新

```
git submodule update -i
cd gr
vi Rakefile
rake version:update
rake apt yum
cd ..
rake apt yum
```

ビルド方法とかインストール後のファイルの構成とかが変わっていたら`gr`での`rake apt yum`で失敗するので随時修正。