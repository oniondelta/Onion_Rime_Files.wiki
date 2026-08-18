## 編譯環境準備

* 下載安裝 Xcode

  > https://itunes.apple.com/tw/app/xcode/id497799835?mt=12

* 安裝 Xcode Command Line Tools

  > ``` sh
  > xcode-select --install
  > ```

* 安裝 Homebrew

  > ``` sh
  > /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install.sh)"
  > ```

* Homebrew 安裝 cmake、git 編譯工具

  > ``` sh
  > brew install cmake git
  > ```

* 需 Python，Mac 原生已有

* Homebrew 安裝 deps 依賴包（該項請忽略，不要執行⚠️，除非 macOS 版本太舊，yaml-cpp 要降版才能安裝時，才需要）

  > ``` sh
  > brew install yaml-cpp  #此處示意，非直接輸入該行程式碼！而是改用 yaml-cpp.rb 安裝舊的依賴包
  > brew install leveldb glog googletest marisa opencc
  > ```


## 編譯

* 從 GitHub 獲取檔案

  > ``` sh
  > git clone --recursive https://github.com/rime/librime.git
  > ```

* 獲取 librime 插件檔案

  > ``` sh
  > #可不用# bash librime/install-plugins.sh rime/librime-sample
  > 
  > bash librime/install-plugins.sh rime/librime-predict
  > bash librime/install-plugins.sh lotem/librime-octagram
  > bash librime/install-plugins.sh hchunhui/librime-lua
  > ```

  > 備註： librime-charcode 插件，編譯後只能本機使用？！且需特別設定。[參考一](https://github.com/rime/librime/blob/master/README-mac.md#install-boost-c-libraries)、[參考二](https://github.com/rime/squirrel/issues/544)、[參考三](https://github.com/alswl/librime/blob/cfd8ef961ca750fb57cc7f477486ff9b7e842f16/README-alswl.md)、[參考四](https://github.com/rime/librime/issues/386)。不推薦附加，因 lua 也可做出相同功能替代。

* 獲取 librime-lua 缺少之分支檔案

  > 移到 lua 資料夾，clone 缺少之檔案

  > ``` sh
  > cd /Users/〔使用者名稱〕/librime/plugins/lua
  > git clone https://github.com/hchunhui/librime-lua.git -b thirdparty --depth=1 thirdparty
  > ```

  > 備註：-b 〈分支名〉（只下載該分支檔案，第一個 thirdparty 為分支名稱）；--depth=1 （只下載最新 commit 的檔案）；最後的 thirdparty 為 clone 到的資料夾（最後一個 thirdparty 為資料夾名稱）

* 編譯 deps 依賴包

  > 移到 librime 資料夾，編譯 deps 依賴包 

  > ``` sh
  > cd /Users/〔使用者名稱〕/librime/
  > make deps
  > ```

* 個別編譯 deps 依賴包（該項請忽略，不要執行⚠️，特殊情形才需執行此條）

  > This builds libraries located at librime/deps/*, and installs the build artifacts to librime/include, librime/lib and librime/bin.
You can also build an individual library, eg. opencc, with:

  > ``` sh
  > make deps/opencc
  > ```

* 完成編譯

  > ``` sh
  > make
  > ```

* 編譯後 librime 檔案和其 plusgins 外掛組件位置

  > `/Users/〔使用者名稱〕/librime/build/lib/Release/librime.1.7.0.dylib`

  > `/Users/〔使用者名稱〕/librime/build/lib/Release/rime-plugins`

## 替換更新 librime 核心

* 鼠鬚管( Squirrel )

  > 把前面編譯好的 `librime.1.7.0.dylib` 更名為 `librime.1.dylib`。

  > `/Library/Input Methods/Squirrel.app` 右鍵顯示套件內容，其下 `/Contents/Frameworks/` 置換 `librime.1.dylib` 和 `rime-plugins` 資料夾。


## 參考連結

* https://github.com/rime/librime/blob/master/README-mac.md
