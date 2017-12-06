## VirtualBoxをWindowsにインストールする

[VirtualBox](http://www.oracle.com/technetwork/server-storage/virtualbox/downloads/index.html?ssSourceSiteId=otnjp)をインストールする

## VagrantをWindowsにインストールする

[Vagrant](https://www.vagrantup.com/downloads.html)をインストールする

## Vagrantを実行するためのユーザーを作成する

このステップは、Windowsのユーザー名に日本語が含まれている方向けのエラー回避作です。
もし、ユーザー名が日本語の場合はエラーが出るため、英語名のアカウントを作成してください。

1.  Windowsボタンを押して人型のアイコンをクリックする。
2. 「アカウントの設定の変更」をクリック。
3.  左側にある「他のユーザ」をクリックし、「そのほかのユーザーをこのPCに追加」をクリック。
4. 「このユーザーのサインイン情報はありません」をクリック。
5. 「Microsoftアカウントを持たないユーザを追加」をクリック。
6.  「次へ」をクリック。

> ユーザー名: ror
> パスワード: ror
> パスワードのヒント: ruby on rails

8.  Windowsボタンを押して人型のアイコンで先ほど作った、ユーザーを切り替えて下さい。

![Windowsアカウント](https://t.gyazo.com/teams/yasslab/e8f88915bf1907829edc1d0891cb2cd5.png)

## Vagrantでスターターキットツールを使えるようにする

### 必要なアプリをダウンロードする

- [Git for Windows](https://git-scm.com/download/win) をインストールする

- sshクライアント([TeraTerm](http://ttssh2.sourceforge.jp/)など)をインストールする


### スターターキットを使えるようにする

※以下の手順は先ほど作ったユーザもしくは英字アカウントで行って下さい。

Windowsボタン右の検索マークを押し「PowerShell」と入力してPowerShellを左クリック、「別のユーザとして実行」をクリックする。

先ほど、入力したログイン情報を使って「OK」をクリックすると、PowerShellの入力画面が表示される

1. スターターキットを Gitからcloneする

次のコマンドを実行すると必要なキットが用意されます。

```
$ git clone https://github.com/yasslab/railstutorial.jp_starter_kit.git
```

2. `Vagrantfile` があるディレクトリに移動して、`vagrant up`を実行する

`cd`で移動した中に `Vafrantfile`があるので次のコマンドで実行する

```
$ cd /railstutorial.jp_starter_kit
$ vagrant up
```

3. TeraTermを起動し、`vagrant ssh`で出てきた設定情報をTeraTermに入力する。

> ホスト: 127.0.0.1
> TCPポート: 2222
> ユーザー名: vagrant
> パスワード: vagrant

4. `vagrant ssh` でゲストOSにログインする
```
$ vagrant ssh
```

5. `ruby --version` や `rails --version` でちゃんと動くか確かめる