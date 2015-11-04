#Native Android 機能と設定

- [動画の録画とアップロードの基本](#1)
  - [動画の録画](#1.1)
  - [動画の合成設定](#1.2)
  - [音量ボリューム設定](#1.3)
  - [システムオーバーレイの使用](#1.4)
  - [フレームレート、ビットレートの設定](#1.5)
  - [動画のプレビューとシェア](#1.6)
  - [コミュニティUI](#1.7)
- [メタ情報の設定](#2)
  - [動画タイトルの設定](#2.1)
  - [ニックネームの設定](#2.2)
  - [メタタグの設定](#2.3)
  - [プレイヤーIDの設定](#2.4)
  - [メタデータの設定](#2.5)
  - [フィルタリングした動画一覧の表示](#2.6)
- [コールバック](#3)
- [シェア先の設定](#4)
  - [YouTube](#4.1)
  - [ニコニコ動画](#4.2)
- [サポートチェック](#5)

このドキュメントでは、OPENREC SDKの導入に必要な作業について説明しています。  

**[注意]** ニコニコ動画シェアのために必要な「ニコニコOAuthシステムのクライアントID」の発行手続きは**1週間**ほど要しますので、お早めにご申請ください。申請方法につきましては、[ニコニコ動画](#4.2)をご参照ください。

<a name="1"></a>

##動画の録画とアップロードの基本

以下のメソッドで録画処理の開始と終了を制御することができます。  


```Java
void startRecording(boolean needRecordAudio, boolean needFaceCamera, int cameraViewPosition, boolean needRecordStatus, int statusViewPosition);
void StopRecording();
```

以下のメソッドで、直近に録画した動画をプレビューしシェアするためのUIを表示します。「動画を投稿する」ボタンを押すと動画のアップロードが開始します。

```Java
void showVideoView();
```
[OPENRECから他のSNSサービスへの連携について教えて下さい。](./FAQ#12)

<img src="https://github.com/openrec/openrec-sdk/wiki/images/android/ss002.png" width="300">

以上が動画を録画してシェアするために最低限必要なメソッドになります。次項でそれぞれのメソッドの使い方について説明していきます。  

<a name="1.1"></a>
### 動画の録画

下記のメソッドで設定を行うことで、ボイスのみの実況録画、自画撮り録画を選択して録画できることができます。
<BR>

|メソッド|内容|パラメータ|戻り値|
|---|---|---|---|
|void startCapture()|ゲームの録画処理を開始する。|なし|なし|
|void setVoiceOverlayEnabled(boolean eanbled)|ボイス実況録画の設定をする。|**enabled**　- `true`: ボイス実況録画の設定をする。 `false`: ゲーム画面は録画するが、ボイス実況での録画をしない。<br/>|なし|
|void setCameraEnabled(boolean needFaceCamera, int cameraViewPosition)|自画撮り録画の設定と位置の設定をする。|**needFaceCamera** - `true`: 自画撮り録画の設定をする。 `false`: ゲーム画面は録画するが、ボイス実況での録画をしない。<br/>**cameraViewPosition** - 自画撮り中のユーザー自身の姿を表示しているオブジェクト（以後、ワイプと称します）をゲーム画面上のどこに表示するかを設定します。上記表の` cameraViewPosition`から8種類の位置を設定できます。また、自画撮り録画中、ユーザーはワイプをドラッグして位置を調整することができます。<br/>|なし|
|void setRecordStatusEnabled(boolean needRecordStatus, int statusViewPosition)|録画中を示すアイコンをゲーム画面に表示する設定と位置の設定をする。|**needRecordStatus** - `true`: 録画中を示すアイコンをゲーム画面に表示する。`false`: アイコン表示を行わない。<br/> **position** - 録画中を示すアイコンの表示位置を設定する。<br/>上記の**RECXCameraStatusViewPosition**から8種類の位置を設定できます。<br/>|なし|

実装例としては以下となります。

##### ボイス実況録画

```Java
Openrec.setVoiceOverlayEnabled(true);
Openrec.startCapture();
```

##### 自画撮り録画

```Java
Openrec.setCameraEnabled(true, Openrec.LEFT_TOP);
Openrec.setRecordStatusEnabled(true, Openrec.RIGHT_TOP);
Openrec.startCapture();
```

##### startCaptureのみ利用した場合のデフォルト設定

録画中を示すアイコンが右上に表示され、ゲーム画面の録画のみとなります。<BR>ボイス実況録画、自画撮り録画機能は無効になります。

```Java
Openrec.startCapture();
```

OPENREC SDKではゲームプレイ中、ユーザーが端末のフロントカメラを利用して自分自身の姿を録画することができます。このドキュメントではこの機能のことを自画撮り機能と呼んでいます。  

<img src="https://github.com/openrec/openrec-sdk/wiki/images/android/ss009.png" width="300">

`setCameraEnabled`メソッドがこの自画撮り機能を制御するものとなります。  
1番目の引数を```true```にすることで自画撮り機能を有効にします。  
2番目の引数は自画撮り中のユーザー自身の姿を表示しているオブジェクト（以後、ワイプと称します）をゲーム画面上のどこに表示するかを設定します。以下の8種類の位置を設定できます。また、自画撮り録画中、ユーザーはワイプをドラッグして位置を調整することができます。

cameraViewPositionとstatusViewPositionの値|表示位置
---------------------|-------------
Openrec.LEFT_TOP|左上
Openrec.RIGHT_TOP|右上
Openrec.LEFT_BOTTOM|左下
Openrec.RIGHT_BOTTOM|右下
Openrec.TOP_CENTER|中央上
Openrec.BOTTOM_CENTER|中央下
Openrec.LEFT_CENTER|左中央
Openrec.RIGHT_CENTER|右中央


`setRecordStatusEnabled`メソッドの1番目と2番目の引数は、ゲームプレイを録画中であることをユーザーに知らせるための赤く点滅するアイコンを制御するものとなります。
1番目の引数を`true`にすることでこのアイコンを表示します。2番目の引数はこのアイコンをゲーム画面上のどこに表示するかを設定します。設定できる値は上記`statusViewPosition`となります。  

#### 録画の停止

録画の停止は```stopCapture()```メソッドにより行います。

|メソッド|内容|パラメータ|戻り値|
|---|---|---|---|
|stopCapture()|ゲームの録画処理を停止する。|なし|なし|

<a name="1.2"></a>
#### 動画の合成設定
下記のインターフェースを利用してゲームの録画と自画撮り録画の合成設定を行えます。<BR>
ゲームと自画撮りの動画を1つの動画ファイルとして合成する際は[音量ボリューム設定](#1.3)のインターフェースを用いることで、自画撮りとゲーム音量のボリュームを調整することができます。<BR>
合成した場合、コミュニティページからの動画再生画面にてワイプを任意の位置に動かすことができなくなりますのでご注意ください。


|メソッド|内容|パラメータ|戻り値|
|---|---|---|---|
|void setCompositeMode(int mode)|ゲームの録画と自画撮り録画の合成設定をする。|ゲームの録画と自画撮り録画の合成設定を行えます。下記の定数より設定できます。|なし|

定数の内容は下記の通りです。

|定数|内容|メリット|デメリット|
|---|---|---|---|
| COMPOSITE\_2\_STREAM |ゲームと自画撮りの動画が別々の動画ファイルとして生成します。|・動画編集画面でのワイプ/ボイスの撮り直しが可能　| ・音量ボリューム設定ができない<BR>・SNSシェア(Youtube,ニコニコ動画)をした際に、自画撮りが表示されない|
| COMPOSITE\_1\_STREAM |ゲームと自画撮りの動画が1つの動画ファイルとして生成します。|・録画時のワイプの移動が動画再生時に反映する<BR>・音量ボリューム設定が可能(自画撮り/ゲーム)<BR>・SNSシェア(Youtube,ニコニコ動画)をした際に、自画撮りが表示される|・動画編集画面でのワイプ/ボイスの編集ができない<BR>・録画しながら合成するため、低スペック端末ではゲームの処理が遅くなる |
初期設定では、COMPOSITE\_2\_STREAM(ゲームと自画撮りが別々のファイルとして生成する)仕様になっております。また初期設定を実装頂くことを推奨しております。

実装例としては以下となります。

#####自画撮り録画（録画合成設定あり）
```Java
Openrec.setCameraEnabled(true, Openrec.LEFT_TOP);
Openrec.setRecordStatusEnabled(true, Openrec.RIGHT_TOP);
Openrec.setCompositeMode(Openrec.COMPOSITE_1_STREAM);
Openrec.startCapture();
```

<a name="1.3"></a>
#### 音量ボリューム設定
[動画の合成設定](#1.2)でsetCompositeModeの引数に**COMPOSITE\_1\_STREAM**に設定している場合、下記のインターフェースを利用して自画取り、ゲームの音量ボリューム設定を行えます。<BR>

|メソッド|内容|パラメータ|戻り値|
|---|---|---|---|
|void setFaceCameraVolume(float volume)|自画撮りの音量ボリューム調整設定をする。(デフォルト値:1 最大値:2)|**volume** - 自画撮りのデフォルトの音量に対してボリュームの倍率設定をすることができます。|なし|
|void setGameVolume(float volume)|ゲームの音量ボリューム調整設定をする。(デフォルト値:1 最大値:2)|**volume** - ゲームのデフォルトの音量に対してボリュームの倍率設定をすることができます。|なし|

実装例としては以下となります。

#####自画撮り録画（ゲームの音量ボリューム設定あり）
```Java
Openrec.setCameraEnabled(true, Openrec.LEFT_TOP);
Openrec.setRecordStatusEnabled(true, Openrec.RIGHT_TOP);
Openrec.setFaceCameraVolume(1.6);
Openrec.setGameVolume(0.8);
Openrec.startCapture();
```

<a name="1.4"></a>
### システムオーバーレイの使用

NativeActivityを使用しているゲームなど、一部のゲームで実況中の自画撮り画像や録画ステータスが表示されない場合があります。
自画撮り画像と録画ステータスが表示されない場合には、下記メソッドのパラメータに`true`を設定して録画開始前に実行してください。

|メソッド|内容|パラメータ|戻り値|
|---|---|---|---|
|void setSystemOverlayEnabled(boolean eanbled)|実況中の自画撮り画像、録画ステータスの表示にシステムオーバーレイを使用する設定をする。|**enabled**　- `true`: システムオーバーレイを使用する。 `false`: システムオーバーレイを使用しない。<br/>|なし|

本メソッドを使用する際には`AndroidManifest.xml`に下記のパーミションを追加する必要があります。

```xml
<uses-permission android:name="android.permission.SYSTEM_ALERT_WINDOW" />
```

<a name="1.5"></a>

### フレームレート、ビットレートの設定

フレームレートの設定は```Openrec.setFrameRate(xxxxx)```メソッドにより行います。<BR>
設定されたフレームレートを上限の目安に録画を行いますが、実際に録画されるフレームレートは端末やゲームに依存します。<BR>
デフォルト値は 30 FPS になります。さらに下記のメソッドを使用することによって、より低い フレームレート を指定することができます。(xxxxxは任意の数値)

|メソッド|内容|パラメータ|戻り値|
|---|---|---|---|
|void setFrameRate(int frameRate)|任意のフレームレートに設定する。|**frameRate** - 任意の数値|なし|
<BR>
ビットレートの設定は```Openrec.setBitRate(xxxxx)```メソッドにより行います。<BR>
録画された動画はデフォルトで2.5Mbpsになります。さらに下記のメソッドを使用することによって、より低い ビットレート を指定することができます。(xxxxxは任意の数値)<BR>
オーディオのビットレートは176kbpsで固定です。

|メソッド|内容|パラメータ|戻り値|
|---|---|---|---|
| void setBitRate(int bitRate)|任意のビットレートに設定する。|**bitRate** - 任意の数値|なし|


<a name="1.6"></a>

### 動画のプレビューとシェア

`showVideoView()`メソッドにより、直近に録画した動画をプレビューしシェアするためのUIを表示します。  

<img src="https://github.com/openrec/openrec-sdk/wiki/images/android/ss002.png" width="300">

動画をシェアする前にこの画面で動画のタイトルやコメントをユーザーが編集することができます。  
Facebook、Twitter、YouTube、ニコニコ動画ボタンを押すと、それぞれの認証画面が表示されます。
画面右下の「動画を投稿する」ボタンを押すことで動画がOPENRECサーバーにアップロードされます。FacebookとTwitterの場合は、アップロード完了後にシェアされます。YouTubeとニコニコ動画の場合は、OPENRECサーバーへのアップロード完了後に逐次アップロードが開始されます。

以下の画面では、録画した動画をシェアする前にユーザーがプレビューすることができます。上記の画面のサムネイル部分をタップすることでこの画面に遷移することができます。この画面では動画のトリムや、自画撮り録画を撮り直すことが可能です。

<img src="https://github.com/openrec/openrec-sdk/wiki/images/android/ss010.png" width="300">

`showVideoView()`メソッドと[後述](#1.3)の```showHomePage()```メソッドを実行する際、録画中ではないことを確認してからこれらのメソッドを実行するようにしてください。録画中ではないことの確認は、```isRecording()```メソッドの戻り値が```false```であるかを確認することで行うことができます。  
なお、OPENRECのUIの中で動画を再生する事があるため、OPENRECのUIを表示する際には、ゲーム側のサウンドを停止するように実装頂くことを推奨しています。ゲーム側のサウンドを停止・再開するために、[後述](#3)のコールバックの```recxShown```と```recxHidden```をご活用ください。

|メソッド|内容|パラメータ|戻り値|
|---|---|---|---|
|isRecording()|OPENRECが録画中かどうか確認する。|なし|**bool** - `true`: 現在録画中である。 `false`: 録画処理中ではない。|
|showFaceCameraSetting()|ゲームプレイ中に自画撮りワイプ付き録画を行うかどうかを選択できるダイアログを表示する。|なし|なし|
|showVideoView()|直近に録画したゲーム動画のプレビューおよび編集を行い、動画のシェアを行うためのUIをモーダル表示する。|なし|なし|

以下はFacebook、Twitter、YouTube、ニコニコ動画にシェアした時の例となります。  
下記スクリーンショット中の「動画コメント」には、ユーザーが動画をシェアする際に入力したコメントが設定されます。「動画タイトル」には、[後述](#2.1)の```setMetaInfo(string)```で設定した動画タイトルが設定されます。「ゲームタイトル」には、[OPENREC Developerサイト](http://openrec.jp/developer/top)で登録したゲームタイトル名が設定されます。

* Facebook

<img src="https://github.com/openrec/openrec-sdk/wiki/images/man010.png" width="600">

* Twitter

<img src="https://github.com/openrec/openrec-sdk/wiki/images/man011.png" width="600">

* YouTube

<img src="https://github.com/openrec/openrec-sdk/wiki/images/man012.png" width="600">

* ニコニコ動画

<img src="https://github.com/openrec/openrec-sdk/wiki/images/man013.png" width="600">

<a name="1.7"></a>

### コミュニティUI

上述の「動画を投稿する」ボタンを押すと表示されるポップアップ内の「動画を見る」ボタンを押すか、```showHomePage()```メソッドを実行すると、コミュニティUI画面に遷移します。コミュニティUIでは、ユーザーがこれまでに投稿した動画を管理できたり、他のユーザーがシェアした動画を閲覧したりすることができます。

|メソッド|内容|パラメータ|戻り値|
|---|---|---|---|
|showHomePage()|他のユーザーがシェアしたプレイ動画を閲覧することができるUIをモーダル表示する。|なし|なし|

* コミュニティUI マイページ

<img src="https://github.com/openrec/openrec-sdk/wiki/images/android/ss007.png" width="300">

* コミュニティUI プレイ動画

<img src="https://github.com/openrec/openrec-sdk/wiki/images/android/ss008.png" width="300">


<a name="2"></a>

## メタ情報の設定

OPENREC SDKでは録画した動画に様々なメタ情報を付与することができます。

<a name="2.1"></a>

### 動画タイトルの設定

録画した動画にタイトルを設定します。このメソッドは```showVideoView()```メソッドを実行するまでに設定してください。動画タイトルには、録画時のステージ名や難易度、スコアなどの情報を付与することを推奨しています。なお、この動画タイトルは動画のシェア前にユーザーが編集することが可能です。

|メソッド|内容|パラメータ|戻り値|
|---|---|---|---|
|setMetaInfo(String metaInfo)|動画投稿画面のタイトル部分にデフォルト文言として表示されます。|**metaInfo** - 動画タイトル文字列|なし|

<a name="2.2"></a>

### ニックネームの設定

OPENREC SDK内のコミュニティで使用するニックネームを設定します。設定したニックネームはシェアした動画の投稿者に表示されたり、動画にコメントした時などに表示されます。このメソッドに設定する文字列は、ゲーム内で表示しているプレイヤーのニックネームを推奨しています。なお、OPENRECサーバーへのニックネームの更新APIのリクエストは、```showVideoView()```メソッドまたは```showHomePage()```メソッドの実行時に送信されますので、これらのメソッドの実行前に以下のメソッドでニックネームを設定してください。

|メソッド|内容|パラメータ|戻り値|
|---|---|---|---|
|void setNickname(String nickname)|ユーザー投稿のニックネームを設定します。|**nickname** - ニックネーム文字列|なし|

<a name="2.3"></a>

### メタタグの設定

OPENRECのコミュニティUIの動画一覧には、動画を検索する機能があります。ユーザーが入力した検索キーワードが、以下のメソッドによって設定されたタグ情報に一致する動画を検索し、画面に表示します。

|メソッド|内容|パラメータ|戻り値|
|---|---|---|---|
|setMetaTags(String metaTags)|動画のタグ情報を設定します。動画検索の際にキーワード情報として利用されます。半角スペース区切りで何個でも設定可能です。|**metaTags** - タグ情報文字列|なし|

<a name="2.4"></a>

### プレイヤーIDの設定

ゲームのプレイヤーを識別するための一意な文字列を設定します。今後のSDKのアップデートで追加予定のキャンペーン機能などを活用するために、設定することを推奨しております。

**キャンペーン機能について:**動画投稿キャンペーンによってユーザーにインセンティブを付与できるようにする機能です。OPENRECのコールバックAPIからゲームアプリ側のサーバーに対して通知を行う際、設定されたプレイヤーIDと一緒に通知されます。

|メソッド|内容|パラメータ|戻り値|
|---|---|---|---|
|void setPlayerId(String playerId)|ゲームのプレイヤーを識別するための一意な文字列を設定します。|**playerId** - プレイヤー識別文字列|なし|

<a name="2.5"></a>

### メタデータの設定

以下のメソッドで、動画に紐づく様々なメタデータを設定することが可能です。メタデータを設定することにより、後述する[フィルタリングによる動画一覧表示](#2.6)で、ユーザーに対して適切な動画を表示することが可能となります。なお、引数に設定できるString文字列は160文字までとなります。

|メソッド|内容|パラメータ|戻り値|
|---|---|---|---|
|void setMetadata(String displayKey, String displayValue)|メタデータを設定します。|1. **displayKey** - メタデータのキー文字列<br/>2. **displayValue** - メタデータのキー文字列に紐づく値|なし|
|void setMetadata(String displayKey, String displayValue, int numericValue)|範囲検索が可能なメタデータを設定します。|1. **displayKey** - メタデータのキー文字列<br/>2. **displayValue** - メタデータのキー文字列に紐づく値(char)<br/>3. **numericValue** - メタデータのキー文字列に紐づく値(int)。この値は後述の[フィルタリングによる動画一覧表示](#2.6)で値の範囲検索を行う際に使用されます。|なし|

実装例としては以下となります。

```Java

// プレイヤーはステージ2をプレイした。
Openrec.setMetadata("StageLevel", "2");

// プレイヤーはステージをクリアした。
Openrec.setMetadata("StageCompleted", "YES");

// プレイヤーはステージでスコア12345を出した。
Openrec.setMetadata("StageScore", "12345", 12345);

```

#### [注意]メタデータがリセットされるタイミングについて

これらのメソッドで設定したメタデータと動画との紐付けは、`showVideoView()`メソッドで表示した動画投稿画面でユーザーが動画の投稿ボタンを押した時に行われます。そのため、ユーザーが動画の投稿を行わずに再度動画を録画するケースを考慮し、設定したメタデータのリセットを以下の2箇所のタイミングで行っています。

* `startRecording`メソッドによる録画開始時
* 動画のアップロード開始時

従って、メタデータを設定するタイミングは、`startRecording`メソッドの実行から`showVideoView()`メソッドの実行までに行う必要があります。

<a name="2.6"></a>

###フィルタリングした動画一覧の表示

[メタデータの設定](#2.5)メソッドで動画に設定したメタデータに一致する動画を検索し、画面に表示することが可能です。

|メソッド|内容|パラメータ|戻り値|
|---|---|---|---|
|void showVideoWithFilter(Condition condition)|動画に紐づくメタデータ情報に一致する動画の一覧画面を表示します。|**condition** - 表示したい動画のメタデータのキー文字列とそのキー文字列紐づく値を組み合わせたjson文字列|なし|

例えば、[メタデータの設定](#2.5)で動画に対して「ステージ2を攻略した」事を識別するためのメタデータを設定しておき、別のユーザーがステージ2をクリアできなかった時に、「ステージ2を攻略した」動画の一覧を表示することで、ユーザーにヒントを与える事が可能です。

```C++

// ステージ2をクリアした動画
Condition condition = new Condition.Builder()
        .addCondition("StageLevel", "2")    // ステージ2
        .addCondition("StageCompleted", "YES")    // ステージをクリアした
        .build();

// フィルタ情報を元に動画一覧を表示する
Openrec.showVideoWithFilter(condition);

```

また、```setMetadata(String, String, int)```メソッドの3番目の引数で設定した値に対して範囲検索で動画を抽出することが可能です。`min`キーが範囲検索の最小値であり、`max`キーが範囲検索の最大値となります。`min`のみを指定した場合には、指定した値以上の動画を検索します。逆に`max`のみを指定した場合には、指定した値以下の動画を検索します。

```Java

// ステージ2でスコア10000以上20000以下を出した動画
Condition condition = new Condition.Builder()
        .addCondition("StageLevel", "2")    // ステージ2
        .addMinCondition("StageScore", 10000)    // スコア10000以上
        .addMaxCondition("StageScore", 20000)    // スコア20000以下
        .build();

// フィルタ情報を元に動画一覧を表示する
Openrec.showVideoWithFilter(condition);

```

<a name="3"></a>

## イベント

OPENREC SDKでは以下のリスナーによるコールバックを提供しています。

### RecxListener

|コールバックされるメソッド|内容|
|---|---|
|recxShown|```showVideoView()```メソッドまたは```showHomePage()```メソッドによりOPENREC UIを開いた時に通知されます。|
|recxHidden|OPENREC UIを閉じた時に通知されます。|
|recxFaceCameraSettingShown|カメラ設定UIを開いた時に通知されます。|
|recxFaceCameraSettingHidden|カメラ設定UIを閉じた時に通知されます。|

コールバックの活用方法の一つとして、OPENRECのUIを開いた際にゲームのサウンドを停止する処理を```recxShown```コールバックメソッド内で行い、OPENRECのUIを閉じた時にゲームのサウンドを再開する処理を```recxHidden```コールバックメソッド内で行うとよいでしょう。以下が実装例となります。

```Java
Openrec.setRecxListener(new RecxListener() {

	@Override
	public void recxShown() {
		Log.i("openrec", "------------recxShown--------------");
		// ゲームのサウンドを停止
	}

	@Override
	public void recxHidden() {
		Log.i("openrec", "-------------recxHidden--------------");
		// ゲームのサウンドを再開
	}
});
```

### VideoUploadProgressListener

|コールバックされるメソッド|内容|
|---|---|
|onVideoWillUpload(String videoId, VideoType videoType)|動画のアップロード処理の開始時に通知されます。<br/>**videoId** - 動画毎に付与される一意なID<br/>**videoType** - どのサービスにアップロードしているかを示します。|
|onVideoUploadProgressed(String videoId, VideoType videoType, float progress)|動画のアップロード処理の進捗状況が通知されます。<br/>**videoId** - 動画毎に付与される一意なID<br/>**videoType** - どのサービスにアップロードしているかを示します。<br/>**progress** - 動画のアップロードの進捗率を示します。型は```float```であり、値の範囲は0〜1です。|
|onVideoFinishedUploading(String videoId, VideoType videoType, boolean success)|動画のアップロード処理の終了時に通知されます。<br/>**videoId** - 動画毎に付与される一意なID<br/>**videoType** - どのサービスにアップロードしているかを示します。型は```VideoType```enumです。<br/>**success** - 動画のアップロード処理が成功したかどうかを示します。|

* ```VideoType```は動画のアップロード対象のサービスを示すenumです。各enum値の説明は以下の通りです。

|VideoType|内容|
|---|---|
|OPENREC|OPENREC|
|YOUTUBE|YouTube|
|NICONICO|ニコニコ動画|

```Java
Openrec.setVideoUploadListener(new VideoUploadProgressListener() {
    @Override
    public void onVideoWillUpload(String videoId, VideoType videoType) {
        // ビデオのアップロード開始
    }

    @Override
    public void onVideoUploadProgressed(String videoId, VideoType videoType, float progress) {
        // ビデオアップロードの進捗状況
    }

    @Override
    public void onVideoFinishedUploading(String videoId, VideoType videoType, boolean success) {
        // ビデオのアップロード完了
    }
});
```

<a name="4"></a>

## シェア先の設定

OPENREC SDKでは、録画した動画のシェアをOPENRECのサービスだけでなく、各種SNSに対しても行うことが可能です。**OPENREC.tv、Facebook、Twitter、YouTube、ニコニコ動画、LINE、WeChat**へのシェアに対応しています。<BR>
YouTube、ニコニコ動画をシェア先にした場合は投稿した動画を端末から直接アップロードします。<BR>
Facebook、Twitter、LINE、WeChatをシェア先にした場合は投稿した動画を再生するURLをシェアすることができます。<BR>
また、リンクをコピーのボタンからでもリンクのシェアは可能です。<BR>

[OPENRECから他のSNSサービスへの連携について教えて下さい。](./FAQ#12)

一部のSNSについてはシェアの機能を有効にするために、以下に記す設定が必要となります。

<a name="4.1"></a>

### YouTube

Androidアプリで録画した動画をYouTubeにシェアする場合、以下の設定が必要となります。

**事前準備**

1. ゲームのapkファイルを作成する際に使用したkeystoreファイルから生成したsha1  
こちらはコマンドにより生成します。
2. ゲームのパッケージ名  
こちらはAndroidManifest.xml内のpackageに指定した項目になります。

**GoogleDeveloperConsoleでの登録内容**

1. [Google Developer Console](https://console.developers.google.com)にアクセスし、任意のプロジェクトを作成します。
2. 「APIと認証」セクション内の「API」を選択します。
3. 「YouTube Data API v3」を有効にします。
4. 「APIと認証」セクション内の「認証情報」を選択します。
5. 「新しいクライアントIDを作成」ボタンを選択します。
6. 事前準備1,2を元に、項目を埋めます。

**Google Play Servicesの導入**

すでにゲームアプリでGoogle Play Servicesを導入している場合、手順3のみ実施してください。

1. [Google Play Services](https://s3-ap-northeast-1.amazonaws.com/openrec-sdk/google_play_services/6.5.87/play-services-base-6.5.87.zip)をダウンロードします。
2. 解凍したファイルの中の`play-services-base`プロジェクトをEclipseでゲームアプリのワークスペースにインポートします。
3. `OPENREC-UI-Library`プロジェクトの`Project -> Properties -> Android -> Add`で表示される画面から、`play-services-base`プロジェクトを選択し、OKボタンを押してください。  
すでにGoogle Play Servicesを導入済みの場合は、ゲームアプリで使用しているGoogle Play Servicesプロジェクトを代わりに選択してください。

<a name="4.2"></a>

### ニコニコ動画

ニコニコ動画にシェアするためには「ニコニコOAuthシステムのクライアントID」が必要となります。株式会社ドワンゴ様がご提供している[ニコニコスマホSDKのご案内ページ](http://info.nicovideo.jp/sdk/)の「3.ニコニコOAuthシステム クライアントIDの作成」より発行手続きをお願い致します。その際、登録フォーム中の「利用するSDKサービス」に「他社SDK」を、「利用SDK」に「OPENREC SDK」をご選択ください。発行されたクライアントIDとクライアントシークレットを```setNiconicoInfo(string, string, string)```メソッドに設定してください。  

|メソッド|内容|パラメータ|戻り値|
|---|---|---|---|
|void setNiconicoInfo(String clientId, String clientSecret, String redirectUrl)|ニコニコ動画投稿のための情報を設定します。|1. **clientId** - ニコニコ動画のクライアントIDを設定します。<br/>2. **clientSecret** - ニコニコ動画のクライアントシークレットを設定します。<br/>3. **redirectUrl** - ニコニコ動画のコールバックURLを https&#58;//www.openrec.tv/api/share/nv/callback に設定してください。|なし|

**[注意]**「ニコニコOAuthシステムのクライアントID」の発行手続きは**1週間**ほど要しますので、お早めにご申請ください。

<a name="5"></a>

## サポートチェック

実行中のデバイス・OSのバージョンが、OPENREC SDKの動作をサポートしている環境かどうかを確認することができます。  
以下のメソッドにより、実行中のデバイスとOSのバージョンがOPENREC SDKをサポートしているかを確認できます。戻り値に応じて、OPENREC SDKの機能を有効にするかを判断してください。

```Java
int isSupported();
```

戻り値は以下の3種類に分けられます。

|戻り値|説明|
|---|---|
|Openrec.BLACK_LIST_DEVICE|OPENREC SDKが動作しない環境となりますので、OPENREC SDKの機能を無効にしてください。|
|Openrec.WHITE_LIST_DEVICE|OPENREC SDKが動作することが弊社で確認済みの環境となります。|
|Openrec.BOTH_NO|OPENREC SDKが動作するかの検証が弊社で未確認の端末・OSとなります。OPENREC SDKの機能の動作を保証しない旨のアラートメッセージを画面に表示頂くか、OPENREC SDKの機能を無効にしてください。|
