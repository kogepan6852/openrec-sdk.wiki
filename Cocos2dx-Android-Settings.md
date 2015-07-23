#Cocos2d-x Android 機能と設定

- [動画の録画とアップロードの基本](#1)
  - [動画の録画](#1.1)
  - [動画のプレビューとシェア](#1.2)
  - [コミュニティUI](#1.3)
- [メタデータの設定](#2)
  - [動画タイトルの設定](#2.1)
  - [ニックネームの設定](#2.2)
  - [メタタグの設定](#2.3)
- [コールバック](#3)
- [シェア先の設定](#4)
  - [Youtube](#4.1)
  - [ニコニコ動画](#4.2)
- [サポートチェック](#5)

このドキュメントでは、OPENREC SDKの導入に必要な作業について説明しています。  

**[注意]** ニコニコ動画シェアのために必要な「ニコニコOAuthシステムのクライアントID」の発行手続きは**1週間**ほど要しますので、お早めにご申請ください。申請方法につきましては、[ニコニコ動画](#4.2)をご参照ください。

<a name="1"></a>

##動画の録画とアップロードの基本	

以下のメソッドで録画処理の開始と終了を制御することができます。  

```Java
void startRecording(boolean needRecordAudio, boolean needFaceCamera, int cameraViewPosition, boolean needRecordStatus, int statusViewPosition);
void stopRecording();
```

以下のメソッドで、直近に録画した動画をプレビューしシェアするためのUIを表示します。「動画を投稿する」ボタンを押すと動画のアップロードが開始します。

```Java
void showVideoView();
```

<img src="https://github.com/openrec/openrec-sdk/wiki/images/android/ss004.png" width="300">

以上が動画を録画してシェアするために最低限必要なメソッドになります。次項でそれぞれのメソッドの使い方について説明していきます。  

###動画の録画

ゲームプレイの録画は

```Java
void startRecording(boolean needRecordAudio,　boolean needFaceCamera, int cameraViewPosition, boolean needRecordStatus, int statusViewPosition);
```
によって開始します。  

|メソッド|内容|パラメータ|戻り値|
|---|---|---|---|
|startRecording(boolean needRecordAudio,　boolean needFaceCamera, int cameraViewPosition, boolean needRecordStatus, int statusViewPosition)|ゲームの録画処理を開始する。|1. **needRecordAudio** - `true`: ゲーム画面とゲーム音声を録画する。 `false`: ゲーム画面は録画するが、ゲーム音声は録画しない。<br/>2. **needFaceCamera** - `true`: ゲームプレイ中に自画撮り録画を行う。 `false`: 自画撮り録画を行わない。<br/>3. **cameraViewPosition** - プレイ中の自画撮り録画を行う場合の自画撮りワイプの初期表示位置を設定する。<br/>4. **needRecordStatus** - `YES`: 録画中を示すアイコンをゲーム画面に表示する。<br/>5. **statusViewPosition** - 録画中を示すアイコンの表示位置を設定する。|なし|

OPENREC SDKではゲームプレイ中、ユーザーが端末のフロントカメラを利用して自分自身の姿を録画することができます。このドキュメントではこの機能のことを自画撮り機能と呼んでいます。  

<img src="https://github.com/openrec/openrec-sdk/wiki/images/android/ss005.png" width="300">

`startRecording`メソッドの2番目と3番目の引数がこの自画撮り機能を制御するものとなります。  
2番目の引数を```true```にすることで自画撮り機能を有効にします。  
3番目の引数は自画撮り中のユーザー自身の姿を表示しているオブジェクト（以後、ワイプと称します）をゲーム画面上のどこに表示するかを設定します。以下の8種類の位置を設定できます。また、自画撮り録画中、ユーザーはワイプをドラッグして位置を調整することができます。

cameraViewPositionとstatusViewPositionの値|表示位置|
---------------------|-------------|
0|左上|
1|右上|
2|左下|
3|右下|
4|中央上|
5|中央下|
6|左中央|
7|右中央|  

`startRecording`メソッドの4番目と5番目の引数は、ゲームプレイを録画中であることをユーザーに知らせるため
の赤く点滅するアイコンを制御するものとなります。4番目の引数を```true```にすることでこのアイコンを表示します。5番目の引数はこのアイコンをゲーム画面上のどこに表示するかを設定します。設定できる値は上記```statusViewPosition```となります。  
  
録画の停止は```stopRecording()```メソッドにより行います。

|メソッド|内容|パラメータ|戻り値|
|---|---|---|---|
|stopRecording()|ゲームの録画処理を停止する。|なし|なし|

<a name="1.2"></a>

###動画のプレビューとシェア

`showVideoView()`メソッドにより、直近に録画した動画をプレビューしシェアするためのUIを表示します。  

<img src="https://github.com/openrec/openrec-sdk/wiki/images/android/ss004.png" width="300">

動画をシェアする前にこの画面で動画のタイトルやコメントをユーザーが編集することができます。  
Facebook、Twitter、Youtube、ニコニコ動画ボタンを押すと、それぞれの認証画面が表示されます。
画面右下の「動画を投稿する」ボタンを押すことで動画がOPENRECサーバーにアップロードされます。FacebookとTwitterの場合は、アップロード完了後にシェアされます。Youtubeとニコニコ動画の場合は、OPENRECサーバーへのアップロード完了後に逐次アップロードが開始されます。

以下の画面では、録画した動画をシェアする前にユーザーがプレビューすることができます。上記の画面のサムネイル部分をタップすることでこの画面に遷移することができます。この画面では動画のトリムや、自画撮り録画を撮り直すことが可能です。

<img src="https://github.com/openrec/openrec-sdk/wiki/images/android/ss006.png" width="300">

`showVideoView()`メソッドと[後述](#1.3)の```showHomePage()```メソッドを実行する際、録画中ではないことを確認してからこれらのメソッドを実行するようにしてください。録画中ではないことの確認は、```isRecording()```メソッドの戻り値が```false```であるかを確認することで行うことができます。  
なお、OPENRECのUIの中で動画を再生する事があるため、OPENRECのUIを表示する際には、ゲーム側のサウンドを停止するように実装頂くことを推奨しています。ゲーム側のサウンドを停止・再開するために、[後述](#3)のコールバックの```recxShown```と```recxHidden```をご活用ください。

|メソッド|内容|パラメータ|戻り値|
|---|---|---|---|
|isRecording()|OPENRECが録画中かどうか確認する。|なし|**bool** - `true`: 現在録画中である。 `false`: 録画処理中ではない。|
|showFaceCameraSetting()|ゲームプレイ中に自画撮りワイプ付き録画を行うかどうかを選択できるダイアログを表示する。|なし|なし|
|showVideoView()|直近に録画したゲーム動画のプレビューおよび編集を行い、動画のシェアを行うためのUIをモーダル表示する。|なし|なし|

以下はFacebook、Twitter、Youtube、ニコニコ動画にシェアした時の例となります。  
下記スクリーンショット中の「動画コメント」には、ユーザーが動画をシェアする際に入力したコメントが設定されます。「動画タイトル」には、[後述](#2.1)の```setMetaInfo(string)```で設定した動画タイトルが設定されます。「ゲームタイトル」には、[OPENREC Developerサイト](http://openrec.jp/developer/top)で登録したゲームタイトル名が設定されます。

* Facebook

<img src="https://github.com/openrec/openrec-sdk/wiki/images/man010.png" width="600">

* Twitter

<img src="https://github.com/openrec/openrec-sdk/wiki/images/man011.png" width="600">

* Youtube

<img src="https://github.com/openrec/openrec-sdk/wiki/images/man012.png" width="600">

* ニコニコ動画

<img src="https://github.com/openrec/openrec-sdk/wiki/images/man013.png" width="600">

<a name="1.3"></a>

###コミュニティUI

上述の「動画を投稿する」ボタンを押すと表示されるポップアップ内の「動画を見る」ボタンを押すか、```showHomePage()```メソッドを実行すると、コミュニティUI画面に遷移します。コミュニティUIでは、ユーザーがこれまでに投稿した動画を管理できたり、他のユーザーがシェアした動画を閲覧したりすることができます。

|メソッド|内容|パラメータ|戻り値|
|---|---|---|---|
|showHomePage()|他のユーザーがシェアしたプレイ動画を閲覧することができるUIをモーダル表示する。|なし|なし|

* コミュニティUI マイページ

<img src="https://github.com/openrec/openrec-sdk/wiki/images/android/ss007.png" width="300">

* コミュニティUI プレイ動画

<img src="https://github.com/openrec/openrec-sdk/wiki/images/android/ss008.png" width="300">


<a name="2"></a>

##メタデータの設定

OPENREC SDKでは録画した動画に様々なメタデータを付与することができます。

<a name="2.1"></a>

###動画タイトルの設定

録画した動画にタイトルを設定します。このメソッドは```showVideoView()```メソッドを実行するまでに設定してください。動画タイトルには、録画時のステージ名や難易度、スコアなどの情報を付与することを推奨しています。なお、この動画タイトルは動画のシェア前にユーザーが編集することが可能です。

|メソッド|内容|パラメータ|戻り値|
|---|---|---|---|
|setMetaInfo(String metaInfo)|動画投稿画面のタイトル部分にデフォルト文言として表示されます。|**metaInfo** - 動画タイトル文字列|なし|

<a name="2.2"></a>

###ニックネームの設定

OPENREC SDK内のコミュニティで使用するニックネームを設定します。設定したニックネームはシェアした動画の投稿者に表示されたり、動画にコメントした時などに表示されます。このメソッドに設定する文字列は、ゲーム内で表示しているプレイヤーのニックネームを推奨しています。なお、OPENRECサーバーへのニックネームの更新APIのリクエストは、```showVideoView()```メソッドまたは```showHomePage()```メソッドの実行時に送信されますので、これらのメソッドの実行前に以下のメソッドでニックネームを設定してください。

|メソッド|内容|パラメータ|戻り値|
|---|---|---|---|
|void setNickname(String nickname)|ユーザー投稿のニックネームを設定します。|**nickname** - ニックネーム文字列|なし|

<a name="2.3"></a>

###メタタグの設定

OPENRECのコミュニティUIの動画一覧には、動画を検索する機能があります。ユーザーが入力した検索キーワードが、以下のメソッドによって設定されたタグ情報に一致する動画を検索し、画面に表示します。

|メソッド|内容|パラメータ|戻り値|
|---|---|---|---|
|setMetaTags(String metaTags)|動画のタグ情報を設定します。動画検索の際にキーワード情報として利用されます。半角スペース区切りで何個でも設定可能です。|**metaTags** - タグ情報文字列|なし|

<a name="3"></a>

##コールバック

OPENREC SDKでは以下のリスナー(RecxListener)によるコールバックを提供しています。

|コールバックされるメソッド|内容|
|---|---|
|recxShown|```showVideoView()```メソッドまたは```showHomePage()```メソッドによりOPENREC UIを開いた時に通知されます。|
|recxHidden|OPENREC UIを閉じた時に通知されます。|
|recxFaceCameraSettingShown|カメラ設定UIを開いた時に通知されます。|
|recxFaceCameraSettingHidden|カメラ設定UIを閉じた時に通知されます。|

イベントの活用方法の一つとして、OPENRECのUIを開いた際にゲームのサウンドを停止する処理を```recxShown```イベント内で行い、OPENRECのUIを閉じた時にゲームのサウンドを再開する処理を```recxHidden```イベント内で行うとよいでしょう。以下が実装例となります。   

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
}
```


<a name="4"></a>

##シェア先の設定	

OPENREC SDKでは、録画した動画のシェアをOPENRECのサービスだけでなく、各種SNSに対しても行うことが可能です。Facebook、Twitter、Youtube、ニコニコ動画へのシェアに対応しています。一部のSNSについてはシェアの機能を有効にするために、以下に記す設定が必要となります。

<a name="4.1"></a>

###Youtube

Androidアプリで録画した動画をYoutubeにシェアする場合、以下の設定が必要となります。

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

<a name="4.2"></a>

###ニコニコ動画

ニコニコ動画にシェアするためには「ニコニコOAuthシステムのクライアントID」が必要となります。株式会社ドワンゴ様がご提供している[ニコニコスマホSDKのご案内ページ](http://info.nicovideo.jp/sdk/)の「3.ニコニコOAuthシステム クライアントIDの作成」より発行手続きをお願い致します。その際、登録フォーム中の「利用するSDKサービス」に「他社SDK」を、「利用SDK」に「OPENREC SDK」をご選択ください。発行されたクライアントIDとクライアントシークレットを```setNiconicoInfo(string, string, string)```メソッドに設定してください。  

|メソッド|内容|パラメータ|戻り値|
|---|---|---|---|
|void setNiconicoInfo(String clientId, String clientSecret, String redirectUrl)|ニコニコ動画投稿のための情報を設定します。|1. **clientId** - ニコニコのクライアントIDを設定します。<br/>2. **clientSecret** - ニコニコのクライアントシークレットを設定します。<br/>3. **redirectUrl** - ニコニコのコールバックURLを https&#58;//www.openrec.tv/api/share/nv/callback に設定してください。|なし|

**[注意]**「ニコニコOAuthシステムのクライアントID」の発行手続きは**1週間**ほど要しますので、お早めにご申請ください。

<a name="5"></a>

##サポートチェック	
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