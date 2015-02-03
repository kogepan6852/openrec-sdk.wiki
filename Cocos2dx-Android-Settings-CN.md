#Cocos2d-x Android 機能與設定

- [錄製動畫和上傳的基礎設定](#1)
  - [錄製動畫](#1.1)
  - [動畫的preview和分享](#1.2)
  - [community UI](#1.3)
- [meta data的設定](#2)
  - [動畫title的設定](#2.1)
  - [nickname的設定](#2.2)
  - [meta tag的設定](#2.3)
- [callback](#3)
- [Share的設定](#4)
  - [Youtube](#4.1)
  - [niconico動畫](#4.2)
- [Support Check](#5)

本文檔旨在對導入OPENREC SDK所需的作業予以說明。  

<a name="1"></a>

##錄製動畫和上傳的基礎設定	

以下的method控制錄製的開始和停止。 
  
```Java
void startRecording(boolean needRecordAudio, boolean needFaceCamera, int cameraViewPosition, boolean needRecordStatus, int statusViewPosition);
void stopRecording();
```

錄製的動畫，通過以下method表示的UI來share。按「投稿動畫」按鈕後開始動畫的上傳。

```Java
void showVideoView();
```

<img src="https://github.com/openrec/openrec-sdk/wiki/images/android/ss004.png" width="300">

以上為錄製動畫後實現share動畫所需的最低限的method。下一項中對各method的使用方法進行說明。   

###動画の録画

遊戲動畫的錄製由

```Java
void startRecording(boolean needRecordAudio,　boolean needFaceCamera, int cameraViewPosition, boolean needRecordStatus, int statusViewPosition);
```
開始。  

|method|內容|parameter|返回值|
|---|---|---|---|
|startRecording(boolean needRecordAudio,　boolean needFaceCamera, int cameraViewPosition, boolean needRecordStatus, int statusViewPosition)|開始遊戲動畫錄製的處理。|1. **needRecordAudio** - `true`: 錄製遊戲畫面和遊戲音效。 `false`: 只錄製遊戲畫面，不錄製遊戲音效。<br/>2. **needFaceCamera** - `true`: 在玩遊戲時進行視頻自拍。 `false`: 不進行視頻自拍。<br/>3. **cameraViewPosition** - 遊戲中進行視頻自拍時，設定自拍鏡頭wipe的初始位置。<br/>4. **needRecordStatus** - `YES`: 將表示正在錄製中的icon換成遊戲畫面。<br/>5. **statusViewPosition** - 設置表示正在錄製中的icon的位置。|無|

OPENREC SDK能在遊戲進行的同時，使用戶能夠利用smart phone的front camera錄製自己玩遊戲的樣子。在此document中，將此機能稱呼作視頻自拍機能。   

<img src="https://github.com/openrec/openrec-sdk/wiki/images/android/ss005.png" width="300">

`startRecording`method的第二和第三個argument是用以控制視頻自拍機能的。  
通過將第二個argument設為```ture``，來完成視頻自拍機能的有效化。  
第三個argument用來設定表示視頻自拍中用戶自身的object（下文中稱作wipe）在遊戲畫面上的位置。可以設置下述四種位置。此外，在視頻自拍中，用戶可以拖曳wipe以實現位置調整。

cameraViewPosition和statusViewPosition的值|表示位置|
---------------------|-------------|
0|左上|
1|右上|
2|左下|
3|右下|
4|中間上方|
5|中間下方|
6|左邊中間|
7|右邊中間|  

`startRecording`method第四和第五個argument是用來控制讓用戶知道遊戲進行中正在錄製動畫的紅色的閃爍icon的。通過將第四個argument設為```ture```來顯示icon。第五個argument用來設定這個icon在畫面上的顯示位置。可以設定的值為上述的```statusViewPosition```。  
  
停止錄製由```stopRecording()```method執行。

|method|內容|parameter|返回值|
|---|---|---|---|
|stopRecording()|停止遊戲的錄製處理。|無|無|

<a name="1.2"></a>

###動畫的preview和share

通過`showVideoView()`method，可以顯示出用於preview和share最新錄製的動畫的UI。  

<img src="https://github.com/openrec/openrec-sdk/wiki/images/android/ss004.png" width="300">

在分享動畫之前，用戶可以在此頁面編輯動畫的title或comment。  
分別按下Facebook、Twitter、Youtube、niconico的按鈕，會顯示出各自的認證頁面。
頁面右下方有「投稿動畫」的按鈕，按此按鈕即開始向OPENREC的服務器上傳動畫。Facebook和Twitter，向OPENREC服務器的上傳完畢後，動畫即被share。Youtube和niconico，向OPENREC服務器的上傳完畢後，依次開始向Youtube和niconico上傳。

在以下頁面中，用戶可以在share錄製的動畫之前preview該動畫。點擊上述頁面的thumbnail部分，即可跳轉至本頁面。在本頁面可以編輯所錄製的動畫，並可重新錄製視頻自拍部分。

<img src="https://github.com/openrec/openrec-sdk/wiki/images/android/ss006.png" width="300">

請在執行`showVideoView()`method和[後述](#1.3)```showHomePage()```method時，確認了並未在錄製之後執行以下method。要確認是否正在錄製録画中，只需確認```isRecording()```method的返回值是不是```false```即可。  
此外，考慮到會有在OPENREC的UI中播放動畫的情況，顯示OPENREC的UI時，推薦將遊戲端的音效關閉再安裝。關於遊戲端音效的停止和打開，請參照[見下文](#3)的callback```recxShown```和```recxHidden```。

|method|內容|parameter|返回值|
|---|---|---|---|
|isRecording()|確認OPENREC是否正在錄製動畫。|無|**bool** - `true`: 正在錄製。 `false`: 未在錄製。|
|showFaceCameraSetting()|遊戲進行中，顯示能夠對含視頻自拍wipe進行選擇的對話框。|無|無|
|showVideoView()|可對最新錄製的動畫進行preview和編輯，以modal顯示用以share動畫的UI。|無|無|

以下為將動畫share到Facebook、Twitter、Youtube、niconico動畫時的示例。  
下述的Screen Short中的「動畫comment」裡，用戶在share動畫時輸入的comment也被設定在其中。「動畫title」裡，在[見下文](#2.1)```setMetaInfo(string)```中設定好的動畫title被設定在其中。「game title」裡，在[OPENREC Developerサイト](http://openrec.jp/developer/top)完成登錄的game title名被設定在其中。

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

按完上述的「投稿動畫」按鈕之後會跳出一個popup，點擊popup裡的「看動畫」按鈕，即執行```showHomePage()```method，跳轉到Community UI頁面。在Community UI中，用戶可以對已經投稿了的動畫進行管理，也可以看到其他用戶share的動畫。

|method|內容|parameter|返回值|
|---|---|---|---|
|showHomePage()|以modal顯示能夠看其他用戶share的play動畫的UI。|無|無|

* Community UI my page

<img src="https://github.com/openrec/openrec-sdk/wiki/images/android/ss007.png" width="300">

* Community UI play動畫

<img src="https://github.com/openrec/openrec-sdk/wiki/images/android/ss008.png" width="300">


<a name="2"></a>

##meta data的設定

OPENREC SDK可以給錄製的動畫添加各種meta data。

<a name="2.1"></a>

###動画タイトルの設定

設定所錄製的動畫的title。此method的設定請在執行```showVideoView()```method之前完成。推薦在動畫title裡，添加錄製時的stage名稱，難易度，以及score等情報。此外，在share動畫之前，用戶可以編輯動畫title。

|method|內容|parameter|返回值|
|---|---|---|---|
|setMetaInfo(String metaInfo)|在動畫投稿頁面的title部分作為初始文字而顯示。|**_metaInfo** - 動畫title string|無|

<a name="2.2"></a>

###nickname的設定

設定在OPENREC SDK內的community中使用的nickname。設定的nickname會在被share的動畫的投稿人處，或對動畫提交comment等處被顯示。在此method設定的string，推薦在game內顯示的玩家的nickname。此外，向OPENREC服務器提出的nickname的更新用API的request，因在執行```showVideoView()```method或```showHomePage()```methodの時被發送的緣故，在執行這些method之前，請在以下的method中設置nickmame。

|method|內容|parameter|返回值|
|---|---|---|---|
|void setNickname(String nickname)|設定用戶投稿的nickname。|**nickname** - nickname string|無|

<a name="2.3"></a>

###meta tag的設定

OPENREC的Community UI的動畫一覽，具備動畫檢索的機能。用戶輸入的key word，會檢索通過以下的method設定的tag情報一致的動畫，並在頁面上顯示出來。

|method|內容|parameter|返回值|
|---|---|---|---|
|setMetaTags(String metaTags)|設定動畫的tag情報。檢索動畫時，作為key word情報使用。半形space標點符號無論多少個都可以設定。|**metaTags** - tag情報string|無|

<a name="3"></a>

##callback

OPENREC SDK通過以下的Listener(RecxListener)提供callback。

|被callback的method|內容|
|---|---|
|recxShown|通過```showVideoView()```method或者```showHomePage()```method打開OPENREC UI時被通知。|
|recxHidden|OPENREC UI關閉時被通知。|
|recxFaceCameraSettingShown|camera設定UI打開時被通知。|
|recxFaceCameraSettingHidden|camera設定UI關閉時被通知。|

作為活用Event的方法之一，可將打開OPENREC UI時的停止遊戲端音效的處理在```recxShown```callback內執行，將關閉OPENREC UI時再次打開遊戲端音效的處理在```recxHidden```callback內執行。以下為安裝示例。  

```Java
Openrec.setRecxListener(new RecxListener() {
	
	@Override
	public void recxShown() {
		Log.i("openrec", "------------recxShown--------------");
		// 遊戲音效停止
	}
	
	@Override
	public void recxHidden() {
		Log.i("openrec", "-------------recxHidden--------------");
		// 遊戲音效打開
	}
}
```


<a name="4"></a>

##Share的設定	

OPENREC SDK並不只是將錄製的動畫share到OPENREC內部的service，也可面向各種SNS進行share操作。可將動畫share到Facebook、Twitter、Youtube、niconico動畫。其中一部分SNS，要使share機能有效化，必須首先完成下述設定。

<a name="4.1"></a>

###Youtube

在Android APP上錄製的動畫share到Youtube時，需要首先完成以下設定。

**事前準備**

1. 從作成遊戲的apkfile時使用的keystorefile生成了sha1  
此處由command生成。
2. 遊戲的package名  
此處為AndroidManifest.xml內的package中的指定項目。

**在GoogleDeveloperConsole上的登錄內容**

1. 在[Google Developer Console](https://console.developers.google.com)作成人意的project。
2. 「API和認證」section裡選擇「API」。
3. 使「YouTube Data API v3」有效化。
4. 「API和認證」section裡選擇「認證情報」。
5. 選擇「作成新client ID」按鈕。
6. 參照事前準備1,2，完成項目填寫。

<a name="4.2"></a>

###niconico動畫

要將動畫share到niconico動畫，需要「niconico OAuth system的client ID」。請在多玩國株式會社[niconico smart phone SDK的guide page](http://info.nicovideo.jp/sdk/)裡，通過「3.作成niconico OAuth system的client ID」完成發行手續。登錄form的「所利用的SDK service」的「他社SDK」中，在「利用SDK」裡選擇「OPENREC SDK」。而後請將將發行的client ID和client secret設定進```setNiconicoInfo(string, string, string)```method中。  

|method|內容|parameter|返回值|
|---|---|---|---|
|void setNiconicoInfo(String clientId, String clientSecret, String redirectUrl)|設定用於niconico投稿的情報。|1. **clientId** - 設定niconico的client ID。<br/>2. **clientSecret** - 設定niconico的client secret。<br/>3. **redirectUrl** - 設定niconico的callback URL。請設定任意的URL string。|無|

**[注意]**「niconico OAuth system的client ID」，其發行手續需要約一周時間左右的時間，請儘早申請。

<a name="5"></a>

##Support Check
能夠確認運行中的device・OS版本，是否屬於支持OPENREC SDK機能正常動作的環境。   
通過下述method，可確認正在運行的device和OS版本是否支持OPENREC SDK。根據返回值，可判斷OPENREC SDK的機能是否有效。

```Java
int isSupported();
```

返回值可以分為以下三類。

|返回值|說明|
|---|---|
|Openrec.BLACK_LIST_DEVICE|判斷為OPENREC SDK無法運作的環境，請將OPENREC SDK機能無效化。|
|Openrec.WHITE_LIST_DEVICE|OPENREC SDK正常運作，是敝公司已經確認完畢的環境。|
|Openrec.BOTH_NO|敝公司尚未就OPENREC SDK是否正常運作進行確認的Device・OS。請在頁面中顯示不保證OPENREC SDK機能正常運作的alert message，或者將OPENREC SDK機能無效化。|
