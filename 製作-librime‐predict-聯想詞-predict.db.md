## 編譯環境準備

* 先下載並編譯 librime，然後終端機執行編譯。[Mac 編譯 librime 說明](https://github.com/oniondelta/Onion_Rime_Files/wiki/%E9%BC%A0%E9%AC%9A%E7%AE%A1%E6%A0%B8%E5%BF%83-librime-%E7%B7%A8%E8%AD%AF%E2%80%902026)。

## 聯想詞文檔放置

* 〈聯想詞文檔〉可為「.txt」或「.tsv」兩種格式。

* 把〈聯想詞文檔〉放到 librime 資料夾下第一層：

## 執行轉換

* 以下 xxx.tsv 為〈聯想詞文檔〉檔名：

  > ```sh
  > cd /Users/〔使用者名稱〕/librime
  > cat xxx.tsv | ./build/plugins/predict/bin/build_predict
  > ```

* 於 librime 資料夾第一層生成出「predict.db」。

## 使用聯想詞 predict.db

* [librime-predict 官方說明](https://github.com/rime/librime-predict#usage)。

## 參考連結

* https://github.com/iDvel/rime-ice/issues/805#issuecomment-2081254590

* https://github.com/rime/librime-predict/issues/23

* https://github.com/kenspc/rime-predict-zh/blob/main/README.zh-Hant.md#%E9%80%99%E4%BA%9B%E5%BA%AB%E6%80%8E%E9%BA%BC%E4%BE%86%E7%9A%84

