
## 主程式安裝

- Windows 安裝：執行安裝檔。

- Mac 安裝：執行 Squirrel.pkg 安裝檔。

  > 執行後於預設輸入法中會有「鼠鬚管」選項，如沒有：「打開鍵盤偏好」 ⇨ 「+」「簡體中文」 ⇨ 選取「鼠鬚管」加入！

  > 承上，最新版本，可在「繁體中文」中選取到。

- 安裝後登出或重開機！再下一步，避免問題！


## 在 Windows 上使用洋蔥注音 plus 版和 mixin 版請注意

- 洋蔥注音 plus 版和 mix‧in 版掛接《Easy》，用提示碼作英漢字典，Windows 整頁提示碼太多，程式會崩潰！

- 提供 custom 檔給 Windows 用戶，以正則簡化提示碼，防崩潰。該檔 Mac 上會使《Easy》無法出字，Mac 用戶勿使用。

  > 分別於「`plus注音_防崩潰：Win必加，Mac勿加`」和「`mixin注音_同顯2修改檔(Win)`」資料夾內，把資料夾內 .custom.yaml 檔拖至上一層，與方案文件同一層，按「重新部署」方可。


## 修改方案前請注意

- 懶得爬文沒耐心不斷修改測試的人，就不要去修改方案了！只花一二天，就想修改成自己想要的樣子，別折騰了！

- 鼠鬚管（Mac）和小狼毫（Windows）某些程式碼一方可行，一方會有問題。修改前需注意！！！

- 不是網友提供的修改方法都可通行，他的系統可行，你的不一定。

  > 如：改選字單數量，修改下列程式碼，在鼠鬚管（Mac）可只改「page_size: 」數量，雖有瑕疵：6 項後面選項，無法快捷直選，但還能用。在小狼毫（Windows）則會崩潰給你看！「 alternative_select_keys: 」數量要大於等於「 page_size: 」數字。

  > ``` yaml
  > menu:
  >   alternative_select_keys: "QAZWSX"
  >   page_size: 6
  > ```

- 方案寫法不同，網友提供「標點符號」、「快捷鍵」、「選字按鍵或數量」等變更方法，不是所有方案都能通用。

  > 如：用 custom 檔修改洋蔥注音 plus 和 mix-in 版「標點符號」或「快捷鍵」，新手修改容易不起作用！此兩方案此兩功能以「 import_preset: 」置入，按網友的修改方法，沒把「 import_preset: 」改掉，依舊會置入原設定。

  > 有好心網友上述原因修改不起作用，竟修改「build」裡面文件，非常不建議！「build」中的文件不要更動🚫️！！！


## 設定檔安裝啟用

- 下載解開壓縮檔，Python 跑 sort_rime_file.py 作分類。

- 進入「電腦RIME方案」選取欲使用方案（設定檔）資料夾。

- 把內含文件通通放入『 用戶設定 (Rime) 』資料夾：

  > ※ MAC路徑：`~/Library/Rime/`

  > ※ Windows路徑：`C:\Users\使用者名稱\AppData\Roaming\Rime`

- 如方案含 opencc 資料夾，整個放入，如 rime 資料夾內已有 opencc 資料夾，移動裡面文件。

- Windows 用戶，使用洋蔥注音 plus 版和 mixin 版，請把「方案名稱.custom.yaml」拉到『 用戶設定 (Rime) 』資料夾中，Mac 用戶不用。

- 按「重新部署」即完成。


## 備註

- 如 rime 資料夾內已有 default.custom.yaml，不建議 default.custom.yaml 直接覆蓋。先刪除原 default.custom.yaml 並「重新部署」，後再添加文件「重新部署」，避免部署失敗！

- 如無法部署成功，可從 default.custom.yaml，關閉主方案，一般為 `schema_list:` 下第一個項目 ，先部署掛接方案，再部署主方案！

- 內附 default.custom.yaml，會隱藏原有方案！

- 內附 squirrel.custom.yaml，Mac 專用 鼠鬚管 外觀設定，參用！

- 內附 weasel.custom.yaml，Win 專用 小狼毫 外觀設定，參用！

- 之前「注音 mixin 」發生 Mac 正常，Win 中有問題的狀況。以 Mac 鼠鬚管為實作，Win 小狼毫盡量完善，如發現 Bug，請先說明系統版本等資訊。

- Mac 於終端機輸入 `$TMPDIR`，可得到報錯日誌的位置。

- Win 於檔案路徑輸入 `%TEMP%`，底下即有報錯日誌。



