### BKGBUILD: パッケージビルド用スクリプトについて

Arch Linuxのビルドシステムを参考にしています。

#### 実行時に与えられる情報（書き換え可能）

* package_directory 変数 [デフォルト=./package]
* source_directory 変数 [デフォルト=./source]

#### スクリプト内で実装するもの

* 変数
    * package_name [必須]
        * パッケージの名前（[a-z], [0-9], -, _）
    * package_version [必須]
        * パッケージのバージョンID
    * package_release [必須]
        * パッケージのリリースID
    * url [任意]
        * パッケージに関するウェブページなどがあれば
    * license [任意]
        * パッケージのライセンス情報
        * わかる範囲で設定
    * depends [任意]
        * 依存するパッケージ
            * depends
    * provides [任意]
        * パッケージが提供するもの
            * provides=('hello')
            * provides=('hello=x.y.z')
                * バージョン指定
    * groups [任意]
        * パッケージが属するグループ
* 関数
    * build [任意]
        * $source_directoryに含まれるファイルに対してビルドの処理を記述する
            * makeの実行
            * 不要なファイルの削除
    * check [任意]
        * テストなどの実行 
            * make test
    * package [必須]
        * $source_directoryからパッケージに含めるファイルを移動
            * ~~fakerootでファイルの権限を設定~~
                * ユーザースペースのためのパッケージなのでビルドに管理者権限を必要とするようなことがあってはダメ
            * make DESTDIR=$package_directory install

#### リンク
* https://wiki.archlinux.org/index.php/PKGBUILD_(%E6%97%A5%E6%9C%AC%E8%AA%9E)

