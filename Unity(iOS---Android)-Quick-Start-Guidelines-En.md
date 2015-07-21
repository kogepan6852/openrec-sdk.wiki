# Unity(iOS + Android) Quick Start Guidelines

- [Sign up for OPENREC Developer](#1)
- [Download SDK](#2)
- [Install SDK](#3)
- [Add object as Prefab](#4)
- [Record screen and upload](#5)
- [How to build](#6)
  - [iOS](#6.1)
  - [Android](#6.2)

----

Following and including OPENREC SDK as a instruction below, you can capture your game screen, edit your movie, and upload to multi-platform.

<a name="1"></a>

## Sign up for OPENREC Developers

If you do not have Developer's account, sign up for OPENREC Developer's site.
* sign up at [OPENREC Developer's site](http://openrec.jp/developer/top)
* After Logging in to Developer's site, click the menu and register your apps from "Configure Apps". You can get SDK Key from the page.

<a name="2"></a>

## Download SDK
Log in to Developer's site and click the "Supported SDK". Then, choose which plat form you want on "Apply SDK " page. Our service will send you a url to download to your email.   

<a name="3"></a>

## Install SDK
First, unzip the File you've downloaded, and find `OpenRecSDK.unitypackage`.  
Second, Open your Unity.app and click `Assets -> Import Package -> Custom Package ...` from the menu. Then, Import the unitypackage you've downloaded.  
Before importing your package, confirm all items on the dialog.

<img src="https://github.com/openrec/openrec-sdk/wiki/images/man001.png" width="600">

<a name="4"></a>

## Add object as Prefab

After importing package, add ( `Scripts/OpenRec/RecordController` )Prefab to Hierarchy view of first scene on the game.

<img src="https://github.com/openrec/openrec-sdk/wiki/images/man002.png" width="600">

<a name="5"></a>

## Recording and Uploading

Developers can test uploading and recording easily by adding a (`Scripts/OpenRec/TestCapture`) Prefab to Hierarchy View.

<img src="https://github.com/openrec/openrec-sdk/wiki/images/man003.png" width="600">

Start recording button, stop recording button, and share button will automatically appears if developers adds `TestCapture` Prefab to a scene.   
Then, replace the parameter of `Scripts/OpenRec/OpenRecTest.cs` to the SDK key that you've got on [Sign up for OPENREC Developer](#1).


```c#
controller.setDeveloperKey("xxxxxxxxxxxxxxxxx");
```
**[Attention]** There are 2 keys (*public key and *private key) for SDK. Use private key when you're testing, and public key when you release app. If you used private key, OPENREC Server will NOT show your movie on the web.


<a name="6"></a>

## Build


Choose the platform you want to build ( [iOS](#6.1), [Android](#6.2) ), and as the example below.

<a name="6.1"></a>

### iOS

<a name="6.1.1"></a>

#### 1.Open Terminal.app

First, you open your terminal.app and enter this command. 

```Bash
$ sudo -E gem install xcodeproj -v 0.24.2
```  

If you got error like these, `"ERROR: Failed to build gem native extension"` 
your command line tool might not installed, so check this command.

```Bash
$ xcode-select --install
``` 

<a name="6.1.2"></a>

#### 2. Export as iOS Project

From the menu in Unity IDE, choose`Build Settings` from  `File -> Build Settings...` .
Make sure that there's check on the iOS platform. Then, push `[Build]` button.

<img src="https://github.com/openrec/openrec-sdk/wiki/images/man025.png" width="600">

<a name="6.2"></a>

### Android

<a name="6.2.1"></a>

#### 1. OPENREC SDK Dependency

OPENREC SDK have dependency on jar files below. If you have already imported these libs, make sure these library is newer.

- Libraries Required
    - android-support-v4.jar (revision 21.0.3)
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
    - library-1.0.9.jar(uses in volley)

If you are using these libraries in your project, select the libraries from  `Assets -> Plugins -> Android -> OPENRECLibrary -> libs` and delete them from your unity project.

<img src="https://github.com/openrec/openrec-sdk/wiki/images/man030.png" width="600">


<a name="6.2.2"></a>

#### 2. OPENREC-UI-Library AndroidManifest.xml settings

If your project includes Android Manifest.xml, delete these meta data

```
        <meta-data
            android:name="com.google.android.gms.version"
            android:value="@integer/google_play_services_version" />
```


in your Games `Assets -> Plugins -> Android -> OPENREC-UI-Library -> AndroidManifest.xml`


<a name="6.2.3"></a>

#### 3. Export as Android Project

From the menu in Unity IDE, open `Build Settings` from `File -> Build Settings...`.
Then, choose Android, Platform and `[Export]`.

<img src="https://github.com/openrec/openrec-sdk/wiki/images/man021.png" width="600">

<a name="6.2.4"></a>

#### 4. Import as OPENREC-UI-Library in Eclipse

Open the project you exported in Eclipse, and choose and import your Android project and OPENREC-UI-Library project from `File -> Import -> Android -> Existing Android Code Into Workspace`.

<img src="https://github.com/openrec/openrec-sdk/wiki/images/man022.png" width="600">  

<img src="https://github.com/openrec/openrec-sdk/wiki/images/man023.png" width="600">

after imported libraries, it will looks like this.

<img src="https://github.com/openrec/openrec-sdk/wiki/images/man024.png" width="300">

<a name="6.2.5"></a>

#### 5. AndroidManifest.xml

Before importing OPENREC into your application, change the setting like this.  `『android:hardwareAccelerated="true"』`

Also, if `android:value` doesn't exsist, add `android:value` , and make sure this tag will not buplicated. If you already have tags, make your `android:value` to true.

```xml
<meta-data android:name="unityplayer.ForwardNativeEventsToDalvik" android:value="true" />
```

<br/>

If you run on real machine, the recording button, pause button and share button will appear.  

<img src="https://github.com/openrec/openrec-sdk/wiki/images/man004.png" width="600">

<br/>

This is the easy explanation to import SDK. `TestCapture` prefab is a just example to check operations, so actually you need to tune up besides your game. To enhance your game by using OPENREC SDK, ckeck these links.

* [Settings and Functions](Unity-Settings): Explains about OPENREC SDK's each function.
