# 洋蔥版電腦 Rime 方案安裝與修改


### ＊ 主程式安裝：

- Windows 安裝：直接執行安裝檔。

- Mac 安裝：執行 Squirrel.pkg 安裝檔。執行後於預設輸入法中會有 鼠鬚管 選項，如沒有：「打開鍵盤偏好」 ⇨ 「+」「簡體中文」 ⇨ 選取 鼠鬚管 加入！

- 官方建議安裝後登出或重開機！再進行下一步，避免發生一些問題！

---

### ＊ 在 Windows 上使用洋蔥注音 plus 版和 mixin 版請注意：

- 洋蔥注音 plus 版和 mix‧in 版掛接《Easy》方案用提示碼做英漢字典，Windows 輸入時，整頁提示碼太多時，程式會崩潰！故以正則簡化提示碼！但 Windows 可行程式碼在 Mac 會使《Easy》無法正常出字😳！

- 提供 custom 檔給 Windows 用戶，防程式崩潰（ Mac 用戶勿使用該 custom 檔）。分別在「plus注音_防崩潰：Win必加，Mac勿加」和「mixin注音_同顯2修改檔(Win)」資料夾內，Windows 用戶請把資料夾內「方案名稱.custom.yaml」 檔拖到 Rime 資料夾內（和方案其他文件同一層），「重新部署」即可。

---

### ＊ 修改方案前請注意：

- 懶得爬文且沒耐心去不斷修改測試的人，就不要去修改方案了！只想花一二天時間，就想把方案修改成自己想要的樣子，請別折騰了！

- 鼠鬚管（Mac）和小狼毫（Windows）可能某些程式碼一方可行，一方會發生問題。修改前需注意！！！

- 不是網友提供的修改方法都可通行，他的系統可行，你的不一定。如：更改選字單數量，需更改下列程式碼，在鼠鬚管（Mac）可只更改「page_size: 」數量，雖有瑕疵產生：6項後面的選字條列無法快捷直選，但還能用。在小狼毫（Windows）則會崩潰給你看！「 alternative_select_keys: 」數量要大於「 page_size: 」數字。

```
menu:
  alternative_select_keys: "QAZWSX"
  page_size: 6
```

- 方案寫法不同，網上一些變更「標點符號」、「快捷鍵」、「選字按鍵或數量」等方法，在洋蔥版眾多方案中，不是都能通用。如：用 custom 檔修改洋蔥注音 plus 和 mix-in 版之「標點符號」或「快捷鍵」，新手修改很容易不起作用！因為此兩個方案此兩個功能使用「 import_preset: 」置入，按照其他網友提供的修改方法，沒把「 import_preset: 」改掉，依然會置入原本的設定。有好心網友上述原因修改一直不起作用，最後發現從「build」修改方案可行，非常不建議！「build」中的檔案不要更動🚫️！！！

---

### ＊ 設定檔安裝啟用：

- 下載解開壓縮檔，用 Python 跑 sort_rime_file.py 該檔作分類。

- 進入「電腦RIME方案」選擇欲使用方案（設定檔）之資料夾。

- 把資料夾內 全部文件( .yaml) 放進『 用戶設定 (Rime) 』資料夾。

  `※ MAC路徑：~/Library/Rime/`

  `※ Windows路徑：C:\Users\使用者名稱\AppData\Roaming\Rime`

- 如方案檔案有 opencc 資料夾，整個放入，如 rime 資料夾裡已有 opencc 資料夾，移動裡面檔案。

- Windows 用戶，且使用洋蔥注音 plus 版和 mixin 版，請再把「方案名稱.custom.yaml」檔拉到『 用戶設定 (Rime) 』資料夾中（ Mac 用戶不需要）。

- 按「重新部署」即完成。

---

### ＊ 備註：

- 如方案無法部署成功，可從 default.custom.yaml ，關閉主方案，一般為`schema_list:`下第一個或前幾個項目 ，先部署掛接方案，再部署主方案！

- 如先前 rime 資料夾內已有 default.custom.yaml ，不建議 default.custom.yaml 直接覆蓋，請先刪除原先 default.custom.yaml ，「重新部署」後再添加新增的檔案，避免發生部署不了的問題！

- 內附 default.custom.yaml 檔案，會隱藏選單原有方案！詳細自行爬文！

- 內附 squirrel.custom.yaml ，Mac 專用 鼠鬚管 外觀設定，參用！

- 內附 weasel.custom.yaml ，Win 專用 小狼毫 外觀設定，參用！

- 之前幾版的「注音 mixin 」發生 Mac 沒問題，但 Win 中有問題的 Bug 。作者用 Mac 鼠鬚管，Win 小狼毫盡量避免問題，如發現bug ，請先說明系統版本等資訊。
