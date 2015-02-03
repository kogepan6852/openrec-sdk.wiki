# Native iOS 퀵 스타트 가이드

- [개발자 계정 만들기](#1)
- [SDK 다운로드](#2)
- [SDK 설치](#3)
- [초기화 처리의 구현](#4)
- [녹화 처리의 구현](#5)

----

이 퀵 스타트 가이드에 따르면 OPENREC를 쉽게 게임에 도입 게임을 녹화하고 동영상을 업로드 할 수 있습니다

<a name="1"></a>

## 개발자 계정 만들기

만약 개발자 등록을 하지 않았다면 OPENREC 개발자 사이트에서 개발자등록을 해야합니다

* [OPENREC 개발자 사이트](http://openrec.jp/developer/top)에서 개발자 등록을 해야합니다.
* OPENREC 개발자 사이트에 로그인 한 후 왼쪽 메뉴의 「앱 등록 및 편집」에서 새 응용 프로그램을 등록하고, SDK Key를 취득합니다.

<a name="2"></a>

## SDK 다운로드

OPENREC 개발자 사이트에 로그인 후 왼쪽 메뉴의 「대응 SDK」로 전환 후 「SDK신청」폼에 원하시는 SDK를 선택후 송신을 부탁드립니다. 폼 양식에 입력하신 E-mail 주소로 SDK 다운로드 URL을 알려드립니다.

<a name="3"></a>

## SDK 설치

다운로드 한 Zip 파일의 압축을 풀면 다음 두 파일이 있습니다.

* OPENREC.framework
* OPENRECResource.bundle

이 2파일을 아래의 그림과 같이 파일 시스템에서 드래그하여 Xcode 프로젝트에 드롭하십시오.

<img src="https://github.com/openrec/openrec-sdk/wiki/images/man049.png" width="600">

다음 화면에서 대상 프로젝트를 선택하고 「Finish」버튼을 클릭하십시오.

<img src="https://github.com/openrec/openrec-sdk/wiki/images/man050.png" width="600">

Xcode 프로젝트의 `TARGETS 설정 -> General -> Linked Frameworks and Libraries` 에서 다음의 라이브러리를 Xcode에 추가하십시오.

* AssetsLibrary.framework
* AVFoundation.framework
* CoreGraphics.framework
* CoreMedia.framework
* CoreVideo.framework
* Foundation.framework
* MobileCoreServices.framework
* OpenGLES.framework
* QuartzCore.framework
* UIKit.framework

이미 아래의 라이브러리를 추가 한 경우는 삭제할 것을 권장합니다.

* OpenAL.framework

iOS5계를 포함한 iOS를 대상으로 하는 경우는 다음과 프레임 워크의 Status를 Required에서 Optional으로 설정하십시오.

* OPENREC.framework
* UIKit.framework

<img src="https://github.com/openrec/openrec-sdk/wiki/images/man051.png" width="600">


<a name="4"></a>

## 초기화 처리의 구현

* 아래의 헤더 파일을 Import합니다.

```Objective-C
#import <OPENREC/OpenrecRecorder.h>
```

* OpenGL View 설정

```Objective-C
[OpenrecRecorder initWithView:__glView eaglContext:__glView.context layer:(CAEAGLLayer*)__glView.layer];
```

* ViewController 설정

UIWindow에 설정되는 viewController를 설정하십시오.

```Objective-C
[OpenrecRecorder setParentViewController:viewController];
```

* SDK Key 설정

[개발자용 계정 생성](#1) 에서 취득한 SDK Key를 설정하십시오.

```Objective-C
[OpenrecRecorder setDeveloperKey:@"************************"];
```

**[주의]** SDK Key는 공개용과 비공개용의 2종류가 있습니다. 동작 테스트시에는 비공개용 SDK Key를 사용하십시오. 시장에 출시 할 때는 공개용 SDK Key를 사용하십시오. 비공개 용 SDK Key를 사용하여 OPENREC서버에 업로드 된 동영상은 공개용 SDK Key를 사용해서 어플리케이션 위에 표시되는 것은 아닙니다.

**게임이 가로 화면만 지원하는 경우 구현**

OPENREC SDK 화면의 일부는 세로 화면이기 때문에 게임이 가로화면만 지원하는 경우 OPENREC SDK의 화면을 제대로 표시되지 않을 수 있습니다. 따라서 아래의 구현을 추가 하십시오.

* AppDelegate.m 에 다음의 구현을 추가

```Objective-C
// 세로 화면과 가로 화면 게임을 대응 
- (NSUInteger)application:(UIApplication *)application supportedInterfaceOrientationsForWindow:(UIWindow *)window {
    return (1 << UIInterfaceOrientationPortrait) | (1 << UIInterfaceOrientationLandscapeRight) | (1 << UIInterfaceOrientationLandscapeLeft);
}
```

* 게임 화면에서 가로 화면에 표시하고 싶은 Controller에 다음의 구현을 추가

```Objective-C
- (NSUInteger) supportedInterfaceOrientations{
    /*
    게임이 LandscapeRight만을 지원하는 경우, 반환 값에 UIInterfaceOrientationMaskLandscapeRight를 지정 
    게임이 LandscapeLeft만을 지원하는 경우, 반환 값에 UIInterfaceOrientationMaskLandscapeLeft를 지정 
    */
    return UIInterfaceOrientationMaskLandscape;
}
```

<a name="5"></a>

## 녹화 처리의 구현

아래의 코드를 구현함으로써 게임의 녹화 및 동영상 업로드 테스트를 간단하게 할 수 있습니다. 아래 코드는 어플리케이션 시작 후 10초 동안 게임 화면을 녹화하고, 녹화 종료 후 동영상의 미리보기 및 업로드를 할 수있는 OPENREC UI를 표시합니다.  

우선 아래의 인스턴스 변수를 녹화 처리를 구현하는 클래스에 정의하십시오.

```Objective-C
GLint framebuffer;
```

그런 다음 처리를 구현하십시오.

```Objective-C
framebuffer=0;
glGetIntegerv(GL_FRAMEBUFFER_BINDING, &framebuffer);
[OpenrecRecorder createFramebuffer:framebuffer];
[OpenrecRecorder startCapturing:YES withRecordFaceCamera:YES viewPos:RECXViewPositionLeftTop withRecordStatus:YES statusViewPos:RECXViewPositionLeftTop];
    
//녹화개시해 10초 경과후에 녹화를 정지, OPENREC UI를 표시
dispatch_time_t stopTime = dispatch_time(DISPATCH_TIME_NOW, 10 * NSEC_PER_SEC);
dispatch_after(stopTime, dispatch_get_main_queue(), ^(void) {
    [OpenrecRecorder endCapturing];
    [OpenrecRecorder showVideoView];
});
```

또한 렌더링 처리 프레임 버퍼를 ​​바꿔넣기 위해 렌더링 처리를 할 drawInRect 함수의 처음에 아래의 코드를 추가하십시오.

```Objective-C
[OpenrecRecorder afterPresentRenderbuffer];
```

또한 drawInRect 함수의 마지막에 다음 코드를 구현합니다. 인수에는 인스턴스 변수에 정의한 `framebuffer`를 설정하십시오.

```Objective-C
[OpenrecRecorder beforePresentRenderbuffer:framebuffer];
```

실기에서 동작 시키면 어플리케이션 기동 후 자동으로 녹화를 개시합니다.

<img src="https://github.com/openrec/openrec-sdk/wiki/images/man047.png" width="300">

10초후 녹화가 종료되고 자동으로 OPENREC UI가 표시됩니다. 이 화면에서부터 사용자가 동영상을 업로드 할 수 있습니다.

<img src="https://github.com/openrec/openrec-sdk/wiki/images/man048.png" width="300">

<br/>

상기의 내용이 OPENREC SDK의 동작 확인을 간단히 실행하는 방법입니다. [녹화 처리의 구현](#5) 코드는 OPENREC SDK의 동작 확인을 간단하게 위한것 으로 실제로는 게임에 맞게 구현을 할 필요가 있습니다. OPENREC SDK를 최대한 활용하기 위해서는 아래의 링크를 참조하십시오.

* [기능 및 설정](Native-iOS-Settings-KO): OPENREC SDK에 포함 된 각 기능의 설명 및 구현 방법에 대해 설명합니다.

* [임베디드 디자인 가이드](Integration-Design-Guideline-KO): 게임 내에서 사용자에 녹화를 실시 공유를 위한 모범 사례에 대해 설명하고 있습니다.

* [Cocos2d-x iOS 샘플 프로젝트](Native-iOS-SampleProject-KO):OPENREC SDK를 이미 도입한 Cocos2d-x의 샘플 게임 프로젝트를 다운로드 할 수 있습니다. 게임에 OPENREC SDK도입시 참고하시기 바랍니다.