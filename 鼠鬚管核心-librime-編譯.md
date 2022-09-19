## 編譯環境準備

* 下載安裝xcode

  https://itunes.apple.com/tw/app/xcode/id497799835?mt=12

* 安裝 Xcode Command Line Tools

  > ``` sh
  > xcode-select --install
  > ```

* 安裝 Homebrew

  > ``` sh
  > /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install.sh)"
  > ```

* 用 Homebrew 安裝 cmake、git、boost

  > ``` sh
  > brew install cmake git boost
  > ```

* 需 Python，Mac 原生已有，可略過？！

***

## 開始編譯 librime

* 從 GitHub 獲取檔案

  > ``` sh
  > git clone --recursive https://github.com/rime/librime.git
  > ```

* 獲取 librime 常用插件檔案

  > librime-charcode 插件，好似編譯後只能本機使用？！且需特別設定。[參考一](https://github.com/rime/librime/blob/master/README-mac.md#install-boost-c-libraries)、[參考二](https://github.com/rime/squirrel/issues/544)。

  > ``` sh
  > bash librime/install-plugins.sh rime/librime-sample
  > bash librime/install-plugins.sh lotem/librime-octagram
  > bash librime/install-plugins.sh hchunhui/librime-lua
  > ```

* 獲取 librime-lua 插件缺少之分支文件

  > 進到 lua 資料夾內，下載所需 librime-lua 分支文件

  > ``` sh
  > cd /Users/〔使用者名稱〕/librime/plugins/lua
  > git clone https://github.com/hchunhui/librime-lua.git -b thirdparty --depth=1 thirdparty
  > ```

* 構建 boost

  > 退到 librime 資料夾中，開始 boost

  > ``` sh
  > cd /Users/〔使用者名稱〕/librime/
  > make xcode/deps/boost
  > export BOOST_ROOT="$(pwd)/deps/boost_1_78_0"
  > ```

* 最後編譯完成

  > ```
  > make xcode/deps
  > make xcode
  > ```

* 編譯後 librime 檔案

  > 位置： `/Users/〔使用者名稱〕/librime/build/lib/librime.1.7.3.dylib`

***

## 使用場景

* librime 核心更新

  > 把 `librime.1.7.3.dylib` 檔名修改成 `librime.1.dylib`

  > 於 `/Library/Input Methods/Squirrel.app/Contents/Frameworks/` 替換檔案

  > 重新部署，完成 librime 核心更新

* 替換 squirrel 的 librime 核心

  > 這邊編譯 squirrel 主程式過程只要附加 `librime-lua` 插件皆失敗，故用替換方式

  > 同場景一 `librime.1.7.3.dylib` 檔名修改成 `librime.1.dylib`

  > `/Squirrel.app/Contents/Frameworks/`替換檔案

***

## 參考連結

* https://github.com/rime/librime/blob/master/README-mac.md