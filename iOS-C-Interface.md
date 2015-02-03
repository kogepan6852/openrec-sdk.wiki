# Cocos2d-x iOS Cインターフェース

OPENREC SDKはCインターフェースも提供しており、`<OPENREC/Openrec-C-Interface.h>`に定義されています。これらのCインターフェースはObjective-C版と同じ機能を有しています。以下、Cインターフェースのメソッド一覧です。

## 動画の録画

以下のメソッドで録画処理の開始と終了を制御することができます。

```C++
void OPENREC_startRecording(bool needRecordAudio,bool needFaceCamera, RECXCameraStatusViewPosition cameraViewPosition,bool needRecordStatus, RECXCameraStatusViewPosition statusViewPosition);
void OPENREC_stopRecording();
```

引数の意味はObjective-C版と同一となります。3番目と5番目の引数の型`RECXCameraStatusViewPosition`の定義は以下となります。

|RECXCameraStatusViewPosition|内容|
|---|---|
|RECXCameraStatusViewPositionLeftTop|左上|
|RECXCameraStatusViewPositionRightTop|右上|
|RECXCameraStatusViewPositionLeftBottom|左下|
|RECXCameraStatusViewPositionRightBottom|右下|
|RECXCameraStatusViewPositionTopCenter|中央上|
|RECXCameraStatusViewPositionBottomCenter|中央下|
|RECXCameraStatusViewPositionLeftCenter|左中央|
|RECXCameraStatusViewPositionRightCenter|右中央|

OPENRECが録画中かどうかは以下のメソッドで確認できます。

```C++
bool OPENREC_IsRecording();
```

バックグラウンドタスクを起動してから録画を停止するには以下のメソッドを実行してください。アプリがバックグラウンドに移行した時や電話などの割り込み時の録画停止処理のためにこのメソッドが必要です。このメソッドは`AppController.mm`の`applicationWillResignActive:`内で実行してください。

```C++
void OPENREC_applicationWillResignActive();
```

## OPENREC UIの表示

直近に録画した動画をプレビューし、シェアするためのUIを以下のメソッドで表示します。

```C++
void OPENREC_showVideoView();
```

ユーザーがこれまでに投稿した動画を管理できたり、他のユーザーがシェアした動画を閲覧することができるコミュニティUIを以下のメソッドで表示します。

```C++
void OPENREC_showMyPage();
```

## メタデータの設定

録画した動画にタイトルを設定するには以下のメソッドを実行してください。このメソッドは`OPENREC_showVideoView()`メソッドを実行するまでに実行してください。

```C++
void OPENREC_setMetaInfo(char * _metaInfo);
```

以下のメソッドで、OPENREC SDK内のコミュニティで使用するニックネームを設定します。設定したニックネームはシェアした動画の投稿者に表示されたり、動画にコメントした時などに表示されます。このメソッドは`OPENREC_showVideoView()`メソッドまたは`OPENREC_showMyPage()`メソッドを実行するまでに実行してください。

```C++
void OPENREC_setNickname(char * _nickname);
```

OPENRECのコミュニティUIの動画一覧には、動画を検索する機能があります。ユーザーが入力した検索キーワードが、以下のメソッドによって設定されたタグ情報に一致する動画を検索し、画面に表示します。半角スペース区切りで何個でも設定可能です。このメソッドは`OPENREC_showVideoView()`メソッドを実行するまでに実行してください。

```C++
void OPENREC_setMetaTags(char *_metaTags);
```

## シェア先の設定

ニコニコ動画へのシェア機能を有効にするためには以下のメソッドを実行してください。

```C++
void OPENREC_setNiconicoInfo(char * _clientId, char * _clientSecret, char * _redirectUrl);
```

## サポートチェック

以下のメソッドを実行することで、デバイス・OSのバージョンのサポート範囲を記載してある管理ファイルをダウンロードします。

```C++
void OPENREC_getSupportedDevicesList();
```

以下のメソッドにより、実行中のデバイスとOSのバージョンがOPENREC SDKをサポートしているかを確認できます。戻り値に応じて、OPENREC SDKの機能を有効にするかを判断してください。

```C++
RECXSDKSupportedStatus OPENREC_isSupportTheDevice();
```

戻り値の`RECXSDKSupportedStatus`の定義は以下となります。

|RECXSDKSupportedStatus|内容|
|---|---|
|RECXSDKSupportedStatusNotSupported|OPENREC SDKが動作しない環境となりますので、OPENREC SDKの機能を無効にしてください。|
|RECXSDKSupportedStatusSupported|OPENREC SDKが動作することが弊社で確認済みの環境となります。|
|RECXSDKSupportedStatusUnknown|OPENREC SDKが動作するかの検証が弊社で未確認の端末・OSとなります。OPENREC SDKの機能の動作を保証しない旨のアラートメッセージを画面に表示頂くか、OPENREC SDKの機能を無効にしてください。|

