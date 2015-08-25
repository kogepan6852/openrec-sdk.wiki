# iOS Cインターフェース

OPENREC SDKはCインターフェースも提供しており、`<OPENREC/Openrec-C-Interface.h>`に定義されています。これらのCインターフェースはObjective-C版と同じ機能を有しています。以下、Cインターフェースのメソッド一覧です。対となるObjective-C用のインターフェースも記載しています。Objective-C用は`OpenrecRecorder.h`のスタティックメソッドとして定義しています。


## OPENRECの初期化

AppController.mmのアプリの初期化コードで、OPENRECを初期化するために次の行を追加してください。

```C
void OPENREC_InitInterface(void* glview, void* eaglContext, void* layer);
void OPENREC_setParentViewController(void* parentViewController);
```


## 動画の録画

以下のメソッドで録画処理の開始と終了を制御することができます。

##### Objective-C

```Objective-C
// Cocos2d-xゲームの録画には対応していません。C用をご利用ください。
+ (void)startCapturing:(BOOL)needRecordAudio withRecordFaceCamera:(BOOL)needFaceCamera viewPos:(RECXViewPosition)viewPosition withRecordStatus:(BOOL)needRecordStatus statusViewPos:(RECXViewPosition)statusViewPosition
+ (void)endCapturing;
+ (void)startCapture;
+ (void)setVoiceOverlayEnabled:(bool)enabled;
+ (void)setCameraEnabled:(bool)needFaceCamera cameraViewPosition:(RECXViewPosition)position;
+ (void)setRecordStatusEnabled:(bool)needRecordStatus statusViewPosition:(RECXViewPosition)position;
```

##### C

```C
void OPENREC_startRecording(bool needRecordAudio,bool needFaceCamera, RECXCameraStatusViewPosition cameraViewPosition,bool needRecordStatus, RECXCameraStatusViewPosition statusViewPosition);
void OPENREC_stopRecording();
void OPENREC_startCapture();
void OPENREC_setVoiceOverlayEnabled(bool eanbled);
void OPENREC_setCameraEnabled(bool needFaceCamera, RECXCaptureViewPosition cameraViewPosition);
void OPENREC_setRecordStatusEnabled(bool needRecordStatus,RECXCaptureViewPosition statusViewPosition);
```

引数の意味はObjective-C版と同一となります。3番目と5番目の引数の型`RECXViewPosition`および`RECXCameraStatusViewPosition`の定義は以下となります。

|RECXViewPosition(Objective-C)|RECXCameraStatusViewPosition(C)|内容|
|---|---|---|
|RECXViewPositionLeftTop|RECXCameraStatusViewPositionLeftTop|左上|
|RECXViewPositionRightTop|RECXCameraStatusViewPositionRightTop|右上|
|RECXViewPositionLeftBottom|RECXCameraStatusViewPositionLeftBottom|左下|
|RECXViewPositionRightBottom|RECXCameraStatusViewPositionRightBottom|右下|
|RECXViewPositionTopCenter|RECXCameraStatusViewPositionTopCenter|中央上|
|RECXViewPositionBottomCenter|RECXCameraStatusViewPositionBottomCenter|中央下|
|RECXViewPositionLeftCenter|RECXCameraStatusViewPositionLeftCenter|左中央|
|RECXViewPositionRightCenter|RECXCameraStatusViewPositionRightCenter|右中央|

OPENRECが録画中かどうかは以下のメソッドで確認できます。

##### Objective-C

```Objective-C
+ (BOOL)isRecording;
```

##### C

```C
bool OPENREC_IsRecording();
```

バックグラウンドタスクを起動してから録画を停止するには以下のメソッドを実行してください。アプリがバックグラウンドに移行した時や電話などの割り込み時の録画停止処理のためにこのメソッドが必要です。このメソッドは`AppController.mm`の`applicationWillResignActive:`内で実行してください。

##### Objective-C

```Objective-C
+ (void)endCapturing;
```

##### C

```C
void OPENREC_applicationWillResignActive();
```

録画する動画ファイルのフレームレートの設定を行うには以下のメソッドを実行してください。
##### Objective-C

```Objective-C
+ (void)setFrameRate:(int)frameRate;
```

##### C

```C
void OPENREC_setFrameRate(int frameRate);
```

録画する動画ファイルのビットレートの設定を行うには以下のメソッドを実行してください。
##### Objective-C

```Objective-C
+ (void)setBitRate:(int)bitRate;
```

##### C

```C
void OPENREC_setBitRate(int bitRate);
```



## OPENREC UIの表示

直近に録画した動画をプレビューし、シェアするためのUIを以下のメソッドで表示します。

##### Objective-C

```Objective-C
+ (void)showVideoView;
```

##### C

```C
void OPENREC_showVideoView();
```

ユーザーがこれまでに投稿した動画を管理できたり、他のユーザーがシェアした動画を閲覧することができるコミュニティUIを以下のメソッドで表示します。

##### Objective-C

```Objective-C
+ (void)showMyPage;
```

##### C

```C
void OPENREC_showMyPage();
```

## メタ情報の設定

###動画タイトルの設定

録画した動画にタイトルを設定するには以下のメソッドを実行してください。このメソッドは`OPENREC_showVideoView()`メソッドを実行するまでに実行してください。

##### Objective-C

```Objective-C
+ (void)setMetaInfo:(NSString *)_metaInfo;
```

##### C

```C
void OPENREC_setMetaInfo(char * _metaInfo);
```

###ニックネームの設定

以下のメソッドで、OPENREC SDK内のコミュニティで使用するニックネームを設定します。設定したニックネームはシェアした動画の投稿者に表示されたり、動画にコメントした時などに表示されます。このメソッドは`OPENREC_showVideoView()`メソッドまたは`OPENREC_showMyPage()`メソッドを実行するまでに実行してください。

##### Objective-C

```Objective-C
+ (void)setNickname:(NSString *)_setNickname;
```

##### C

```C
void OPENREC_setNickname(char * _nickname);
```

###メタタグの設定

OPENRECのコミュニティUIの動画一覧には、動画を検索する機能があります。ユーザーが入力した検索キーワードが、以下のメソッドによって設定されたタグ情報に一致する動画を検索し、画面に表示します。半角スペース区切りで何個でも設定可能です。このメソッドは`OPENREC_showVideoView()`メソッドを実行するまでに実行してください。

##### Objective-C

```Objective-C
+ (void)setMetaTags:(NSString *)_metaTags;
```

##### C

```C
void OPENREC_setMetaTags(char *_metaTags);
```

###プレイヤーIDの設定（version 2.8以降対応）

ゲームのプレイヤーを識別するための一意な文字列を設定します。現状はOPENRECのシステムはこのIDを使用する機能はありませんが、今後のSDKのアップデートで追加される機能を活用するために、設定することを推奨しております。

##### Objective-C

```Objective-C
+ (void)setPlayerId:(NSString *)playerId;
```

##### C

```C
void OPENREC_setPlayerId(const char *_playerId);
```

###メタデータの設定（version 2.8以降対応）

以下のメソッドで、動画に紐づく様々なメタデータを設定することが可能です。

##### Objective-C

```Objective-C
+ (void)setMetadata:(NSString *)displayKey displayValue:(NSString *)displayValue;
+ (void)setMetadata:(NSString *)displayKey displayValue:(NSString *)displayValue numericValue:(NSUInteger)numericValue;
```

##### C

```C
void OPENREC_setMetadata(const char * _displayKey, const char * _displayValue);
void OPENREC_setMetadataWithNumericValue(const char * _displayKey, const char * _displayValue, int _numericValue);
```

###フィルタリングした動画一覧の表示（version 2.8以降対応）

動画に設定したメタデータに一致する動画を検索し、画面に表示することが可能です。

##### Objective-C

```Objective-C
+ (void)showVideoWithFilter:(NSDictionary *)filter;
```

##### C

```C
void OPENREC_showVideoWithFilter(const char * jsonDictionary);
```

## シェア先の設定

ニコニコ動画へのシェア機能を有効にするためには以下のメソッドを実行してください。

##### Objective-C

```Objective-C
+ (void)setNiconicoInfo:(NSString ) _clientId userName:(NSString)_clientSecret;
```

##### C

```C
void OPENREC_setNiconicoInfo(char * _clientId, char * _clientSecret);
```

## サポートチェック

以下のメソッドを実行することで、デバイス・OSのバージョンのサポート範囲を記載してある管理ファイルをダウンロードします。

##### Objective-C

```Objective-C
+ (void)getSupportedDevicesList;
```

##### C

```C
void OPENREC_getSupportedDevicesList();
```

以下のメソッドにより、実行中のデバイスとOSのバージョンがOPENREC SDKをサポートしているかを確認できます。戻り値に応じて、OPENREC SDKの機能を有効にするかを判断してください。

##### Objective-C

```Objective-C
+ (RECXSupportedStatus)isSupportTheDevice;
```

##### C

```C
RECXSDKSupportedStatus OPENREC_isSupportTheDevice();
```

戻り値の`RECXSupportedStatus`および`RECXSDKSupportedStatus`の定義は以下となります。

|RECXSupportedStatus(Objective-C)|RECXSDKSupportedStatus(C)|内容|
|---|---|---|
|RECXSupportedStatusNotSupported|RECXSDKSupportedStatusNotSupported|OPENREC SDKが動作しない環境となりますので、OPENREC SDKの機能を無効にしてください。|
|RECXSupportedStatusSupported|RECXSDKSupportedStatusSupported|OPENREC SDKが動作することが弊社で確認済みの環境となります。|
|RECXSupportedStatusUnknown|RECXSDKSupportedStatusUnknown|OPENREC SDKが動作するかの検証が弊社で未確認の端末・OSとなります。OPENREC SDKの機能の動作を保証しない旨のアラートメッセージを画面に表示頂くか、OPENREC SDKの機能を無効にしてください。|

## コールバック

##### Objective-C

OPENREC SDKが提供しているコールバックをObjective-Cのクラスで受け取るには、`<OPENREC/OpenrecRecorder.h>`内の`RecxDelegate`を採用したクラスで、以下のメソッドにそのクラスのインスタンスを設定します。

```Objective-C
+ (void)setDelegate:(id<RecxDelegate>)delegate;
```

##### C

OPENREC SDKが提供しているコールバックをC++のクラスで受け取るには、`<OPENREC/Openrec-CPP-Interface.h>`内の`IOPENRECDelegate`純粋仮想クラスにあるすべてのメソッドを実装したC++クラスのインスタンスを、以下のメソッドに設定します。

```C
void OPENREC_SetDelegate(IOPENRECDelegate* delegate);
```
