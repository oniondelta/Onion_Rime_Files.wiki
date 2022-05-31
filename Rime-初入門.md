- Rime 為跨平臺的輸入法算法框架，為以下統稱：

|Windows|Mac|Linux|Android|iOS|
| ---- | ---- | ---- | ---- | ---- |
|小狼毫( weasel )|鼠鬚管( squirrel )|中州韻( ibus-rime )|同文輸入法( trime )|iRime 輸入法|


> - Linux 上還有 fcitx-rime 和 fcitx5-rime 。另有個別軟體專用 emacs-rime。

> - 以上為 Rime 在各個平臺的［前端介面］，或稱「殼」，非核心！當然其中是有包裹核心。

> - Rime 的［核心］叫「 librime 」，各個平臺都是此名稱！

> - 「 librime-lua 」為「 librime 」其中一個［外掛套件］，補充原本沒有的功能和操作。

> - ［前端介面］、［核心］、［外掛套件］分別有不同新舊版本，可自行組合封裝。

> - 網上封裝好的 Rime 程式，即使是最新版，這三個組件不一定都是最新版。


- 「方案」為各種拼音、注音、倉頡……輸入法的字典檔、設定檔等相關文件集合。

> - 把「方案」用到的所有文件置入「用戶設定」資料夾，其名稱為「 Rime 」或「 rime 」，「重新部署」後，程式會依靠前項三個組件來實現輸入法各種功能。

> - 雖然 Rime 「方案」文件在各平臺通用，但封裝的［前端介面］、［核心］、［外掛套件］版本新舊不同，會有不相容情形發生。如：某些「方案」設定寫法在 A 平臺沒問題，但在 B 平臺會無法作用。故請注意各個版本號！

> - 「 installation.yaml 」可檢視［前端介面］［核心］版本。

- 修改、新增、刪除「方案」相關文件後，皆須按「重新部署」才可作用。


> - 「重新部署」會在「用戶設定( Rime )」底下的「 build 」：建立「 .table.bin 」固態詞典、「 .prism.bin 」，以利打字時程式快速反應運作，建立「 .reverse.bin 」供反查用，並彙整另存「 .schema.yaml 」方案設定檔，如後來修改的設定檔出現錯誤語法，會使用「 build 」中「 .schema.yaml 」的設定。


- 不要去修改「用戶設定( Rime )」底下「 build 」内的文件！網上好幾篇文章教人在此作修改 orz 


- 各平臺「方案」置入路徑，或稱「用戶設定」資料夾：
```
%APPDATA%\Rime  ( Windows 小狼毫 )
~/Library/Rime  ( Mac OS 鼠鬚管 )
~/.config/ibus/rime  ( Linux 中州韻 )
~/.config/fcitx/rime  ( Linux )
```


- 路徑下，「 default.custom.yaml 」該檔為〔新增〕或〔關閉〕方案的地方！最初始不存在，需自行建立。


- 承上，以下為洋蔥純注音方案範例：


```
patch:
  schema_list:
    - schema: bopomo_onion
    - schema: cangjie5


#「 bopomo_onion 」為純注音主方案，「 cangjie5 」為掛接反查用方案。
# 掛接方案只是相對性的稱呼，也可直接當主方案用。
# 主方案、掛接方案，置入後第一次「重新部屬」皆需開通，功能才正常完整。
```


- 檔名末尾「 .schema.yaml 」為「方案」設定檔。


- 檔名末尾「 .dict.yaml 」為字典（詞庫）檔。


- 單純的「 .yaml 」，如：punctuation.yaml，可供多個不同設定檔引用其內含的程式碼。PS：特定名稱除外，如：Mac 系統預設介面外觀設定檔 squirrel.yaml。


- 「 xxx.custom.yaml 」為名稱「 xxx.schema.yaml 」設定檔之補丁（修改檔），也可為名稱「 xxx.yaml 」之補丁（修改檔）。可不改變原文件程式碼內容，但對該「方案」文件作修改。


- Mac 鼠鬚管：「 squirrel.custom.yaml 」該檔為介面外觀設定檔。


- Win 小狼毫：「 weasel.custom.yaml 」該檔為介面外觀設定檔。


- 「 rime.lua 」為 Rime 外掛 librime-lua 之設定檔（程式碼檔）。


- 「 opencc 」資料夾內為 opencc 內建濾鏡功能相關檔案匯入處。


- 「 .userdb 」為打字紀錄（用戶詞典）所產生之文件。


- 程式碼開頭「#」為註釋，該條目程式碼不起作用。


- 程式碼每行開頭或當中「空格」數很重要，「,」「'」「"」也很重要。以上若錯漏，修改不起作用甚至報錯！


