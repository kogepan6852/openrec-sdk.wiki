# Android Cインターフェース

OPENREC SDKはCインターフェースも提供しており、`Openrec-C-Interface.h`に定義されています。これらのCインターフェースはJava版と同じ機能を有しています。以下、Cインターフェースのメソッド一覧です。対となるJava用のインターフェースも記載しています。Java用は`Openrec`クラスのスタティックメソッドとして定義しています。


## 設定

アプリからCインターフェイスを呼び出すためには、アプリのビルド時、予めOPENRECライブラリをリンクする必要があります。プロジェクトのjni/Android.mkファイルに次の行を追加してください。

```
# OPENRECライブラリ
OPENREC_SDK_PATH := /ABSOLUTE/PATH/TO/OPENREC/LIBRARY/
LOCAL_C_INCLUDES += $(OPENREC_SDK_PATH)/jni
LOCAL_LDLIBS += -L$(OPENREC_SDK_PATH)/libs/$(TARGET_ARCH_ABI)/ -lOPENREC
```


## OPENRECの初期化

アプリがJavaからネイティブライブラリをロードする際に、OPENRECライブラリも明示的にロードしてください。また、Androidのライブラリ読み込みロジックは個々のライブラリの依存性を考慮していないので、アプリが必要とするライブラリのロードより先にOPENRECライブラリをロードしてください。

```
System.loadLibrary(“OPENREC”);
```

次にC/C++で書かれたアプリの初期化コードで、OPENRECを初期化するために次の行を追加してください。

```
void OPENREC_InitInterface_Android();
```


## 動画の録画

以下のメソッドで録画処理の開始と終了を制御することができます。

##### Java

```Java
void startRecording(boolean needRecordAudio, boolean needFaceCamera, int cameraViewPosition, boolean needRecordStatus, int statusViewPosition);
void stopRecording();
```

##### C

```C
void OPENREC_startRecording(bool needRecordAudio, bool needFaceCamera, RECXCameraStatusViewPosition cameraViewPosition,bool needRecordStatus, RECXCameraStatusViewPosition statusViewPosition);
void OPENREC_stopRecording();
```

引数の意味はJava版と同一となります。3番目と5番目の引数の型`RECXViewPosition`および`RECXCameraStatusViewPosition`の定義は以下となります。

|RECXViewPosition(Java)|RECXCameraStatusViewPosition(C)|内容|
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

##### Java

```Java
isRecording();
```

##### C

```C
bool OPENREC_IsRecording();
```

録画する動画ファイルのフレームレートの設定を行うには以下のメソッドを実行してください。
##### Java

```Java
void setFrameRate:(int frameRate);
```

##### C

```C
void OPENREC_setFrameRate(int frameRate);
```

録画する動画ファイルのビットレートの設定を行うには以下のメソッドを実行してください。
##### Java

```Java-C
void setBitRate:(int bitRate);
```

##### C

```C
void OPENREC_setBitRate(int bitRate);
```

## OPENREC UIの表示

直近に録画した動画をプレビューし、シェアするためのUIを以下のメソッドで表示します。

##### Java

```Java
void showVideoView();
```

##### C

```C
void OPENREC_showVideoView();
```

ユーザーがこれまでに投稿した動画を管理できたり、他のユーザーがシェアした動画を閲覧することができるコミュニティUIを以下のメソッドで表示します。

##### Java

```Java
void showHomePage();
```

##### C

```C
void OPENREC_showMyPage();
```

## メタ情報の設定

###動画タイトルの設定

録画した動画にタイトルを設定するには以下のメソッドを実行してください。このメソッドは`OPENREC_showVideoView()`メソッドを実行するまでに実行してください。

##### Java

```Java
void setMetaInfo(String metaInfo);
```

##### C

```C
void OPENREC_setMetaInfo(char * _metaInfo);
```

###ニックネームの設定

以下のメソッドで、OPENREC SDK内のコミュニティで使用するニックネームを設定します。設定したニックネームはシェアした動画の投稿者に表示されたり、動画にコメントした時などに表示されます。このメソッドは`OPENREC_showVideoView()`メソッドまたは`OPENREC_showMyPage()`メソッドを実行するまでに実行してください。

##### Java

```Java
void setNickname(String nickname);
```

##### C

```C
void OPENREC_setNickname(char * _nickname);
```

###メタタグの設定

OPENRECのコミュニティUIの動画一覧には、動画を検索する機能があります。ユーザーが入力した検索キーワードが、以下のメソッドによって設定されたタグ情報に一致する動画を検索し、画面に表示します。半角スペース区切りで何個でも設定可能です。このメソッドは`OPENREC_showVideoView()`メソッドを実行するまでに実行してください。

##### Java

```Java
void setMetaTags(String metaTags);
```

##### C

```C
void OPENREC_setMetaTags(char *_metaTags);
```

###プレイヤーIDの設定（version 2.8以降対応）

ゲームのプレイヤーを識別するための一意な文字列を設定します。現状はOPENRECのシステムはこのIDを使用する機能はありませんが、今後のSDKのアップデートで追加される機能を活用するために、設定することを推奨しております。

##### Java

```Java
void setPlayerId(String playerId);
```

##### C

```C
void OPENREC_setPlayerId(const char *_playerId);
```

###メタデータの設定（version 2.8以降対応）

以下のメソッドで、動画に紐づく様々なメタデータを設定することが可能です。

##### Java

```Java
void setMetadata(String displayKey, String displayValue);
void setMetadata(String displayKey, String displayValue, int numericValue);
```

##### C

```C
void OPENREC_setMetadata(const char * _displayKey, const char * _displayValue);
void OPENREC_setMetadataWithNumericValue(const char * _displayKey, const char * _displayValue, int _numericValue);
```

###フィルタリングした動画一覧の表示（version 2.8以降対応）

動画に設定したメタデータに一致する動画を検索し、画面に表示することが可能です。

##### Java

```Java
void showVideoWithFilter(Condition condition)
```

##### C

```C
void OPENREC_showVideoWithFilter(const char * jsonDictionary);
```

## シェア先の設定

ニコニコ動画へのシェア機能を有効にするためには以下のメソッドを実行してください。

##### Java

```Java
void setNiconicoInfo(String clientId, String clientSecret, String redirectUrl);
```

##### C

```C
void OPENREC_setNiconicoInfo(char * _clientId, char * _clientSecret);
```

## サポートチェック

以下のメソッドを実行することで、デバイス・OSのバージョンのサポート範囲を記載してある管理ファイルをダウンロードします。

##### Java

```Java
void getSupportedDevicesList();
```

##### C

```C
void OPENREC_getSupportedDevicesList();
```


以下のメソッドにより、実行中のデバイスとOSのバージョンがOPENREC SDKをサポートしているかを確認できます。戻り値に応じて、OPENREC SDKの機能を有効にするかを判断してください。

##### Java

```Objective-C
int isSupported();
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

##### Java

OPENREC SDKが提供しているコールバックをJavaのクラスで受け取るには、`RecxListener`を実装したクラスを以下のメソッドで設定します。

```Java
void setRecxListener(RecxListener recxListener)
```

##### C

OPENREC SDKが提供しているコールバックをC++のクラスで受け取るには、`Openrec-CPP-Interface.h`内の`IOPENRECDelegate`純粋仮想クラスにあるすべてのメソッドを実装したC++クラスのインスタンスを、以下のメソッドに設定します。

```C
void OPENREC_SetDelegate(IOPENRECDelegate* delegate);
```
