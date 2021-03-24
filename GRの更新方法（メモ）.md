
    # gr/Reakfileのバージョンを更新
    cd gr
    rake version:update
    rake apt yum
    cd ..
    rake apt yum

ビルド方法とかインストール後のファイルの構成とかが変わっていたら4.で失敗するので随時修正。