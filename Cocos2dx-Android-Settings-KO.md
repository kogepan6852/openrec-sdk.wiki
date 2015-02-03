#Cocos2d-x Android 기능 및 설정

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
  - [Youtube](#4.1)
  - [니코니코 동화](#4.2)
- [지원 확인](#5)

이 문서에서는 OPENREC SDK의 도입에 필요한 작업에 대해 설명합니다.

<a name="1"></a>

## 동영상 녹화 및 업로드의 기본	

아래의 메소드로 녹화 처리의 시작과 종료를 제어 할 수 있습니다.  

```Java
void startRecording(boolean needRecordAudio, boolean needFaceCamera, int cameraViewPosition, boolean needRecordStatus, int statusViewPosition);
void stopRecording();
```

아래의 메소드로 최근에 녹화 된 동영상을 미리 공유하기위한 UI를 표시합니다. 「동영상을 투고」 버튼을 누르면 동영상 업로드를 시작합니다.

```Java
void showVideoView();
```

<img src="https://github.com/openrec/openrec-sdk/wiki/images/android/ss004.png" width="300">

상기의 내용이 동영상을 녹화하고 공유하기 위해 필요한 최소한의 방법입니다. 다음 절에서 각 메소드의 사용법에 대해 설명하고 있습니다.  

###동영상 녹화

게임 플레이 녹화은

```Java
void startRecording(boolean needRecordAudio,　boolean needFaceCamera, int cameraViewPosition, boolean needRecordStatus, int statusViewPosition);
```
에 의해 개시합니다.  

|메소드|내용|매개 변수|반환 값|
|---|---|---|---|
|startRecording(boolean needRecordAudio,　boolean needFaceCamera, int cameraViewPosition, boolean needRecordStatus, int statusViewPosition)|게임의 녹화 처리를 시작한다.|1. **needRecordAudio** - `true`: 게임 화면과 게임 음성을 녹화한다. `false`: 게임 화면은 녹화하지만, 게임 오디오는 녹화하지 않는다. <br/>2. **needFaceCamera** - `true`: 게임 플레이 중에 자화(自画)를 찍어 녹화를 실시한다. `false`: 셀프카메라를 찍어 녹화를하지 않는다. <br/>3. **cameraViewPosition** - 게임중인 셀프카메라를 찍어 녹화를 할 경우의 자화(自画)를 찍어 와이프(wipe)의 초기 위치를 결정한다. <br/>4. **needRecordStatus** - `YES`: 녹화 중임을 나타내는 아이콘을 게임 화면에 표시한다. <br/>5. **statusViewPosition** - 녹화 중임을 나타내는 아이콘의 표시 위치를 설정한다.|없음|

OPENREC SDK는 게임 플레이 중 사용자가 단말기의 전면 카메라를 이용하여 자신의 모습을 녹화 할 수 있습니다. 이 문서에서는이 기능을 자화(自画) 촬영 기능이라고 부르고 있습니다.  

<img src="https://github.com/openrec/openrec-sdk/wiki/images/android/ss005.png" width="300">

`startRecording` 메서드의 두 번째 및 세 번째 인수가이 자화(自画) 촬영 기능 을 제어하는 것 입니다.
2번째 인수 를 `true`로 하여 자화 찍어 기능 을 활성화 합니다.  
3번째 인수는 자화(自画) 촬영중인 사용자 자신의 모습을 보고있는 개체 (이후, 와이프이라고합니다)을 게임 화면의 어디에 표시할지 여부를 설정합니다. 아래의 8종류의 위치를 설정할 수 있습니다. 또한 자화(自画) 촬영 녹화 중 사용자가 와이프를 드래그하여 위치를 조정할 수 있습니다.

cameraViewPosition와statusViewPosition의값|표시 위치|
---------------------|-------------|
0|왼쪽 상단|
1|오른쪽 상단|
2|왼쪽 하단|
3|오른쪽 하단|
4|중앙 상단|
5|중앙 하단|
6|왼쪽 중앙|
7|오른쪽 중앙|  

`startRecording` 메소드 의 4번째 와 5번째 인수는 게임 플레이 를 녹화 중임을 사용자에게 알리기 위한 붉게 점멸 하는 아이콘 을 제어하는 것 입니다. 네 번째 인수를 `true`로 하면 이 아이콘 을 표시합니다. 다섯 번째 인수는 이 아이콘을 게임화면의 어디에 표시할지 여부를 설정합니다. 설정 가능한 값은 상기 `statusViewPosition` 입니다.  

녹화 중지 `stopRecording()` 메소드에 의해 실시합니다

|메소드|내용|매개 변수|반환 값|
|---|---|---|---|
|stopRecording()|게임의 녹화 처리를 중지한다.|없음|없음|

<a name="1.2"></a>

###동영상의 미리보기 및 공유

`showVideoView()` 메소드는 최근 녹화 된 동영상을 미리 공유하기위한 UI를 표시합니다.

<img src="https://github.com/openrec/openrec-sdk/wiki/images/android/ss004.png" width="300">

동영상을 공유하기 전에 이 화면에서 동영상 제목이나 코멘트를 사용자가 편집 할 수 있습니다.  
Facebook, Twitter, Youtube, 니코 니코 동화 버튼을 누르면 각각의 인증 화면이 표시됩니다. 화면 오른쪽 아래의 「動画を投稿する(동영상를 투고하기)」 버튼을 누르면 동영상이 OPENREC 서버에 업로드됩니다.  Facebook과 Twitter의 경우 업로드 완료 후 공유됩니다. Youtube와 니코 니코 동화의 경우 OPENREC 서버에 업로드 완료된 후 순차적으로 업로드가 시작됩니다.  

아래의 화면에서 녹화 한 동영상을 공유하기 전에 사용자가 미리 볼 수 있습니다. 위의 스크린 샷 썸네일 부분을 탭하여 이 화면에 전환 할 수 있습니다. 이 화면에서는 동영상 트림과 자화 촬영 녹화를 찍을 수 있습니다.  

<img src="https://github.com/openrec/openrec-sdk/wiki/images/android/ss006.png" width="300">

`showVideoView()` 메소드와 [아래](#1.3)의 `showHomePage()` 메소드를 실행하면 녹화중이 아닌지를 확인한후 메소드를 실행하도록 하십시오. 녹화 중이 아니라는 것을 확인은 `isRecording()` 메소드의 반환 값이 `false` 인지 확인하는 것으로 할 수 있습니다. 또한 OPENREC의 UI에서 동영상을 재생할 수 있기 때문에 OPENREC의 UI를 표시 할 때 게임 측의 사운드를 정지하도록 구현하실 것을 권장하고 있습니다. 게임 측의 사운드를 정지 · 재개하기 위해 [아래](#3)의 콜백의 `recxShown` 과 `recxHidden` 을 활용하시기 바랍니다.

|메소드|내용|매개 변수|반환 값|
|---|---|---|---|
|isRecording()|OPENREC이 녹화되고 있는지 확인한다.|없음|**bool** - `true`: 현재 녹화 중이다. `false`: 녹화처리중이 아니다.|
|showFaceCameraSetting()|게임 플레이 중에 자화(自画)를 찍어 와이프와 함께 녹화를 할 것인지를 선택할수 있는 대화 상자를 표시한다.|없음|없음|
|showVideoView()|최근에 녹화 한 게임 동영상 미리보기 및 편집 할 동영상의 공유를 위한 UI모달을 표시한다.|없음|없음|

다음은 Facebook, Twitter, Youtube, 니코 니코 동화에 공유했을 때의 예입니다. 
아래 스크린 샷에서 「동영상 댓글」에는 사용자가 동영상을 공유 할 때 입력 한 댓글이 설정됩니다. 「동영상 제목」에는 [아래](#2.1)의 `setMetaInfo(string)` 에서 설정한 동영상 제목이 설정됩니다. 「게임 타이틀」에는 [OPENREC Developer 사이트](http://openrec.jp/developer/top) 에 등록된 게임 타이틀 이름이 설정됩니다.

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

위의 「動画を投稿する(동영상을 투고하기)」버튼을 누르면 나타나는 팝업에서 「동영상보기」버튼을 누르거나 `showHomePage()` 메소드를 실행하면 커뮤니티 UI 화면으로 이동합니다. 커뮤니티 UI는 사용자가 이전에 게시한 동영상을 관리 할 수 있고 다른 사용자가 공유한 동영상을 열람 할 수 있습니다.

|메소드|내용|매개 변수|반환 값|
|---|---|---|---|
|showHomePage()|다른 사용자가 공유한 플레이 동영상을 볼 수있는 UI를 모달 표시한다.|없음|없음|

* 커뮤니티 UI 마이 페이지

<img src="https://github.com/openrec/openrec-sdk/wiki/images/android/ss007.png" width="300">

* 커뮤니티 UI 플레이 동영상

<img src="https://github.com/openrec/openrec-sdk/wiki/images/android/ss008.png" width="300">


<a name="2"></a>

##메타 데이터 설정

OPENREC SDK에서 녹화 한 동영상에 다양한 메타 데이터를 부여 할 수 있습니다.

<a name="2.1"></a>

###동영상 제목 설정

녹화한 동영상에 제목을 설정합니다. 이 메소드는 `showVideoView()` 메소드를 실행하기 전에 설정하십시오. 동영상 제목은 녹화시 스테이지명, 난이도, 점수 등의 정보를 부여 할 것을 권장하고 있습니다. 또한 이 동영상 제목은 동영상 공유 전에 사용자가 편집 할 수 있습니다.

|메소드|내용|매개 변수|반환 값|
|---|---|---|---|
|setMetaInfo(String metaInfo)|동영상 투고 화면의 제목 부분에 기본 문구로 표시됩니다.|**metaInfo** - 동영상 제목 문자열|없음|

<a name="2.2"></a>

###별명 설정

OPENREC SDK의 커뮤니티에서 사용하는 별명을 설정합니다. 설정한 별명은 공유한 동영상의 작성자에 표시되거나 동영상의 댓글등에 표시됩니다. 이 메소드에 설정하는 문자열은 게임 내에서 볼 수있는 플레이어의 별명을 권장하고 있습니다. 또한 OPENREC 서버에 별명의 업데이트 API 요청은 `showVideoView()` 메소드 또는 `showHomePage()` 메소드의 실행시에 전송되기 때문에 이러한 방법을 실행하기 전에 다음과 같은 방법으로 별명을 설정하십시오.

|메소드|내용|매개 변수|반환 값|
|---|---|---|---|
|void setNickname(String nickname)|사용자 게시물의 별명을 설정합니다.|**nickname** - 별명 문자열|없음|

<a name="2.3"></a>

###메타 태그 설정

OPENREC 커뮤니티 UI의 동영상 목록에는 동영상을 검색하는 기능이 있습니다. 사용자가 입력한 검색어가 다음의 메소드에 의해 설정된 태그 정보와 일치하는 동영상을 검색하고 화면에 표시합니다.

|메소드|내용|매개 변수|반환 값|
|---|---|---|---|
|setMetaTags(String metaTags)|동영상의 태그 정보를 설정합니다. 동영상 검색시 키워드 정보로 이용됩니다. 공백으로 몇개라도 설정이 가능합니다.|**metaTags** - 태그 정보 문자열|없음|

<a name="3"></a>

##콜백

OPENREC SDK는 아래의 청취자(RecxListener)에 의한 콜백을 제공합니다.

|콜백되는 방법|내용|
|---|---|
|recxShown|`showVideoView()` 메소드 또는 `showHomePage()` 메소드에 의해 OPENREC UI를 열었을 때 통지됩니다.|
|recxHidden|OPENREC UI를 닫을 때 통지됩니다.|
|recxFaceCameraSettingShown|카메라 설정 UI를 열었을 때 통지됩니다.|
|recxFaceCameraSettingHidden|카메라 설정 UI를 닫을 때 통지됩니다.|
 
이벤트의 활용 방법의 하나로서 OPENREC의 UI를 열면 게임의 사운드를 중지 처리를 `recxShown` 이벤트에서하고 OPENREC의 UI를 닫을 때 게임의 사운드를 재개하는 처리를 `recxHidden` 이벤트에서 하는것을 권장합니다. 다음은 구현 예입니다.


```Java
Openrec.setRecxListener(new RecxListener() {
	
	@Override
	public void recxShown() {
		Log.i("openrec", "------------recxShown--------------");
		// 게임의 사운드를 정지
	}
	
	@Override
	public void recxHidden() {
		Log.i("openrec", "-------------recxHidden--------------");
		// 게임의 사운드를 재개
	}
}
```


<a name="4"></a>

##공유 대상 설정

OPENREC SDK에서 녹화한 동영상의 공유를 OPENREC 서비스뿐만 아니라 각종 SNS에 대해서도 할 수 있습니다. Facebook, Twitter, Youtube, 니코 니코 동화가 공유에 대응하고 있습니다. 일부 SNS에 대한 공유 기능을 활성화하기 위해 아래의 설정이 필요합니다.

<a name="4.1"></a>

###Youtube

Android 응용 프로그램에서 녹화한 동영상을 Youtube에 공유하는 경우 다음과 같은 설정이 필요합니다.

**사전 준비**

1. 게임의 apk파일을 만들때 사용한 keystore 파일에서 생성한 sha1  
이것은 커맨드로로 생성합니다.
2. 게임 패키지 이름  
이것은 AndroidManifest.xml의 package에 지정된 항목입니다.

**GoogleDeveloperConsole의 등록 내용**

1. [Google Developer Console](https://console.developers.google.com)에 액세스하고 임의의 프로젝트를 만듭니다.
2. 「API와 인증」 섹션내의 「API」를 선택합니다.
3. 「YouTube Data API v3」를 사용합니다.
4. 「API와 인증」섹션안에 「인증 정보」를 선택합니다.
5. 「새로운 클라이언트 ID를 작성」버튼을 선택합니다.
6. 사전 준비 1,2를 바탕으로 항목을 채웁니다.
	
<a name="4.2"></a>

###니코 니코 동화

니코 니코 동화에 공유하기 위해서는 「니코니코 OAuth 시스템의 클라이언트 ID」가 필요합니다. 주식회사 도왕고에서 제공하고 있습니다. [니코니코 스마트 폰 SDK 안내 페이지](http://info.nicovideo.jp/sdk/) 의 「3. 니코니코 OAuth 시스템 클라이언트 ID 작성」에서 발급 수속을 부탁 드립니다. 이때 등록폼안에 「이용할 SDK 서비스」에 「타사SDK」를 「이용SDK」에 「OPENREC SDK」를 선택하세요. 발행된 클라이언트 ID 및 클라이언트 시크릿을 `setNiconicoInfo(String clientId, String clientSecret, String redirectUrl)` 메소드로 설정하십시오.


|메소드|내용|매개 변수|반환 값|
|---|---|---|---|
|void setNiconicoInfo(String clientId, String clientSecret, String redirectUrl)|니코 니코 동화 게시물에 대한 정보를 설정합니다.|1. **clientId** - 니코 니코 클라이언트 ID를 설정합니다. <br/>2. **clientSecret** - 니코 니코 클라이언트 암호를 설정합니다. <br/>3. **redirectUrl** - 니코 니코 콜백 URL을 설정합니다. 임의의 URL 문자열을 설정하십시오.|없음|

**[주의]**「니코니코 OAuth 시스템 클라이언트ID」발행절차는**1주**정도 필요하기 때문에, 서둘러 신청해 주십시요.

<a name="5"></a>

##지원 확인

실행중인 디바이스 OS 버전이 OPENREC SDK 의 동작을 지원하는 환경 여부 를 확인 할 수 있습니다.  
다음 메소드는 실행중인 장치 와 OS 버전이 OPENREC SDK 를 지원 하고 있는지 를 확인할 수 있습니다. 
반환 값에 따라 OPENREC SDK 의 기능 을 활성화 할지 여부를 결정 합니다.

```Java
int isSupported();
```

반환 값은 다음의 3종류로 나눌 수 있습니다.

|반환 값|설명|
|---|---|
|Openrec.BLACK_LIST_DEVICE|OPENREC SDK가 동작하지 않는 환경이되므로, OPENREC SDK의 기능을 해제하십시오.|
|Openrec.WHITE_LIST_DEVICE|OPENREC SDK가 동작하는 것이 당사에서 확인된 환경입니다.|
|Openrec.BOTH_NO|OPENREC SDK가 작동하는지 확인이 당사에서 미확인 단말OS입니다. OPENREC SDK 기능의 작동을 보장하지 않는다는 취지의 경고 메시지를 화면에 표시 하시거나 OPENREC SDK의 기능을 해제하십시오.|
