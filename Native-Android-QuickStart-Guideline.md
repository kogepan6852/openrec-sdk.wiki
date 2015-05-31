# Native Android クイックスタートガイド

** cocos2d-xをコピーして違う部分を修正する **

** サンプルアプリはAndroid 4.3.1 API18で実装する **

- [開発者用アカウントの作成](#1)
- [SDKのダウンロード](#2)
- [SDKのインストール](#3)
- [設定](#4)
- [動画の録画とアップロード](#5)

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

ダウンロードしたZipファイルを解凍すると、以下の２つのフォルダーがあります。

dependent_library  コピーするjarファイル

openrec-android-sdk-release  ライブラリープロジェクト

File->New->Project-Android Project from Existing Code より openrec-android-sdk-releaseを選択します。

openrec-android-sdk-releaseの追加

<img src="https://github.com/openrec/openrec-sdk/wiki/images/android/pc002.png" width="600">



### サンプルアプリ準備

以下のフォルダーにあるBasicGLSurfaceViewをEclipseに入れて実行します。
以降BasicGLSurfaceViewをOpenGLアプリと呼ぶ事にします。

android-sdk-macosx/samples/android-18/legacy/BasicGLSurfaceView

android-sdk-macosxやandroid-18はインストール状況によって変わる可能性があります。

File->New->Project-Android Project from Existing Code より BasicGLSurfaceViewを選択します


BasicGLSurfaceViewの追加

<img src="https://github.com/openrec/openrec-sdk/wiki/images/android/pc004.png" width="600">

インポート後は以下になります。
earthwarr-openrecはゲームアプリのプロジェクト、libcocos2dx34はcocos2d-xのプロジェクトになります。

<img src="https://github.com/openrec/openrec-sdk/wiki/images/android/pc003.png" width="600">


## OpenGLアプリのプロジェクトの変更

OPENRECをOpenGLアプリのプロジェクトに組み込むための変更内容を説明します。


<a name="5.1"></a>

### ライブラリプロジェクトを追加

OpenGLアプリのProject->Properties->Android->Addで表示される画面から、OPENREC-UI-Libraryプロジェクトを選定し、OKボタンを押してください。


<img src="https://raw.githubusercontent.com/openrec/openrec-android-sdk/master/images/cocos2dx/002.png" width="600">


<a name="5.2"></a>

### 必要なjarファイルをコピー

OPENRECのSDKの動作には以下のjarファイルが必要です。

OpenGLアプリのプロジェクトのlibsに以下のjarファイルをコピーしてください。

- コピーするライブラリ
    - android-support-v4.jar
    - apache-mime4j-core-0.7.2.jar
    - aspectjrt-1.8.2.jar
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
    - isoparser-1.0.4.2.jar
    - library-1.0.9.jar


<a name="5.3"></a>

### AndroidManifest.xmlの変更

Activity、uses-permission、uses-feature、meta-data、service項目を追加してください。  

OpenGLアプリのプロジェクトのActivityに、『android:hardwareAccelerated="true"』のフラグ設定を行ってください。

追加の内容は以下となります。

```xml
    <uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE" />
    <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
    <uses-permission android:name="android.permission.CAMERA" />
    <uses-permission android:name="android.permission.RECORD_AUDIO" />
    <uses-permission android:name="android.permission.GET_ACCOUNTS" />
    <uses-permission android:name="android.permission.NETWORK" />
    <uses-permission android:name="android.permission.USE_CREDENTIALS" />
    <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
    <uses-permission android:name="android.permission.WAKE_LOCK" />
    <uses-feature
        android:name="android.hardware.camera"
        android:required="false" />
    <uses-feature
        android:name="android.hardware.camera.front"
        android:required="false" />
<application>
    <meta-data 
        android:name="com.google.android.gms.version"
        android:value="@integer/google_play_services_version" />
    <activity
        android:name="jp.co.cyberz.openrec.ui.EditVideoActivity"
        android:configChanges="orientation|keyboardHidden|screenSize"
        android:hardwareAccelerated="true"
        android:screenOrientation="portrait"
        android:theme="@style/FullscreenTheme" />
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
        android:name="jp.co.cyberz.openrec.ui.PlayVideoActivity"
        android:configChanges="orientation|keyboardHidden|screenSize"
        android:screenOrientation="portrait"
        android:theme="@style/OpenrecTheme" >
    </activity>
    <activity
        android:name="jp.co.cyberz.openrec.ui.PlayDefaultVideoActivity"
        android:configChanges="orientation|keyboardHidden|screenSize"
        android:screenOrientation="portrait"
        android:theme="@style/OpenrecTheme" >
    </activity>

    <service
        android:name="jp.co.cyberz.openrec.service.AmazonS3NetworkService"
        android:exported="false" >
    </service>
    <service
        android:name="jp.co.cyberz.openrec.service.YoutubeUploadService"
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
        android:exported="false" >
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
```

<a name="6"></a>

### 初期化処理の実装

AppActivity.javaを変更します。

* implements OnClickListener を追加します。

```Java
public class AppActivity extends Cocos2dxActivity implements OnClickListener {
```

* importの追加

```Java
import jp.co.cyberz.openrec.Openrec;
```

* onCreate()の追加

Openrec.initKeyのパラメータには[開発者用アカウントの作成](#1)で取得したSDK Keyを設定してください。


```Java
    protected void onCreate(Bundle savedInstanceState){
		super.onCreate(savedInstanceState);	
		
		Log.v("AppActivity", "onCreate");
		
		//Openrecの初期化
		Openrec.initActivity(this);
		Openrec.initKey("取得したSDK Key");	//取得したSDK Keyを設定します
		
```
*Openrec.startDraw()の追加

*Openrec.stopDraw()の追加

GLES20TriangleRenderer.javaのonDrawFrameの最初と最後に追加します。

```Java
    public void onDrawFrame(GL10 glUnused) {
        	Openrec.startDraw(); //Openrec追加
        	
        	・・・
        	描画処理
        	・・・
        	
        	Openrec.stopDraw(); //Openrec追加
    }
```

**[注意]** SDK Keyには**公開用**と**非公開用**の2種類があります。動作テスト時には非公開用のSDK Keyを使用してください。市場にリリースする際には公開用のSDK Keyを使用してください。非公開用のSDK Keyを使用してOPENRECサーバーにアップロードされた動画は、公開用のSDK Keyを使用したアプリ上に表示されることはありません。


<a name="5.5"></a>

### 録画処理の実装

** 作成途中です　AndroidのJavaで同等の機能を実装する予定 **

以下のコードを実装することで、ゲームの録画と動画のアップロードの動作確認を簡単に行うことができます。以下のコードはアプリ起動後に10秒間ゲーム画面の録画を行い、録画終了後に動画のプレビューとアップロードを行うことができるOPENREC UIを表示します。

```Objective-C

// 録画の開始
[OpenrecRecorder startCapturing:YES withRecordFaceCamera:YES viewPos:RECXViewPositionLeftTop withRecordStatus:YES statusViewPos:RECXViewPositionRightTop];

// 録画開始して10秒経過後に、録画を停止し、OPENREC UIを表示する。
dispatch_time_t stopTime = dispatch_time(DISPATCH_TIME_NOW, 10 * NSEC_PER_SEC);
dispatch_after(stopTime, dispatch_get_main_queue(), ^(void) {
    [OpenrecRecorder endCapturing];
    [OpenrecRecorder showVideoView];
});
```

** 作成途中です　Androidスクリーンショットに差し替え予定 **

実機で動作させると、アプリ起動後に自動的に録画が開始します。

<img src="https://github.com/openrec/openrec-sdk/wiki/images/android/ss001.png" width="300">

10秒後に録画が終了し、自動的にOPENREC UIが表示されます。この画面からユーザーは動画をアップロードすることができます。

<img src="https://github.com/openrec/openrec-sdk/wiki/images/android/ss002.png" width="300">

<br/>

以上がOPENREC SDKの動作確認を行う簡単な方法となります。[動画の録画とアップロード](#5)のコードはOPENREC SDKの動作確認を簡単に行うためのものとなりますので、実際にはゲームに合わせて実装を行っていく必要があります。OPENREC SDKを最大限活用するため、以下のリンクをご覧ください。  

* [機能と設定](Cocos2dx-iOS-Settings): OPENREC SDKに用意された各機能の説明と実装方法について解説しています。

* [組み込みデザインガイド](): ゲーム内でユーザーに録画を行いシェアをしてもらうためのベストプラクティスについて解説しています。

* [UIカスタマイズガイド](): OPENREC SDKに用意された各種UI画面を、ゲームの雰囲気に合わせてカスタマイズすることが可能です。そのための方法について解説しています。

* [OPENRECコミュニティガイド]():

