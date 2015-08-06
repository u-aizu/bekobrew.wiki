# Bekobrew Project

UNDER CONSTRUCTION

## Motivation

* 会津大学の学内ワークステーション環境で利用できるユーザースペースなパッケージ管理システムをつくる
* モダンなソフトウェアをインストールして使う（要らなくなったら削除）
* ソフトウェアのバージョン切り替えを気軽に行う

## Design

### Install bekobrew

`bekorc` というファイルを source コマンドで実行するだけで環境変数などがいい感じに設定されて、bekobrew 自身を含め信用済みのパッケージ（ビルド時に最低限必要なりそうなパッケージ）などがすぐに使える。

```
$ echo 'source /path/to/bekobrew/etc/bekorc' >> ~/.bashrc
$ source ~/.bashrc
$ bekobrew --version
bekobrew 1.2.3
$ trusted-pkg --version
trusted-pkg 1.2.3
```

* [ ] `bekobrew` グループの申請
  - `/path/to/bekobrew` の管理
  - パッケージをメンテナンスする人達の学籍番号を追加
  - AINS利用に関する注意事項: http://web-int.u-aizu.ac.jp/labs/istc/ipc/rules/caution.html
* [ ] `/path/to/bekobrew` の確保
  - グループの共有ディレクトリなど

### Create a package

```
$ echo 'bkg_name=awesome-pkg ...' > BKGBUILD
$ bekobrew publish
=> BKGBUILD を JSON などでシリアライズしてレジストリに投げる
$ bekobrew search awesome
awesome-pkg
$ bekobrew install awesome-pkg
$ awesome-pkg --version
awesome-pkg 1.2.3
```

#### BKGBUILD

```
bkg_name="パッケージ名"
bkg_version="バージョン"
bkg_deps=( 依存するパッケージ )
bkg_sources=( アーカイブのURL )
bkg_sums=( アーカイブのハッシュ値 )
bkg_build() { make など }
bkg_package() { make install など }
bkg_test() { 動作確認 }
```

* PKGBUILD - ArchWiki: https://wiki.archlinux.org/index.php/PKGBUILD
