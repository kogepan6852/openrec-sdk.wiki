# Cocos2d-x iOS Quick Start Guidelines

- [Sign up for OPENREC Developer](#1)
- [Download SDK](#2)
- [Install SDK](#3)
- [Init OPENREC SDK](#4)
- [Record Screen](#5)

----

Following and including OPENREC SDK as a instruction below, you can record your game screen, edit your movie, and upload to multi-platform.


<a name="1"></a>

## Sign up for OPENREC Developers

If you don't have Developer's account, sign up from OPENREC Developer's site.

* sign up at [OPENREC Developer's site](http://openrec.jp/developer/top)
* After Logging in to Developer's site, click the menu and register your apps from "Configure Apps". You can get SDK Key from the page.

<a name="2"></a>

## Download SDK

Logging in to Developer's site and click the "Supported SDK". Then, choose which platform you want on "Apply SDK " page. Our service will send you a url to download to your email.

<a name="3"></a>

## Install SDK

After downloading and unzipping file, there's a each version of Cocos2d-x folders. Name of folder is  ```OPENREC_cocos2d-x-[VERSIONS_OF_Cocos2d-x]_iOS_sdk_[OPENREC SDK_VERSION_NUMBER]```. Choose the version of the game is using.

<img src="https://github.com/openrec/openrec-sdk/wiki/images/man026.png" width="600">

Drag and drop `OPENREC.framework` and `OPENRECResource.bundle` into targeted Xcode project.

<img src="https://github.com/openrec/openrec-sdk/wiki/images/man027.png" width="600">

Click `[Finish]`.

<img src="https://github.com/openrec/openrec-sdk/wiki/images/man028.png" width="600">

Then, Add these libraries from `TARGETS SETTINGS -> General -> Linked Frameworks and Libraries` to Xcode.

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

If you've already adding these libraries, we recommend to delete them.

* OpenAL.framework

if you've already have target to iOS5, set framework Status from `Required` to `Optional`.

* OPENREC.framework
* UIKit.framework

<img src="https://github.com/openrec/openrec-sdk/wiki/images/man029.png" width="600">


<a name="4"></a>

## Init method

* Import a header files as below.

```Objective-C
#import <OPENREC/OpenrecRecorder.h>
#import <OPENREC/Openrec-C-Interface.h>
```

* OpenGL View Settings

```Objective-C
[OpenrecRecorder initWithView:__glView eaglContext:__glView.context layer:(CAEAGLLayer*)__glView.layer];
```

* ViewController Settings

Set a viewController in UIWindow as below.

```Objective-C
[OpenrecRecorder setParentViewController:viewController];
```

* SDK Key Settings.

Set a SDK key you got in [Sign up for OPENREC Developer](#1).

```Objective-C
[OpenrecRecorder setDeveloperKey:@"************************"];
```
**[Attention]** There are 2 keys (*public key and *private key) for SDK. Use private key when you're testing, and public key when you release app. If you used private key, OPENREC Server will NOT show you uploaded movie.

** If games only have landscape **

OPENREC SDK have portlait in some scene, so OPENREC SDK might not diplay in right way.
Add these method to avoid it.

* Add method below to AppController.mm 

```Objective-C
// adapt game to portrait and landscape
- (NSUInteger)application:(UIApplication *)application supportedInterfaceOrientationsForWindow:(UIWindow *)window {
    return (1 << UIInterfaceOrientationPortrait) | (1 << UIInterfaceOrientationLandscapeRight) | (1 << UIInterfaceOrientationLandscapeLeft);
}
```

* Add  method to RootViewController.mm add （The controller you want to play in landscape）

```Objective-C
- (NSUInteger) supportedInterfaceOrientations{
    /*
    If game is only aimed at LandscapeRight, set UIInterfaceOrientationMaskLandscapeRight in this argument.
    If game is only aimed at LandscaleLeft, set UIInterfaceOrientationMaskLandscapeLeft in this argument.
    */
    return UIInterfaceOrientationMaskLandscape;
}
```

<a name="5"></a>

## Recording method

Developers can test uploading and recording easily by adding a script below. This code represents recording 10 second of video game, and then show you OPENREC UI which is preview of the video.



```C++
// Recording
OPENREC_startRecording(true, true, RECXCameraStatusViewPositionLeftTop, true, RECXCameraStatusViewPositionRightTop);

// Record users video game for 10 second, and then shows uesr an OPENREC UI.
dispatch_time_t stopTime = dispatch_time(DISPATCH_TIME_NOW, 10 * NSEC_PER_SEC);
dispatch_after(stopTime, dispatch_get_main_queue(), ^(void) {
    OPENREC_stopRecording();
    OPENREC_showVideoView();
});
```

If you run this script on real machine, recroding will automatically start right after application launched.

<img src="https://github.com/openrec/openrec-sdk/wiki/images/man031.png" width="600">

After 10 second, recording will finish automatically and move to the next scene. From this new screen, users can upload a movie.

<img src="https://github.com/openrec/openrec-sdk/wiki/images/man032.png" width="600">

<br/>

This is the easy explanation to import SDK. [Record screen](#5) is just a example, so actually you need to tune up besides your game. To enhance your game by using OPENREC SDK, check these links.
* [Settings and Functions](Unity-Settings): Explains about OPENREC SDK's each function.

* [Cocos2d-x iOS Sample Projects](Cocos2dx-iOS-SampleProject): Developers can download sample project from here. Developers can refer from this projects while integrating SDK into your game.