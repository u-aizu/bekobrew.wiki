*The userspace package manager for the University of Aizu.*


## プロジェクトの目的
* 会津大学にあるワークステーション環境で利用できるパッケージマネージャーをつくる。



## 機能要件

### 概要
* パッケージ管理
    * パッケージの追加と削除
    * パッケージの依存関係解決
* パッケージのビルド


### システムアーキテクチャ
![System Architecture](https://googledrive.com/host/0Bz19k_5gA4wVWTRGNDhadndWTlU/m002_system_architecture.svg)

* パッケージの配信方法
    * GitHub
        * ビルド済みパッケージ
            * http://u-aizu.github.io/bekobrew/packages/{arch}/{package-name}.tar.gz
        * ビルドスクリプト（パッケージの情報を含む）
            * http://u-aizu.github.io/bekobrew/packages/{package-name}.recipe
    * P2P Cache
        * ビルド済みのパッケージをローカルで共有
* ビルドシステム
    * ビルドスクリプトの実行
    * ビルドスクリプトの微調整
* パッケージマネージャー
    * パッケージの追加
        * パッケージのダウンロード
        * ビルドスクリプトの呼び出し
        * パッケージのハッシュ、署名確認
    * パッケージの削除
    * パッケージの依存関係解決



### パッケージをインストールするときの流れ
![Installation Processes](https://googledrive.com/host/0Bz19k_5gA4wVWTRGNDhadndWTlU/m003_package_installation.svg)

以下、二通りのインストール方法を提供する:
* ビルド済みパッケージのインストール
    * 基本的なパッケージに限定する
        * GNU coreutils, GNU make, git or etc...
* ビルドしてインストール



## 開発関連

### Gitリポジトリの運用モデル
![Git Repository Model](https://googledrive.com/host/0Bz19k_5gA4wVWTRGNDhadndWTlU/m001_repositories.svg)

* GitHubリポジトリ
    * [u-aizu/bekobrew](https://github.com/u-aizu/bekobrew)
        * リリース用のリポジトリ
    * [sh19910711/bekobrew](https://github.com/sh19910711/bekobrew)
        * 開発用のリポジトリ


### ブランチの運用モデル
![Git Branching Model](https://googledrive.com/host/0Bz19k_5gA4wVWTRGNDhadndWTlU/m004_branching_model.svg)

#### [u-aizu/bekobrew](https://github.com/u-aizu/bekobrew)
* [master](https://github.com/u-aizu/bekobrew/tree/master)
    * パッケージマネージャーやビルドシステム開発用
    * プルリクエストをマージする
* [installer-dev](https://github.com/u-aizu/bekobrew/tree/installer-dev)
    * システムインストール用スクリプト開発用
    * プルリクエストをマージする
* [gh-pages](https://github.com/u-aizu/bekobrew/tree/gh-pages)
    * システムインストール用スクリプトや配信するパッケージを含む
    * ここに含まれるファイルは http://u-aizu.github.io/bekobrew/ 上で公開される。

#### [sh19910711/bekobrew](https://github.com/sh19910711/bekobrew)
* [master](https://github.com/sh19910711/bekobrew/tree/master)
    * パッケージマネージャーやビルドシステム開発用
    * 安定版
    * sh19910711/bekobrew/developをマージ
    * u-aizu/bekobrew/masterにプルリクエスト
* [develop](https://github.com/sh19910711/bekobrew/tree/master)
    * パッケージマネージャーやビルドシステム開発用
    * 開発版。変更はここに集約する
* [installer-dev](https://github.com/sh19910711/bekobrew/tree/installer-dev)
    * システムインストール用スクリプト開発用
    * u-aizu/bekobrew/installer-devにプルリクエスト
