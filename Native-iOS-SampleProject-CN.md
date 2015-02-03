# Native iOS sample工程

可以從以下URL下載已經安裝好OPENREC SDK的Native iOS sample工程。

[sample工程](https://s3-ap-northeast-1.amazonaws.com/openrec-sdk/manual/sample/native/Test_opengl.zip)

此sample工程無需追加安裝或設定，處於下載後即可運作的狀態。要確認sample工程內的OPENREC SDK的安裝方法，請以關鍵字「OPENREC」進行檢索。  
因為此工程內設定的SDK Key使sample工程專用，所以務必注意，請不要在計劃導入OPENREC SDK的遊戲裡設定此處的SDK key進行動畫的投稿。此外，其他的developer在sample工程投稿的動畫也有可能會被顯示在play動畫一覽，造成不便之處，還望見諒。  
另外，OPENREC SDK只在smart phone能運作，在iPhone simulator上無法運作，敬請見諒。

### sample工程的build方法
1. 用Xcode打開Test_opengl.xcodeproj。
2. 選擇Test_opengl scheme。
3. 將Test_opengl scheme的Code Signing置換為所持code。
