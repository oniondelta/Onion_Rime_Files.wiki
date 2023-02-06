需使用編譯封裝含 librime-lua 的鼠鬚管或小狼毫。

注音 plus 和 mixin 版才有以下功能，純注音版則無。

雙拼版功能啟始鍵「 ' 」「 / 」替換為「 \` 」。


## 【網址和E-Mail】

原生 Rime 架構也可達成該功能，這邊使用 librime-lua 優化效果。

 - 開頭打「http:」「https:」「ftp:」「mailto:」「file:」，前面變英文，後面只能輸入英文和英文標點，方便網址輸入。

 - 開頭打 a～z，中間輸入「@」，前面變英文，後面只能輸入英文和英文標點，方便 E-Mail 輸入。


## 【時間日期】

 - 「 ' 」「 / 」接「提示碼」，輸入各種變化。

 - 「 ' 」「 / 」「 f 」，輸入目前日期。

 - 「 ' 」「 / 」「 t 或 n 」，輸入目前時間。

 - 「 ' 」「 / 」接「數數數數 y 數數 m 數數」、「數數數數 y 數數 m」、「數數數數 y 數數 m」、「數數 m 數數 d」、「數數數數 y」、「數數 m」、「數數 d」，輸入自訂日期之格式。

 - 輸入前前項日期格式後，可查詢「西曆」→「農曆」或「農曆」→「西曆」。（公元1900-2100年）

    > 不限定只能在開頭打，該設定會產生「 ' 」的標點「、」後，無法接續「ㄥ」的問題，權衡方便性後選擇該模式。

    <img src="https://user-images.githubusercontent.com/54584047/209669567-f4f15136-8df1-4aa7-a832-ff070994cc4e.png" alt="Cover" height=180 />
    <img src="https://user-images.githubusercontent.com/54584047/209669585-350258a3-235c-4f7e-9452-26ece0f811e6.png" alt="Cover" height=180 /><br>

    <img src="https://user-images.githubusercontent.com/54584047/209669606-f77eac7c-6a26-4e8f-95a1-2127ecd2bdef.png" alt="Cover" height=180 />
    <img src="https://user-images.githubusercontent.com/54584047/209669621-4f81a29a-b53c-45a5-935b-fa6a31453055.png" alt="Cover" height=180 />
    <img src="https://user-images.githubusercontent.com/54584047/209669637-e2ba4bfe-5c7e-401b-be50-9c25c2b8a775.png" alt="Cover" height=55 /><br>

    <img src="https://user-images.githubusercontent.com/54584047/209669647-77fc7c2e-1a86-4802-9ab4-a6008cfaf1f7.png" alt="Cover" height=180 />
    <img src="https://user-images.githubusercontent.com/54584047/209669663-4c9404fd-cf43-4dda-95be-9d08332b9123.png" alt="Cover" height=55 /><br>

    <img src="https://user-images.githubusercontent.com/54584047/209669715-1fd792b3-845a-4cab-b5de-67db80645882.png" alt="Cover" height=180 />
    <img src="https://user-images.githubusercontent.com/54584047/209669726-607e3c67-f552-4d2a-bc3d-8cbb407e82d4.png" alt="Cover" height=180 />
    <img src="https://user-images.githubusercontent.com/54584047/209669735-cf18b1b0-c92e-45bb-8fe7-36dfb8c4801c.png" alt="Cover" height=180 />
    <img src="https://user-images.githubusercontent.com/54584047/209669748-444d7156-df6b-46d5-a812-184af574fb33.png" alt="Cover" height=180 /><br>


## 【各種形式數字】

許多筆電沒右邊〔數字鍵盤〕，使用 librime-lua 去方便輸入數字，且增加各種數字格式。

 - ［ shift ］+［ return / Enter ］可直出前面輸入鍵位所對應的英文、數字、符號，可用來更快打數字。

    > 例：打「 2 」「 0 」「 0 」「 1 」，會顯示〔ㄉㄢ|ㄢㄅ〕，不用理會，按［ shift ］+［ return / Enter ］，直出數字。

    > 該項為原生 Rime 產生，非使用 librime-lua 去達成。某些數字組合可能無法，方便法。

 - 「 ' 」「 / 」接「 0-9 」，輸入各種格式數字。

    > 數字可含小數點和負號。

    <img src="https://user-images.githubusercontent.com/54584047/209668888-b3b178e7-7061-47b7-901e-e45048f0578c.png" alt="Cover" height=180 />
    <img src="https://user-images.githubusercontent.com/54584047/209668903-cc247fe0-4f02-4ade-b669-ab207b1ba468.png" alt="Cover" height=180 />
    <img src="https://user-images.githubusercontent.com/54584047/209668928-12e76b9b-e93a-4fdf-8b42-9b186817e699.png" alt="Cover" height=180 />
    <img src="https://user-images.githubusercontent.com/54584047/209668948-8bf31747-a8c5-436c-9ee8-19ab8d7659b9.png" alt="Cover" height=105 /><br>


 - 「 ` 」加長串的「0-9」，可打出長串阿拉伯數字。

    > 例：「 ` 」「 0 」「 9 」「 1 」「 1 」「 - 」「 2 」「 2 」「 2 」「 - 」「 0 」「 0 」「 0 」⇨ 0911-222-000。

    > 該項為原生 Rime 產生，非使用 librime-lua 去達成。某些數字組合可能會跳掉，方便法。


## 【各種形式字母】

 - 「 ' 」「 / 」「 ; 」接「 a-z 」，輸入各種形式全大寫字母。

 - 「 ' 」「 / 」「 / 」接「 a-z 」，輸入各種形式全小寫字母。

 - 「 ' 」「 / 」「 ' 」接「 a-z 」，輸入各種形式開頭大寫字母。

 - 啟始鍵後輸入「 . 」「 / 」為空格。

 - 啟始鍵後輸入符號「 - 」、「 ' 」、「 . 」、「 , 」、「 / 」可出相同符號。

    <img src="https://user-images.githubusercontent.com/54584047/209670382-3c74220f-2940-46be-b9a9-8e3ad7a48c2f.png" alt="Cover" height=180 />
    <img src="https://user-images.githubusercontent.com/54584047/209670389-b6af9e14-08e6-43bf-a57d-710709e3ef2c.png" alt="Cover" height=105 /><br>

    <img src="https://user-images.githubusercontent.com/54584047/209670406-469383ba-112e-4552-a417-d60b648118be.png" alt="Cover" height=180 />
    <img src="https://user-images.githubusercontent.com/54584047/209670425-24da6842-30d1-42c4-a051-b1b2bca78899.png" alt="Cover" height=180 /><br>


## 【Unicode內碼】

 - 「 ' 」「 / 」「 e 」接「 0-9a-f 」，網頁百分號/URL編碼 （Percent/URL encoding）

 - 「 ' 」「 / 」「 u 」接「 0-9a-f 」，Unicode 內碼（Hex）（一般 Unicode 編碼）

 - 「 ' 」「 / 」「 x 」接「 0-9a-f 」，Unicode 內碼（Hex）（一般 Unicode 編碼）

 - 「 ' 」「 / 」「 c 」接「 0-9 」，Unicode 內碼（Dec）

 - 「 ' 」「 / 」「 o 」接「 0-7 」，Unicode 內碼（Oct）

    <img src="https://user-images.githubusercontent.com/54584047/209672723-4aaff326-66ac-4da9-9812-f997ef4bb341.png" alt="Cover" height=80 />
    <img src="https://user-images.githubusercontent.com/54584047/209674014-22866504-9921-46a4-be37-9644aed876b1.png" alt="Cover" height=80 /><br>

    <img src="https://user-images.githubusercontent.com/54584047/209672883-e5105b3f-1be4-4887-82e9-4069e187bf0d.png" alt="Cover" height=180 />
    <img src="https://user-images.githubusercontent.com/54584047/209673451-ce881b8d-0858-425d-8f63-ffddda446477.png" alt="Cover" height=180 /><br>

    <img src="https://user-images.githubusercontent.com/54584047/209673624-a48ad4bc-968a-4508-8acb-3a6e4714d4ab.png" alt="Cover" height=180 />
    <img src="https://user-images.githubusercontent.com/54584047/209673731-30134332-b7ef-4a49-bcf7-870833dcda6a.png" alt="Cover" height=180 /><br>


## 【簡易計算機】

 - 「 ' 」「 / 」「 0-9 」接「 + - * / ^ 」 ... 開始使用計算機。

   > 數字可含小數點和負號。

   > 觸發條件為數字後加運算符。

   > 運算符可用英文輸入：‹+ a› ‹- r› ‹* x› ‹/ v› ‹^ s› ‹ ( q› ‹ ) w› 

    <img src="https://user-images.githubusercontent.com/54584047/217095355-60ac4e67-5b60-49ca-b5a7-12a40172e048.png" alt="Cover" height=90 /><br>

