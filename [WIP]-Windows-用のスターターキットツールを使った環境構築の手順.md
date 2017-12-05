## VirtualBoxをWindowsにインストールする

[VirtualBox](http://www.oracle.com/technetwork/server-storage/virtualbox/downloads/index.html?ssSourceSiteId=otnjp)をインストールする

## VagrantをWindowsにインストールする

[Vagrant](https://www.vagrantup.com/downloads.html)をインストールする

## Vagrantを実行するためのユーザーを作成する

このステップは、Windowsのユーザー名に日本語が含まれている方向けのエラー回避作です。
もし、ユーザー名が日本語の場合はエラーが出るため、英語名のアカウントを作成してください。

1.  スタートを押して右上の検索欄に「アカウント」を入力する。
2. 「他のユーザーアカウントを追加、削除、管理する」をクリック。
3.  アカウントの管理画面の「その他のアカウント」をクリック。
4. 「アカウントを追加する」をクリック。
5. 「Microsoftアカウントを使わずにサインインする(お勧めしません)」をクリック。
6.  ローカルアカウントをクリック。

> ユーザー名: ror
> パスワード: ror
> パスワードのヒント: ruby on rails

7.「完了」をクリック。
8. スタートボタンを押して右上の名前の横からユーザーを切り替える。
![スクリーンショット 2015-04-02 11.37.50.png](https://qiita-image-store.s3.amazonaws.com/369/2074/f882c6a6-c497-8e87-0935-8781b88c60f9.png)


## sshクライアント([TeraTerm](http://ttssh2.sourceforge.jp/)など)をインストールする


## 5. `Vagrantfile` があるディレクトリに移動して、`vagrant up`を実行する
## 6. `vagrant ssh` でゲストOSにログインする
## 7. `ruby --version` や `rails --version` でちゃんと動くか確かめる