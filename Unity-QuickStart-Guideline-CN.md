# Unity(iOS + Android) 快速開始指南

- [開發者帳號的生成](#1)
- [下載SDK](#2)
- [安裝SDK](#3)
- [追加Prefab](#4)
- [動畫錄像和上傳](#5)
- [Build](#6)
  - [iOS](#6.1)
  - [Android](#6.2)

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

解壓下載好的Zip文件，在解壓後文件夾中，有`OpenRecSDK.unitypackage`。請在Unity IDE上部的menu中，將package文件按照`Assets -> Import Package -> Custom Package...`的方式指定，導入Unity工程。  
在選定了需要導入的package文件時，會有以下的對話框彈出，請勾選所有項目，然後按`[Import]`鍵。

<img src="https://github.com/openrec/openrec-sdk/wiki/images/man001.png" width="600">

<a name="4"></a>

## 追加Prefab

在完成了package的導入之後，請將`Scripts/OpenRec/RecordController`Prefab追加到遊戲最開始的場景的Hierarchy View裡。

<img src="https://github.com/openrec/openrec-sdk/wiki/images/man002.png" width="600">

<a name="5"></a>

## 動畫錄像和上傳

將`Scripts/OpenRec/TestCapture`Prefab追加到上一步中加入了`RecordController`Prefab的場景的Hierarchy View裡，可以簡單地對動畫錄像和上傳的動作進行確認。  

<img src="https://github.com/openrec/openrec-sdk/wiki/images/man003.png" width="600">

追加`TestCapture`Prefab後，該場景中會被配置錄像的開始／停止，以及用於分享所錄製的動畫的按鈕。  
其後，在`Scripts/OpenRec/OpenRecTest.cs`中，將以下method的函數，置換為在[開發者帳號的生成](#1)中獲取的SDK Key。  

```c#
controller.setDeveloperKey("xxxxxxxxxxxxxxxxx");
```

**[注意]** SDK Key中分為**公開用**與**非公開用**兩種。在進行動作test的時候，請使用非公開用的SDK Key。公開發佈時請使用公開用的SDK Key。使用非公開用的SDK Key上傳到OPENREC服務器的動畫，在使用公開用的SDK Key的APP上不會被顯示。

<a name="6"></a>

## Build

根據不同平台([iOS](#6.1), [Android](#6.2))，分別按照下述順序進行Build。  

<a name="6.1"></a>

### iOS的Build

<a name="6.1.1"></a>

#### 1.　在terminal執行command

請在terminal執行下述command。

```Bash
$ sudo -E gem install xcodeproj -v 0.24.2
```  

在執行以上command時，如果出現`「ERROR: Failed to build gem native extension」`的error，則Xcode中未安裝command line tool的可能性很高，請執行下述command以安裝command line tool。

```Bash
$ xcode-select --install
```  

<a name="6.1.2"></a>

#### 2. iOS工程的導出

從Unity IDE上部的menu中，在`File -> Build Settings...`打開`Build Settings`頁面，在Platform裡選擇iOS，按下`[Build]`按鈕。

<img src="https://github.com/openrec/openrec-sdk/wiki/images/man025.png" width="600">

<a name="6.2"></a>

### Android的Build

<a name="6.2.1"></a>

#### 1. OPENREC SDK的依賴Library

OPENREC SDK依賴於下述外部Library。遊戲端的Eclipse工程既已使用了下表內的jar文件時，比較兩者的版本情況之後，請使用高版本的文件。

- 安裝所需的外部Library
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
    - library-1.0.9.jar(使用volley)

上述外部Library中，若最終使用遊戲端的Eclipse工程裡libs既存文件，請從Unity工程的`Assets -> Plugins -> Android -> OPENRECLibrary -> libs`的Library中將相對應的文件（版本較低的）刪除。

<img src="https://github.com/openrec/openrec-sdk/wiki/images/man030.png" width="600">


<a name="6.2.2"></a>

#### 2. OPENREC-UI-Library中的AndroidManifest.xml設定

遊戲端的AndroidManifest.xml中包涵以下記述時，請在Assets->Plugins->Android->OPENREC-UI-Library->AndroidManifest.xml中刪除以下記述。
```
        <meta-data
            android:name="com.google.android.gms.version"
            android:value="@integer/google_play_services_version" />
```

<a name="6.2.3"></a>

#### 3. Android工程的導出

從Unity IDE上部的menu中，在`File -> Build Settings...`打開`Build Settings`頁面，在Platform裡選擇Android，按下`[Export]`按鈕。

<img src="https://github.com/openrec/openrec-sdk/wiki/images/man021.png" width="600">

<a name="6.2.4"></a>

#### 4. 在Eclipse導入OPENREC-UI-Library工程

用Eclipse打開導入的工程，在`File -> Import -> Android -> Existing Android Code Into Workspace`裡，將導出的Andorid工程和OPENREC-UI-Library工程分別導入。

<img src="https://github.com/openrec/openrec-sdk/wiki/images/man022.png" width="600">  

<img src="https://github.com/openrec/openrec-sdk/wiki/images/man023.png" width="600">

導入後如下。

<img src="https://github.com/openrec/openrec-sdk/wiki/images/man024.png" width="300">

<a name="6.2.5"></a>

#### 5. AndroidManifest.xml的設定

請對安裝了OPENREC的遊戲application，進行`『android:hardwareAccelerated="true"』`的flag設定。  

同時，請追加以下tag。若tag既已存在，`android:value`表示為`false`時，請將之改為`true`。
```xml
<meta-data android:name="unityplayer.ForwardNativeEventsToDalvik" android:value="true" />
```

<br/>

在smart phone上實際啓動，則會如下顯示出錄像的開始／停止，以及用於分享所錄製的動畫的按鈕。  

<img src="https://github.com/openrec/openrec-sdk/wiki/images/man004.png" width="600">

<br/>

以上為確認OPENREC SDK動作的簡單方法。因為`TestCapture`Prefab是專門用於對OPENREC SDK動作進行簡單確認的，所以需要根據實際遊戲的需求進行安裝。為了最大限度的活用OPENREC SDK，請務必閱讀以下鏈接。  

* [機能與設定](Unity-Settings-CN): 針對OPENREC SDK的各項機能的說明與安裝方法進行解說。

* [安裝設計指南](Integration-Design-Guideline-CN): 針對在遊戲中能促進用戶錄製動畫並分享的最佳方法進行解說。
