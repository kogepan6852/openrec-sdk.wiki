# Unity(iOS + Android) 퀵 스타트 가이드

- [개발자 계정 만들기](#1)
- [SDK 다운로드](#2)
- [SDK 설치](#3)
- [Prefab 추가](#4)
- [동영상 녹화 및 업로드](#5)
- [빌드](#6)
  - [iOS](#6.1)
  - [Android](#6.2)

----

이 퀵 스타트 가이드에 따르면 OPENREC를 간단히 게임에 도입, 게임을 녹화해 동영상을 업로드 할 수 있습니다.

<a name="1"></a>

## 개발자 계정 만들기

만약 개발자 등록을하지 않은 것이라면, OPENREC 개발자 사이트에서 개발자 등록을 하십시오.

* [OPENREC 개발자 사이트](http://openrec.jp/developer/top)에서 개발자 등록을 하십시오.
* OPENREC 개발자 사이트에 로그인 한 후 왼쪽 메뉴의 「앱 등록 및 편집」에서 새 응용 프로그램을 등록하고 SDK Key를 취득합니다.

<a name="2"></a>

## SDK 다운로드

OPENREC 개발자 사이트에 로그인 후 왼쪽 메뉴의 「대응 SDK」로 전환 후 SDK의 신청양식에 원하시는 SDK를 선택하셔서 보내주시기 바랍니다. 양식에 입력하신 E-mail 주소로 SDK 다운로드 URL을 알려드립니다.

<a name="3"></a>

## SDK 설치

다운로드 한 Zip 파일의 압축을 풀면 압축을 푼 폴더 안에`OpenRecSDK.unitypackage`가있습니다. 이 패키지 파일을 Unity IDE 상단의 메뉴에서`Assets -> Import Package -> Custom Package ...`로 지정하고 Unity 프로젝트로 가져와야 합니다. 가져올 패키지 파일을 선택할 때 다음과 같은 대화 상자가 표시되므로 모든 항목을 체크하고`[Import]`버튼을 누르십시오.

<img src="https://github.com/openrec/openrec-sdk/wiki/images/man001.png" width="600">

<a name="4"></a>

## Prefab 추가

패키지 파일 가져 오기가 완료되면`Scripts/OpenRec/RecordController`Prefab를 게임의 가장 첫 장면의 Hierarchy 뷰에 추가하십시오.

<img src="https://github.com/openrec/openrec-sdk/wiki/images/man002.png" width="600">

<a name="5"></a>

## 동영상 녹화 및 업로드

`Scripts/OpenRec/TestCapture`Prefab를 방금전의`RecordController`Prefab를 추가한 씬의 Hierarchy 뷰에 추가하는 것으로, 녹화 및 동영상 업로드 테스트를 간단하게 실행 할 수 있습니다.

<img src="https://github.com/openrec/openrec-sdk/wiki/images/man003.png" width="600">

`TestCapture`Prefab를 추가하면 해당 장면에 녹화 시작과 정지 ​​및 동영상을 공유 할 수있는 버튼이 배치됩니다. 다음으로`Scripts/OpenRec/OpenRecTest.cs`안에 아래의 메소드의 인수에 [개발자용 계정생성](#1)으로 취득한 SDK Key를 넣어주십시오.

```c#
controller.setDeveloperKey("xxxxxxxxxxxxxxxxx");
```

**[주의]** SDK Key는 공개용과 비공개용의 2종류가 있습니다. 동작 테스트시에는 비공개용 SDK Key를 사용하십시오. 시장에 출시 할 때는 공개용 SDK Key를 사용하십시오. 비공개 용 SDK Key를 사용하여 OPENREC서버에 업로드 된 동영상은 공개용 SDK Key를 사용한 어플리케이션 위에 표시되는 것은 아닙니다.

<a name="6"></a>

## 빌드

빌드하고자하는 플랫폼마다 ( [iOS](#6.1) , [Android](#6.2) )에 다음과 같이 하십시오.

<a name="6.1"></a>

### iOS 빌드

<a name="6.1.1"></a>

#### 1. 터미널에서 명령을 실행

터미널에서 다음 명령을 실행하십시오.

```Bash
$ sudo -E gem install xcodeproj -v 0.24.2
```  

위 명령 실행시에`「ERROR : Failed to build gem native extension」`라는 오류 메시지가 나오는 경우는 Xcode 커맨드라인 툴이 설치되어 있지 않을 가능성이 있으므로 다음 명령을 실행하여 설치 하십시오.

```Bash
$ xcode-select --install
```  

<a name="6.1.2"></a>

#### 2. iOS 프로젝트 Import

Unity IDE 상단의 메뉴에서`File -> Build Settings ... 에서 Build Settings`화면을 열고 Platform에 iOS를 선택하고`[Build]`버튼을 누르십시오.

<img src="https://github.com/openrec/openrec-sdk/wiki/images/man025.png" width="600">

<a name="6.2"></a>

### Android 빌드

<a name="6.2.1"></a>

#### 1. OPENREC SDK의 의존 라이브러리

OPENREC SDK는 다음과 같은 외부 라이브러리에 의존하고 있습니다. 게임측의 Eclipse 프로젝트에서 이미 목록에있는 jar파일을 사용하고 있는경우 두 버전을 비교하여 더 최신의 jar파일 사용 하십시오.

- 설치 필수 외부 라이브러리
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
    - library-1.0.9.jar(volley에서 사용)

상기의 외부 라이브러리에서 게임 측의 Eclipse 프로젝트의 libs에 있는것을 사용하는 경우, Unity 프로젝트의 `Assets -> Plugins -> Android -> OPENRECLibrary -> libs`안에있는 라이브러리에서 해당하는 것을 제거 하십시오.

<img src="https://github.com/openrec/openrec-sdk/wiki/images/man030.png" width="600">


<a name="6.2.2"></a>

#### 2. OPENREC-UI-Library안의 AndroidManifest.xml설정

게임 측의 AndroidManifest.xml에 다음과 같은 설명이있는 경우, `Assets -> Plugins -> Android -> OPENREC-UI-Library -> AndroidManifest.xml` 파일 안에서 아래의 내용을 삭제하십시오.

```
        <meta-data
            android:name="com.google.android.gms.version"
            android:value="@integer/google_play_services_version" />
```

<a name="6.2.3"></a>

#### 3. Android 프로젝트 Export

Unity IDE 상단의 메뉴에서 `File -> Build Settings ...` 에서`Build Settings`화면을 열고 Platform에 Android를 선택하고 [Export] 버튼을 누르십시오

<img src="https://github.com/openrec/openrec-sdk/wiki/images/man021.png" width="600">

<a name="6.2.4"></a>

#### 4. Eclipse에서 OPENREC-UI-Library 프로젝트 Import

Export한 프로젝트를 Eclipse에서 열고 `File -> Import -> Android -> Existing Android Code Into Workspace` 에서 Export 한 Andorid 프로젝트와 OPENREC-UI-Library 프로젝트를 각각 Import하십시오.

<img src="https://github.com/openrec/openrec-sdk/wiki/images/man022.png" width="600">  

<img src="https://github.com/openrec/openrec-sdk/wiki/images/man023.png" width="600">

Import한후 다음 입니다.

<img src="https://github.com/openrec/openrec-sdk/wiki/images/man024.png" width="300">

<a name="6.2.5"></a>

#### 5. AndroidManifest.xml 설정

OPENREC을 통합 게임 application에`『android : hardwareAccelerated ="true"』`의 플래그 설정을 해 주시기 바랍니다  

또한 다음의 태그를 추가하십시오. 만약 이미 태그가 존재해서`android:value`가`false`로 되어있는 경우는 `true`로 변경하십시오.

```xml
<meta-data android:name="unityplayer.ForwardNativeEventsToDalvik" android:value="true" />
```

<br/>

실기에서 동작 시키면 다음과 같이 녹화 시작과 정지 및 동영상을 공유하기 위한 버튼이 표시됩니다.  

<img src="https://github.com/openrec/openrec-sdk/wiki/images/man004.png" width="600">

<br/>

상기의 내용들이 OPENREC SDK의 동작을 확인할수 있는 간단한 방법입니다. `TestCapture`Prefab은 OPENREC SDK의 동작확인을 간단하게 하기위한 것이기 때문에 실제로는 게임에 맞게 구현 할 필요가 있습니다. OPENREC SDK를 최대한 활용하기 위해 다음의 링크를 참조하십시오.

* [기능 및 설정](Unity-Settings-KO) : OPENREC SDK에 포함 된 각 기능의 설명 및 구현 방법에 대해 설명합니다.

* [임베디드 디자인 가이드](Integration-Design-Guideline-KO) : 게임안에서 사용자에게 녹화를 실시 공유를 하기위한 모범 사례에 대해 설명하고 있습니다.