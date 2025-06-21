## 前言

官方於各系統編譯之核心版本不一，網友編譯版本紛多。其 librime 核心新舊和其外掛組件（如：librime-lua）有無、版本新舊，不一定相容方案設置，故說明之。

不是相同 Rime 主程式版本號，內容功能就一樣，參看：[Rime 入門需知](https://github.com/oniondelta/Onion_Rime_Files/wiki/Rime-%E5%85%A5%E9%96%80%E9%9C%80%E7%9F%A5)

由於官方可能隨時更新打包釋出新版 app，或是許久才更新，如果方案設置符合官方版本，下載官版即可，以下跳過。

## Mac 鼠鬚管

20230131 Mac 鼠鬚管直接使用[官方最新編譯](https://github.com/rime/squirrel/releases)即可相容方案設置。

之後如果本方案設置使用新功能或函數，再使用下列方法。

以下「自行編譯」或「依賴官方編譯版」，兩者擇其一即可。

### 自行編譯：

有用到 librime-charcode 不好在編譯時附加，如有用到，可用替換 librime 核心方式。

編譯方法請見：[鼠鬚管主程式編譯](https://github.com/oniondelta/Onion_Rime_Files/wiki/%E9%BC%A0%E9%AC%9A%E7%AE%A1%E4%B8%BB%E7%A8%8B%E5%BC%8F%E7%B7%A8%E8%AD%AF)

### 依賴官方編譯版（更換 librime 核心）：

- 於 rime 官方下載並安裝：

  > https://github.com/rime/squirrel/releases

- 下載較新 librime 核心（兩版本依需擇一下載即可）：

  - librime 官方下載（推薦）：

    > 內含 librime-octagram、librime-lua、librime-charcode 三個功能插件。

    > https://github.com/rime/librime/releases

    > 可從該處找尋更新版：https://github.com/rime/librime/actions ，須登入 GitHub，否則無法下載！

  - librime-lua 官方下載：

    > 此版 librime 核心沒封裝 librime-octagram 和 librime-charcode 功能插件。

    > 以下連結須登入 GitHub，否則無法下載！

    > https://github.com/hchunhui/librime-lua/suites/10375614145/artifacts/511845526

    > 如上方變舊版可從該處找尋更新版：https://github.com/hchunhui/librime-lua/actions

- 置換鼠鬚管 librime 核心：

  > 解壓縮 `rime-xxxx-macOS-universal.tar.bz2` 於底下 `dist/lib` 尋找 `librime.x.x.x.dylib`（依版本如：librime.1.11.2.dylib 等）和 `rime-plugins` 資料夾。

  > `librime.x.x.x.dylib` 更名為 `librime.1.dylib`。

  > 於 `/Library/Input Methods/Squirrel.app/Contents/Frameworks` 置換 `librime.1.dylib` 同名檔案，並加入 `rime-plugins` 資料夾。

  > 「重新部署」。

- 完成後『建議重開機』

## Win 小狼毫

20250604 Windows 小狼毫 0.17.4 直接使用[官方最新編譯](https://github.com/rime/weasel/releases)即可相容方案設置。

之後如果本方案設置使用新功能或函數，再使用下列方法。

### 依賴官方或網友編譯版（更換 librime 核心）：

- 下載並安裝（兩版本擇一下載即可，推薦官方）：

  - 於 rime 官方下載並安裝（推薦）：

    > https://github.com/rime/squirrel/releases

  - 於 fxliang 下載並安裝：

    > 該版最大特色為候選框可設定圓角和陰影。（現在官方版也可）

    > 該版較舊版本：https://github.com/fxliang/weasel/releases

    > 該版於上方連結 releases 中好似不再發佈更新，改至 https://github.com/fxliang/weasel/actions ，需登入 GitHub。

    <!-- 20230411 其最新版之 librime 核心和 librime-lua 皆為最新，除非有進一步更新，可不用進行下面動作。(舊版最新，現在不是，註解掉)-->

- 下載較新 librime 核心（兩版本依需擇一下載即可）：

  - librime 官方下載（推薦）：

    > 內含 librime-octagram、librime-lua、librime-charcode 三個功能插件。

    > https://github.com/rime/librime/releases

    > 可從該處找尋更新版：https://github.com/rime/librime/actions ，須登入 GitHub，否則無法下載！

  - librime-lua 官方下載：

    > 此版 librime 核心沒封裝 librime-octagram 和 librime-charcode 功能插件。

    > 以下連結須登入 GitHub，否則無法下載！

    > https://github.com/hchunhui/librime-lua/suites/10375614145/artifacts/511845526

    > 如上方變舊版可從該處找尋更新版：https://github.com/hchunhui/librime-lua/actions

- 置換小狼毫 librime 核心：

  > 於「工作管理員」把「小狼毫算法服務」結束工作。

  > 解壓縮 `rime-xxxx-Windows-xxxx-x64.7z` 於底下 `dist/lib` 尋找 `rime.dll` 檔。

  > 於 `C:\Program Files (x86)\Rime\weasel-0.16.3\` 置換 `rime.dll` 同名檔案。

  > 點擊開始選單「小狼毫輸入法」中的「小狼毫算法服務」和「【小狼毫】重新部署」。

- 完成後『建議重開機』


