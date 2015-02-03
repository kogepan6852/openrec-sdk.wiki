#Cocos2d-x Android sample工程

可以從以下URL下載已經安裝好OPENREC SDK的Cocos2d-x sample工程。

[sample工程](https://s3-ap-northeast-1.amazonaws.com/openrec-sdk/manual/sample/cocos2d-x/android/cocos2d-x-OPENREC-Sample.zip)

此sample工程無需追加安裝或設定，處於下載後即可運作的狀態。要確認sample工程內的OPENREC SDK的安裝方法，請以關鍵字「OPENREC」進行檢索。
  
因為此工程內設定的SDK Key使sample工程專用，所以務必注意，請不要在計劃導入OPENREC SDK的遊戲裡設定此處的SDK key進行動畫的投稿。此外，其他的developer在sample工程投稿的動畫也有可能會被顯示在play動畫一覽，造成不便之處，還望見諒。    

### sample工程的build方法
1. 啓動Eclipse。

2. 安裝openrec-android-sdk-release: 從`File -> New -> Project... -> Android Project from Existing Code`中選擇 ```openrec-android-sdk-release``` 。

3. 安裝cocos2d-x: 使用被收入```cocos2d-x-3.4/cocos/platform/android/java``` 中的folder。
從`File -> New -> Project... -> Android Project from Existing Code`中選擇 ```java``` 。

4. 追加library工程: 從`libcocos2dx`工程裡的`Properties -> Android -> Add`顯示的畫面中選擇`OPENREC-UI-Library`工程，按OK按鈕。

5. 安裝androidSampleト:使用被收入 ```cocos2d-x-3.4/projects/androidSample/proj.android``` 中的folder。
從`File -> New -> Project... -> Android Project from Existing Code`中選擇 ```proj.android``` 。

6. 追加library工程: `androidSample`工程裡的`Project -> Properties -> Android -> Add`顯示的畫面中選擇`OPENREC-UI-Library`工程，按OK按鈕。

7. 將Android smart phone連接到PC，執行 ```androidSample``` 。