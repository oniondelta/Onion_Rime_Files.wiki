
『 洋蔥版 形碼 mixin 版 』用到最新 librime-lua #200 函數，較舊的版本需自行編譯含最新 librime-lua 主程式或置換 librime 核心，才不會報錯！[參考說明](https://github.com/oniondelta/Onion_Rime_Files/wiki/%E6%8E%A8%E8%96%A6-Rime-%E4%B8%BB%E7%A8%8B%E5%BC%8F%E5%AE%89%E8%A3%9D%E4%B9%8B%E7%89%88%E6%9C%AC%E5%92%8C%E6%96%B9%E6%B3%95)，202306 後 Mac 和 Win 官方封裝之新版本鼠鬚管和小狼毫則不用置換。


## 【圖示範例】

![image](https://raw.githubusercontent.com/oniondelta/Onion_Rime_Files/master/img/demo_ocm_mixin.gif)

## 【前言】

 - 全部語言可連打。

    > 連打出字不符合預期，可選字讓電腦記憶，下次輸入就能符合預期。

 - 原蝦米符號輸入「 , 」「 a ~ z 」等不可連打。

 - 合併繁簡日罕字，可連打直出。

 - 「=」「符號鍵位」，調出各鍵位半形符號。


## 【說明】

打字時中文與外語同在一個選單上，可中文與外語同組成一句。

多國語言編碼：

- 日文：[日語羅馬字輸入](https://github.com/oniondelta/Onion_Rime_Files/blob/main/img/Gojuuon.jpg)

- 韓文：[洋蔥韓文形碼介紹](https://github.com/oniondelta/Hangul_Rime_Files/blob/main/Hangul_Onion_Structure/README.md)

- 拉丁：[洋蔥西歐字母形碼介紹](https://github.com/oniondelta/Latin_Greek_Cyrillic_Rime_Files/blob/main/README_introduction.md)、[洋蔥西歐字母形碼範例說明](https://github.com/oniondelta/Latin_Greek_Cyrillic_Rime_Files/blob/main/README_explanation.md)

#### 日文

- 日文平假名突顯 → 尾綴「 , 」

- 日文片假名突顯 → 尾綴「 . 」

#### 韓文

- 韓文突顯 → 尾綴「 / 」

- 韓文單音 → 尾綴「 / 」

- 韓文合併字元 → 尾綴「 / 」「 / 」

  > 或舊字。

#### 拉丁

- 拉丁(希俄)大寫突顯 → 尾綴「 ; 」

- 拉丁(希俄)小寫突顯 → 尾綴「 ' 」

  > 或無法分大小寫字母。

- 拉丁(希俄)組合字符 → 尾綴「 ' ' 」

#### 中文

- 中文突顯 → 尾綴「 \` 」

#### 中文特殊字元

- 中文特殊字 → 尾綴「 ; ; 」

  > 注音、中日韓漢字部首補充 CJK Radicals Supplement 字元。

#### 切分

- 切分 → 「 | 」

  > 可善用上述各種尾綴來切分。


## 【掛接功能】

- 系列標點 → 開頭「 = 」

  > 「 = 」「各個符號鍵」。

- 系列符號 → 開頭「 ; 」

  > 「 ; ; 」「 1 ~ 0 and - 」顏文字。

  > 「 ; ; 」「 a ~ z 」字母變化。

- 注音文 → 開頭「 ' ; ' 」

- 注音反查蝦米 → 開頭「 ' ; 」

- 蝦米反查注音 → 開頭「 ; ' 」

- Easy英語 → 開頭「 ' . 」

  > 「 ' . 」「a~z」全小寫。

  > 「 ' . 」「a~z」「 ; 」開頭大寫或大小寫混合。

  > 「 ' . 」「a~z」「 ; 」「 ; 」全大寫。

- 純日語 → 開頭「 ' , 」

  > 假名可拼打出漢字。

  > 「 ' , 」「a~z」「 . 」「 , 」羅馬字和純假名。

- 日期時間數字字母 → 開頭「 ' / 」

- 希臘文 → 開頭「 ' [ 」

- 俄文(西里爾文) → 開頭「 ' ] 」

- 全形字母 → 開頭「 ' = 」


## 【快捷和功能鍵】

- 「control」+「 \` 」 → 方案選單

- 「control」+「shift」+「 \` 」 → 同上，防衝突

- 「shift」+「空白鍵」 → 中英切換

  > 方便單手操作。

以下換成「control」+「Shift」+「 … 」為切換至初始設定。

- 「control」+「 , 」 → 切換英文

- 「control」+「 . 」 → 切換全形

- 「control」+「 ; 」 → 切換簡體

- 「control」+「 ' 」 → 切換字符範圍為精簡

  > 預設全部字符顯示。

- 「control」+「 [ 」 → 關閉編碼提示

- 「control」+「 ] 」 → 關閉字符提示

  > 如：字符屬KK音標等，標點符號設定無法關閉字符提示，一般輸入碼才能關閉。

