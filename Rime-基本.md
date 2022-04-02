# Rime 基本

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
