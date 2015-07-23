#Unity(iOS + Android) Setting and Function

- [Basic use of recording and uploading movies](#1)
  - [Recording](#1.1)
  - [Preview and share](#1.2)
  - [community UI](#1.3)
- [Set meta data](#2)
  - [Game title Setting](#2.1)
  - [Username Setting ](#2.2)
  - [Meta-tags Setting](#2.3)
- [Events](#3)
- [Sharing Settings](#4)
  - [Youtube](#4.1)
  - [niconico](#4.2)
- [Checking support](#5)

This document explains how to import OPENREC SDK.

**[Attention]** To share videos to niconico, you'll need "OAuth client ID". This procedures will take **about 1 week**, so we recommend early apply. Explains [Niconico](#4.2)


<a name="1"></a>

## How to record and upload videos

StartRecording method manipulates start and stop recording videos.

```C#
void StartRecording(bool needRecordAudio,bool needFaceCamera, RECXCaptureViewPosition cameraViewPosition,bool needRecordStatus, RECXCaptureViewPosition statusViewPosition);
void StopRecording();
```

ShowVideoView method is a User Interface that shows preview and shares the recorded vide. Upload will begin when users pushed the "Upload" Button.

```C#
void ShowVideoView();
```

<img src="https://github.com/openrec/openrec-sdk/wiki/images/man005.png" width="600">

These are the basic method to record and share videos. 
To run the method below, call ```GetInstance()``` static method of ```OpenRecCaptureController``` class as a singleton. From now here, we will call this singleton instance ```OpenRecCaptureController```  as a ```controller```.
 
  
```c#
OpenRecCaptureController controller = OpenRecCaptureController.GetInstance();
```

|Method|value|params|return|
|---|---|---|---|
|GetInstance()| Get a singloton instance of `OpenRecCaptureController`. |None|`OpenRecCaptureController`|

<a name="1.1"></a>

### Recording movies

Screen recording will begin by running ```StartRecording(bool, bool, RECXCaptureViewPosition, bool, RECXCaptureViewPosition)``` method.  

|method|value|params|return|
|---|---|---|---|
|StartRecording(bool, bool, RECXCaptureViewPosition, bool, RECXCaptureViewPosition)|Starts game recording|1. **bool** - `true`: start recording game screen and game BGM.  `false`: start recording games but without game BGM.<br/>2. **bool** - `true`: start recording selfiy by using inner camera. `false`: Without using inner camera <br/>3. **RECXCaptureViewPosition** - Set a initial position of selfy window, while playing video games.<br/>4. **bool** - `true`: Shows icon on the game screen while recording.<br/>5. **RECXCaptureViewPosition** - Set a initial position of icon on the game screen while recording. |None|

OPENREC SDK presents not only play and record games but also record yourself by using inner camera. In this document, we call this as a selfy.

<img src="https://github.com/openrec/openrec-sdk/wiki/images/man014.png" width="600">

`StartRecording` second and third arguments of this method will manipulate this selfy function.  
Selfy is enable while second arguments are true.  
Third arguments can set a vague position selfy window as below. Also, users can adjust the position of this window by just dragging.

|RECXCaptureViewPosition|value|
|---|---|
|RECXCaptureViewPositionLeftTop|upper-left|
|RECXCaptureViewPositionRightTop|upper-right|
|RECXCaptureViewPositionLeftBottom|bottom-left|
|RECXCaptureViewPositionRightBottom|bottom-right|
|RECXCaptureViewPositionTopCenter|upper-center|
|RECXCaptureViewPositionBottomCenter|bottom-center|
|RECXCaptureViewPositionLeftCenter|left-center|
|RECXCaptureViewPositionRightCenter|right-center|

`StartRecording` fourth and fifth argument represents the red blinking icon to show that the video game is recording. If you set the fourth argument ```true```, icon will appear. The fifth argument can set position of this icon. Value of this argument also must set by using ```RECXCaptureViewPosition```.

Recording will stop by using ```StopRecording()``` method.


|method|value|params|return|
|---|---|---|---|
|StopRecording()|Stop recording video games.|None|None|

<a name="1.2"></a>

### Preview and share the movie

`ShowVideoView()` ShowVideoView method is a User Interface that shows preview and shares the recorded video.

<img src="https://github.com/openrec/openrec-sdk/wiki/images/man005.png" width="600">

Before sharing the video, users can set the title and comment of this video.  
If users press the each SNS button, such as Facebook, Twitter, Youtube, or Niconico, each authorize popup will appear. when users pushed the uloead button, SDK will start to upload the OPENREC server. Facebook and Twitter will be shared after completing upload process. OPENREC Server will reupload when users want to upload to Youtube or Niconico.

In a screen as below, users can watch the preview before sharing videos. By tapping thumbnail, users can jump to this screen. Users can also trim or re-take selfy in this screen.

<img src="https://github.com/openrec/openrec-sdk/wiki/images/man006.png" width="600">


Make sure that the users are not on recording status while ```ShowMyPage()``` and `ShowVideoView()` method are running. Developers can easily check this status by ```IsRecording()```. OPENREC will enables users to edit videos, so that we will recomend to stop the game system sound. To stop or restart a game system sound, ```OnRecxUIShown``` and ```OnRecxUIHidden``` method might be easy to use it.

|method|value|params|return|
|---|---|---|---|
|IsRecording()|Check if OPENREC is recording the screen. |None|**bool** - `true`: is recording. `false`: is not recording.|
|ShowFaceCameraSetting()| Shows the dialog if users want to show their selfy video while playing video games.|None|None|
|ShowVideoView()| Edit and shows preview of the video that recorded most recently and shows the modal to share the video.|None|None|


These are the example when user shared a video to each SNS.
 
Users can set some "Comment" first. Users can also set a [Game title] (#2.1). of this video which can get the value by ```setMetaInfo(string)```. In the "game title",  the name of game registerd on [OPENREC Developer Site](http://openrec.jp/developer/top) will automatically placed.

* Facebook

<img src="https://github.com/openrec/openrec-sdk/wiki/images/man010.png" width="600">

* Twitter

<img src="https://github.com/openrec/openrec-sdk/wiki/images/man011.png" width="600">

* Youtube

<img src="https://github.com/openrec/openrec-sdk/wiki/images/man012.png" width="600">

* Niconico

<img src="https://github.com/openrec/openrec-sdk/wiki/images/man013.png" width="600">

<a name="1.3"></a>

### Community UI

There are two ways to jump to Community UI screen.
One is pushing the "watch video" button which appears when users pushed the "upload the video" button.
Second, running ```ShowMyPage()``` method.
In community UI screen, users can manage a movie that has been posted or watch a movie that the other user have shared.

|method|value|params|return|
|---|---|---|---|
|ShowMyPage()| Shows a modal that the video of other users is available.|None|None|

* Community UI Mypage

<img src="https://github.com/openrec/openrec-sdk/wiki/images/man008.png" width="300">

* Community UI Recorded Video Games.

<img src="https://github.com/openrec/openrec-sdk/wiki/images/man009.png" width="300">


<a name="2"></a>


## Setting a meta-data

Users can set a various meta-data onto a video.

<a name="2.1"></a>

### Setingt a title of video

Users can set a title of video. Read this ```setMetaInfo``` method **BEFORE** running ```ShowVideoView()```. We recommend to set a difficulty of the stage, score of the recordings, or some kind of data refer to the video. By the way, this users can edit this title before shareing the video. 　 

|method|value|params|return|
|---|---|---|---|
|setMetaInfo(string)|  This will appear as a default letters on the title of video.|**string** - Video title|None|

<a name="2.2"></a>

### Setting Username
Set a Username uses in commnunity site. Username will be displayed on author of the video, or on the comments. We recommend to use same username to the player name in games. ```ShowVideoView()``` and ```ShowMyPage()``` method uses post method to API server, so use these method after nickname has fixed.


|method|value|params|return|
|---|---|---|---|
|setNickname(string)|set a username uses in community site|**string** - username |none|

<a name="2.3"></a>

### Setting meta-tag
In the OPENREC community site, there's a search bar section. Users will be able to search this keywords.

|method|value|params|return|
|---|---|---|---|
|setMetaTags(string)| Set a meta-tags information to the video. These words are used as keywords to search a movies in community site. Users can set a data as many as user want.|None|

<a name="3"></a>

## Events
OPENREC SDK represents these event below.

|Event|Delegates |contents|
|---|---|---|
|OnStartedEvent|OnStartedEvent(object sender, EventArgs args)|This event will be active on start recording.|
|OnStoppedEvent|OnStoppedEvent(object sender, EventArgs args)|This event will be active on stop recroding.|
|OnRecxUIShown|OnRecxUIShown(object sender, EventArgs args)|```ShowVideoView()``` or ```ShowMyPage()``` event will be active on opening OPENREC UI.|
|OnRecxUIHidden|OnRecxUIHidden(object sender, EventArgs args)|This event will be active on closing OPENREC UI|
|OnRecxFaceCameraSettingShown|OnRecxFaceCameraSettingShown(object sender, EventArgs args)|This event will be active on opening camera settings.|
|OnRecxFaceCameraSettingHidden|OnRecxFaceCameraSettingHidden(object sender, EventArgs args)|This event will be active on closing camera settings.|

For example, good practice is to hadle a process that stops game system sound in ```OnRecxUIShown``` events, and restart in ```OnRecxUIHidden``` events. Here's sample codes.

```C#
public class OpenRecTest : MonoBehaviour {
  OpenRecCaptureController controller;

  void Awake() {
    if (OpenRecCaptureController.GetInstance () != null) {
      controller = OpenRecCaptureController.GetInstance();
      controller.OnRecxUIShown += OnRecxShown;
      controller.OnRecxUIHidden += OnRecxHidden;
    }
  }

  void OnDestroy() {
    controller.OnRecxUIShown -= OnRecxShown;
    controller.OnRecxUIHidden -= OnRecxHidden;
  }

  public void OnRecxShown(object sender, EventArgs args) {
    Debug.Log("OPENREC UI shown");
    // stop game BGM
    MyGameEngine.StopBGM();
  }

  public void OnRecxHidden(object sender, EventArgs args) {
    Debug.Log("OPENREC UI hidden");
    // restart game BGM
    MyGameEngine.PlayBGM();
  }
}
```

<a name="4"></a>

## Setting shares

By using OPENREC SDK, not only to share a videos on OPENREC community, but also share a videos to Facebook, Twitter, Youtube, Niconico. For some SNS, you need few settings to activate SNS.
<a name="4.1"></a>

###Youtube


**Preparations**

1. sha1 string which generated from keystore file on game apk. **uses command line
2. package name of the game
** This must be written on AndroidManifest.xml.

**Registeration in GoogleDeveloperConsole**

1. Access to [Google Developer Console](https://console.developers.google.com), and make new project.
2. Choose "APIs and auth" -> "APIs".
3. Enables your "YouTube Data API v3"
4. Choose "APIs and auth" -> "Credentials".
5. Choose Create new Client ID and configure
6. Use the data you've got on preparations and fill the items.

<a name="4.2"></a>

### Niconico
To share a video to Nicovideo, developers need "Niconico OAuth sysytem Client ID". Developers can this ID from [Niconico sdk page](https://secure.nicovideo.jp/form/sdk). Input your service data, check OPENREC SDK.
After getting client ID and secret ID, set an ID to ```setNiconicoInfo``` method.

|method|value|params|return|
|---|---|---|---|
|setNiconicoInfo(string, string, string) |set information for uploading to niconico|1. **string** - set a client ID of niconico SDK client ID<br/>2. **string** - set a secret ID of niconico.<br/>3. **string** - Please set a callback url of niconico to https&#58//www.openrec.tv/api/share/nv/callback . |None|

**[Attention]** "Niconico OAuth System Client ID" procedures will take **about 1 week**, so we recommend early apply.

<a name="5"></a>

## Support Check

This method can check the OS Version if user's device satisfies OPENREC SDK or not.
If you run this method, developers can download the filed that writted supported os.

```c#
controller.getSupportedDevicesList();
```  
Actually, developers can refer the data which we preserved, but this method allows you to refresh your file and get the latest data. So, we recommend to use this method.

By using this method, developers can check if user's device satisfies OPENREC SDK or not. So, developer need to get the user's device and discriminate if developers enables OPENREC SDK or not.


```c#
controller.isSupportTheDevice();
```
Return value is RECXSDKSupportedStatus and, these are classified to 3 patterns.

|RECXSDKSupportedStatus|contents|
|---|---|
|RECXSDKSupportedStatusNotSupported|OPENREC SDK status is not ready. We recommend to disable OPENREC SDK. |
|RECXSDKSupportedStatusSupported|OPENREC SDK status is ready.|
|RECXSDKSupportedStatusUnknown|OPENREC SDK status is unverified. Alert that recording function is not supported or disable OPENREC SDK. |

