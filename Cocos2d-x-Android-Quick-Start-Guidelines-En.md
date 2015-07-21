# Cocos2d-x Android Quick Start Guidelines


- [Sign up for OPENREC Developer](#1)
- [Download SDK](#2)
- [Install SDK](#3)
- [Changing project of cocos2d-x's](#4)
- [Changing project of application](#5)
- [Init OPENREC SDK](#6)
- [Record Screen](#7)



----


Following and including OPENREC SDK as a instruction below, you can record your game screen, edit your movie, and upload to multi-platform.

<a name="1"></a>

## Sign up for OPENREC Developers

If you don't have Developer's account, sign up from OPENREC Developer's site.

* sign up at [OPENREC Developer's site](http://openrec.jp/developer/top)
* After Logging in to Developer's site, click the menu and register your apps from "Configure Apps". You can get SDK Key from the page.

<a name="2"></a>

## Download SDK  

logging in to Developer's site and click the "Supported SDK". Then, choose which plat form you want on "Apply SDK " page. Our service will send you a url to download to your email.



<a name="3"></a>

## Install SDK

### Add projects to Eclipse

If you unzip the downloaded file, There is 3 files or folders.


* dependent_library 
* openrec-android-sdk-release
* openrec_404.html


Select `openrec-android-sdk-release` from `File -> New -> Project-Android Project from Existing Code`.

<img src="https://raw.githubusercontent.com/openrec/openrec-android-sdk/master/images/cocos2dx/004.png" width="600">


`earthwarr-openrec` is a game project `libcocos2dx34` is a cocos2d-x project.

<img src="https://raw.githubusercontent.com/openrec/openrec-android-sdk/master/images/cocos2dx/005.png" width="600">

<a name="4"></a>

## Changing project of cocos2d-x's


### To add project to libraries

Select `OPENREC-UI-Library` from `Project -> Properties -> Android -> Add` in the cocos2d-x project.

<img src="https://raw.githubusercontent.com/openrec/openrec-android-sdk/master/images/cocos2dx/002.png" width="600">

Next, change the source code.
Developers need to change 3 files in `src/org.cocos2dx.lib` and add few more lines in `Cocos2dxRenderer.java`, `Cocos2dxMusic.java`, and`Cocos2dxSound.java`.

* Cocos2dxRenderer.java

Add `Openrec.startDraw();` in to the beginning line of  `onDrawFrame()` method.
Add `Openrec.stopDraw();`  in to the last line of `onDrawFrame()` method.

```Java
    public void onDrawFrame(final GL10 gl) {
    	Openrec.startDraw(); //add openrec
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
        Openrec.stopDraw(); //add OPENREC
    }
```

* Changing Cocos2dxMusic.java

Replace MediaPlayer to OPENREC's MediaPlayer.

```Java
//import android.media.MediaPlayer;
import jp.co.cyberz.openrec.MediaPlayer; //replace to openrec media player
```

* Changing Cocos2dxSound.java

Changing Sound Pool to Openrec's SoundPool

```Java
//import android.media.SoundPool;
import jp.co.cyberz.openrec.SoundPool; //replace to openrec soundpool
```

<a name="5"></a>

## Changing game application project.

### Add Library project

Select `OPENREC-UI-Library` from game project screen in `Project -> Properties -> Android -> Add`, and push ok.

<img src="https://raw.githubusercontent.com/openrec/openrec-android-sdk/master/images/cocos2dx/006.png" width="600">

### Copy the resources you need

OPENREC SDK need these HTML files.
Copy this html file into your assets project.

- The resources to copy
    - openrec_404.html

### Copy the jar file you need

OPENREC SDK allso needs jar files.

Copy a jar files into libs in game application project.

- libs to copy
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


### Changing AndroidManifest.xml

Add Activity, uses-permission, uses-feature, meta-data, service into AndroidManifest.xml.
Also, set "android:hardwareAccelerated="true"" into your game activity.

These are the example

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

<a name="6"></a>

## Init OPENREC SDK

Change `AppActivity.java`.

* Add implements OnClickListener 

```Java
public class AppActivity extends Cocos2dxActivity implements OnClickListener {
```

* Add import

```Java
import jp.co.cyberz.openrec.Openrec;
```

* Add onCreate() method

Set a SDK key you got from [Sign up for OPENREC Developer.](#1). `Openrec.initKey` in `Openrec.initKey`

```Java
    protected void onCreate(Bundle savedInstanceState){
		super.onCreate(savedInstanceState);	
		
		Log.v("AppActivity", "onCreate");
		
		//Init Openrec
		Openrec.initActivity(this);
		Openrec.initKey("SDK Key you've got");	//setting SDK keys
		
```

**[Attention]** There are 2 keys (*public key and *private key) for SDK. Use private key when you're testing, and public key when you release app. If you used private key, OPENREC Server will NOT show you uploaded movie.

<a name="7"></a>

## Recording method

Users can see preview screen and upload by inserting the code below. This sample code will record your game screen for 10 second and automatically jump to OPENREC UI which page that you can see preview and upload videos. 

Recording process

```Java
	// Start recroding
	Openrec.startRecording(true, false, Openrec.LEFT_TOP, true, Openrec.RIGHT_TOP);
	// finish recording after 10 seconds(postDelayed)
	new Handler().postDelayed( delayFunc, 1000*10);
```

Stop recording

```Java
        // Stop recording after 10 seconds and shows OPENREC UI
	private final Runnable delayFunc= new Runnable() {
	    @Override
	    public void run() {
	        Log.v(TAG,"delayFunc run");
    		Openrec.stopRecording();
    		Openrec.showVideoView();
	    }
	};
```
Recording is only available in real machine.

<img src="https://github.com/openrec/openrec-sdk/wiki/images/android/ss003.png" width="300">

Record users video game for 10 second, and then shows uesr an OPENREC UI.

<img src="https://github.com/openrec/openrec-sdk/wiki/images/android/ss004.png" width="300">

<br/>
This is the easy explanation to import SDK. [Record Screen](#7) is just a example, so actually you need to tune up besides your game. To enhance your game by using OPENREC SDK, check these links.

* [Settings and Functions](Cocos2d-x-iOS-Setting-and-Function-En): Explains about OPENREC SDK's each function.

* [Cocos2d-x iOS Sample Projects](Cocos2d-x-iOS-Sample-Project-En): Developers can download sample project from here. Developers can refer from this projects while integrating SDK into your game.