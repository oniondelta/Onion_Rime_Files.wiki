## 前言

官方編譯版本太舊，網友編譯版本紛多。其 librime 核心新舊和其外掛組件（如：librime-lua）有無和版本新舊不一定符合需求，故說明之。

不是相同 Rime 主程式版本號，內容功能就一樣，參看：[Rime 入門需知](https://github.com/oniondelta/Onion_Rime_Files/wiki/Rime-%E5%85%A5%E9%96%80%E9%9C%80%E7%9F%A5)


## Mac 鼠鬚管

以下「自行編譯」或「依賴官方編譯版」，兩者擇其一即可。

### 自行編譯：

鼠鬚管官方編譯版本，在簡繁、中英等預設選項切換時會顯示狀態，其他方式之前測試好像會不顯示？！

自行編譯最新版，所有選項切換時都會顯示狀態。

有用到 librime-charcode 不好附加，如有用到，推薦依賴官方編譯版，用替換 librime 核心方式。

編譯方法請見：[鼠鬚管主程式編譯](https://github.com/oniondelta/Onion_Rime_Files/wiki/%E9%BC%A0%E9%AC%9A%E7%AE%A1%E4%B8%BB%E7%A8%8B%E5%BC%8F%E7%B7%A8%E8%AD%AF)

### 依賴官方編譯版：

- 於 rime 官方下載並安裝：

  > https://github.com/rime/squirrel/releases

- 下載較新 librime 核心（兩版本依需擇一下載即可）：

  - librime 官方下載（推薦）：

    > 內含 librime-octagram、librime-lua、librime-charcode 三個功能插件。

    > 以下連結須登入 GitHub，否則無法下載！

    > https://github.com/rime/librime/suites/10581767960/artifacts/527049694

    > 如上方變舊版可從該處找尋更新版：https://github.com/rime/librime/actions

  - librime-lua 官方下載：

    > 此版 librime 核心沒封裝 librime-octagram 和 librime-charcode 功能插件。

    > 以下連結須登入 GitHub，否則無法下載！

    > https://github.com/hchunhui/librime-lua/suites/10375614145/artifacts/511845526

    > 如上方變舊版可從該處找尋更新版：https://github.com/hchunhui/librime-lua/actions

- 置換鼠鬚管 librime 核心：

  > 解壓縮 `rime-xxxx-macOS.tar.bz2` 於底下 `dist/lib` 尋找 `librime.x.x.x.dylib`（ librime.1.7.3.dylib 或 librime.1.8.3.dylib ）

  > `librime.x.x.x.dylib` 更名為 `librime.1.dylib`

  > 於 `/Library/Input Methods/Squirrel.app/Contents/Frameworks` 置換 `librime.1.dylib` 同名檔案

- 完成後『務必重開機』

## Win 小狼毫

### 依賴網友編譯版：

- 下載 fxliang 最新版並安裝：

  > 該版最大特色為候選框可設定圓角和陰影。

  > https://github.com/fxliang/weasel/releases

- 下載較新 librime 核心（兩版本依需擇一下載即可）：

  - librime 官方下載（推薦）：

    > 內含 librime-octagram、librime-lua、librime-charcode 三個功能插件。

    > 以下連結須登入 GitHub，否則無法下載！

    > https://github.com/rime/librime/suites/10581767960/artifacts/527049694

    > 如上方變舊版可從該處找尋更新版：https://github.com/rime/librime/actions

  - librime-lua 官方下載：

    > 此版 librime 核心沒封裝 librime-octagram 和 librime-charcode 功能插件。

    > 以下連結須登入 GitHub，否則無法下載！

    > https://github.com/hchunhui/librime-lua/suites/10375614145/artifacts/511845526

    > 如上方變舊版可從該處找尋更新版：https://github.com/hchunhui/librime-lua/actions

- 置換小狼毫 librime 核心：

  > 解壓縮 `rime-xxxx-Windows.7z` 於底下 `dist/lib` 尋找 `rime.dll` 檔

  > 於 `C:\Program Files (x86)\Rime\weasel-0.14.3\` 置換 `rime.dll` 同名檔案。

- 完成後『務必重開機』


