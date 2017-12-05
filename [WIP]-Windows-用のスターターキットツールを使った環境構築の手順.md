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

7. 「完了」をクリック。
8.  スタートボタンを押して右上の名前の横からユーザーを切り替える。

![Windows画面ログイン](https://t.gyazo.com/teams/yasslab/04c4da292531aa1396aa2de9fb4f9fce.png)

## sshクライアント([TeraTerm](http://ttssh2.sourceforge.jp/)など)をインストールする
## スターターキットをCloneしてくる

```
$ git clone https://github.com/yasslab/railstutorial.jp_starter_kit.git

```
## `Vagrantfile` があるディレクトリに移動して、`vagrant up`を実行する

※以下の手順は先ほど作ったユーザもしくは英字アカウントで行って下さい。

スタートボタンを押して右上の方の検索マークを押し「PowerShell」と入力してPowerShellを実行

```
$ cd railstutorial.jp_starter_kit
$ vagrant up
```

## 6. `vagrant ssh` でゲストOSにログインする
```
$ vagrant ssh
```
## 7. `ruby --version` や `rails --version` でちゃんと動くか確かめる