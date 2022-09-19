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

## 開始編譯

* 從 GitHub 獲取檔案

  > ``` sh
  > git clone --recursive https://github.com/rime/librime.git
  > ```

* 獲取 librime 插件檔案

  > librime-charcode 插件，編譯後只能本機使用？！且需特別設定。[參考一](https://github.com/rime/librime/blob/master/README-mac.md#install-boost-c-libraries)、[參考二](https://github.com/rime/squirrel/issues/544)。

  > ``` sh
  > bash librime/install-plugins.sh rime/librime-sample
  > bash librime/install-plugins.sh lotem/librime-octagram
  > bash librime/install-plugins.sh hchunhui/librime-lua
  > ```

* 獲取 librime-lua 缺少之分支文件

  > 進到 lua 資料夾，clone 獲取缺少文件

  > ``` sh
  > cd /Users/〔使用者名稱〕/librime/plugins/lua
  > git clone https://github.com/hchunhui/librime-lua.git -b thirdparty --depth=1 thirdparty
  > ```

* 構建 boost

  > 退到 librime 資料夾，構建 boost

  > ``` sh
  > cd /Users/〔使用者名稱〕/librime/
  > make xcode/deps/boost
  > export BOOST_ROOT="$(pwd)/deps/boost_1_78_0"
  > ```

* 編譯完成

  > ``` sh
  > make xcode/deps
  > make xcode
  > ```

* 編譯後 librime 檔案位置

  `/Users/〔使用者名稱〕/librime/build/lib/Release/librime.1.7.3.dylib`

***
## 替換更新 librime 核心

* 鼠鬚管( Squirrel )

  > 把前面編譯好的 `librime.1.7.3.dylib` 更名為 `librime.1.dylib`

  > Squirrel.app 右鍵顯示套件內容，於其中 `/Contents/Frameworks/librime.1.dylib` 替換

***

## 參考連結

* https://github.com/rime/librime/blob/master/README-mac.md
