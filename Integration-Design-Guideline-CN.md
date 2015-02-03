# 安裝設計指南

此document旨在就最大限度活用OPENREC SDK的方法進行說明。## 有道用戶進行動畫錄製並上傳通過投稿動畫的UI，讓用戶可以對所錄製的動畫進行preview和編輯，並可以share。將打開此UI的按鈕設置在醒目的位置，相信可以招致眾多用戶的使用。  
大多數情況下在clear遊戲的關卡後顯示按鈕會比較號，在關卡途中顯示也可行。比如，可以用來share挑戰強力BOSS失敗或搞笑視頻。

## 動畫community用戶在使用OPENREC時即使自己不投稿，也能看其他用戶的投稿動畫，並發表comment，這樣提供了一個用戶之間互相交流的community。
<img src="https://github.com/openrec/openrec-sdk/wiki/images/man045.png" width="300"><img src="https://github.com/openrec/openrec-sdk/wiki/images/man046.png" width="300">
通過將表示動畫community的按鈕配置到用戶可以輕鬆接觸的位置，推動community的活性化。## 視頻自拍機能的有效化視頻自拍機能的有效化能拓寬遊戲的娛樂性。<img src="https://github.com/openrec/openrec-sdk/wiki/images/man014.png" width="600">是否進行視頻自拍的選擇權交給用戶。其選擇的時機設置在（錄製）設定頁面或遊戲關卡開始之前最為妥當。## 追加metadata為了時用戶更方便檢索動畫，，可以適當追加設定metadata。  matadata中有「meta tag」。meta tag用於在OPENREC UI的動畫一覽中檢索動畫。可以在`setMetaTags`method設定meta tag，此method的參數請以半形space符號設定為，與動畫內容相關的string（關卡名或角色名）。  假設，投稿動畫時，在`setMetaTags`method中設定了以下的 meta
tag。  
|動畫No.|meta tag|
|---|---|
|1|關卡1 角色A|
|2|關卡3 角色B|
|3|關卡3 BossB 角色B Boss決戰|
|4|關卡4 BossB 角色C Boss決戰|
|5|關卡5 BossB 角色C Boss決戰|
上述動畫被投稿時，用戶如果在play動畫頁面的檢索box中輸入「關卡3」，則上表中的動畫No.2和3將在一覽中被顯示。  
<img src="https://github.com/openrec/openrec-sdk/wiki/images/man042.png" width="300">
事先在[Developer site](http://openrec.jp/developer/top)で設定以下的檢索tag。  
<img src="https://github.com/openrec/openrec-sdk/wiki/images/man044.png" width="600">

通過設定這個檢索tag，在play動畫頁面的檢索box的下面，會顯示這些
檢索tag。用戶可以通過點擊這些檢索tag，直接檢索動畫。比如，在手動輸入「關卡3」進行檢索之後，點擊檢索tag的「Boss決戰」，則上表中的動畫No.3被顯示在一覽中。
<img src="https://github.com/openrec/openrec-sdk/wiki/images/man043.png" width="300">