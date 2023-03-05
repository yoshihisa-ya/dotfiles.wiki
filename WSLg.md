## Setup WSLg
Windows 10 もしくは Windows 11 の WSLg で、 Arch Linux を利用し、 rxvt-unicode ターミナル環境を作成します。
日本語入力 ibus-skk, 仮想マシンマネージャ virt-manager も含まれます。
ネイティブ Linux が利用できない環境向けです。

## Arch Linux のセットアップ
https://github.com/yuk7/ArchWSL
`%USERPROFILE%\wsl\Arch` に展開し、 `Arch.exe` を実行します。

## Users
WSL を実行し、 root ユーザパスワードを設定した後、 sudo と一般ユーザを設定します。
```
>Arch.exe
# passwd
# echo "%wheel ALL=(ALL:ALL) NOPASSWD: ALL" > /etc/sudoers.d/wheel
# useradd -m -G wheel -s /bin/bash $USERNAME
# passwd $USERNAME
```
```
>Arch.exe config --default-user $USERNAME
```

## Initialize pacman
```
$ sudo pacman-key --init
$ sudo pacman-key --populate
$ sudo pacman -Sy archlinux-keyring
$ sudo pacman -Su
$ EDITOR=vim sudoedit /etc/pacman.d/mirrorlist
Server = http://mirrors.cat.net/archlinux/$repo/os/$arch
Server = http://ftp.tsukuba.wide.ad.jp/Linux/archlinux/$repo/os/$arch
Server = http://ftp.jaist.ac.jp/pub/Linux/ArchLinux/$repo/os/$arch
$ sudo pacman -Syu
```

## Network
`/etc/resolv.conf` を手動管理に変更し、 `search example.com` を利用できるようにします。
参考: [Troubleshooting Windows Subsystem for Linux](https://learn.microsoft.com/en-us/windows/wsl/troubleshooting#wsl-has-no-network-connectivity-once-connected-to-a-vpn)
```
$ sudo cp /etc/resolv.conf /etc/resolv.conf.new
$ sudo unlink /etc/resolv.conf
$ sudo mv /etc/resolv.conf.new /etc/resolv.conf
$ EDITOR=vim sudoedit /etc/resolv.conf
$ EDITOR=vim sudoedit /etc/wsl.conf
[network]
generateResolvConf=false
```

## LANG
```
$ sudo sed -i -e 's/#ja_JP.UTF-8/ja_JP.UTF-8/' /etc/locale.gen
$ sudo locale-gen
$ echo LANG=ja_JP.UTF-8 | sudo tee /etc/locale.conf
```

## yay
```
$ sudo pacman -S base-devel
:: fakeroot is in IgnorePkg/IgnoreGroup. Install anyway? [Y/n]
:: fakeroot and fakeroot-tcp are in conflict. Remove fakeroot-tcp? [y/N] y
$ sudo pacman -S git go
$ git clone https://aur.archlinux.org/yay.git
$ cd yay
$ makepkg -si
```

## environment
```
$ EDITOR=vim sudoedit /etc/environment
GTK_IM_MODULE=ibus
QT_IM_MODULE=ibus
XMODIFIERS=@im=ibus
```

## 環境依存ファイルの追加
他の WSL 環境などから、 ssh や rsync を用いて、 ~/.gnupg などをセットアップします。
```
$ yay -S openssh rsync
$ sudo systemctl start sshd
```
もし、 github.com 以外にも dotfiles が存在する場合、 git clone しておきます。
```
$ e_github_address="github.example.com"
$ e_github_username="$USERNAME"
$ mkdir -p "${HOME}/dev/src/${e_github_address}/${e_github_username}"
$ cd "${HOME}/dev/src/${e_github_address}/${e_github_username}"
$ git clone "https://${e_github_address}/${e_github_username}/dotfiles.git"
```

## dotfiles
chezmoi を実行します。
```
$ yay -S unzip
$ sh -c "$(curl -fsLS get.chezmoi.io)" -- init --apply yoshihisa-ya
$ zsh
$ chsh -s /bin/zsh
```

必要に応じて、 `.git/config` を変更します。
```
$ chezmoi cd
$ vi .git/config
[remote "origin"]
        url = git@github.com:yoshihisa-ya/dotfiles.git
        fetch = +refs/heads/*:refs/remotes/origin/*
[user]
        name = Yoshihisa Yamano
        email = your-email-address@example.com
[commit]
        gpgsign = false
```

## wsl-init
`~/bin/wsl-init` に、 .Xresources や ibus-daemon 起動のためのスクリプトを用意しているので、 Windows タスクスケジューラでログオン時に実行します。

- ユーザがログオン時
- 遅延時間 10秒 ( `jgregmac/hyperv-fix-for-devs` を利用している場合は、 `jgregmac/hyperv-fix-for-devs` が完了するまで遅延させる。)
- プログラム: `C:\Windows\System32\wsl.exe`
- 引数の追加: `-d Arch /home/$USER/bin/wsl-init` ($USER は実際のユーザ名に変更)
- 「AC電源のみ」のチェックを外す

## ibus-skk
ibus-setup を実行し、キーボードショートカットを `Ctrl + Space` に、入力メソッドに `英語(US)` を追加する。