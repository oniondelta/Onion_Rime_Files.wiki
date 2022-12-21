## 前言

官方編譯版本太舊，網友編譯版本紛多。其 librime 核心新舊和其外掛組件（如：librime-lua）有無和版本新舊不一定符合需求，故說明之。

不是相同 Rime 主程式版本號，內容功能就一樣，參看：[Rime 入門需知](https://github.com/oniondelta/Onion_Rime_Files/wiki/Rime-%E5%85%A5%E9%96%80%E9%9C%80%E7%9F%A5)


## Mac 鼠鬚管

推薦自行編譯：

> 鼠鬚管官方編譯版本，在簡繁、中英、全形半形等預設選項切換時會顯示狀態，但自行設定之選項則無法顯示。自行編譯最新版，所有選項切換時都會顯示狀態。

> 承上，還有下方說明外掛組件有無和版本新舊因素，推薦自行編譯。

> 鼠鬚管編譯方法請見：[鼠鬚管主程式編譯](https://github.com/oniondelta/Onion_Rime_Files/wiki/%E9%BC%A0%E9%AC%9A%E7%AE%A1%E4%B8%BB%E7%A8%8B%E5%BC%8F%E7%B7%A8%E8%AD%AF)

依賴官方編譯版：

- 於 rime 官方下載並安裝：

  > https://github.com/rime/squirrel/releases

- 下載 librime 含 librime-lua 新版之核心：

  > 確保 librime-lua 版本為最新。

  > https://github.com/hchunhui/librime-lua/suites/9748346318/artifacts/467986280

  > 如上方變舊版可從該處找尋更新版：https://github.com/hchunhui/librime-lua/actions

- 下載 Rime 官方更新版 librime 核心：

  > 上方 librime 核心沒有封裝 librime-octagram 該外掛，如有用到該功能，可用下面官方版本，下載含 plusins 字眼版本才含 librime-lua，但該版 librime-lua 版本舊了許多。

  > https://github.com/rime/librime/releases

- 置換鼠鬚管 librime 核心：

  > 上兩條目依需求擇一下載。

  > `librime.1.7.3.dylib` 更名為 `librime.1.dylib`

  > 於 `/Library/Input Methods/Squirrel.app/Contents/Frameworks` 置換 `librime.1.dylib` 同名檔案

- 完成後『務必重開機』

## Win 小狼毫

- 下載 fxliang 最新版並安裝：

  > 該版最大特色為候選框可設定圓角和陰影。

  > https://github.com/fxliang/weasel/releases

- 下載 librime 含 librime-lua 新版之核心：

  > 確保 librime-lua 版本為最新。

  > https://github.com/hchunhui/librime-lua/suites/9748346318/artifacts/467986280

  > 如上方變舊版可從該處找尋更新版：https://github.com/hchunhui/librime-lua/actions

- 下載 Rime 官方更新版 librime 核心：

  > 上方 librime 核心沒有封裝 librime-octagram 該外掛，如有用到該功能，可用下面官方版本，下載含 plusins 字眼版本才含 librime-lua，但該版 librime-lua 版本舊了許多。

  > https://github.com/rime/librime/releases

- 置換小狼毫 librime 核心：

  > 上兩條目依需求擇一下載。

  > 於 `C:\Program Files (x86)\Rime\weasel-0.14.3\` 置換 `rime.dll` 同名檔案。

- 完成後『務必重開機』


