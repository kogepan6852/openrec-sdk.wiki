# Native Android 快速開始指南

- [開發者帳號的生成](#1)
- [下載SDK](#2)
- [安裝SDK](#3)
- [OpenGL APP的工程變更](#4)
- [初期化處理](#5)
- [安裝動畫錄製](#6)

----

按照此快速開始指南，可以簡單地將OPENREC組裝進遊戲中，對遊戲進行錄像，並上傳所錄製的動畫。

<a name="1"></a>

## 開發者帳號的生成

如果尚未登錄為developer，請先行在OPENREC developer site完成developer的登錄。

* 請於[OPENREC developer site](http://openrec.jp/developer/top)完成developer的登錄。
* 在log in進入OPENREC developer site之後，從左側菜單menu裡的「APP的登錄與編輯」中完成新APP的登錄，以獲取SDK Key。

<a name="2"></a>

## 下載SDK

log in進入OPENREC developer site，跳轉至左側menu的「SDK對應」之後，從「SDK的申請」的表格中選取所需的SDK，並發送。敝公司會將SDK的下載地址，發送至您在表格中所填的E-mail地址。


<a name="3"></a>

## 安裝SDK

### 向Eclipse追加工程

解壓下載好的Zip文件，在解壓後文件夾中，有以下兩個file

* dependent_library　copy的jar file

* openrec-android-sdk-release　library工程

從`File -> New -> Project... -> Android Project from Existing Code`中選擇`openrec-android-sdk-release`。

<img src="https://github.com/openrec/openrec-sdk/wiki/images/android/pc002.png" width="600">


### 「組裝APP」的準備

「組裝APP」是繼承了`GLSurfaceView`的東西。  
(例)

```Java
class BasicGLSurfaceView extends GLSurfaceView
```

變更implement了GLSurfaceView.Renderer的class的source。  
(例)

```Java
class GLES20TriangleRenderer implements GLSurfaceView.Renderer
```

下文中將此「組裝APP」稱作OpenGL APP。

<a name="4"></a>

## OpenGL APP的工程變更

對在OPENREC裡加入OpenGL APP的工程所需的變更內容進行說明。

### 追加library工程

從OpenGL APP`Project -> Properties -> Android -> Add`表示的畫面中，選擇`OPENREC-UI-Library`工程，按OK按鈕。

<img src="https://raw.githubusercontent.com/openrec/openrec-android-sdk/master/images/cocos2dx/002.png" width="600">

### copy必要的jar file

運作OPENREC SDK需要以下的jar file。

在OpenGL APP工程的libs下copy以下jar file。

- copy的library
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

### AndroidManifest.xml的變更

請追加Activity、uses-permission、uses-feature、meta-data、service。  

在OpenGL APP工程的Activity裡，設定`『android:hardwareAccelerated="true"』`的flag。

追加內容如下。

```xml

        <!-- meta-data -->
        <meta-data 
        android:name="com.google.android.gms.version"
        android:value="@integer/google_play_services_version" />

        <!-- activity -->
        <activity
            android:name="jp.co.cyberz.openrec.ui.OpenrecActivity"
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

<a name="5"></a>

## 初期化處理

將OpenGL APP的工程的Activity作為MyActivity class來加以說明。

變更MyActivity.java。

```Java
public class MyActivity extends GLSurfaceView  {
```

* 追加import

```Java
import jp.co.cyberz.openrec.Openrec;
```

* 追加onCreate()

在`Openrec.initKey`的paramata裡設定在[開發者帳號的生成](#1)で中獲取的SDK Key。


```Java
    protected void onCreate(Bundle savedInstanceState){
		super.onCreate(savedInstanceState);	
		
		Log.v("AppActivity", "onCreate");
		
		//Openrec的初始化
		Openrec.initActivity(this);
		Openrec.initKey("獲取的SDK Key");	//設定獲取的SDK Key
		
```

* 追加Openrec.startDraw()和Openrec.stopDraw()

追加到 implement 了 GLSurfaceView.Renderer 的 class 的 onDrawFrame method的首尾處。

```Java
    public void onDrawFrame(GL10 glUnused) {
        	Openrec.startDraw(); //Openrec追加
        	
        	・・・
        	描画処理
        	・・・
        	
        	Openrec.stopDraw(); //Openrec追加
    }
```

**[注意]** SDK Key中分為**公開用**與**非公開用**兩種。在進行動作test的時候，請使用非公開用的SDK Key。公開發佈時請使用公開用的SDK Key。使用非公開用的SDK Key上傳到OPENREC服務器的動畫，在使用公開用的SDK Key的APP上不會被顯示。

<a name="6"></a>

## 安裝動畫錄製

通過組裝以下code，可以簡單地確認遊戲動畫的錄製和上傳的運作。以下code錄製了APP啓動後10秒內的遊戲動畫，並顯示用以preview和上傳所錄製動畫的OPENREC UI。

開始処理
```
// 開始錄製
    Openrec.startRecording(true, false, Openrec.LEFT_TOP, true, Openrec.RIGHT_TOP);
    //10秒後停止錄製(postDelayed)
    new Handler().postDelayed( delayFunc, 1000*10);
```

停止錄製
```
// 錄製開始10秒以後，停止錄製，顯示OPENREC UI。
    private final Runnable delayFunc= new Runnable() {
        @Override
        public void run() {
            Log.v(TAG,"delayFunc run");
            Openrec.stopRecording();
            Openrec.showVideoView();
        }
    };
```

在smart phone上運作，APP啓動後即自動開始錄製動畫。

<img src="https://github.com/openrec/openrec-sdk/wiki/images/android/ss001.png" width="300">

10秒後，錄製結束，自動顯示OPENREC UI。從這個動畫開始，用戶即可上傳動畫。

<img src="https://github.com/openrec/openrec-sdk/wiki/images/android/ss002.png" width="300">

<br/>

以上為確認OPENREC SDK動作的簡單方法。  
[安裝動畫錄製](#6)的code是專門用於對OPENREC SDK動作進行簡單確認的，所以需要根據實際遊戲的需求進行安裝。為了最大限度的活用OPENREC SDK，請務必閱讀以下鏈接。 

* [機能與設定](Native-Android-Settings-CN): 針對OPENREC SDK的各項機能的說明與安裝方法進行解說。

* [安裝設計指南](Integration-Design-Guideline-CN): 針對在遊戲中能促進用戶錄製動畫並分享的最佳方法進行解說。

* [Native Android sample工程](Native-Android-SampleProject-CN):可以下載已經安裝好OPENREC SDK的Native sample工程。請在將OPENREC SDK安裝進遊戲時用作參考。