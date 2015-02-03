#Native Android サンプルプロジェクト

OPENREC SDKを組み込んだNative Androidのサンプルプロジェクトを下記URLよりダウンロードすることができます。

[サンプルプロジェクト](https://s3-ap-northeast-1.amazonaws.com/openrec-sdk/manual/sample/native/android/native-Android-OPENREC-Sample.zip)

このサンプルプロジェクトは必要なライブラリープロジェクトを参照する事によって、すぐに動作する状態となっています。サンプルプロジェクト内のOPENREC SDKの実装方法をご確認するには、「OPENREC」で検索してください。 
 
なお、このプロジェクト内に設定してあるSDK Keyはサンプルプロジェクト用となりますので、OPENREC SDK導入予定のゲームにこのSDK Keyを設定して動画を投稿することのないようご注意をお願いいたします。また、他のデベロッパー様がサンプルプロジェクトで投稿した動画もプレイ動画一覧画面に表示されている可能性がありますのでご了承ください。  

## サンプルプロジェクトのビルド方法
1. Eclipseを起動します。

2. openrec-android-sdk-releaseのインポート: `File -> New -> Project... -> Android Project from Existing Code`より ```openrec-android-sdk-release``` を選択します。

3. BasicGLSurfaceViewのインポート: `File -> New -> Project... -> Android Project from Existing Code`より ```BasicGLSurfaceView``` を選択します。

4. ライブラリプロジェクトを追加: `BasicGLSurfaceView`のプロジェクトの`Properties -> Android -> Add`で表示される画面から、`OPENREC-UI-Library`プロジェクトを選択し、OKボタンを押してください。

5. Android端末をPCに接続して ```BasicGLSurfaceView``` を実行します。