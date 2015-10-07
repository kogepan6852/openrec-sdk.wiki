# Cocos2d-x Android クイックスタートガイド

- [開発者用アカウントの作成](#1)
- [SDKのダウンロード](#2)
- [SDKのインストール](#3)
- [cocos2d-xのプロジェクトの変更](#4)
- [ゲームアプリのプロジェクトの変更](#5)
- [初期化処理の実装](#6)
- [録画処理の実装](#7)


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


`File -> New -> Project-Android Project from Existing Code`より`openrec-android-sdk-release`を選択します。

<img src="https://raw.githubusercontent.com/openrec/openrec-android-sdk/master/images/cocos2dx/004.png" width="600">

インポート後は以下になります。
`earthwarr-openrec`はゲームアプリのプロジェクト、`libcocos2dx34`はcocos2d-xのプロジェクトになります。

<img src="https://raw.githubusercontent.com/openrec/openrec-android-sdk/master/images/cocos2dx/005.png" width="600">

<a name="4"></a>

## cocos2d-xのプロジェクトの変更

OPENRECをcocos2d-xに組み込むための変更内容を説明します。

### ライブラリプロジェクトを追加

cocos2d-xのプロジェクトの`Project -> Properties -> Android -> Add`で表示される画面から、`OPENREC-UI-Library`プロジェクトを選択し、OKボタンを押してください。

<img src="https://raw.githubusercontent.com/openrec/openrec-android-sdk/master/images/cocos2dx/002.png" width="600">


次に、javaのソースコードを変更します。

変更するファイルは cocos2d-xのプロジェクトの`src/org.cocos2dx.lib`以下に格納されています。

`Cocos2dxRenderer.java`、`Cocos2dxMusic.java`、`Cocos2dxSound.java`の３つのファイルの一部を修正します。  
修正内容は以下の通りです。

* Cocos2dxRenderer.javaの変更

`onDrawFrame()`メソッドの最初に`Openrec.startDraw();`を追加します。

`onDrawFrame()`メソッドの最後に`Openrec.stopDraw();`を追加します。

```Java
    public void onDrawFrame(final GL10 gl) {
    	Openrec.startDraw(); //OPENREC追加
        /*
         * No need to use algorithm in default(60 FPS) situation,
         * since onDrawFrame() was called by system 60 times per second by default.
         */
        if (sAnimationInterval <= 1.0 / 60 * Cocos2dxRenderer.NANOSECONDSPERSECOND) {
            Cocos2dxRenderer.nativeRender();
        } else {
            final long now = System.nanoTime();
            final long interval = now - this.mLastTickInNanoSeconds;

            if (interval < Cocos2dxRenderer.sAnimationInterval) {
                try {
                    Thread.sleep((Cocos2dxRenderer.sAnimationInterval - interval) / Cocos2dxRenderer.NANOSECONDSPERMICROSECOND);
                } catch (final Exception e) {
                }
            }
            /*
             * Render time MUST be counted in, or the FPS will slower than appointed.
            */
            this.mLastTickInNanoSeconds = System.nanoTime();
            Cocos2dxRenderer.nativeRender();
        }
        Openrec.stopDraw(); //OPENREC追加
    }
```

* Cocos2dxMusic.javaの変更

MediaPlayerをOPENRECのものに差し替えます。

```Java
//import android.media.MediaPlayer;
import jp.co.cyberz.openrec.MediaPlayer; //OPENREC差し替え
```

* Cocos2dxSound.javaの変更

SoundPoolをOPENRECのものに差し替えます。

```Java
//import android.media.SoundPool;
import jp.co.cyberz.openrec.SoundPool; //OPENREC差し替え
```

<a name="5"></a>

## ゲームアプリのプロジェクトの変更

OPENRECをゲームアプリのプロジェクトに組み込むための変更内容を説明します。

### ライブラリプロジェクトを追加

ゲームアプリプロジェクトの`Project -> Properties -> Android -> Add`で表示される画面から、`OPENREC-UI-Library`プロジェクトを選択し、OKボタンを押してください。

<img src="https://raw.githubusercontent.com/openrec/openrec-android-sdk/master/images/cocos2dx/006.png" width="600">

### 必要なリソースファイルをコピー

OPENRECのSDKの動作には以下のhtmlファイルが必要です。  
ゲームアプリのプロジェクトのassetsに以下のhtmlファイルをコピーしてください。

- コピーするリソースファイル
    - openrec_404.html

### 必要なjarファイルをコピー

OPENRECのSDKの動作には以下のjarファイルが必要です。

ゲームアプリのプロジェクトのlibsに以下のjarファイルをコピーしてください。

- コピーするライブラリ
    - android-support-v4.jar (revision 21.0.3)
    - apache-mime4j-core-0.7.2.jar
    - aspectjrt-1.8.2.jar
    - aws-android-sdk-2.1.10.jar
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
    - play-services-base.jar


### AndroidManifest.xmlの変更

Activity、uses-permission、uses-feature、meta-data、service項目を追加してください。  

また、ゲームアプリのActivityに、`『android:hardwareAccelerated="true"』`のフラグ設定を行ってください。

追加の内容は以下となります。

```xml
        <!-- meta-data -->
        <meta-data
        android:name="com.google.android.gms.version"
        android:value="@integer/google_play_services_version" />

        <!-- activity -->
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
            android:screenOrientation="portrait"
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

    <!-- uses-permission -->
    <uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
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

**version 2.8以降**

version 2.8以降のSDKをお使いの場合は追加で以下の設定を追加してください。

```xml
    <service
        android:name="jp.co.cyberz.openrec.service.RetryUploadService"
        android:exported="false" >
    </service>
    <service
        android:name="jp.co.cyberz.openrec.service.RetryUploadServieProc"
        android:exported="false" >
    </service>

    <receiver android:name="jp.co.cyberz.openrec.network.NetworkStateChangeReceiver" >
        <intent-filter>
            <action android:name="android.net.conn.CONNECTIVITY_CHANGE" />
        </intent-filter>
    </receiver>
```

**version 2.10以降**

version 2.10以降のSDKをお使いの場合は以下の2Activityのみ、設定を変更してください。

```xml
        <activity
            android:name="jp.co.cyberz.openrec.ui.SnsAuthActivity"
            android:configChanges="orientation|keyboardHidden|screenSize"
            android:theme="@style/FullscreenActionBarTheme" >
        </activity>
        <activity
            android:name="jp.co.cyberz.openrec.ui.ChangeProfileIconActivity"
            android:configChanges="orientation|keyboardHidden|screenSize"
            android:theme="@style/TranslucentTheme" >
        </activity>
```

<a name="6"></a>

## 初期化処理の実装

`AppActivity.java`を変更します。

* implements OnClickListener を追加します。

```Java
public class AppActivity extends Cocos2dxActivity implements OnClickListener {
```

* importの追加

```Java
import jp.co.cyberz.openrec.Openrec;
```

* onCreate()の追加

`Openrec.initKey`のパラメータには[開発者用アカウントの作成](#1)で取得したSDK Keyを設定してください。


```Java
    protected void onCreate(Bundle savedInstanceState){
		super.onCreate(savedInstanceState);

		Log.v("AppActivity", "onCreate");

		//Openrecの初期化
		Openrec.initActivity(this);
		Openrec.initKey("取得したSDK Key");	//取得したSDK Keyを設定します

```

**[注意]** SDK Keyには**公開用**と**非公開用**の2種類があります。動作テスト時には非公開用のSDK Keyを使用してください。市場にリリースする際には公開用のSDK Keyを使用してください。非公開用のSDK Keyを使用してOPENRECサーバーにアップロードされた動画は、公開用のSDK Keyを使用したアプリ上に表示されることはありません。

<a name="7"></a>

## 録画処理の実装

以下のコードを実装することで、ゲームの録画と動画のアップロードの動作確認を簡単に行うことができます。以下のコードはアプリ起動後に10秒間ゲーム画面の録画を行い、録画終了後に動画のプレビューとアップロードを行うことができるOPENREC UIを表示します。

録画開始処理

```Java
	// 録画の開始
	Openrec.startRecording(true, false, Openrec.LEFT_TOP, true, Openrec.RIGHT_TOP);
	//10秒後に終了処理(postDelayed)
	new Handler().postDelayed( delayFunc, 1000*10);
```

録画終了処理

```Java
	// 録画開始して10秒経過後に、録画を停止し、OPENREC UIを表示する。
	private final Runnable delayFunc= new Runnable() {
	    @Override
	    public void run() {
	        Log.v(TAG,"delayFunc run");
    		Openrec.stopRecording();
    		Openrec.showVideoView();
	    }
	};
```

実機で動作させると、アプリ起動後に自動的に録画が開始します。

<img src="https://github.com/openrec/openrec-sdk/wiki/images/android/ss003.png" width="300">

10秒後に録画が終了し、自動的にOPENREC UIが表示されます。この画面からユーザーは動画をアップロードすることができます。

<img src="https://github.com/openrec/openrec-sdk/wiki/images/android/ss004.png" width="300">

<br/>

以上がOPENREC SDKの動作確認を行う簡単な方法となります。[録画処理の実装](#7)のコードはOPENREC SDKの動作確認を簡単に行うためのものとなりますので、実際にはゲームに合わせて実装を行っていく必要があります。OPENREC SDKを最大限活用するため、以下のリンクをご覧ください。  

* [機能と設定](Cocos2dx-Android-Settings): OPENREC SDKに用意された各機能の説明と実装方法について解説しています。

* [組み込みデザインガイド](Integration-Design-Guideline): ゲーム内でユーザーに録画を行いシェアをしてもらうためのベストプラクティスについて解説しています。

* [Cocos2d-x Android サンプルプロジェクト](Cocos2dx-Android-SampleProject):OPENREC SDKを既に組み込んであるCocos2d-xのサンプルゲームのプロジェクトをダウンロードできます。ゲームにOPENREC SDKを組み込む際にご参考ください。
