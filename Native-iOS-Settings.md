# Native iOS 機能と設定

- [動画の録画とアップロードの基本](#1)
  - [動画の録画](#1.1)
  - [動画の合成設定](#1.2)
  - [音量ボリューム設定](#1.3)
  - [フレームレート、ビットレートの設定](#1.4)
  - [動画のプレビューとシェア](#1.5)
  - [コミュニティUI](#1.6)
- [メタ情報の設定](#2)
  - [動画タイトルの設定](#2.1)
  - [ニックネームの設定](#2.2)
  - [メタタグの設定](#2.3)
  - [プレイヤーIDの設定](#2.4)
  - [メタデータの設定](#2.5)
  - [フィルタリングした動画一覧の表示](#2.6)
- [イベント](#3)
- [シェア先の設定](#4)
  - [ニコニコ動画](#4.1)
- [サポートチェック](#5)

このドキュメントでは、OPENREC SDKの導入に必要な作業について説明しています。  

**[注意]** ニコニコ動画シェアのために必要な「ニコニコOAuthシステムのクライアントID」の発行手続きは**1週間**ほど要しますので、お早めにご申請ください。申請方法につきましては、[ニコニコ動画](#4.1)をご参照ください。

<a name="1"></a>

##動画の録画とアップロードの基本

以下のメソッドで録画処理の開始と終了を制御することができます。  

```Objective-C
+ (void)startCapturing:(BOOL)needRecordAudio withRecordFaceCamera:(BOOL)needFaceCamera viewPos:(RECXViewPosition)viewPosition withRecordStatus:(BOOL)needRecordStatus statusViewPos:(RECXViewPosition)statusViewPosition;
+ (void)endCapturing;
```

録画した動画は、以下のメソッドで表示したUIからシェアすることができます。

```Objective-C
+ (void)showVideoView;
```
[OPENRECから他のSNSサービスへの連携について教えて下さい。](./FAQ#12)

<img src="https://github.com/openrec/openrec-sdk/wiki/images/man005.png" width="600">

以降のマニュアルで説明しているOPENREC SDKのメソッドは`OpenrecRecorder.h`のスタティックメソッドとして定義しています。これらのメソッドを使用するには、`<OPENREC/OpenrecRecorder.h>`をインポートしてください。  

<a name="1.1"></a>
###動画の録画
下記のメソッドで設定を行うことで、ボイスのみの実況録画、自画撮り録画を選択して録画できることができます。
<BR>

|メソッド|内容|パラメータ|戻り値|
|---|---|---|---|
|+ (void)startCapture|ゲームの録画処理を開始する。|なし|なし|
|+ (void)setVoiceOverlayEnabled:(bool)enabled|ボイス実況録画の設定をする。|**enabled**　- `YES`: ボイス実況録画の設定をする。 `NO`: ゲーム画面は録画するが、ボイス実況での録画をしない。<br/>|なし|
|+ (void)setCameraEnabled:(bool)needFaceCamera cameraViewPosition:(RECXViewPosition)position|自画撮り録画の設定と位置の設定をする。|**needFaceCamera** - `YES`: 自画撮り録画の設定をする。 `NO`: ゲーム画面は録画するが、ボイス実況での録画をしない。<br/>**position** - 自画撮り中のユーザー自身の姿を表示しているオブジェクト（以後、ワイプと称します）をゲーム画面上のどこに表示するかを設定します。上記の**RECXViewPosition**から8種類の位置を設定できます。また、自画撮り録画中、ユーザーはワイプをドラッグして位置を調整することができます。<br/>|なし|
|+ (void)setRecordStatusEnabled:(bool)needRecordStatus statusViewPosition:(RECXViewPosition)position|録画中を示すアイコンをゲーム画面に表示する設定と位置の設定をする。|**needRecordStatus** - `YES`: 録画中を示すアイコンをゲーム画面に表示する。`NO`: アイコン表示を行わない。<br/> **position** - 録画中を示すアイコンの表示位置を設定する。<br/>上記の**RECXViewPosition**から8種類の位置を設定できます。<br/>|なし|


実装例としては以下となります。

#####ボイス実況録画
```Objective-C
[OpenrecRecorder setVoiceOverlayEnabled:YES];
[OpenrecRecorder startCapture];
```

#####自画撮り録画
```Objective-C
[OpenrecRecorder setCameraEnabled:YES cameraViewPosition:RECXViewPositionLeftTop];
[OpenrecRecorder setRecordStatusEnabled:YES statusViewPosition:RECXViewPositionRightTop];
[OpenrecRecorder startCapture];
```

#####startCaptureのみ利用した場合のデフォルト設定
録画中を示すアイコンが右上に表示され、ゲーム画面の録画のみとなります。<BR>ボイス実況録画、自画撮り録画機能は無効になります。

```Objective-C
[OpenrecRecorder startCapture];
```


`setCameraEnabled:YES `メソッドの1番目と2番目の引数がこの自画撮り機能を制御するものとなります。  
2番目の引数を```YES```にすることで自画撮り機能を有効にします。  
3番目の引数は自画撮り中のユーザー自身の姿を表示しているオブジェクト（以後、ワイプと称します）をゲーム画面上のどこに表示するかを設定します。以下の8種類の位置を設定できます。また、自画撮り録画中、ユーザーはワイプをドラッグして位置を調整することができます。

|RECXViewPosition|内容|
|---|---|
|RECXViewPositionLeftTop|左上|
|RECXViewPositionRightTop|右上|
|RECXViewPositionLeftBottom|左下|
|RECXViewPositionRightBottom|右下|
|RECXViewPositionTopCenter|中央上|
|RECXViewPositionBottomCenter|中央下|
|RECXViewPositionLeftCenter|左中央|
|RECXViewPositionRightCenter|右中央|

`setRecordStatusEnabled `メソッドの1番目と2番目の引数は、ゲームプレイを録画中であることをユーザーに知らせるため
の赤く点滅するアイコンを制御するものとなります。1番目の引数を```YES```にすることでこのアイコンを表示します。2番目の引数はこのアイコンをゲーム画面上のどこに表示するかを設定します。設定できる値は上記```RECXViewPosition```となります。  


####録画の停止
録画の停止は```[OpenrecRecorder stopCapture]```メソッドにより行います。

|メソッド|内容|パラメータ|戻り値|
|---|---|---|---|
|+ (void)stopCapture|ゲームの録画処理を停止する。|なし|なし|

**バックグラウンド移行時や他アプリケーションの割り込み時に録画を終了する処理の設定**

録画中、アプリがバックグラウンドに移行した時や電話などの割り込み時には録画を終了させる必要があります。これらのタイミングで録画を自動的に終了するために、`AppDelegate.m`の`applicationWillResignActive:`の中で以下のメソッドを実行してください。このメソッドの機能は録画を停止する```[OpenrecRecorder endCapturing]```の動作と同様ですが、アプリがバックグラウンドに移行しても録画停止処理が続行するようにバックグラウンドタスクが起動する点が異なります。

```Objective-C
- (void)applicationWillResignActive:(UIApplication *)application {
  [OpenrecRecorder applicationWillResignActive];
}
```


###動画の録画（version 2.8以前はこちらをご利用ください）

ゲームプレイの録画は```[OpenrecRecorder startCapturing:withRecordFaceCamera:viewPos:withRecordStatus:statusViewPos:]```によって開始します。  

|メソッド|内容|パラメータ|戻り値|
|---|---|---|---|
|+ (void)startCapturing:(BOOL)needRecordAudio withRecordFaceCamera:(BOOL)needFaceCamera viewPos:(RECXViewPosition)viewPosition withRecordStatus:(BOOL)needRecordStatus statusViewPos:(RECXViewPosition)statusViewPosition|ゲームの録画処理を開始する。|1. **needRecordAudio** - `YES`: ゲーム画面とゲーム音声を録画する。 `NO`: ゲーム画面は録画するが、ゲーム音声は録画しない。<br/>2. **needFaceCamera** - `YES`: ゲームプレイ中に自画撮り録画を行う。 `NO`: 自画撮り録画を行わない。<br/>3. **viewPosition** - プレイ中の自画撮り録画を行う場合の自画撮りワイプの初期表示位置を設定する。<br/>4. **needRecordStatus** - `YES`: 録画中を示すアイコンをゲーム画面に表示する。<br/>5. **statusViewPosition** - 録画中を示すアイコンの表示位置を設定する。|なし|

OPENREC SDKではゲームプレイ中、ユーザーが端末のフロントカメラを利用して自分自身の姿を録画することができます。このドキュメントではこの機能のことを自画撮り機能と呼んでいます。  

<img src="https://github.com/openrec/openrec-sdk/wiki/images/man014.png" width="600">

`startCapturing`メソッドの2番目と3番目の引数がこの自画撮り機能を制御するものとなります。  
2番目の引数を```YES```にすることで自画撮り機能を有効にします。  
3番目の引数は自画撮り中のユーザー自身の姿を表示しているワイプをゲーム画面上のどこに表示するかを設定します。上記のRECXViewPositionから8種類の位置を設定できます。また、自画撮り録画中、ユーザーはワイプをドラッグして位置を調整することができます。

`startCapturing`メソッドの4番目と5番目の引数は、ゲームプレイを録画中であることをユーザーに知らせるため
の赤く点滅するアイコンを制御するものとなります。4番目の引数を```YES```にすることでこのアイコンを表示します。5番目の引数はこのアイコンをゲーム画面上のどこに表示するかを設定します。設定できる値は上記```RECXViewPosition```となります。  

####録画の停止
録画の停止は```[OpenrecRecorder endCapturing]```メソッドにより行います。

|メソッド|内容|パラメータ|戻り値|
|---|---|---|---|
|+ (void)endCapturing|ゲームの録画処理を停止する。|なし|なし|

**バックグラウンド移行時や他アプリケーションの割り込み時に録画を終了する処理の設定**

録画中、アプリがバックグラウンドに移行した時や電話などの割り込み時には録画を終了させる必要があります。これらのタイミングで録画を自動的に終了するために、`AppDelegate.m`の`applicationWillResignActive:`の中で以下のメソッドを実行してください。このメソッドの機能は録画を停止する```[OpenrecRecorder endCapturing]```の動作と同様ですが、アプリがバックグラウンドに移行しても録画停止処理が続行するようにバックグラウンドタスクが起動する点が異なります。

```Objective-C
- (void)applicationWillResignActive:(UIApplication *)application {
  [OpenrecRecorder applicationWillResignActive];
}
```


<a name="1.2"></a>
#### 動画の合成設定
下記のインターフェースを利用してゲームの録画と自画撮り録画の合成設定を行えます。<BR>
ゲームと自画撮りの動画を1つの動画ファイルとして合成する際は[音量ボリューム設定](#1.3)のインターフェースを用いることで、自画撮りとゲーム音量のボリュームを調整することができます。<BR>
合成した場合、コミュニティページからの動画再生画面にてワイプを任意の位置に動かすことができなくなりますのでご注意ください。

|メソッド|内容|パラメータ|戻り値|
|---|---|---|---|
|+ (void)setCompositeMode:(int)mode|ゲームの録画と自画撮り録画の合成設定をする。|ゲームの録画と自画撮り録画の合成設定を行えます。下記の**RECXSynthesisVideoMode**を設定できます。|なし|

**RECXSynthesisVideoMode**の内容は下記の通りです。

| RECXSynthesisVideoMode |内容|メリット|デメリット|
|---|---|---|---|
| RECXSynthesisVideoMode<BR>RecordVideoAndFaceCamera |ゲームと自画撮りの動画が別々の動画ファイルとして生成します。|・動画編集画面でのワイプ/ボイスの撮り直しが可能　| ・音量ボリューム設定ができない<BR>・SNSシェア(Youtube,ニコニコ動画)をした際に、自画撮りが表示されない|
| RECXSynthesisVideoMode<BR>ClientSynthesisVideo<BR>AndFaceCamera |ゲームと自画撮りの動画が1つの動画ファイルとして生成します。|・録画時のワイプの移動が動画再生時に反映する<BR>・音量ボリューム設定が可能(自画撮り/ゲーム)<BR>・SNSシェア(Youtube,ニコニコ動画)をした際に、自画撮りが表示される|・動画編集画面でのワイプ/ボイスの編集ができない<BR>・録画しながら合成するため、低スペック端末ではゲームの処理が遅くなる |

初期設定では、RECXSynthesisVideoModeRecordVideoAndFaceCamera(ゲームと自画撮りが別々のファイルとして生成する)仕様になっております。また初期設定を実装頂くことを推奨しております。

実装例としては以下となります。

#####自画撮り録画（録画合成設定あり） 
```Objective-C
[OpenrecRecorder setCameraEnabled:YES cameraViewPosition:RECXViewPositionLeftTop];
[OpenrecRecorder setRecordStatusEnabled:YES statusViewPosition:RECXViewPositionRightTop];
[OpenrecRecorder setCompositeMode: RECXCompositeVideoModeServerSynthesisVideoAndFaceCamera];
[OpenrecRecorder startCapture];
```


<a name="1.3"></a>
#### 音量ボリューム設定
[動画の合成設定](#1.2)でRECXSynthesisVideoModeを**RECXSynthesisVideoModeClientSynthesisVideoAndFaceCamera**に設定している場合、下記のインターフェースを利用して自画取り、ゲームの音量ボリューム設定を行えます。<BR>

|メソッド|内容|パラメータ|戻り値|
|---|---|---|---|
|+ (void)setFaceCameraVolume:(float)volume|自画撮りの音量ボリューム調整設定をする。(デフォルト値:1 最大値:2)|**volume** - 自画撮りのデフォルトの音量に対してボリュームの倍率設定をすることができます。|なし|
|+ (void)setGameVolume:(float)volume|ゲームの音量ボリューム調整設定をする。(デフォルト値:1 最大値:2)|**volume** - ゲームのデフォルトの音量に対してボリュームの倍率設定をすることができます。|なし|

実装例としては以下となります。

#####自画撮り録画（ゲームの音量ボリューム設定あり）
```Objective-C
[OpenrecRecorder setCameraEnabled:YES cameraViewPosition:RECXViewPositionLeftTop];
[OpenrecRecorder setRecordStatusEnabled:YES statusViewPosition:RECXViewPositionRightTop];
[OpenrecRecorder setFaceCameraVolume:1.6];
[OpenrecRecorder setGameVolume:0.8];
[OpenrecRecorder startCapture];
```

<a name="1.4"></a>

###フレームレート、ビットレートの設定
フレームレートの設定は```[OpenrecRecorder setFrameRate:xxxxx]```メソッドにより行います。<BR>
設定されたフレームレートを上限の目安に録画を行いますが、実際に録画されるフレームレートは端末やゲームに依存します。<BR>
デフォルト値は 30 FPS になります。さらに下記のメソッドを使用することによって、より低い フレームレート を指定することができます。(xxxxxは任意の数値)

|メソッド|内容|パラメータ|戻り値|
|---|---|---|---|
|+ (void)setFrameRate:(int)frameRate|任意のフレームレートに設定する。|**frameRate** - 任意の数値|なし|
<BR>
ビットレートの設定は```[OpenrecRecorder setBitRate:xxxxx]```メソッドにより行います。<BR>
録画された動画はデフォルトで2.5Mbpsになります。さらに下記のメソッドを使用することによって、より低い ビットレート を指定することができます。(xxxxxは任意の数値)<BR>
オーディオのビットレートは64kbpsで固定です。

|メソッド|内容|パラメータ|戻り値|
|---|---|---|---|
|+ (void)setBitRate:(int)bitRate|任意のビットレートに設定する。|**bitRate** - 任意の数値|なし|


<a name="1.5"></a>

###動画のプレビューとシェア

`[OpenrecRecorder showVideoView]`メソッドにより、直近に録画した動画をプレビューしシェアするためのUIを表示します。  

<img src="https://github.com/openrec/openrec-sdk/wiki/images/man005.png" width="600">

動画をシェアする前にこの画面で動画のタイトルやコメントをユーザーが編集することができます。  
Facebook、Twitter、YouTube、ニコニコ動画ボタンを押すと、それぞれの認証画面が表示されます。
画面右下の「動画を投稿する」ボタンを押すことで動画がOPENRECサーバーにアップロードされます。FacebookとTwitterの場合は、アップロード完了後にシェアされます。YouTubeとニコニコ動画の場合は、OPENRECサーバーへのアップロード完了後に逐次アップロードが開始されます。

以下の画面では、録画した動画をシェアする前にユーザーがプレビューすることができます。上記の画面のサムネイル部分をタップすることでこの画面に遷移することができます。この画面では動画のトリムや、自画撮り録画を撮り直すことが可能です。

<img src="https://github.com/openrec/openrec-sdk/wiki/images/man006.png" width="600">

`[OpenrecRecorder showVideoView]`メソッドと[後述](#1.3)の```[OpenrecRecorder showMyPage]```メソッドを実行する際、録画中ではないことを確認してからこれらのメソッドを実行するようにしてください。録画中ではないことの確認は、```[OpenrecRecorder isRecording]```メソッドの戻り値が```NO```であるかを確認することで行うことができます。  
なお、OPENRECのUIの中で動画を再生する事があるため、OPENRECのUIを表示する際には、ゲーム側のサウンドを停止するように実装頂くことを推奨しています。ゲーム側のサウンドを停止・再開するために、[後述](#3)のコールバックの```recxShown```と```recxHidden```をご活用ください。

|メソッド|内容|パラメータ|戻り値|
|---|---|---|---|
|+ (BOOL)isRecording|OPENRECが録画中かどうか確認する。|なし|`YES`: 現在録画中である。 `NO`: 録画処理中ではない。|
|+ (void)showFaceCameraSetting|ゲームプレイ中に自画撮りワイプ付き録画を行うかどうかを選択できるダイアログを表示する。|なし|なし|
|+ (void)showVideoView|直近に録画したゲーム動画のプレビューおよび編集を行い、動画のシェアを行うためのUIをモーダル表示する。|なし|なし|

以下はFacebbok、Twitter、YouTube、ニコニコ動画にシェアした時の例となります。  
下記スクリーンショット中の「動画コメント」には、ユーザーが動画をシェアする際に入力したコメントが設定されます。「動画タイトル」には、[後述](#2.1)の```[OpenrecRecorder setMetaInfo:]```で設定した動画タイトルが設定されます。「ゲームタイトル」には、[OPENREC Developerサイト](http://openrec.jp/developer/top)で登録したゲームタイトル名が設定されます。

* Facebook

<img src="https://github.com/openrec/openrec-sdk/wiki/images/man010.png" width="600">

* Twitter

<img src="https://github.com/openrec/openrec-sdk/wiki/images/man011.png" width="600">

* YoutTube

<img src="https://github.com/openrec/openrec-sdk/wiki/images/man012.png" width="600">

* ニコニコ動画

<img src="https://github.com/openrec/openrec-sdk/wiki/images/man013.png" width="600">

<a name="1.6"></a>

###コミュニティUI

上述の「動画を投稿する」ボタンを押すと表示されるポップアップ内の「動画を見る」ボタンを押すか、```[OpenrecRecorder showMyPage]```メソッドを実行すると、コミュニティUI画面に遷移します。コミュニティUIでは、ユーザーがこれまでに投稿した動画を管理できたり、他のユーザーがシェアした動画を閲覧したりすることができます。

|メソッド|内容|パラメータ|戻り値|
|---|---|---|---|
|+ (void)showMyPage|他のユーザーがシェアしたプレイ動画を閲覧することができるUIをモーダル表示する。|なし|なし|

* コミュニティUI マイページ

<img src="https://github.com/openrec/openrec-sdk/wiki/images/man008.png" width="300">

* コミュニティUI プレイ動画

<img src="https://github.com/openrec/openrec-sdk/wiki/images/man009.png" width="300">


<a name="2"></a>

##メタ情報の設定

OPENREC SDKでは録画した動画に様々なメタ情報を付与することができます。

<a name="2.1"></a>

###動画タイトルの設定
録画した動画にタイトルを設定します。このメソッドは```[OpenrecRecorder showVideoView]```メソッドを実行するまでに設定してください。動画タイトルには、録画時のステージ名や難易度、スコアなどの情報を付与することを推奨しています。なお、この動画タイトルは動画のシェア前にユーザーが編集することが可能です。

|メソッド|内容|パラメータ|戻り値|
|---|---|---|---|
|+ (void)setMetaInfo:(NSString *)_metaInfo|動画投稿画面のタイトル部分にデフォルト文言として表示されます。|**_metaInfo** - 動画タイトル文字列|なし|

<a name="2.2"></a>

###ニックネームの設定
OPENREC SDK内のコミュニティで使用するニックネームを設定します。設定したニックネームはシェアした動画の投稿者に表示されたり、動画にコメントした時などに表示されます。このメソッドに設定する文字列は、ゲーム内で表示しているプレイヤーのニックネームを推奨しています。なお、OPENRECサーバーへのニックネームの更新APIのリクエストは、```[OpenrecRecorder showVideoView]```メソッドまたは```[OpenrecRecorder showMyPage]```メソッドの実行時に送信されますので、これらのメソッドの実行前に以下のメソッドでニックネームを設定してください。

|メソッド|内容|パラメータ|戻り値|
|---|---|---|---|
|+ (void)setNickname:(NSString *)_setNickname|ユーザー投稿のニックネームを設定します。|**_setNickname** - ニックネーム文字列|なし|

<a name="2.3"></a>

###メタタグの設定
OPENRECのコミュニティUIの動画一覧には、動画を検索する機能があります。ユーザーが入力した検索キーワードが、以下のメソッドによって設定されたタグ情報に一致する動画を検索し、画面に表示します。

|メソッド|内容|パラメータ|戻り値|
|---|---|---|---|
|+ (void) setMetaTags:(NSString *) _metaTags|動画のタグ情報を設定します。動画検索の際にキーワード情報として利用されます。半角スペース区切りで何個でも設定可能です。|**_metaTags** - タグ情報文字列|なし|

<a name="2.4"></a>

###プレイヤーIDの設定

ゲームのプレイヤーを識別するための一意な文字列を設定します。今後のSDKのアップデートで追加予定のキャンペーン機能などを活用するために、設定することを推奨しております。

**キャンペーン機能について:**動画投稿キャンペーンによってユーザーにインセンティブを付与できるようにする機能です。OPENRECのコールバックAPIからゲームアプリ側のサーバーに対して通知を行う際、設定されたプレイヤーIDと一緒に通知されます。

|メソッド|内容|パラメータ|戻り値|
|---|---|---|---|
|+ (void)setPlayerId:(NSString *)playerId|ゲームのプレイヤーを識別するための一意な文字列を設定します。|**playerId** - プレイヤー識別文字列|なし|

<a name="2.5"></a>

###メタデータの設定

以下のメソッドで、動画に紐づく様々なメタデータを設定することが可能です。メタデータを設定することにより、後述する[フィルタリングによる動画一覧表示](#2.6)で、ユーザーに対して適切な動画を表示することが可能となります。なお、引数に設定できるNSString文字列は160文字までとなります。

|メソッド|内容|パラメータ|戻り値|
|---|---|---|---|
|+ (void)setMetadata:(NSString *)displayKey displayValue:(NSString *)displayValue|メタデータを設定します。|1. **displayKey** - メタデータのキー文字列<br/>2. **displayValue** - メタデータのキー文字列に紐づく値|なし|
|+ (void)setMetadata:(NSString *)displayKey displayValue:(NSString *)displayValue numericValue:(NSUInteger)numericValue|範囲検索が可能なメタデータを設定します。|1. **displayKey** - メタデータのキー文字列<br/>2. **displayValue** - メタデータのキー文字列に紐づく値(char)<br/>3. **numericValue** - メタデータのキー文字列に紐づく値(int)。この値は後述の[フィルタリングによる動画一覧表示](#2.6)で値の範囲検索を行う際に使用されます。|なし|

実装例としては以下となります。

```Objective-C

// プレイヤーはステージ2をプレイした。
[OpenrecRecorder setMetadata:@"StageLevel" displayValue:@"2"];

// プレイヤーはステージをクリアした。
[OpenrecRecorder setMetadata:@"StageCompleted" displayValue:@"YES"];

// プレイヤーはステージでスコア12345を出した。
[OpenrecRecorder setMetadata:@"StageScore" displayValue:@"12345" numericValue:12345];

```

####[注意]メタデータがリセットされるタイミングについて

これらのメソッドで設定したメタデータと動画との紐付けは、`[OpenrecRecorder showVideoView]`メソッドで表示した動画投稿画面でユーザーが動画の投稿ボタンを押した時に行われます。そのため、ユーザーが動画の投稿を行わずに再度動画を録画するケースを考慮し、設定したメタデータのリセットを以下の2箇所のタイミングで行っています。

* `[OpenrecRecorder startCapturing:withRecordFaceCamera:viewPos:withRecordStatus:statusViewPos:]`メソッドによる録画開始時
* 動画のアップロード開始時

従って、メタデータを設定するタイミングは、`[OpenrecRecorder startCapturing:withRecordFaceCamera:viewPos:withRecordStatus:statusViewPos:]`メソッドの実行から`[OpenrecRecorder showVideoView]`メソッドの実行までに行う必要があります。

<a name="2.6"></a>

###フィルタリングした動画一覧の表示

[メタデータの設定](#2.5)メソッドで動画に設定したメタデータに一致する動画を検索し、画面に表示することが可能です。

|メソッド|内容|パラメータ|戻り値|
|---|---|---|---|
|+ (void)showVideoWithFilter:(NSDictionary *)filter|動画に紐づくメタデータ情報に一致する動画の一覧画面を表示します。|**filter** - 表示したい動画のメタデータのキー文字列とそのキー文字列紐づく値のDictionary|なし|

例えば、[メタデータの設定](#2.5)で動画に対して「ステージ2を攻略した」事を識別するためのメタデータを設定しておき、別のユーザーがステージ2をクリアできなかった時に、「ステージ2を攻略した」動画の一覧を表示することで、ユーザーにヒントを与える事が可能です。

```Objective-C

NSMutableDictionary *dic = [NSMutableDictionary dictionary];

// ステージ2
[dic setObject:@"2" forKey:@"StageLevel"];
// ステージをクリアした
[dic setObject:@"YES" forKey:@"StageCompleted"];

// フィルタ情報を元に動画一覧を表示する。
[OpenrecRecorder showVideoWithFilter:dic];

```

また、```[OpenrecRecorder setMetadata:displayValue:numericValue:]```メソッドの3番目の引数で設定した値に対して範囲検索で動画を抽出することが可能です。`min`キーが範囲検索の最小値であり、`max`キーが範囲検索の最大値となります。`min`のみを指定した場合には、指定した値以上の動画を検索します。逆に`max`のみを指定した場合には、指定した値以下の動画を検索します。

```Objective-C

NSMutableDictionary *dic = [NSMutableDictionary dictionary];

// ステージ2
[dic setObject:@"2" forKey:@"StageLevel"];

NSMutableDictionary *rangeDic = [NSMutableDictionary dictionary];
[rangeDic setObject:@10000 forKey:@"min"];
[rangeDic setObject:@20000 forKey:@"max"];

// ステージでスコア10000以上20000以下を出した動画
[dic setObject:rangeDic forKey:@"StageScore"];

// フィルタ情報を元に動画一覧を表示する。
[OpenrecRecorder showVideoWithFilter:dic];

```

<a name="3"></a>

##コールバック
OPENREC SDKでは各種のコールバックメソッドを提供しています。これらのコールバックメソッドは`<OPENREC/OpenrecRecorder.h>`内の`RecxDelegate`プロトコルに定義されています。これらのコールバックメソッドを利用するには、`RecxDelegate`を採用したクラスで、以下のメソッドにそのクラスのインスタンスを設定します。

|メソッド|パラメータ|戻り値|
|---|---|---|---|
|+ (void)setDelegate:(id<RecxDelegate>)delegate|`RecxDelegate`を採用したクラスのインスタンス|なし|

以下がコールバックメソッドの一覧となります。

|コールバックメソッド|内容|
|---|---|
|- (void)recxShown|録画開始時に通知されます。|
|- (void)recxHidden|録画終了時に通知されます。|
|- (void)recxRecordingStarted|```[OpenrecRecorder showVideoView]```メソッドまたは```[OpenrecRecorder showMyPage]```メソッドによりOPENREC UIを開いた時に通知されます。|
|- (void)recxRecordingStopped|OPENREC UIを閉じた時に通知されます。|
|- (void)recxFaceCameraSettingShown|カメラ設定UIを開いた時に通知されます。|
|- (void)recxFaceCameraSettingHidden:(NSNumber*)needRecordFaceCamera|カメラ設定UIを閉じた時に通知されます。**needRecordFaceCamera**の値は、カメラ設定UIで「録画のみ」を選択した場合は`@NO`、「録画+カメラ実況」を選択した場合は`@YES`となります。|
|- (void)recxVideoWillUpload:(NSString *)videoId uploadType:(RECXUploadType)uploadType|動画のアップロード処理の開始時に通知されます。<br/>**videoId** - 動画毎に付与される一意なID<br/>**uploadType** - どのサービスにアップロードしているかを示します。型は```RECXUploadType```enumです。|
|- (void)recxVideoUploadProgressed:(NSString *)videoID uploadType:(RECXUploadType)uploadType progress:(float)progress|動画のアップロード処理の進捗状況が通知されます。<br/>**videoId** - 動画毎に付与される一意なID<br/>**uploadType** - どのサービスにアップロードしているかを示します。型は```RECXUploadType```enumです。<br/>**progress** - 動画のアップロードの進捗率を示します。型は```float```であり、値の範囲は0〜1です。|
|- (void)recxVideoFinishedUploading:(NSString *)videoID uploadType:(RECXUploadType)uploadType success:(BOOL)success|動画のアップロード処理の終了時に通知されます。<br/>**videoId** - 動画毎に付与される一意なID<br/>**uploadType** - どのサービスにアップロードしているかを示します。型は```RECXUploadType```enumです。<br/>**success** - 動画のアップロード処理が成功したかどうかを示します。型は```bool```です。|

* ```RECXUploadType```は動画のアップロード対象のサービスを示すenumです。各enum値の説明は以下の通りです。

|RECXUploadType|内容|
|---|---|
|RECXUploadTypeOpenRec|OPENREC|
|RECXUploadTypeYoutube|YouTube|
|RECXUploadTypeNiconico|ニコニコ動画|

コールバックの活用方法の一つとして、OPENRECのUIを開いた際にゲームのサウンドを停止する処理を```recxShown```コールバックメソッド内で行い、OPENRECのUIを閉じた時にゲームのサウンドを再開する処理を```recxHidden```コールバックメソッド内で行うとよいでしょう。以下が実装例となります。

```Objective-C
- (void)recxShown {
    NSLog(@"OPENREC UI shown");
    // ゲームのサウンドの停止
    [[MyGameAudioEngine sharedEngine] pauseBGM];
}

- (void)recxHidden {
    NSLog(@"OPENREC UI hidden");
    // ゲームのサウンドの再開
    [[MyGameAudioEngine sharedEngine] resumeBGM];
}

- (void)recxVideoWillUpload:(NSString *)videoId uploadType:(RECXUploadType)uploadType {
    NSLog(@"OPENREC VideoWillUpload");
}

- (void)recxVideoUploadProgressed:(NSString *)videoID uploadType:(RECXUploadType)uploadType progress:(float)progress {
    NSLog(@"OPENREC VideoUploadProgressed");
}

- (void)recxVideoFinishedUploading:(NSString *)videoID uploadType:(RECXUploadType)uploadType success:(BOOL)success {
    NSLog(@"OPENREC VideoFinishedUploading");
}

```

<a name="4"></a>

##シェア先の設定

OPENREC SDKでは、録画した動画のシェアをOPENRECのサービスだけでなく、各種SNSに対しても行うことが可能です。**OPENREC.tv、Facebook、Twitter、YouTube、ニコニコ動画、LINE、WeChat**へのシェアに対応しています。<BR>
YouTube、ニコニコ動画をシェア先にした場合は投稿した動画を端末から直接アップロードします。<BR>
Facebook、Twitter、LINE、WeChatをシェア先にした場合は投稿した動画を再生するURLをシェアすることができます。<BR>
また、リンクをコピーのボタンからでもリンクのシェアは可能です。<BR>

[OPENRECから他のSNSサービスへの連携について教えて下さい。](./FAQ#12)

一部のSNSについてはシェアの機能を有効にするために、以下に記す設定が必要となります。

<a name="4.1"></a>

###ニコニコ動画

ニコニコ動画にシェアするためには「ニコニコOAuthシステムのクライアントID」が必要となります。株式会社ドワンゴ様がご提供している[ニコニコスマホSDKのご案内ページ](http://info.nicovideo.jp/sdk/)の「3.ニコニコOAuthシステム クライアントIDの作成」より発行手続きをお願い致します。その際、登録フォーム中の「利用するSDKサービス」に「他社SDK」を、「利用SDK」に「OPENREC SDK」をご選択ください。発行されたクライアントIDとクライアントシークレットを```[OpenrecRecorder setNiconicoInfo:userName:niconicoRedirectUrl:]```メソッドに設定してください。  

|メソッド|内容|パラメータ|戻り値|
|---|---|---|---|
|+ (void)setNiconicoInfo:(NSString *) _clientId userName:(NSString*)_clientSecret niconicoRedirectUrl:(NSString *)_redirectUrl;|ニコニコ動画投稿のための情報を設定します。|1. **_clientId** - ニコニコ動画のクライアントIDを設定します。<br/>2. **_clientSecret** - ニコニコ動画のクライアントシークレットを設定します。<br/>3. **_redirectUrl** - ニコニコ動画のコールバックURLをhttps&#58;//www.openrec.tv/api/share/nv/callbackに設定してください。|なし|

**[注意]**「ニコニコOAuthシステムのクライアントID」の発行手続きは**1週間**ほど要しますので、お早めにご申請ください。

<a name="5"></a>

##サポートチェック
実行中のデバイス・OSのバージョンが、OPENREC SDKの動作をサポートしている環境かどうかを確認することができます。  

まず、以下のメソッドを実行することで、デバイス・OSのバージョンのサポート範囲を記載してある管理ファイルをダウンロードします。  

```Objective-C
[OpenrecRecorder getSupportedDevicesList];
```  

なお、このメソッドを実行しなくても、OPENREC SDK内に予め保持してある管理ファイルを参照しますが、このメソッドを実行することで管理ファイルを最新の状態に更新することができますので、実行することを推奨致します。  

以下のメソッドにより、実行中のデバイスとOSのバージョンがOPENREC SDKをサポートしているかを確認できます。戻り値に応じて、OPENREC SDKの機能を有効にするかを判断してください。

```Objective-C
[OpenrecRecorder isSupportTheDevice];
```  

戻り値の型はRECXSupportedStatusであり、以下の3種類に分けられます。

|RECXSupportedStatus|内容|
|---|---|
|RECXSupportedStatusNotSupported|OPENREC SDKが動作しない環境となりますので、OPENREC SDKの機能を無効にしてください。|
|RECXSupportedStatusSupported|OPENREC SDKが動作することが弊社で確認済みの環境となります。|
|RECXSupportedStatusUnknown|OPENREC SDKが動作するかの検証が弊社で未確認の端末・OSとなります。OPENREC SDKの機能の動作を保証しない旨のアラートメッセージを画面に表示頂くか、OPENREC SDKの機能を無効にしてください。|
