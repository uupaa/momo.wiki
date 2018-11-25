このエントリでは、Ubuntu 18.04 のインストールから、momoのビルドまでの手順を説明します。

1. Install Ubuntu
2. Setup Packages

# Install Ubuntu

USBメモリ に Ubuntu のブートイメージを焼き込みます。Macと空のUSBメモリ(USB 3.0 16GB)を用意します。
> この作業はおよそ1時間かかります。

- Mac のディスクユーティリティを使い、USBメモリをFAT32で初期化します。
- https://www.ubuntu.com/download/desktop から Ubuntu 18.04 LTS をダウンロードし iso イメージを解凍します。
- https://www.balena.io/etcher/ をダウンロードし、USBメモリに、isoイメージを書き込みます。
- USB メモリからブートし、Ubuntu をインストールします。
- Ubuntu インストール後は、OSからの指示に従い、必要なパッケージのupdateを行ってください。

# Setup Packages

素の状態のUbuntuに必要なパッケージを追加しビルド環境を構築します。
> この作業はおよそ20分かかります。

Chrome をインストールします。

```sh
sudo apt install -y git make curl
```

Docker CE x86版をインストールします。

```sh
sudo apt remove docker docker-engine docker.io
sudo apt update
sudo apt install -y apt-transport-https ca-certificates software-properties-common
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"`
sudo apt update
sudo apt install -y docker-ce
```

> via: [Get Docker CE for Ubuntu](https://docs.docker.com/install/linux/docker-ce/ubuntu/)  
> via: [Ubuntuにdockerをインストールする](https://qiita.com/tkyonezu/items/0f6da57eb2d823d2611d)


Ubuntu では docker の実行には root 権限が必要です。 `docker ps` を実行すると `Got permission denied...` とエラーが表示される事になります。

現在のログインユーザを docker グループに追加すると sudo なしでも docker コマンドを実行できるようにします。

```sh
# 現在のログインユーザを docker グループに追加する
sudo gpasswd -a $(whoami) docker  

# docker.sock にグループに対する書き込み権限を与える
sudo chgrp docker /var/run/docker.sock

# docker daemon を再起動する
sudo service docker restart

# 動作確認
docker ps
```

> via: [dockerコマンド実行時の「Got permission denied while trying to connect to the Docker daemon socket」](https://tech.librastudio.co.jp/index.php/2018/07/14/post-1924/)

一連のコマンド実行後にも同じエラーが表示される場合は、一度再起動してください。

# Build

momo (x86_64) をビルドします。
> この作業はマシンパワーにもよりますが、30〜1時間かかります。

```sh
cd ~
mkdir work
cd work
git clone --recursive https://github.com/uupaa/momo.git
cd momo/build
make x86_64
```

# vainfo

[vainfo](vainfo) コマンドを実行し、QSVが利用可能かどうかを確認します。
