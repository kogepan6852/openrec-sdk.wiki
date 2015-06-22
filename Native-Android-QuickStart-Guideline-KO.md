# Native Android 퀵 스타트 가이드

- [개발자용 계정 만들기](#1)
- [SDK 다운로드](#2)
- [SDK 설치](#3)
- [OpenGL 응용 프로그램 프로젝트의 변경](#4)
- [초기화 처리의 구현](#5)
- [녹화 처리의 구현](#6)

----

이 퀵 스타트 가이드에 따르면 OPENREC를 쉽게 게임에 도입 게임을 녹화하고 동영상을 업로드 할 수 있습니다.

<a name="1"></a>

## 개발자 계정 만들기

만약 개발자 등록을 하지 않았다면 OPENREC 개발자 사이트에서 개발자등록을 해야합니다

* [OPENREC 개발자 사이트](http://openrec.jp/developer/top)에서 개발자 등록을 해야합니다.
* OPENREC 개발자 사이트에 로그인 한 후 왼쪽 메뉴의 「앱 등록 및 편집」에서 새 응용 프로그램을 등록하고, SDK Key를 취득합니다.

<a name="2"></a>

## SDK 다운로드

OPENREC 개발자 사이트에 로그인 후 왼쪽 메뉴의 「대응 SDK」로 전환 후 「SDK신청」폼에 원하시는 SDK를 선택후 송신을 부탁드립니다. 폼 양식에 입력하신 E-mail 주소로 SDK 다운로드 URL을 알려드립니다.

<a name="3"></a>

## SDKのインストール

### Eclipseにプロジェクトを追加

다운로드 한 Zip파일을 압축을 풀면 아래의 2개의 폴더가 있습니다.

* dependent_library　복사할 jar파일

* openrec-android-sdk-release　라이브러리 프로​​젝트

`File -> New -> Project-Android Project from Existing Code`에서`openrec-android-sdk-release`를 선택합니다.

<img src="https://github.com/openrec/openrec-sdk/wiki/images/android/pc002.png" width="600">


### 통합 어플리케이션 준비

통합 어플리케이션은 `GLSurfaceView` 를 상속한 것입니다. 
(예)

```Java
class BasicGLSurfaceView extends GLSurfaceView
```

`GLSurfaceView.Renderer`를 구현한 클래스의 소스를 변경합니다. 
(예)

```Java
class GLES20TriangleRenderer implements GLSurfaceView.Renderer
```

이후 통합 어플리케이션을 OpenGL어플리케이션 이라고 부르기로 합니다.

<a name="4"></a>

## OpenGL 응용 프로그램 프로젝트의 변경

OPENREC를 OpenGL 응용 프로그램 프로젝트에 도입하기 위한 변경 내용을 설명합니다.

### 라이브러리 프로​​젝트를 추가

OpenGL 응용 프로그램의 `Project-> Properties-> Android-> Add` 에표시되는 화면에서 `OPENREC-UI-Library` 프로젝트를 선택후 OK버튼을 누르십시오.

<img src="https://raw.githubusercontent.com/openrec/openrec-android-sdk/master/images/cocos2dx/002.png" width="600">

### 필요한 jar파일을 복사

OPENREC의 SDK의 동작은 아래의 jar파일이 필요합니다.  

OpenGL 어플리케이션 프로젝트의 libs에 아래의 jar파일을 복사하십시오.

- 복사 할 라이브러리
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

### AndroidManifest.xml 변경

Activity, uses-permission, uses-feature, meta-data, service 항목을 추가하십시오.  

OpenGL 어플리케이션 프로젝트의 Activity에 `『android:hardwareAccelerated="true"』`의 플래그설정을 해야합니다.  

추가 내용은 아래와 같습니다.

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

## 초기화 처리의 구현

OpenGL 어플리케이션 프로젝트의 Activity를 My​​Activity 클래스로써 설명합니다.

```Java
public class MyActivity extends GLSurfaceView  {
```

* import 추가

```Java
import jp.co.cyberz.openrec.Openrec;
```

* onCreate() 추가

Openrec.initKey의 매개 변수는 [개발자용 계정 생성](#1) 에서 취득한 SDK Key를 설정하십시오.

```Java
    protected void onCreate(Bundle savedInstanceState){
		super.onCreate(savedInstanceState);	
		
		Log.v("AppActivity", "onCreate");
		
		//Openrec의 초기화
		Openrec.initActivity(this);
		Openrec.initKey("취득한SDK Key");	//취득한SDK Key를 설정합니다.
		
```

* Openrec.startDraw()추가 및 Openrec.stopDraw()추가

GLSurfaceView.Renderer를 구현한 클래스의 onDrawFrame 메소드의 시작과 끝에 추가 합니다

```Java
    public void onDrawFrame(GL10 glUnused) {
        	Openrec.startDraw(); //Openrec추가
        	
        	・・・
        	描画処理
        	・・・
        	
        	Openrec.stopDraw(); //Openrec추가
    }
```

**[주의]** SDK Key는 공개용과 비공개용 2종류가 있습니다. 동작 테스트시에는 비공개용 SDK Key를 사용하십시오. 시장에 출시 할 때 공개용 SDK Key를 사용하십시오. 비공개용 SDK Key를 사용하여 OPENREC 서버에 업로드 된 동영상은 공개용 SDK Key를 사용하여 응용 프로그램에 표시되는 것은 아닙니다.

<a name="6"></a>

## 녹화 처리의 구현

아래의 코드를 구현함으로써 게임의 녹화 및 동영상 업로드 테스트를 간단하게 할 수 있습니다. 다음 코드는 어플리케이션 시작 후 10초동안 게임 화면을 녹화하고, 녹화 종료 후 동영상의 미리보기 및 업로드를 할 수있는 OPENREC UI를 표시합니다.  

시작처리
```
// 녹화개시
    Openrec.startRecording(true, false, Openrec.LEFT_TOP, true,     Openrec.RIGHT_TOP);//녹화개시
    new Handler().postDelayed( delayFunc, 1000*10); //10초후에 완료처리(postDelayed)(postDelayed)
    });
```

완료처리
```
// 녹화 시작 하고 10초 경과 후 녹화를 중지 하고 OPENREC UI 를 표시 한다.
    private final Runnable delayFunc= new Runnable() {
        @Override
        public void run() {
            Log.v(TAG,"delayFunc run");
            Openrec.stopRecording();
            Openrec.showVideoView();
        }
    };
```

실기에서 동작 시키면 응용 프로그램 시작 후 자동으로 녹화를 개시합니다.

<img src="https://github.com/openrec/openrec-sdk/wiki/images/android/ss001.png" width="300">

10 초 후 녹화가 종료되고 자동으로 OPENREC UI가 표시됩니다. 이 화면에서 사용자가 동영상을 업로드 할 수 있습니다.

<img src="https://github.com/openrec/openrec-sdk/wiki/images/android/ss002.png" width="300">

<br/>

상기의 내용이 OPENREC SDK의 동작 확인을 간단히 실행하는 방법입니다. [녹화 처리의 구현](#6) 코드는 OPENREC SDK의 동작 확인을 간단하게 위한것 으로 실제로는 게임에 맞게 구현을 할 필요가 있습니다. OPENREC SDK를 최대한 활용하기 위해서는 아래의 링크를 참조하십시오. 

* [기능 및 설정](Native-Android-Settings-KO): OPENREC SDK에 포함 된 각 기능의 설명 및 구현 방법에 대해 설명합니다.

* [임베디드 디자인 가이드](Integration-Design-Guideline-KO): 게임 내에서 사용자에 녹화를 실시 공유를 위한 모범 사례에 대해 설명하고 있습니다.

* [Cocos2d-x Android 샘플 프로젝트](Native-Android-SampleProject-KO):OPENREC SDK를 이미 도입한 Cocos2d-x의 샘플 게임 프로젝트를 다운로드 할 수 있습니다. 게임에 OPENREC SDK도입시 참고하시기 바랍니다.