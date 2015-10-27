# Native Android クイックスタートガイド

- [開発者用アカウントの作成](#1)
- [SDKのダウンロード](#2)
- [SDKのインストール](#3)
- [OpenGLアプリのプロジェクトの変更](#4)
- [初期化処理の実装](#5)
- [録画処理の実装](#6)

----

このクイックスタートガイドに従えば、OPENRECを簡単にゲームに組み込み、ゲームを録画し、動画をアップロードすることができます。

<a name="1"></a>

## 開発者用アカウントの作成

もし、デベロッパー登録を行っていないのであれば、OPENRECデベロッパーサイトでデベロッパー登録を行ってください

* [OPENRECデベロッパーサイト](http://openrec.jp/developer/top)でデベロッパー登録を行ってください。
* OPENRECデベロッパーサイトにログインし、左メニューの「アプリの登録と編集」から新規アプリを登録し、SDK Keyを取得してください。

<a name="2"></a>

## SDKのダウンロード

OPENRECデベロッパーサイトにログイン後、左メニューの「対応SDK」に遷移後、「SDKのお申込み」フォームでご希望のSDKをご選択頂き、送信をお願いします。フォームにご
入力頂いたE-mailアドレス宛に、SDKのダウンロードURLをご連絡させて頂きます。


<a name="3"></a>

## SDKのインストール

### Eclipseにプロジェクトを追加

ダウンロードしたZipファイルを解凍すると、以下の3つのファイル・フォルダーがあります。

* dependent_library　コピーするjarファイル

* openrec-android-sdk-release　ライブラリープロジェクト

* openrec_404.html　404ページ表示用html

`File -> New -> Project... -> Android Project from Existing Code`より`openrec-android-sdk-release`を選択します。

<img src="https://github.com/openrec/openrec-sdk/wiki/images/android/pc002.png" width="600">


### 組み込むアプリ準備

組み込むアプリは`GLSurfaceView`を継承したものとします。  
(例)

```Java
class BasicGLSurfaceView extends GLSurfaceView
```

GLSurfaceView.Rendererをインプリメントしたクラスのソースを変更します。  
(例)

```Java
class GLES20TriangleRenderer implements GLSurfaceView.Renderer
```

以降組み込むアプリをOpenGLアプリと呼ぶ事にします。

<a name="4"></a>

## OpenGLアプリのプロジェクトの変更

OPENRECをOpenGLアプリのプロジェクトに組み込むための変更内容を説明します。

### ライブラリプロジェクトを追加

OpenGLアプリの`Project -> Properties -> Android -> Add`で表示される画面から、`OPENREC-UI-Library`プロジェクトを選択し、OKボタンを押してください。

<img src="https://raw.githubusercontent.com/openrec/openrec-android-sdk/master/images/cocos2dx/002.png" width="600">

### 必要なリソースファイルをコピー

OPENRECのSDKの動作には以下のhtmlファイルが必要です。  
ゲームアプリのプロジェクトのassetsに以下のhtmlファイルをコピーしてください。

- コピーするリソースファイル
    - openrec_404.html

### 必要なjarファイルをコピー

OPENRECのSDKの動作には以下のjarファイルが必要です。

OpenGLアプリのプロジェクトのlibsに以下のjarファイルをコピーしてください。

- コピーするライブラリ
    - android-support-v4.jar (revision 21.0.3)
    - apache-mime4j-core-0.7.2.jar
    - aspectjrt-1.8.2.jar
    - aws-android-sdk-core-2.2.5.jar
    - aws-android-sdk-s3-2.2.5.jar
    - google-api-client-1.19.0.jar
    - google-api-client-android-1.19.0.jar
    - google-api-services-youtube-v3-rev125-1.19.0.jar
    - google-http-client-1.19.0.jar
    - google-http-client-android-1.19.0.jar
    - google-http-client-gson-1.19.0.jar
    - google-oauth-client-1.19.0.jar
    - gson-2.3.1.jar
    - httpcore-4.4.jar
    - httpmime-4.3.6.jar
    - isoparser-1.0.5.4.jar
    - library-1.0.9.jar (Volley)

### AndroidManifest.xmlの変更

activity、uses-permission、uses-feature、meta-data、service, receiver項目を追加してください。  

OpenGLアプリのActivityに、`『android:hardwareAccelerated="true"』`のフラグ設定を行ってください。

追加の内容は以下となります。

```xml
        <!-- meta-data -->
        <meta-data
        android:name="com.google.android.gms.version"
        android:value="@integer/google_play_services_version" />

        <!-- Applicationタグ内 -->
        <activity
            android:name="jp.co.cyberz.openrec.ui.OpenrecActivity"
            android:screenOrientation="portrait"
            android:configChanges="orientation|keyboardHidden|screenSize"
            android:theme="@style/FullscreenTheme"
            android:hardwareAccelerated="true" />
        <activity
            android:name="jp.co.cyberz.openrec.ui.SnsAuthActivity"
            android:screenOrientation="portrait"
            android:theme="@style/FullscreenActionBarTheme" >
        </activity>
        <activity
            android:name="jp.co.cyberz.openrec.ui.HomeActivity"
            android:screenOrientation="portrait"
            android:theme="@style/FullscreenTheme" >
        </activity>
        <activity
            android:name="jp.co.cyberz.openrec.ui.PlayDefaultVideoActivity"
            android:screenOrientation="portrait"
            android:configChanges="orientation|keyboardHidden|screenSize"
            android:theme="@style/FullscreenTheme">
        </activity>

        <service
            android:name="jp.co.cyberz.openrec.service.AmazonS3NetworkService"
            android:exported="false" >
        </service>
        <service
            android:name="jp.co.cyberz.openrec.service.YoutubeUploadService"
            android:exported="false" >
        </service>
        <service
            android:name="jp.co.cyberz.openrec.service.RetryUploadService"
            android:exported="false" >
        </service>
        <service
            android:name="jp.co.cyberz.openrec.service.RetryUploadServieProc"
            android:exported="false" >
        </service>

        <activity
            android:name="jp.co.cyberz.openrec.ui.PostVideoActivity"
            android:screenOrientation="portrait"
            android:theme="@style/FullscreenTheme" >
        </activity>
        <activity
            android:name="jp.co.cyberz.openrec.ui.AgreementActivity"
            android:screenOrientation="portrait"
            android:theme="@style/FullscreenTheme" >
        </activity>

        <service
            android:name="jp.co.cyberz.openrec.service.NiconicoUploadService"
            android:exported="true" >
        </service>

        <activity
            android:name="jp.co.cyberz.openrec.ui.widget.AuthWebviewActivity"
            android:label="@string/title_activity_auth_webview"
            android:theme="@style/FullscreenActionBarTheme" >
        </activity>

        <activity
            android:name="jp.co.cyberz.openrec.ui.ChangeProfileIconActivity"
            android:screenOrientation="portrait"
            android:theme="@style/TranslucentTheme" >
        </activity>
        <activity
            android:name="jp.co.cyberz.openrec.ui.TabWebViewActivity"
            android:screenOrientation="portrait"
            android:configChanges="orientation|keyboardHidden|screenSize"
            android:theme="@style/FullscreenTheme" >
        </activity>
        <receiver android:name="jp.co.cyberz.openrec.network.NetworkStateChangeReceiver" >
            <intent-filter>
                <action android:name="android.net.conn.CONNECTIVITY_CHANGE" />
            </intent-filter>
        </receiver>

    <!-- uses-permission -->
    <uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
    <uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE" />
    <uses-permission android:name="android.permission.CAMERA" />
    <uses-permission android:name="android.permission.RECORD_AUDIO" />
    <uses-permission android:name="android.permission.GET_ACCOUNTS" />
    <uses-permission android:name="android.permission.NETWORK" />
    <uses-permission android:name="android.permission.USE_CREDENTIALS" />
    <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />

    <!-- uses-feature -->
    <uses-feature
        android:name="android.hardware.camera"
        android:required="false" />
    <uses-feature
        android:name="android.hardware.camera.front"
        android:required="false" />
```

<a name="5"></a>

## 初期化処理の実装

OpenGLアプリのプロジェクトのActivityをMyActivityクラスとして説明します。

MyActivity.javaを変更します。

```Java
public class MyActivity extends GLSurfaceView  {
```

* importの追加

```Java
import jp.co.cyberz.openrec.Openrec;
```

* onCreate()の追加

SDK Keyには**公開用**と**非公開用**の2種類があります。本マニュアルでは公開用のSDK Keyを**リリースキー**、非公開用のSDK Keyは**デバッグキー**とします。<BR>

Openrec.initKeyのパラメータには[開発者用アカウントの作成](#1)で取得したSDK Keyを設定してください。<BR>
第一引数に**リリースキー**、第二引数に**デバッグキー**を設定してください。

```Java
    protected void onCreate(Bundle savedInstanceState){
		super.onCreate(savedInstanceState);

		Log.v("AppActivity", "onCreate");

		//Openrecの初期化
		Openrec.initActivity(this);
        Openrec.setDebug(true); // 非公開モードで投稿する
		Openrec.setSDKKey("取得したRelease Key", "取得したDebug Key"); //取得したSDK Keyを設定します
```

* 公開、非公開の設定

下記のメソッドを用いることで、SDKの公開、非公開設定を行うことができます。<BR>
設定しない場合はデフォルトで**公開設定**になります。

**非公開設定時**<BR> SetDebugがtrueの場合は非公開設定になっております。
この際、YouTubeとニコニコ動画への投稿は非公開の設定で投稿されます。

```Java
Openrec.setDebug(true);
```

**公開設定時**<BR> SetDebugがfalseの場合は公開設定になっております。
この際、YouTubeとニコニコ動画への投稿は公開の設定で投稿されます。<BR>
※アプリ申請時は公開設定にして申請を行ってください。

```Java
Openrec.setDebug(false);
```

* Openrec.startDraw()の追加とOpenrec.stopDraw()の追加

GLSurfaceView.RendererをインプリメントしたクラスのonDrawFrameメソッドの最初と最後に追加します。

```Java
    public void onDrawFrame(GL10 glUnused) {
        	Openrec.startDraw(); //Openrec追加

        	・・・
        	描画処理
        	・・・

        	Openrec.stopDraw(); //Openrec追加
    }
```

**注意点**<BR>

* アプリをリリースする際は、setDebugを**false**にするか、コード上からsetDebugを**呼び出さない**ようにして公開設定にしてください。
* デバッグキーを使用してOPENRECサーバーにアップロードされた動画は、リリースキーを使用したアプリ上に表示されることはありません。


<a name="6"></a>

## 録画処理の実装

以下のコードを実装することで、ゲームの録画と動画のアップロードの動作確認を簡単に行うことができます。以下のコードはアプリ起動後に10秒間ゲーム画面の録画を行い、録画終了後に動画のプレビューとアップロードを行うことができるOPENREC UIを表示します。

録画開始処理

```Java
    // 自画撮りカメラを使用する
    Openrec.setCameraEnabled(true, Openrec.LEFT_TOP);
    // 録画ステータスを表示する
    Openrec.setRecordStatusEnabled(true, Openrec.RIGHT_TOP);
	// 録画の開始
    Openrec.startCapture();
	//10秒後に終了処理(postDelayed)
	new Handler().postDelayed(delayFunc, 1000 * 10);
```

録画終了処理

```Java
	// 録画開始して10秒経過後に、録画を停止し、OPENREC UIを表示する。
	private final Runnable delayFunc= new Runnable() {
	    @Override
	    public void run() {
	        Log.v(TAG,"delayFunc run");
    		Openrec.stopCapture();
    		Openrec.showVideoView();
	    }
	};
```

実機で動作させると、アプリ起動後に自動的に録画が開始します。

<img src="https://github.com/openrec/openrec-sdk/wiki/images/android/ss001.png" width="300">

10秒後に録画が終了し、自動的にOPENREC UIが表示されます。この画面からユーザーは動画をアップロードすることができます。

<img src="https://github.com/openrec/openrec-sdk/wiki/images/android/ss002.png" width="300">

<br/>

以上がOPENREC SDKの動作確認を行う簡単な方法となります。[録画処理の実装](#6)のコードはOPENREC SDKの動作確認を簡単に行うためのものとなりますので、実際にはゲームに合わせて実装を行っていく必要があります。OPENREC SDKを最大限活用するため、以下のリンクをご覧ください。  

* [機能と設定](Native-Android-Settings): OPENREC SDKに用意された各機能の説明と実装方法について解説しています。

* [組み込みデザインガイド](Integration-Design-Guideline): ゲーム内でユーザーに録画を行いシェアをしてもらうためのベストプラクティスについて解説しています。

* [Native Android サンプルプロジェクト](Native-Android-SampleProject):OPENREC SDKを既に組み込んであるNativeのサンプルゲームのプロジェクトをダウンロードできます。ゲームにOPENREC SDKを組み込む際にご参考ください。
