# Unity(iOS + Android) クイックスタートガイド

- [開発者用アカウントの作成](#1)
- [SDKのダウンロード](#2)
- [SDKのインストール](#3)
- [Prefabの追加](#4)
- [動画の録画とアップロード](#5)
- [ビルド](#6)
  - [iOS](#6.1)
  - [Android](#6.2)
- [Unity5ビルド設定](#7)

----

このクイックスタートガイドに従えば、OPENRECを簡単にゲームに組み込み、ゲームを録画し、動画をアップロードすることができます。

<a name="1"></a>

## 開発者用アカウントの作成

もし、デベロッパー登録を行っていないのであれば、OPENRECデベロッパーサイトでデベロッパー登録をしてください。

* [OPENRECデベロッパーサイト](http://openrec.jp/developer/top)でデベロッパー登録をしてください。
* OPENRECデベロッパーサイトにログインし、左メニューの「アプリの登録と編集」から新規アプリを登録し、SDK Keyを取得してください。

<a name="2"></a>

## SDKのダウンロード

OPENRECデベロッパーサイトにログイン後、左メニューの「対応SDK」に遷移後、「SDKのお申込み」フォームでご希望のSDKをご選択頂き、送信してください。フォームにご入力頂いたE-mailアドレス宛に、SDKのダウンロードURLをご連絡致します。

<a name="3"></a>

## SDKのインストール

ダウンロードしたZipファイルを解凍すると、展開したフォルダの中に`OpenRecSDK.unitypackage`があります。このパッケージファイルをUnity IDE上部のメニューから、`Assets -> Import Package -> Custom Package...`で指定し、Unityプロジェクトへインポートしてください。  
インポートするパッケージファイルを選択する際に、以下のようなダイアログが表示されますので、すべての項目をチェックし、`[Import]`ボタンを押してください。

<img src="https://github.com/openrec/openrec-sdk/wiki/images/man001.png" width="600">

<a name="4"></a>

## Prefabの追加

パッケージファイルのインポートが完了後、`Scripts/OpenRec/RecordController`プレハブを、ゲームの一番最初のシーンのHierarchyビューに追加してください。

<img src="https://github.com/openrec/openrec-sdk/wiki/images/man002.png" width="600">

<a name="5"></a>

## 動画の録画とアップロード

`Scripts/OpenRec/TestCapture`プレハブを、先ほど`RecordController`プレハブを追加したシーンのHierarchyビューに追加することで、録画と動画のアップロードの動作確認を簡単に行うことができます。  

<img src="https://github.com/openrec/openrec-sdk/wiki/images/man003.png" width="600">

`TestCapture`プレハブを追加すると、そのシーンに、録画の開始・停止、ならびに動画をシェアするためのボタンが配置されます。  

### SDK Keyの設定
SDK Keyには**公開用**と**非公開用**の2種類があります。本マニュアルでは公開用のSDK Keyを**リリースキー**、非公開用のSDK Keyは**デバッグキー**とします。<BR>
[開発者用アカウントの作成](#1)で取得したSDK Keyを`Scripts/OpenRec/OpenRecTest.cs`の中の以下のメソッドに設定してください。<BR><BR>
第一引数に**リリースキー**、第二引数に**デバッグキー**を設定してください。  

```c#
controller.SetSDKKey("xxxxxxxxxxxxxxxxx","xxxxxxxxxxxxxxxxx");
```
### 公開、非公開の設定
下記のメソッドを用いることで、SDKの公開、非公開設定を行うことができます。<BR>
設定しない場合はデフォルトで**公開設定**になります。

##### 非公開設定時
SetDebugがTrueの場合は非公開設定になっております。
この際、YouTubeとニコニコ動画への投稿は非公開の設定で投稿されます。

```c#
controller.SetDebug(true);
```

##### 公開設定時
SetDebugがfalseの場合は公開設定になっております。
この際、YouTubeとニコニコ動画への投稿は公開の設定で投稿されます。<BR>

```c#
controller.SetDebug(false);
```

###注意点
* アプリをリリースする際は、SetDebugを**false**にするか、コード上からSetDebugを**呼び出さない**ようにして公開設定にしてください。
* デバッグキーを使用してOPENRECサーバーにアップロードされた動画は、リリースキーを使用したアプリ上に表示されることはありません。

<a name="6"></a>

## ビルド

ビルドしたいプラットフォーム毎([iOS](#6.1), [Android](#6.2))に以下の手順を実行してください。  

<a name="6.1"></a>

### iOSのビルド

<a name="6.1.1"></a>

#### 1. ターミナルでコマンドを実行

ターミナルで以下のコマンドを実行してください。

```Bash
$ sudo -E gem install xcodeproj -v 0.24.2
```  

※Xcode7で実行する場合はターミナルで以下のコマンドを実行してください。

```Bash
$ sudo -E gem install xcodeproj -v 0.28.1
```  


上記のコマンド実行時に`「ERROR: Failed to build gem native extension」`というエラーが出る場合はXcodeのコマンドラインツールがインストールされていない可能性があるので下記のコマンドを実行して、インストールをしてください。

```Bash
$ xcode-select --install
```  

<a name="6.1.2"></a>

#### 2. iOSプロジェクトのエクスポート

Unity IDE上部のメニューから、`File -> Build Settings...`で`Build Settings`画面を開き、PlatformにiOSを選択し、`[Build]`ボタンを押下してください。

<img src="https://github.com/openrec/openrec-sdk/wiki/images/man025.png" width="600">

<a name="6.2"></a>

### Androidのビルド

<a name="6.2.1"></a>

#### 1. OPENREC SDKの依存ライブラリ

OPENREC SDKは以下の外部ライブラリに依存しています。ゲーム側のEclipseプロジェクトにて既にリスト内のjarファイルを使用していた場合、両者のバージョンを比較し、より新しい方を使用して下さい。

- インストール必須外部ライブラリ
    - android-support-v4.jar (revision 21.0.3)
    - apache-mime4j-core-0.7.2.jar
    - aspectjrt-1.8.2.jar
    - aws-android-sdk-core-2.2.5.jar
    - aws-android-sdk-s3-2.2.5.jar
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
    - isoparser-1.0.5.4.jar
    - library-1.0.9.jar (Volley)

上記の外部ライブラリの中でゲーム側のEclipseプロジェクトのlibsにある方を使用する場合は、Unityプロジェクトの`Assets -> Plugins -> Android -> OPENRECLibrary -> libs`の中にあるライブラリから該当するものを削除してください。

<img src="https://github.com/openrec/openrec-sdk/wiki/images/man030.png" width="600">


<a name="6.2.2"></a>

#### 2. AndroidManifest.xmlの準備

ゲーム`Assets/Plugins/Android`にAndroidManifestが存在する場合はこの手順は必要ありません。次の手順に進んでください。  
存在しない場合は、下記フォルダよりAndroidManifest.xmlの雛形を配置してください。

- Windows
  - C://Program Files/Unity/Editor/Data/PlaybackEngines/androidplayer/


- Mac
  - /Application/Unity/Unity.app/Contents/PlaybackEngines/AndroidPlayer/


 <a name="6.2.3"></a>

#### 3. OPENREC-UI-Library内のAndroidManifest.xmlの設定

AndroidManifest.xmlの中に以下の記述がある場合、`Assets -> Plugins -> Android -> OPENREC-UI-Library -> AndroidManifest.xml`の中の以下の記述を削除してください。
```xml
<meta-data
    android:name="com.google.android.gms.version"
    android:value="@integer/google_play_services_version" />
```

ゲームのActivity(デフォルトではUnityPlayerNativeActivity)タグの属性に`android:hardwareAccelerated=“true”`を追加してください。

また、以下のタグを追加してください。もし、既にタグが存在していて、`android:value`が`false`になっている場合は、`true`に変更してください。
```xml
<meta-data android:name="unityplayer.ForwardNativeEventsToDalvik" android:value="true" />
```

<br/>

実機で動作させると、以下のように録画の開始・停止、ならびに動画をシェアするためのボタンが表示されます。  

<img src="https://github.com/openrec/openrec-sdk/wiki/images/man004.png" width="600">

<br/>

以上がOPENREC SDKの動作確認を行う簡単な方法となります。`TestCapture`プレハブはOPENREC SDKの動作確認を簡単に行うためのものとなりますので、実際にはゲームに合わせて実装を行っていく必要があります。OPENREC SDKを最大限活用するため、以下のリンクをご覧ください。  

* [機能と設定](Unity-Settings): OPENREC SDKに用意された各機能の説明と実装方法について解説しています。

* [組み込みデザインガイド](Integration-Design-Guideline): ゲーム内でユーザーに録画を行いシェアをしてもらうためのベストプラクティスについて解説しています。

<a name="7"></a>

## Unity5ビルド設定
Unity5 IDE上部のメニューから、`[Edit]-[Project Settings]-[Audio]`を選択し、[System Sample Rate]に**44100**を設定して下さい。

<img src="https://github.com/openrec/openrec-sdk/wiki/images/man052.png" width="300">