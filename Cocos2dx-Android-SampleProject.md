#Cocos2d-x Android サンプルプロジェクト

OPENREC SDKを組み込んだCocos2d-xのサンプルプロジェクトを下記URLよりダウンロードすることができます。

[サンプルプロジェクト](https://s3-ap-northeast-1.amazonaws.com/openrec-sdk/manual/sample/cocos2d-x/android/cocos2d-x-OPENREC-Sample.zip)

このサンプルプロジェクトは必要なライブラリープロジェクトを参照する事によって、すぐに動作する状態となっています。サンプルプロジェクト内のOPENREC SDKの実装方法をご確認するには、「OPENREC」で検索してください。 
 
なお、このプロジェクト内に設定してあるSDK Keyはサンプルプロジェクト用となりますので、OPENREC SDK導入予定のゲームにこのSDK Keyを設定して動画を投稿することのないようご注意をお願いいたします。また、他のデベロッパー様がサンプルプロジェクトで投稿した動画もプレイ動画一覧画面に表示されている可能性がありますのでご了承ください。  

## サンプルプロジェクトのビルド方法
1. Eclipseを起動します。

2. openrec-android-sdk-releaseのインポート: `File -> New -> Project... -> Android Project from Existing Code`より ```openrec-android-sdk-release``` を選択します。

3. cocos2d-xのインポート: ```cocos2d-x-3.4/cocos/platform/android/java``` に格納されているフォルダーを使用します。
`File -> New -> Project... -> Android Project from Existing Code`より ```java``` を選択します。

4. ライブラリプロジェクトを追加: `libcocos2dx`のプロジェクトの`Properties -> Android -> Add`で表示される画面から、`OPENREC-UI-Library`プロジェクトを選択し、OKボタンを押してください。

5. androidSampleのインポート: ```cocos2d-x-3.4/projects/androidSample/proj.android``` に格納されているフォルダーを使用します。
`File -> New -> Project... -> Android Project from Existing Code`より ```proj.android``` を選択します。

6. ライブラリプロジェクトを追加: `androidSample`のプロジェクトの`Project -> Properties -> Android -> Add`で表示される画面から、`OPENREC-UI-Library`プロジェクトを選択し、OKボタンを押してください。

7. Android端末をPCに接続して ```androidSample``` を実行します。