需使用編譯封裝含 librime-lua 的鼠鬚管或小狼毫。

注音 plus 和 mixin 版有以下功能，純注音版則無。

雙拼版功能啟始鍵「 ' 」「 / 」替換為「 \` 」。

啟始鍵後，小鍵盤可直輸數字，此時小鍵盤作用非選字，為[【數字】](https://github.com/oniondelta/Onion_Rime_Files/wiki/%E3%80%94%E6%B4%8B%E8%94%A5%E6%B3%A8%E9%9F%B3%E7%B3%BB%E5%88%97%E3%80%95%EF%BC%9ALua-%E7%89%B9%E6%AE%8A%E5%8A%9F%E8%83%BD%E9%9B%86#%E6%95%B8%E5%AD%97)和[【計算機】](https://github.com/oniondelta/Onion_Rime_Files/wiki/%E3%80%94%E6%B4%8B%E8%94%A5%E6%B3%A8%E9%9F%B3%E7%B3%BB%E5%88%97%E3%80%95%EF%BC%9ALua-%E7%89%B9%E6%AE%8A%E5%8A%9F%E8%83%BD%E9%9B%86#%E8%A8%88%E7%AE%97%E6%A9%9F)。

各種「說明」前頭設置數字標號選項，可利用。如設置空碼，後面選項會被方案去重設置給精簡；如選項為說明，用處不大。

## 【網址和E-Mail】

原生 Rime 架構也可達成該功能，這邊使用 librime-lua 優化效果。

 - 開頭打「http:」「https:」「ftp:」「mailto:」「file:」，前面變英文，後面只能輸入英文和英文標點，方便網址輸入。

 - 開頭打 a～z，中間輸入「@」，前面變英文，後面只能輸入英文和英文標點，方便 E-Mail 輸入。


## 【日期和時間】

 - 「 ' 」「 / 」接「提示碼」，輸入各種變化。

 - 「 ' 」「 / 」「 f 」，輸入目前日期。

 - 「 ' 」「 / 」「 t 或 n 」，輸入目前時間。

 - 「 ' 」「 / 」接「數數數數 y 數數 m 數數」、「數數數數 y 數數 m」、「數數數數 y 數數 m」、「數數 m 數數 d」、「數數數數 y」、「數數 m」、「數數 d」，輸入自訂日期之格式。

 - 輸入自訂日期完整年月日，可查詢「西曆」→「農曆」或「農曆」→「西曆」。（公元1900-2100年）

    > 不限定只能在開頭打，該設定會產生「 ' 」的標點「、」後，無法接續「ㄥ」的問題，權衡方便性後選擇該模式。

    <img src="https://i.imgur.com/FIYGz4K.png" alt="Cover" height=180px /><br>



    <img src="https://github.com/oniondelta/Onion_Rime_Files/assets/54584047/6a8bd39a-6bd8-4bb3-ba31-70252b8a6576" alt="Cover" height=180px />
    <img src="https://github.com/oniondelta/Onion_Rime_Files/assets/54584047/a2e34a47-d679-48a3-8195-35ebe41fa703" alt="Cover" height=180px />
    <img src="https://github.com/oniondelta/Onion_Rime_Files/assets/54584047/0e0012ea-ec28-4f3d-a209-b864cc3bfc9e" alt="Cover" height=55px /><br>

    <img src="https://github.com/oniondelta/Onion_Rime_Files/assets/54584047/bc12c484-e124-4c94-bfd2-5a07a73dd614" alt="Cover" height=180px />
    <img src="https://github.com/oniondelta/Onion_Rime_Files/assets/54584047/8536267e-c3f5-4c4d-88fb-d6a9ff66197b" alt="Cover" height=80px /><br>

    <img src="https://github.com/oniondelta/Onion_Rime_Files/assets/54584047/68db1412-3461-48b2-a693-19b30002c94e" alt="Cover" height=180px />
    <img src="https://github.com/oniondelta/Onion_Rime_Files/assets/54584047/2a8b9f3d-0783-4e39-b0c8-fe797322e836" alt="Cover" height=180px /><br>
    <img src="https://github.com/oniondelta/Onion_Rime_Files/assets/54584047/3e0125ef-b5f5-4943-8487-9a2e34d848f7" alt="Cover" height=180px />
    <img src="https://github.com/oniondelta/Onion_Rime_Files/assets/54584047/b45ae6cd-3547-496b-ad6d-977ce8d0fbb2" alt="Cover" height=180px /><br>


## 【數字】

許多筆電沒右邊〔數字鍵盤〕，使用 librime-lua 去方便輸入數字，且增加各種數字格式。

 - ［ shift ］+［ return / Enter ］可直出前面輸入鍵位所對應的英文、數字、符號，可用來更快打數字。

    > 例：打「 2 」「 0 」「 0 」「 1 」，會顯示〔ㄉㄢ|ㄢㄅ〕，不用理會，按［ shift ］+［ return / Enter ］，直出數字。

    > 該項為原生 Rime 產生，非使用 librime-lua 去達成。某些數字組合可能無法，方便法。

 - 「 ' 」「 / 」接「 0-9 」，輸入各種格式數字。

    > 數字可含小數點和負號。

    <img src="https://user-images.githubusercontent.com/54584047/231754556-26f7ea6f-8b6e-46c7-9325-d45d9f54860b.png" alt="Cover" height=180px />
    <img src="https://user-images.githubusercontent.com/54584047/231754716-6b15484a-daeb-4daa-bc02-ab2cba8b2ef4.png" alt="Cover" height=180px />
    <img src="https://user-images.githubusercontent.com/54584047/231754965-0d1ca3d4-db93-4d6b-ace4-051f6edd4c62.png" alt="Cover" height=180px />
    <img src="https://user-images.githubusercontent.com/54584047/231755255-7fa6d382-9fdb-4a20-8b30-4da03f9b788c.png" alt="Cover" height=180px />
    <img src="https://user-images.githubusercontent.com/54584047/231755360-6b7d9a70-047f-462d-8772-b787584b942e.png" alt="Cover" height=60px /><br>


 - 「 \` 」加長串的「0-9」，可打出長串阿拉伯數字。

    > 例：「 \` 」「 0 」「 9 」「 1 」「 1 」「 - 」「 2 」「 2 」「 2 」「 - 」「 0 」「 0 」「 0 」⇨ 0911-222-000。

    > 該項為原生 Rime 產生，非使用 librime-lua 去達成。某些數字組合可能會跳掉，方便法。


## 【字母】

 - 「 ' 」「 / 」「 ; 」接「 a-z 」，輸入各種形式全大寫字母。

 - 「 ' 」「 / 」「 / 」接「 a-z 」，輸入各種形式全小寫字母。

 - 「 ' 」「 / 」「 ' 」接「 a-z 」，輸入各種形式開頭大寫字母。

 - 啟始鍵後輸入「 . 」「 / 」為空格。

 - 啟始鍵後輸入符號「 - 」、「 ' 」、「 . 」、「 , 」、「 / 」可出相同符號。

    <img src="https://user-images.githubusercontent.com/54584047/209670382-3c74220f-2940-46be-b9a9-8e3ad7a48c2f.png" alt="Cover" height=180px />
    <img src="https://user-images.githubusercontent.com/54584047/231756320-8413d649-7c42-46e0-84fb-e215669b2245.png" alt="Cover" height=160px /><br>

    <img src="https://user-images.githubusercontent.com/54584047/231756947-241a275c-27d8-4223-9e17-7dba24fcf326.png" alt="Cover" height=180px />
    <img src="https://user-images.githubusercontent.com/54584047/231757225-aa03180a-4d41-46e7-8fb0-294f74b74f50.png" alt="Cover" height=180px />
    <img src="https://user-images.githubusercontent.com/54584047/231757502-a571ed72-205a-43f3-b014-98afbeb9094b.png" alt="Cover" height=60px /><br>


## 【Unicode內碼】

 - 「 ' 」「 / 」「 i 」接「 0-9a-f 」，網頁百分號/URL編碼 （Percent/URL encoding）

 - 「 ' 」「 / 」「 u 」接「 0-9a-f 」，Unicode 十六進位內碼（Hex）（一般 Unicode 編碼）

 - 「 ' 」「 / 」「 x 」接「 0-9a-f 」，Unicode 十六進位內碼（Hex）（一般 Unicode 編碼）

 - 「 ' 」「 / 」「 c 」接「 0-9 」，Unicode 十進位內碼（Dec）

 - 「 ' 」「 / 」「 o 」接「 0-7 」，Unicode 八進位內碼（Oct）


    <img src="https://i.imgur.com/APFeXvR.png" alt="Cover" height=80px />
    <img src="https://i.imgur.com/UMzi7mk.png" alt="Cover" height=80px /><br>

    <img src="https://user-images.githubusercontent.com/54584047/209672883-e5105b3f-1be4-4887-82e9-4069e187bf0d.png" alt="Cover" height=180px />
    <img src="https://user-images.githubusercontent.com/54584047/209673451-ce881b8d-0858-425d-8f63-ffddda446477.png" alt="Cover" height=180px /><br>

    <img src="https://user-images.githubusercontent.com/54584047/209673624-a48ad4bc-968a-4508-8acb-3a6e4714d4ab.png" alt="Cover" height=180px />
    <img src="https://user-images.githubusercontent.com/54584047/209673731-30134332-b7ef-4a49-bcf7-870833dcda6a.png" alt="Cover" height=180px /><br>


## 【計算機】

 - 「 ' 」「 / 」「 0-9 」接「 + - * / ^ 」 ... 開始使用計算機。

   > 數字可含小數點和負號。

   > 觸發條件為數字後加運算符。

   > 運算符可用英文代替輸入：‹ + a› ‹ - r› ‹ * x› ‹ / v› ‹ ^ s› ‹ ( q› ‹ ) w› 

   > 可用右側小鍵盤輸入數字和運算符。

    <img src="https://i.imgur.com/DHpC9dB.png" alt="Cover" height=105px /><br>


## 【鍵位和編碼】

 - 「 ' 」「 / 」「 k 」接「 k 或 o 」，快捷鍵和操作鍵說明。

 - 「 ' 」「 / 」「 k 」接「 j h s i p y g c 」，外語編碼說明。

    <img src="https://i.imgur.com/pxMm5sU.png" alt="Cover" height=180px />

    <img src="https://i.imgur.com/AGzlcNl.png" alt="Cover" height=142px /><br>


## 【快捷開啟】

 - 「 ' 」「 / 」「 j 」接「 a-z 」「 上屏鍵 」，快捷開啟各種檔案、程式、網站，並可指定開啟軟體。

 - 「 ' 」「 / 」「 j 」接「 t 」「 上屏鍵 」，調出上項之 Lua table 文件，由此自定義所要開啟之檔案。

 - 「 ' 」「 / 」「 j 」接「 c 」「 上屏鍵 」，調出 custom_phrase [短語](https://github.com/oniondelta/Onion_Rime_Files/wiki/%E3%80%94%E6%B4%8B%E8%94%A5%E6%B3%A8%E9%9F%B3%E7%B3%BB%E5%88%97%E3%80%95%EF%BC%9A%E7%9F%AD%E8%AA%9E) 文件，由此添加詞彙，方便快速輸出。

   > 「上屏鍵」：「Space」、「Enter/return」、右邊數字鍵盤「Enter」。

   > 刻意設成〔非起始輸入〕時無法作用，防止誤按，使之前輸入的文字跳掉。

   > 刻意設成〔光標非末尾狀態〕（切分狀態）時無法作用，防開啟程式檔案後，輸入框尚有切分後末尾遺留字碼。

    <img src="https://i.imgur.com/oZKl9RB.png" alt="Cover" height=200px /><br>


