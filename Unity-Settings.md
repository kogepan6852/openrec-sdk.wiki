#Unity(iOS + Android) 機能と設定

##サポートチェック	
アプリが動作している端末・OSが、OPENREC SDKの動作をサポートしている環境かを確認することができます。  
  
以下のメソッドを実行することで、端末・OSのサポート範囲を記載してある管理ファイルをダウンロードします。なお、このメソッドを実行しなくても、OPENREC SDK内に予め保持してある管理ファイルを使用いたしますが、このメソッドを実行することで管理ファイルを最新の状態に更新することができますので、実行することを推奨致します。  
```c#
controller.getSupportedDevicesList();
```  
以下のメソッドの戻り値に応じて、OPENREC SDKを動作させるかを判断することができます。  
戻り値の型はRECXSDKSupportedStatusであり、以下の3種類に分けられます。

* RECXSDKSupportedStatusNotSupported : OPENREC SDKが動作しない環境となりますので、OPENREC SDKの機能を無効にしていただくようお願い致します。
* RECXSDKSupportedStatusSupported : OPENREC SDKが動作することが弊社で確認済みの環境となります。
* RECXSDKSupportedStatusUnknown : OPENREC SDKが動作するかの検証が弊社で未確認の端末・OSとなります。OPENREC SDKの機能の動作を保証しない旨のアラートメッセージを画面に表示頂くか、OPENREC SDKの機能を無効にしていただくようお願い致します。  

```c#
controller.isSupportTheDevice();
```
##動画の録画とアップロードの基本	###動画の録画
###録画中かどうかの判断###動画のプレビューとシェア

![](https://github.com/openrec/openrec-sdk/wiki/images/man005.png)
![](https://github.com/openrec/openrec-sdk/wiki/images/man006.png)

|メソッド|内容|パラメータ|戻り値|
|---|---|---|---|
|StartRecording(bool, bool, RECXCaptureViewPosition, bool, RECXCaptureViewPosition)|ゲームの録画処理を開始する。|bool - true: ゲーム画面とゲーム音声を録画する。 false: ゲーム画面は録画するが、ゲーム音声は録画しない。<br/>bool - true: ゲームプレイ中に自画撮り録画を行う。 false: 自画撮り録画を行わない。<br/>RECXCaptureViewPosition - プレイ中の自画撮り録画を行う場合の自画撮りワイプの初期表示位置を設定する。<br/>bool - true: 録画中を示すアイコンをゲーム画面に表示する。<br/>RECXCaptureViewPosition - 録画中を示すアイコンの表示位置を設定する。|なし|
|StopRecording()|ゲームの録画処理を停止する。|なし|なし|
|IsRecording()|OPENRECが録画処理中か確認する。|なし|bool - true: 現在録画処理中である。 false: 録画処理中ではない。|
|ShowFaceCameraSetting()|ゲームプレイ中に自画撮りワイプ付き録画を行うかどうかを選択できるダイアログを表示する。|なし|なし|
|ShowVideoView()|直近に録画したゲーム動画のプレビューおよび編集を行い、動画のシェアを行うためのUIをモーダル表示する。|なし|なし|
|ShowMyPage()|他のユーザーがシェアしたプレイ動画を閲覧することができるUIをモーダル表示する。|なし|なし|


![](https://github.com/openrec/openrec-sdk/wiki/images/man010.png)
![](https://github.com/openrec/openrec-sdk/wiki/images/man011.png)
![](https://github.com/openrec/openrec-sdk/wiki/images/man012.png)
![](https://github.com/openrec/openrec-sdk/wiki/images/man013.png)


###ウォッチビュー

![](https://github.com/openrec/openrec-sdk/wiki/images/man008.png)
![](https://github.com/openrec/openrec-sdk/wiki/images/man009.png)
##シェア先の設定	
###ニコニコ動画

|メソッド|内容|パラメータ|戻り値|
|---|---|---|---|
|setNiconicoInfo(string, string, string)|ニコニコ動画投稿のための情報を設定します。|string - ニコニコのクライアントIDを設定します。<br/>string - ニコニコのクライアントシークレットを設定します。<br/>string - ニコニコのコールバックURLを設定します。|なし|
##コールバック	

|Event|要求されるデリゲート|内容|
|---|---|---|
|OnStartedEvent|OnStartedEvent(object sender, EventArgs args)|||OnStoppedEvent|OnStoppedEvent(object sender, EventArgs args)|||OnRecxUIShown|OnRecxUIShown(object sender, EventArgs args)|||OnRecxUIHidden|OnRecxUIHidden(object sender, EventArgs args)|||OnRecxFaceCameraSettingShown|OnRecxFaceCameraSettingShown(object sender, EventArgs args)|||OnRecxFaceCameraSettingHidden|OnRecxFaceCameraSettingHidden(object sender, EventArgs args)||

##メタデータの設定
###動画タイトルの設定
###メタタグの設定
###ニックネームの設定

|メソッド|内容|パラメータ|戻り値|
|---|---|---|---|
|setMetaInfo(string)|動画投稿画面のタイトル部分にデフォルト文言として表示されます。|string - 動画タイトル文字列|なし|
|setMetaTags(string)|動画のタグ情報を設定します。動画検索際にキーワード情報として利用されます。半角スペース区切りで何個でも設定可能です。|string - タグ情報文字列|なし|
|setNickname(string)|ユーザー投稿のニックネームを設定します。|string - ニックネーム文字列|なし|



