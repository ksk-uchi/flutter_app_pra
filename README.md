# Steps

## 0. Install dependencies

```bash
$ which bash file mkdir rm which
$ sudo apt-get update -y && sudo apt-get upgrade -y;
$ sudo apt-get install -y curl git unzip xz-utils zip libglu1-mesa
$ sudo apt-get install \
      clang cmake git \
      ninja-build pkg-config \
      libgtk-3-dev liblzma-dev \
      libstdc++-12-dev
```

## 1. Add asdf plugin and install flutter

```bash
$ asdf asdf plugin add flutter
$ asdf list all flutter
$ asdf install flutter 3.19.5-stable
$ asdf global flutter 3.19.5-stable
```

## 2. Start project

```bash
$ mkdir flutter_app
$ asdf local flutter 3.19.5-stable
$ flutter doctor
```

### VSCode

1. flutter extension をインストール
2. `Shift + Ctrl + p` 「Flutter: Change SDK」で asdf install した SDK を指定
   - `/Users/{ユーザ名}/.asdf/installs/flutter/3.19.5-stable`
3. `Shift + Ctrl + p` 「Flutter: New Project > Application」を選択
   - プロジェクト名は `test_drive` とした
4. menu バーの「Run > Start Debugging」か F5 を押下しアプリケーションを立ち上げる
