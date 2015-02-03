#Cocos2d-x iOS 機能與設定

- [錄製動畫和上傳的基礎設定](#1)
  - [錄製動畫](#1.1)
  - [動畫的preview和分享](#1.2)
  - [community UI](#1.3)
- [meta data的設定](#2)
  - [動畫title的設定](#2.1)
  - [nickname的設定](#2.2)
  - [meta tag的設定](#2.3)
- [Event](#3)
- [Share的設定](#4)
  - [niconico動畫](#4.1)
- [Support Check](#5)

本文檔旨在對導入OPENREC SDK所需的作業予以說明。  

<a name="1"></a>

##錄製動畫和上傳的基礎設定	

以下的method控制錄製的開始和停止。   

```C++
void OPENREC_startRecording(bool needRecordAudio,bool needFaceCamera, RECXCameraStatusViewPosition cameraViewPosition,bool needRecordStatus, RECXCameraStatusViewPosition statusViewPosition);
void OPENREC_stopRecording();
```

錄製的動畫，通過以下method表示的UI來share。按「投稿動畫」按鈕後開始動畫的上傳。

```C++
void OPENREC_showVideoView();
```

<img src="https://github.com/openrec/openrec-sdk/wiki/images/man005.png" width="600">

以上為錄製動畫後實現share動畫所需的最低限的method。下一項中對各method的使用方法進行說明。  

為了使用之後說明的OPENREC SDK的method，請import以下的header file。

```Objective-C
#import <OPENREC/OpenrecRecorder.h>
#import <OPENREC/Openrec-C-Interface.h>
```

<a name="1.1"></a>

###錄製動畫

遊戲動畫的錄製由```OPENREC_startRecording```開始。  

|method|內容|parameter|返回值|
|---|---|---|---|
|void OPENREC_startRecording(bool needRecordAudio,bool needFaceCamera, RECXCameraStatusViewPosition cameraViewPosition,bool needRecordStatus, RECXCameraStatusViewPosition statusViewPosition)|開始遊戲動畫錄製的處理。|1. **needRecordAudio** - `true`: 錄製遊戲畫面和遊戲音效。 `false`: 只錄製遊戲畫面，不錄製遊戲音效。<br/>2. **needFaceCamera** - `true`: 在玩遊戲時進行視頻自拍。 `false`: 不進行視頻自拍。<br/>3. **cameraViewPosition** - 遊戲中進行視頻自拍時，設定自拍鏡頭wipe的初始位置。<br/>4. **needRecordStatus** - `YES`: 將表示正在錄製中的icon換成遊戲畫面。<br/>5. **statusViewPosition** - 設置表示正在錄製中的icon的位置。|無|

OPENREC SDK能在遊戲進行的同時，使用戶能夠利用smart phone的front camera錄製自己玩遊戲的樣子。在此document中，將此機能稱呼作視頻自拍機能。  

<img src="https://github.com/openrec/openrec-sdk/wiki/images/man014.png" width="600">

`OPENREC_startRecording`method的第二和第三個argument是用以控制視頻自拍機能的。  
通過將第二個argument設為```ture``，來完成視頻自拍機能的有效化。  
第三個argument用來設定表示視頻自拍中用戶自身的object（下文中稱作wipe）在遊戲畫面上的位置。可以設置下述四種位置。此外，在視頻自拍中，用戶可以拖曳wipe以實現位置調整。

|RECXCameraStatusViewPosition|內容|
|---|---|
|RECXCameraStatusViewPositionLeftTop|左上|
|RECXCameraStatusViewPositionRightTop|右上|
|RECXCameraStatusViewPositionLeftBottom|左下|
|RECXCameraStatusViewPositionRightBottom|右下|
|RECXCameraStatusViewPositionTopCenter|中間上方|
|RECXCameraStatusViewPositionBottomCenter|中間下方|
|RECXCameraStatusViewPositionLeftCenter|左邊中間|
|RECXCameraStatusViewPositionRightCenter|右邊中間|

`OPENREC_startRecording()`method第四和第五個argument是用來控制讓用戶知道遊戲進行中正在錄製動畫的紅色的閃爍icon的。通過將第四個argument設為```ture```來顯示icon。第五個argument用來設定這個icon在畫面上的顯示位置。可以設定的值為上述的```RECXCameraStatusViewPosition```。  
  
停止錄製由```OPENREC_stopRecording()```method執行。

|method|內容|parameter|返回值|
|---|---|---|---|
|+ (void)endCapturing|停止遊戲的錄製處理。|無|無|

**バックグラウンド移行時や他アプリケーションの割り込み時に録画を終了する処理の設定**

**在跳轉background或者被其APP打斷的情況下，關於讓錄製停止的設定**

在錄製過程中，從APP跳轉到background或者有電話進來被打斷時，需要停止錄製。為了在上述的時點能使錄製自動停止，請在`AppController.mm`的`applicationWillResignActive:`中執行以下method。雖然這個method的機能和停止錄製的```OPENREC_stopRecording()```一樣，但為了實現在從app跳轉到background或者有電話進來被打斷時也能停止錄製，background task的啓動時點不一樣。

```C++
- (void)applicationWillResignActive:(UIApplication *)application {
  OPENREC_applicationWillResignActive();
}
```

<a name="1.2"></a>

###動畫的preview和share

通過`OPENREC_showVideoView()`method，可以顯示出用於preview和share最新錄製的動畫的UI。  

<img src="https://github.com/openrec/openrec-sdk/wiki/images/man005.png" width="600">

在分享動畫之前，用戶可以在此頁面編輯動畫的title或comment。  
分別按下Facebook、Twitter、Youtube、niconico的按鈕，會顯示出各自的認證頁面。
頁面右下方有「投稿動畫」的按鈕，按此按鈕即開始向OPENREC的服務器上傳動畫。Facebook和Twitter，向OPENREC服務器的上傳完畢後，動畫即被share。Youtube和niconico，向OPENREC服務器的上傳完畢後，依次開始向Youtube和niconico上傳。

在以下頁面中，用戶可以在share錄製的動畫之前preview該動畫。點擊上述頁面的thumbnail部分，即可跳轉至本頁面。在本頁面可以編輯所錄製的動畫，並可重新錄製視頻自拍部分。

<img src="https://github.com/openrec/openrec-sdk/wiki/images/man006.png" width="600">

請在執行`OPENREC_showVideoView()`method和[見下文](#1.3)```OPENREC_showMyPage()```method時，確認了並未在錄製之後執行以下method。要確認是否正在錄製録画中，只需確認```OPENREC_IsRecording()```method的返回值是不是```false```即可。  
此外，考慮到會有在OPENREC的UI中播放動畫的情況，顯示OPENREC的UI時，推薦將遊戲端的音效關閉再安裝。關於遊戲端音效的停止和打開，請參照[見下文](#3)的callback```recxShown```和```recxHidden```。

|method|內容|parameter|返回值|
|---|---|---|---|
|bool OPENREC_IsRecording()|確認OPENREC是否正在錄製動畫。|無|`YES`: 正在錄製。 `NO`: 未在錄製。|
|void OPENREC_showFaceCameraSetting()|遊戲進行中，顯示能夠對含視頻自拍wipe進行選擇的對話框。|無|無|
|void OPENREC_showVideoView()|可對最新錄製的動畫進行preview和編輯，以modal顯示用以share動畫的UI。|無|無|

以下為將動畫share到Facebook、Twitter、Youtube、niconico動畫時的示例。  
下述的Screen Short中的「動畫comment」裡，用戶在share動畫時輸入的comment也被設定在其中。「動畫title」裡，在[見下文](#2.1)```OPENREC_setMetaInfo()```中設定好的動畫title被設定在其中。「game title」裡，在[OPENREC Developerサイト](http://openrec.jp/developer/top)完成登錄的game title名被設定在其中。

* Facebook

<img src="https://github.com/openrec/openrec-sdk/wiki/images/man010.png" width="600">

* Twitter

<img src="https://github.com/openrec/openrec-sdk/wiki/images/man011.png" width="600">

* Youtube

<img src="https://github.com/openrec/openrec-sdk/wiki/images/man012.png" width="600">

* niconico動畫

<img src="https://github.com/openrec/openrec-sdk/wiki/images/man013.png" width="600">

<a name="1.3"></a>

###Community UI

按完上述的「投稿動畫」按鈕之後會跳出一個popup，點擊popup裡的「看動畫」按鈕，即執行```OPENREC_showMyPage()```method，跳轉到Community UI頁面。在Community UI中，用戶可以對已經投稿了的動畫進行管理，也可以看到其他用戶share的動畫。

|method|內容|parameter|返回值|
|---|---|---|---|
|+ (void)showMyPage|以modal顯示能夠看其他用戶share的play動畫的UI。|無|無|

* Community UI my page

<img src="https://github.com/openrec/openrec-sdk/wiki/images/man008.png" width="300">

* Community UI play動畫

<img src="https://github.com/openrec/openrec-sdk/wiki/images/man009.png" width="300">


<a name="2"></a>

##meta data的設定

OPENREC SDK可以給錄製的動畫添加各種meta data。

<a name="2.1"></a>

###動畫title的設定
設定所錄製的動畫的title。此method的設定請在執行```[OpenrecRecorder showVideoView]```method之前完成。推薦在動畫title裡，添加錄製時的stage名稱，難易度，以及score等情報。此外，在share動畫之前，用戶可以編輯動畫title。

|method|內容|parameter|返回值|
|---|---|---|---|
|+ (void)setMetaInfo:(NSString *)_metaInfo|在動畫投稿頁面的title部分作為初始文字而顯示。|**_metaInfo** - 動畫title string|無|

<a name="2.2"></a>

###nickname的設定
設定在OPENREC SDK內的community中使用的nickname。設定的nickname會在被share的動畫的投稿人處，或對動畫提交comment等處被顯示。在此method設定的string，推薦在game內顯示的玩家的nickname。此外，向OPENREC服務器提出的nickname的更新用API的request，因在執行```[OpenrecRecorder showVideoView]```method或```[OpenrecRecorder showMyPage]```methodの時被發送的緣故，在執行這些method之前，請在以下的method中設置nickmame。

|method|內容|parameter|返回值|
|---|---|---|---|
|+ (void)setNickname:(NSString *)_setNickname|設定用戶投稿的nickname。|**_setNickname** - nickname string|無|

<a name="2.3"></a>

###meta tag的設定
OPENREC的Community UI的動畫一覽，具備動畫檢索的機能。用戶輸入的key word，會檢索通過以下的method設定的tag情報一致的動畫，並在頁面上顯示出來。

|method|內容|parameter|返回值|
|---|---|---|---|
|+ (void) setMetaTags:(NSString *) _metaTags|設定動畫的tag情報。檢索動畫時，作為key word情報使用。半形space標點符號無論多少個都可以設定。|**_metaTags** - tag情報string|無|

<a name="3"></a>

##callback
OPENREC SDK提供了各種callback method。這些callback method在`<OPENREC/OpenrecRecorder.h>`的`RecxDelegate`protocol中被定義。要使用這些callback，需在以下method中，對採用了`RecxDelegate`的class的instance進行設定。

|method|內容|parameter|返回值|
|---|---|---|---|
|+ (void)setDelegate:(id<RecxDelegate>)delegate|採用了`RecxDelegate`class的instance|無|

以下為callback method的一覽。

|callback method|內容|
|---|---|
|- (void)recxShown|錄製開始時被通知。|
|- (void)recxHidden|錄製結束時被通知。|
|- (void)recxRecordingStarted|```[OpenrecRecorder showVideoView]```method或者```[OpenrecRecorder showMyPage]```method打開OPENREC UI時被通知。|
|- (void)recxRecordingStopped|關閉OPENREC UI時被通知。|
|- (void)recxFaceCameraSettingShown|camera設定UI打開時被通知。|
|- (void)recxFaceCameraSettingHidden:(NSNumber*)needRecordFaceCamera|camera設定UI關閉時被通知。**needRecordFaceCamera**的值，在camera設定UI選擇「只有錄製」を時為`@NO`，選擇「錄製＋視頻自拍」時為`@YES`。|

作為活用Event的方法之一，可將打開OPENREC UI時的停止遊戲端音效的處理在```recxShown```callback內執行，將關閉OPENREC UI時再次打開遊戲端音效的處理在```recxHidden```callback內執行。以下為安裝示例。    

```Objective-C
- (void)recxShown {
    NSLog(@"OPENREC UI shown");
    // 遊戲音效停止
    [[MyGameAudioEngine sharedEngine] pauseBGM];
}

- (void)recxHidden {
    NSLog(@"OPENREC UI hidden");
    // 遊戲音效打開
    [[MyGameAudioEngine sharedEngine] resumeBGM];
}
```

<a name="4"></a>

##Share的設定	

OPENREC SDK並不只是將錄製的動畫share到OPENREC內部的service，也可面向各種SNS進行share操作。可將動畫share到Facebook、Twitter、Youtube、niconico動畫。其中一部分SNS，要使share機能有效化，必須首先完成下述設定。

<a name="4.1"></a>

###Niconico動畫

要將動畫share到niconico動畫，需要「niconico OAuth system的client ID」。請在多玩國株式會社[niconico smart phone SDK的guide page](http://info.nicovideo.jp/sdk/)裡，通過「3.作成niconico OAuth system的client ID」完成發行手續。登錄form的「所利用的SDK service」的「他社SDK」中，在「利用SDK」裡選擇「OPENREC SDK」。而後請將將發行的client ID和client secret設定進```OPENREC_setNiconicoInfo```method中。  

|method|內容|parameter|返回值|
|---|---|---|---|
|+ (void)setNiconicoInfo:(NSString *) _clientId userName:(NSString*)_clientSecret niconicoRedirectUrl:(NSString *)_redirectUrl;|設定用於niconico投稿的情報。|1. **_clientId** - 設定niconico的client ID。<br/>2. **string** - 設定niconico的client secret。<br/>3. **_redirectUrl** - 設定niconico的callback URL。請設定任意的URL string。|無|

**[注意]**「niconico OAuth system的client ID」，其發行手續需要約一周時間左右的時間，請儘早申請。

<a name="5"></a>

##Support Check	
能夠確認運行中的device・OS版本，是否屬於支持OPENREC SDK機能正常動作的環境。  
  
首先，執行以下method，下載記錄有device・OS版本的支持範圍的文件。

```C++
OPENREC_getSupportedDevicesList();
```  

雖然不執行上述method，也能參照事先保存在OPENREC SDK的管理文件，但執行上述method能使管理文件更新到最新的狀態，所以推薦執行上述method。  

通過下述method，可確認正在運行的device和OS版本是否支持OPENREC SDK。根據返回值，可判斷OPENREC SDK的機能是否有效。

```C++
OPENREC_isSupportTheDevice();
```  

return type是RECXSDKSupportedStatus，可以分為以下三類。

|RECXSDKSupportedStatus|內容|
|---|---|
|RECXSDKSupportedStatusNotSupported|判斷為OPENREC SDK無法運作的環境，請將OPENREC SDK機能無效化。|
|RECXSDKSupportedStatusSupported|OPENREC SDK正常運作，是敝公司已經確認完畢的環境。|
|RECXSDKSupportedStatusUnknown|敝公司尚未就OPENREC SDK是否正常運作進行確認的Device・OS。請在頁面中顯示不保證OPENREC SDK機能正常運作的alert message，或者將OPENREC SDK機能無效化。|




