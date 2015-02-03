#Cocos2d-x iOS 기능 및 설정

- [동영상 녹화 및 업로드의 기본](#1)
  - [동영상 녹화](#1.1)
  - [동영상의 미리보기 및 공유](#1.2)
  - [커뮤니티 UI](#1.3)
- [메타 데이터 설정](#2)
  - [동영상 제목 설정](#2.1)
  - [별명 설정](#2.2)
  - [메타 태그 설정](#2.3)
- [이벤트](#3)
- [공유 대상 설정](#4)
  - [니코니코 동화](#4.1)
- [지원 확인](#5)

이 문서에서는 OPENREC SDK의 도입에 필요한 작업에 대해 설명합니다.  

<a name="1"></a>

##동영상 녹화 및 업로드의 기본	

다음과 같은 방법으로 녹화 처리의 시작과 종료를 제어 할 수 있습니다.  

```C++
void OPENREC_startRecording(bool needRecordAudio,bool needFaceCamera, RECXCameraStatusViewPosition cameraViewPosition,bool needRecordStatus, RECXCameraStatusViewPosition statusViewPosition);
void OPENREC_stopRecording();
```

녹화 한 동영상은 아래의 방법으로 표시한 UI에서 공유 할 수 있습니다.

```C++
void OPENREC_showVideoView();
```

<img src="https://github.com/openrec/openrec-sdk/wiki/images/man005.png" width="600">

상기의 내용이 동영상을 녹화하고 공유하기 위해 필요한 최소한의 방법입니다. 다음 절에서 각 메소드의 사용법에 대해 설명하고 있습니다.  

이후 매뉴얼에서 설명하고있는 OPENREC SDK의 메소드를 사용하기 위해 다음의 헤더 파일을 가져와야합니다.

```Objective-C
#import <OPENREC/OpenrecRecorder.h>
#import <OPENREC/Openrec-C-Interface.h>
```

<a name="1.1"></a>

###동영상 녹화

게임 플레이 녹화는 `OPENREC_startRecording` 메소드에 의해 개시합니다

|메소드|내용|매개 변수|반환 값|
|---|---|---|---|
|void OPENREC_startRecording(bool needRecordAudio,bool needFaceCamera, RECXCameraStatusViewPosition cameraViewPosition,bool needRecordStatus, RECXCameraStatusViewPosition statusViewPosition)|게임의 녹화 처리를 시작한다.|1. **needRecordAudio** - `true`: 게임 화면과 게임 음성을 녹화한다. `false`: 게임 화면은 녹화하지만, 게임 오디오는 녹화하지 않는다. <br/>2. **needFaceCamera** - `true`: 게임 플레이 중에 자화(自画)를 찍어 녹화를 실시한다. `false`: 셀프카메라를 찍어 녹화를하지 않는다. <br/>3. **cameraViewPosition** - 게임중인 셀프카메라를 찍어 녹화를 할 경우의 자화(自画)를 찍어 와이프(wipe)의 초기 위치를 결정한다. <br/>4. **needRecordStatus** - `YES`: 녹화 중임을 나타내는 아이콘을 게임 화면에 표시한다. <br/>5. **statusViewPosition** - 녹화 중임을 나타내는 아이콘의 표시 위치를 설정한다.|なし|

OPENREC SDK는 게임 플레이 중 사용자가 단말기의 전면 카메라를 이용하여 자신의 모습을 녹화 할 수 있습니다. 이 문서에서는이 기능을 자화(自画)촬영 기능이라고 부르고 있습니다.  

<img src="https://github.com/openrec/openrec-sdk/wiki/images/man014.png" width="600">

`OPENREC_startRecording` 메소드의 2번째 및 3번째 인수가 자화(自画) 촬영 기능을 제어하는 것입니다.  
2번째 인수를 `true` 함으로써 자화(自画)촬영 기능을 활성화합니다.  
3번째 인수는 자화(自画)촬영중인 사용자 자신의 모습을 보고있는 개체 (이후, 와이프라고합니다)을 게임 화면의 어디에 표시할지 여부를 설정합니다. 다음의 8가지 위치를 설정할 수 있습니다. 또한 자화(自画)를 촬영 녹화 중 사용자가 와이프(wipe)를 드래그하여 위치를 조정할 수 있습니다.

|RECXCameraStatusViewPosition|내용|
|---|---|
|RECXCameraStatusViewPositionLeftTop|왼쪽 상단|
|RECXCameraStatusViewPositionRightTop|오른쪽 상단|
|RECXCameraStatusViewPositionLeftBottom|왼쪽 하단|
|RECXCameraStatusViewPositionRightBottom|오른쪽 하단|
|RECXCameraStatusViewPositionTopCenter|중앙 상단|
|RECXCameraStatusViewPositionBottomCenter|중앙 하단|
|RECXCameraStatusViewPositionLeftCenter|왼쪽 중앙|
|RECXCameraStatusViewPositionRightCenter|오른쪽 중앙|

`OPENREC_startRecording()` 메소드 의 4번째 와 5번째 인수는 게임 플레이를 녹화중임을 사용자에게 알리기위한 붉게 점멸 하는 아이콘 을 제어하는 것 입니다. 4번째 인수를 `true`로 하면 이아이콘을 표시합니다. 5번째 인수는 이아이콘을 게임 화면의 어디에 표시할지 여부를 설정합니다. 설정 가능한 값은 상기 `RECXCameraStatusViewPosition` 입니다.  

녹화 중지 `OPENREC_stopRecording()` 메소드에 의해 실시합니다.

|메소드|내용|매개 변수|반환 값|
|---|---|---|---|
|void OPENREC_stopRecording()|게임의 녹화 처리를 중지한다.|없음|없음|

**백그라운드 이동시 및 기타 어플리케이션의 인터럽트시에 녹화를 종료 처리 설정**

녹화 중에 앱이 백그라운드로 전환했을 때나 전화 등의 인터럽트시에는 녹화를 종료시킬 필요가 있습니다. 이러한시기에 녹화를 자동으로 종료하기 위해 `AppController.mm` 의 `applicationWillResignActive:` 안의 아래의 메소드를 실행하십시오. 이 메소드의 기능은 녹화를 중지하는 `OPENREC_stopRecording()` 의 동작과 유사하지만 앱이 백그라운드로 전환하여 녹화 정지 처리를 계속하도록 백그라운드 작업이 기동하는 점이 다릅니다.

```C++
- (void)applicationWillResignActive:(UIApplication *)application {
  OPENREC_applicationWillResignActive();
}
```

<a name="1.2"></a>

###동영상의 미리보기 및 공유

`OPENREC_showVideoView()`메서드는 최근 녹화 된 동영상을 미리 공유하기 위한 UI를 표시합니다.  

<img src="https://github.com/openrec/openrec-sdk/wiki/images/man005.png" width="600">

동영상을 공유하기전에 이 화면에서 동영상 제목이나 코멘트를 사용자가 편집 할 수 있습니다.  
Facebook, Twitter, Youtube, 니코 니코 동화 버튼을 누르면 각각의 인증 화면이 표시됩니다. 화면 오른쪽 아래의 「동영상 게시」버튼을 누르면 동영상이 OPENREC 서버에 업로드 됩니다.  
Facebook과 Twitter의 경우 업로드 완료 후 공유됩니다. Youtube와 니코 니코 동화의 경우 OPENREC 서버에 업로드 완료된 후 순차적으로 업로드가 개시됩니다.  

아래의 화면에서 녹화 한 동영상을 공유하기 전에 사용자가 미리 볼 수 있습니다. 위의 스크린 샷 썸네일 부분을 탭하여 이 화면에 전환 할 수 있습니다. 이 화면에서는 동영상 트림과 셀프카메라를 촬영 녹화를 찍을 수 있습니다.  

<img src="https://github.com/openrec/openrec-sdk/wiki/images/man006.png" width="600">

`OPENREC_showVideoView()` 메소드와 [아래](#1.3) 의 `OPENREC_showMyPage()` 메소드를 실행하면 녹화 중인지 아닌지를 확인하고 나서 이 메소드를 실행하도록 하십시오. 
녹화 중이 아니라는 것을 확인은 `OPENREC_IsRecording()` 메소드의 반환 값이 `false` 인지 확인하는 것으로 할 수 있습니다.  
또한 OPENREC의 UI에서 동영상을 재생할 수 있기 때문에 OPENREC의 UI를 표시 할 때 게임 측의 사운드를 정지하도록 구현하실 것을 권장하고 있습니다.
게임 측의 사운드를 정지 · 재개하기 위해 [아래](#3) 의 콜백 `recxShown` 과 `recxHidden` 를 활용하시기 바랍니다.

|메소드|내용|매개 변수|반환 값|
|---|---|---|---|
|bool OPENREC_IsRecording()|OPENREC이 녹화되고 있는지 확인한다.|없음|`YES`: 현재 녹화 중이다. `NO`: 녹화 처리중이 아니다.|
|void OPENREC_showFaceCameraSetting()|게임 플레이 중에 자화(自画)를 찍어 와이프(wipe)와 함께 녹화를 할 것인지를 선택할 수있는 대화 상자를 표시한다.|없음|없음|
|void OPENREC_showVideoView()|최근에 녹화 한 게임 동영상 미리보기 및 편집 할 동영상의 공유를 위한 UI를 모달로 표시한다.|없음|없음|

다음은 Facebbok, Twitter, Youtube, 니코 니코 동화에 공유했을 때의 예입니다. 아래 스크린 샷에서 「동영상 댓글」에 사용자가 동영상을 공유할 때 입력한 댓글이 설정됩니다. 「동영상 제목」은 [아래](#2.1)의 `OPENREC_setMetaInfo()` 에서 설정한 동영상 제목이 설정됩니다. 「게임 타이틀」에는 [OPENREC Developer 사이트](http://openrec.jp/developer/top) 에 등록된 게임 타이틀 이름이 설정됩니다.

* Facebook

<img src="https://github.com/openrec/openrec-sdk/wiki/images/man010.png" width="600">

* Twitter

<img src="https://github.com/openrec/openrec-sdk/wiki/images/man011.png" width="600">

* Youtube

<img src="https://github.com/openrec/openrec-sdk/wiki/images/man012.png" width="600">

* 니코 니코 동화

<img src="https://github.com/openrec/openrec-sdk/wiki/images/man013.png" width="600">

<a name="1.3"></a>

###커뮤니티 UI

위의 「동영상 게시」버튼을 누르면 나타나는 팝업에서 「동영상을 보기」버튼을 누르거나 `OPENREC_showMyPage()` 메소드를 실행하면 커뮤니티 UI 화면으로 이동합니다. 커뮤니티 UI는 사용자가 이전에 게시한 동영상을 관리 할 수 있고 다른 사용자가 공유한 동영상을 열람 할 수 있습니다.

|메소드|내용|매개 변수|반환 값|
|---|---|---|---|
|void OPENREC_showMyPage();|다른 사용자가 공유 한 플레이 동영상을 볼 수있는 UI 모달을 표시한다.|없음|없음|

* 커뮤니티 UI 마이페이지

<img src="https://github.com/openrec/openrec-sdk/wiki/images/man008.png" width="300">

* 커뮤니티 UI 플레이 동영상

<img src="https://github.com/openrec/openrec-sdk/wiki/images/man009.png" width="300">


<a name="2"></a>

##메타 데이터 설정

OPENREC SDK에서 녹화한 동영상에 다양한 메타 데이터를 부여 할 수 있습니다.

<a name="2.1"></a>

###동영상 제목 설정

녹화한 동영상에 제목을 설정합니다. 이 메소드는 `OPENREC_setMetaInfo()` 메소드를 실행하기 전에 설정하십시오. 동영상 제목은 녹화시 스테이지명이나 난이도, 점수 등의 정보를 부여 할 것을 권장하고 있습니다. 또한 이 동영상 제목은 동영상 공유 전에 사용자가 편집 할 수 있습니다.

|메소드|내용|매개 변수|반환 값|
|---|---|---|---|
|void OPENREC_setMetaInfo(char * _metaInfo)|동영상 투고 화면의 제목 부분에 기본 문구로 표시됩니다.|**_metaInfo** - 동영상 제목 문자열|없음|

<a name="2.2"></a>

###별명 설정

OPENREC SDK의 커뮤니티에서 사용 하는 별명을 설정합니다. 설정한 별명은 공유한 동영상의 작성자에 표시 되거나 동영상의 댓글등에 표시 됩니다. 이 메소드 에 설정 하는 문자열은 게임 내에서 볼 수 있는 플레이어의 별명을 권장 하고 있습니다. 또한 OPENREC 서버에 별명의 업데이트 API 요청은 `OPENREC_showVideoView()` 메소드 또는 `OPENREC_showMyPage()` 메소드의 실행시에 전송 되기 때문에 이러한 방법 을 실행하기 전에 다음과 같은 방법으로 별명을 설정 하십시오.

|메소드|내용|매개 변수|반환 값|
|---|---|---|---|
|void OPENREC_setNickname(char * _nickname)|사용자 게시물의 별명을 설정합니다.|**_nickname** - 별명 문자열|없음|

<a name="2.3"></a>

###메타 태그 설정

OPENREC 커뮤니티 UI의 동영상 목록에는 동영상을 검색하는 기능이 있습니다. 사용자가 입력 한 검색어가 다음의 메소드에 의해 설정된 태그 정보와 일치하는 동영상을 검색하고 화면에 표시합니다.

|메소드|내용|매개 변수|반환 값|
|---|---|---|---|
|void OPENREC_setMetaTags(char *_metaTags)|동영상의 태그 정보를 설정합니다. 동영상 검색시 키워드 정보로 이용됩니다. 공백으로 몇개라도 설정이 가능합니다.|**_metaTags** - 태그 정보 문자열|없음|

<a name="3"></a>

##콜백

OPENREC SDK는 다양한 콜백 메소드를 제공합니다. 이러한 콜백 메소드는 `<OPENREC/OpenrecRecorder.h>` 의 `RecxDelegate` 프로토콜에 정의되어 있습니다. 이러한 콜백 메소드를 이용하려면 `RecxDelegate` 을 채용한 클래스에서 해당 클래스의 인스턴스를 다음 `OpenrecRecorder.h` 정적 메소드로 설정합니다.

|메소드|매개 변수|반환 값|
|---|---|---|---|
|+ (void)setDelegate:(id<RecxDelegate>)delegate|`RecxDelegate`을 채용한 클래스의 인스턴스|없음|

아래는 콜백 메서드 목록입니다.

|콜백 메소드|내용|
|---|---|
|- (void)recxShown|녹화 시작시에 통지됩니다.|
|- (void)recxHidden|녹화 종료시에 통지됩니다.|
|- (void)recxRecordingStarted|```OPENREC_showVideoView()```메소드 또는```OPENREC_showMyPage()```메소드에 의해 OPENREC UI를 열었을 때 통지됩니다.|
|- (void)recxRecordingStopped|OPENREC UI를 닫을 때 통지됩니다.|
|- (void)recxFaceCameraSettingShown|카메라 설정 UI를 열었을 때 통지됩니다.|
|- (void)recxFaceCameraSettingHidden:(NSNumber*)needRecordFaceCamera|카메라 설정 UI를 닫을 때 통지됩니다. **needRecordFaceCamera**값은 카메라 설정 UI에서 「녹화만 을 선택한 경우 `@NO` '녹화 + 카메라 시점 "을 선택한 경우 `@YES` 입니다.|

콜백의 활용 방법의 하나로써 OPENREC의 UI를 열었을때 게임의사운드를 정지 처리를 `recxShown` 콜백 메소드 내에서 행하고 OPENREC의 UI를 닫았을때는 게임의 사운드를 재개하는처리를 `recxHidden` 콜백 메서드 내에서 행하는것이 좋을 것입니다. 다음은 구현 예입니다.

```Objective-C
- (void)recxShown {
    NSLog(@"OPENREC UI shown");
    // 게임사운드의 정지
    [[MyGameAudioEngine sharedEngine] pauseBGM];
}

- (void)recxHidden {
    NSLog(@"OPENREC UI hidden");
    // 게임사운드의 재개
    [[MyGameAudioEngine sharedEngine] resumeBGM];
}
```

<a name="4"></a>

##공유 대상 설정	

OPENREC SDK에서 녹화한 동영상의 공유를 OPENREC 서비스뿐만 아니라 각종 SNS에서도 할 수 있습니다. Facebook, Twitter, Youtube, 니코 니코 동화의 공유에 대응 대응하고 있습니다. 일부 SNS에 대한 공유 기능을 활성화하기 위해 아래의 설정이 필요합니다.

<a name="4.1"></a>

###니코 니코 동화

니코 니코 동화에 공유하기 위해서는 「니코니코 OAuth 시스템의 클라이언트 ID가 필요합니다. 주식회사 dwango가 제공하고 있는 [니코니코 스마트 폰 SDK 안내 페이지](http://info.nicovideo.jp/sdk/) 의 「3. 니코니코 OAuth 시스템 클라이언트 ID 만들기」에서 발급 수속을 부탁드립니다. 그 사이에 등록 폼안의 「이용하는 SDK 서비스」 에 「타사SDK」 를 「이용 SDK」 에 「OPENREC SDK」를 선택하세요. 발행 된 클라이언트 ID 및 클라이언트 시크릿를 `OPENREC_setNiconicoInfo` 메소드로 설정하십시오.

|메소드|내용|매개 변수|반환 값|
|---|---|---|---|
|void OPENREC_setNiconicoInfo(char * _clientId, char * _clientSecret, char * _redirectUrl)|니코 니코 동화 게시물에 대한 정보를 설정합니다.|1. **_clientId** - 니코 니코 클라이언트 ID를 설정합니다. <br/>2. **_clientSecret** - 니코 니코 클라이언트 암호를 설정합니다. <br/>3. **_redirectUrl** - 니코 니코 콜백 URL을 설정합니다. 임의의 URL 문자열을 설정하십시오.|없음|

**[주의]**「니코니코 OAuth 시스템 클라이언트ID」발행절차는**1주**정도 필요하기 때문에, 서둘러 신청해 주십시요.

<a name="5"></a>

##지원 확인	

실행중인 디바이스 OS 버전이 OPENREC SDK의 동작을 지원하는 환경 여부를 확인 할 수 있습니다.  

우선 다음의 메소드를 실행하여 디바이스 OS 버전의 지원 범위를 기재되어있는 관리 파일을 다운로드합니다.

```C++
OPENREC_getSupportedDevicesList();
```  

또한 이 메소드를 실행하지 않아도 OPENREC SDK에 미리 보유하고있는 관리 파일을 참조하지만 이 메소드를 실행하는것으로 관리파일을 최신 상태로 업데이트 할 수 있으므로 실행하는 것을 권장합니다.  

다음 메소드는 실행중인 디바이스와 OS의버전이 OPENREC SDK를 지원하고 있는지를 확인할 수 있습니다. 반환 값에 따라 OPENREC SDK의 기능을 활성화할지 여부를 결정합니다.

```C++
OPENREC_isSupportTheDevice();
```  

반환 형식은 RECXSDKSupportedStatus이며 아래의 3종류로 나눌 수 있습니다.

|RECXSDKSupportedStatus|내용|
|---|---|
|RECXSDKSupportedStatusNotSupported|OPENREC SDK가 동작하지 않는 환경이되므로, OPENREC SDK의 기능을 해제하십시오.|
|RECXSDKSupportedStatusSupported|OPENREC SDK가 동작하는 것이 당사에서 확인된 환경입니다.|
|RECXSDKSupportedStatusUnknown|OPENREC SDK가 작동하는지 확인이 당사에서 미확인 단말OS입니다. OPENREC SDK 기능의 작동을 보장하지 않는다는 취지의 경고 메시지를 화면에 표시 하시거나 OPENREC SDK의 기능을 해제하십시오.|


