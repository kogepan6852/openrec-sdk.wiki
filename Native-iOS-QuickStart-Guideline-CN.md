# Native iOS 快速開始指南

- [開發者帳號的生成](#1)
- [下載SDK](#2)
- [安裝SDK](#3)
- [初期化處理](#4)
- [安裝動畫錄製](#5)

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

解壓下載好的Zip文件，會有以下2個文件。

* OPENREC.framework
* OPENRECResource.bundle

將此2個文件，如下圖所示，從file system拖出，放進Xcode的工程。

<img src="https://github.com/openrec/openrec-sdk/wiki/images/man049.png" width="600">

如下圖中，選擇對象工程，按`[Finish]`按鈕。

<img src="https://github.com/openrec/openrec-sdk/wiki/images/man050.png" width="600">

工程的TARGET設定->通過`「General」`的`「Linked Frameworks and Libraries」`，將以下library追加到Xcode之中。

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

如果已經追加了下述的library的話，推薦將之刪除。

* OpenAL.framework

Target為包括了iOS5系的iOS的情況下，請將以下framework的Status從`Required`改設為`Optional`。

* OPENREC.framework
* UIKit.framework

<img src="https://github.com/openrec/openrec-sdk/wiki/images/man051.png" width="600">


<a name="4"></a>

## 初期化處理

* 請導入以下的header file。

```Objective-C
#import <OPENREC/OpenrecRecorder.h>
```

* OpenGL View的設定

```Objective-C
[OpenrecRecorder initWithView:__glView eaglContext:__glView.context layer:(CAEAGLLayer*)__glView.layer];
```

* ViewController的設定

請對被設置在UIWindow裡的viewController進行設定。

```Objective-C
[OpenrecRecorder setParentViewController:viewController];
```

* SDK Key的設定

請設定在[開發者帳號的生成](#1)中獲取的SDK Key。

```Objective-C
[OpenrecRecorder setDeveloperKey:@"************************"];
```

**[注意]** SDK Key中分為**公開用**與**非公開用**兩種。在進行動作test的時候，請使用非公開用的SDK Key。公開發佈時請使用公開用的SDK Key。使用非公開用的SDK Key上傳到OPENREC服務器的動畫，在使用公開用的SDK Key的APP上不會被顯示。

**遊戲只對應橫向畫面時的追加安裝**

因為OPENREC SDK的畫面有一部分時縱向畫面，若遊戲只對應橫向畫面，可能導致OPENREC SDK的畫面無法正常顯示。針對於此，請完成下述追加安裝。

* 在AppDelegate.m 中完成下述追加安裝

```Objective-C
// 遊戲對應縱向畫面和橫向畫面
- (NSUInteger)application:(UIApplication *)application supportedInterfaceOrientationsForWindow:(UIWindow *)window {
    return (1 << UIInterfaceOrientationPortrait) | (1 << UIInterfaceOrientationLandscapeRight) | (1 << UIInterfaceOrientationLandscapeLeft);
}
```

* 在遊戲畫面中想顯示為橫向畫面的Controller中完成下述追加安裝

```Objective-C
- (NSUInteger) supportedInterfaceOrientations{
    /*
    遊戲只對應LandscapeRight時，返回值指定UIInterfaceOrientationMaskLandscapeRight，
    遊戲只對應LandscapeLeft時，返回值指定UIInterfaceOrientationMaskLandscapeLeft。
    */
    return UIInterfaceOrientationMaskLandscape;
}
```

<a name="5"></a>

## 安裝動畫錄製

通過組裝以下code，可以簡單地確認遊戲動畫的錄製和上傳的運作。以下code錄製了APP啓動後10秒內的遊戲動畫，並顯示用以preview和上傳所錄製動畫的OPENREC UI。

首先，將以下instance變數定義到安装了錄製處理的class。
```Objective-C
GLint framebuffer;
```

接著完成下述處理的安装。

```Objective-C
framebuffer=0;
glGetIntegerv(GL_FRAMEBUFFER_BINDING, &framebuffer);
[OpenrecRecorder createFramebuffer:framebuffer];
[OpenrecRecorder startCapturing:YES withRecordFaceCamera:YES viewPos:RECXViewPositionLeftTop withRecordStatus:YES statusViewPos:RECXViewPositionLeftTop];
    
// 錄製開始10秒以後，停止錄製，顯示OPENREC UI。
dispatch_time_t stopTime = dispatch_time(DISPATCH_TIME_NOW, 10 * NSEC_PER_SEC);
dispatch_after(stopTime, dispatch_get_main_queue(), ^(void) {
    [OpenrecRecorder endCapturing];
    [OpenrecRecorder showVideoView];
});
```

因為更換了繪畫處理frame buffer的緣故，請在進行繪畫處理的`drawInRect`函數的最初追加以下code。

```Objective-C
[OpenrecRecorder afterPresentRenderbuffer];
```

請在drawInRect函數的最後組長以下code。將參數設定為被定義到`framebuffer`的instance變數。

```Objective-C
[OpenrecRecorder beforePresentRenderbuffer:framebuffer];
```



在smart phone上運作，APP啓動後即自動開始錄製動畫。

<img src="https://github.com/openrec/openrec-sdk/wiki/images/man047.png" width="300">

10秒後，錄製結束，自動顯示OPENREC UI。從這個動畫開始，用戶即可上傳動畫。

<img src="https://github.com/openrec/openrec-sdk/wiki/images/man048.png" width="300">

<br/>

以上為確認OPENREC SDK動作的簡單方法。  
[安裝動畫錄製](#5)的code是專門用於對OPENREC SDK動作進行簡單確認的，所以需要根據實際遊戲的需求進行安裝。為了最大限度的活用OPENREC SDK，請務必閱讀以下鏈接。

* [機能與設定](Native-iOS-Settings-CN): 針對OPENREC SDK的各項機能的說明與安裝方法進行解說。

* [安裝設計指南](Integration-Design-Guideline-CN): 針對在遊戲中能促進用戶錄製動畫並分享的最佳方法進行解說。

* [Native iOS sample工程](Native-iOS-SampleProject-CN):可以下載已經安裝好OPENREC SDK的Native sample工程。請在將OPENREC SDK安裝進遊戲時用作參考。