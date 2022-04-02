- 方案置入路徑：
```
~/Library/Rime  ( Mac OS 鼠鬚管 )
%APPDATA%\Rime  ( Windows 小狼毫 )
~/.config/ibus/rime  ( Linux 中州韻 )
~/.config/fcitx/rime  ( Linux )
```
- 路徑下，「 build 」資料夾内的文件不要去修改！看到網上好幾篇文章教人在此作修改 orz

- 路徑下，「 default.custom.yaml 」該檔為〔新增〕或〔關閉〕方案的地方！

- 承上，以下洋蔥純注音範例：
```
patch:
  schema_list:
    - schema: bopomo_onion
    - schema: cangjie5
```
- 檔名末尾「 .schema.yaml 」為方案設定檔。

- 檔名末尾「 .dict.yaml 」為字典（詞庫）檔。

- Mac 鼠鬚管：「 squirrel.custom.yaml 」該檔為介面外觀設定檔。

- Win 小狼毫：「 weasel.custom.yaml 」該檔為介面外觀設定檔。

- 「 opencc 」資料夾內為 opencc 濾鏡功能相關檔案匯入處。

- 「 rime.lua 」為 Rime 外掛 librime-lua 之設定檔（程式碼檔）。

- 程式碼開頭「#」為註釋，該條目程式碼不起作用。

- 程式碼每行開頭或當中「空格」數很重要，「,」「'」「"」有無也很重要，修改時請比對好，否則修改不起作用！

