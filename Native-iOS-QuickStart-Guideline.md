# Native iOS クイックスタートガイド

- [開発者用アカウントの作成](#1)
- [SDKのダウンロード](#2)
- [SDKのインストール](#3)
- [初期化処理の実装](#4)
- [録画処理の実装](#5)

----

このクイックスタートガイドに従えば、OPENRECを簡単にゲームに組み込み、ゲームを録画し、動画をアップロードすることができます。

<a name="1"></a>

## 開発者用アカウントの作成

もし、デベロッパー登録を行っていないのであれば、OPENRECデベロッパーサイトでデベロッパー登録を行ってください

* [OPENRECデベロッパーサイト](http://openrec.jp/developer/top)でデベロッパー登録を行ってください。
* OPENRECデベロッパーサイトにログインし、左メニューの「アプリの登録と編集」から新規アプリを登録し、SDK Keyを取得してください。

<a name="2"></a>

## SDKのダウンロード

OPENRECデベロッパーサイトにログイン後、左メニューの「対応SDK」に遷移後、「SDKのお申込み」フォームでご希望のSDKをご選択頂き、送信をお願いします。フォームにご
入力頂いたE-mailアドレス宛に、SDKのダウンロードURLをご連絡させて頂きます。

<a name="3"></a>

## SDKのインストール

ダウンロードしたZipファイルを解凍すると、以下の2ファイルがあります。

* OPENREC.framework
* OPENRECResource.bundle

この2ファイルを、下記の図のようにファイルシステムからドラッグして、Xcodeのプロジェクトにドロップしてください。

<img src="https://github.com/openrec/openrec-sdk/wiki/images/man049.png" width="600">

以下の画面で対象プロジェクトを選択し、「Finish」ボタンをクリックしてください。

<img src="https://github.com/openrec/openrec-sdk/wiki/images/man050.png" width="600">

プロジェクトのTARGETの設定->「General」の「Linked Frameworks and Libraries」 より、以下のライブラリを Xcode に追加してください。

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

既に以下のライブラリを追加していた場合は削除することを推奨致します。

* OpenAL.framework

iOS5系を含むiOSをターゲットにする場合は、以下のフレームワークのStatusをRequiredからOptionalに設定してください。

* OPENREC.framework
* UIKit.framework

<img src="https://github.com/openrec/openrec-sdk/wiki/images/man051.png" width="600">


<a name="4"></a>

## 初期化処理の実装

* 以下のヘッダーファイルをインポートしてください。

```Objective-C
#import <OPENREC/OpenrecRecorder.h>
```

* OpenGL Viewの設定

```Objective-C
[OpenrecRecorder initWithView:__glView eaglContext:__glView.context layer:(CAEAGLLayer*)__glView.layer];
```

* ViewControllerの設定

UIWindowに設定されるviewControllerを設定してください。

```Objective-C
[OpenrecRecorder setParentViewController:viewController];
```

* SDK Keyの設定

SDK Keyには**公開用**と**非公開用**の2種類があります。本マニュアルでは公開用のSDK Keyを**リリースキー**、非公開用のSDK Keyは**デバッグキー**とします。<BR>
[開発者用アカウントの作成](#1)で取得したSDK Keyを以下のメソッドに設定してください。<BR>

第一引数に**リリースキー**、第二引数に**デバッグキー**を設定してください。  


```Objective-C
    [OpenrecRecorder setSDKKey:@"************************" debugKey:@"************************"];
```

* 公開、非公開の設定

下記のメソッドを用いることで、SDKの公開、非公開設定を行うことができます。<BR>
設定しない場合はデフォルトで**公開設定**になります。

**非公開設定時**<BR> SetDebugがYESの場合は非公開設定になっております。
この際、YouTubeとニコニコ動画への投稿は非公開の設定で投稿されます。

```Objective-C
[OpenrecRecorder setDebug:YES];
```

**公開設定時**<BR> SetDebugがNOの場合は公開設定になっております。
この際、YouTubeとニコニコ動画への投稿は公開の設定で投稿されます。

```Objective-C
[OpenrecRecorder setDebug:NO];
```

**注意点**<BR>

* アプリをリリースする際は、setDebugを**NO**にするか、コード上からsetDebugを**呼び出さない**ようにして公開設定にしてください。
* デバッグキーを使用してOPENRECサーバーにアップロードされた動画は、リリースキーを使用したアプリ上に表示されることはありません。



**ゲームが横画面のみ対応している場合の実装**

OPENREC SDKの画面の一部は縦画面のため、ゲームが横画面のみ対応している場合、OPENREC SDKの画面を正しく表示できない場合があります。そのため、以下の実装を追加してください。

* AppDelegate.m に以下の実装を追加

```Objective-C
// 縦画面と横画面にゲームを対応
- (NSUInteger)application:(UIApplication *)application supportedInterfaceOrientationsForWindow:(UIWindow *)window {
    return (1 << UIInterfaceOrientationPortrait) | (1 << UIInterfaceOrientationLandscapeRight) | (1 << UIInterfaceOrientationLandscapeLeft);
}
```

* ゲーム画面の中で横画面で表示したいControllerに以下の実装を追加

```Objective-C
- (NSUInteger) supportedInterfaceOrientations{
    /*
    ゲームがLandscapeRightのみ対応している場合は、戻り値にUIInterfaceOrientationMaskLandscapeRightを指定し、
    ゲームがLandscapeLeftのみ対応している場合は、戻り値にUIInterfaceOrientationMaskLandscapeLeftを指定。
    */
    return UIInterfaceOrientationMaskLandscape;
}
```

<a name="5"></a>

## 録画処理の実装

以下のコードを実装することで、ゲームの録画と動画のアップロードの動作確認を簡単に行うことができます。以下のコードはアプリ起動後に10秒間ゲーム画面の録画を行い、録画終了後に動画のプレビューとアップロードを行うことができるOPENREC UIを表示します。

まず、以下のインスタンス変数を、録画処理を実装するクラスに定義してください。
```Objective-C
GLint framebuffer;
```

次に以下の処理を実装してください。

```Objective-C
framebuffer=0;
glGetIntegerv(GL_FRAMEBUFFER_BINDING, &framebuffer);
[OpenrecRecorder createFramebuffer:framebuffer];
[OpenrecRecorder startCapturing:YES withRecordFaceCamera:YES viewPos:RECXViewPositionLeftTop withRecordStatus:YES statusViewPos:RECXViewPositionLeftTop];
    
// 録画開始して10秒経過後に、録画を停止し、OPENREC UIを表示する。
dispatch_time_t stopTime = dispatch_time(DISPATCH_TIME_NOW, 10 * NSEC_PER_SEC);
dispatch_after(stopTime, dispatch_get_main_queue(), ^(void) {
    [OpenrecRecorder endCapturing];
    [OpenrecRecorder showVideoView];
});
```

また、描画処理フレームバッファーを入れ換えるため、描画処理を行う`drawInRect`関数の最初に以下のコードを追加してください。

```Objective-C
[OpenrecRecorder afterPresentRenderbuffer];
```

さらに、drawInRect関数の最後に以下のコードを実装してください。 引数にはインスタンス変数に定義した`framebuffer`を設定してください。

```Objective-C
[OpenrecRecorder beforePresentRenderbuffer:framebuffer];
```



実機で動作させると、アプリ起動後に自動的に録画が開始します。

<img src="https://github.com/openrec/openrec-sdk/wiki/images/man047.png" width="300">

10秒後に録画が終了し、自動的にOPENREC UIが表示されます。この画面からユーザーは動画をアップロードすることができます。

<img src="https://github.com/openrec/openrec-sdk/wiki/images/man048.png" width="300">

<br/>

以上がOPENREC SDKの動作確認を行う簡単な方法となります。[録画処理の実装](#5)のコードはOPENREC SDKの動作確認を簡単に行うためのものとなりますので、実際にはゲームに合わせて実装を行っていく必要があります。OPENREC SDKを最大限活用するため、以下のリンクをご覧ください。  

* [機能と設定](Native-iOS-Settings): OPENREC SDKに用意された各機能の説明と実装方法について解説しています。

* [組み込みデザインガイド](Integration-Design-Guideline): ゲーム内でユーザーに録画を行いシェアをしてもらうためのベストプラクティスについて解説しています。

* [Native iOS サンプルプロジェクト](Native-iOS-SampleProject):OPENREC SDKを既に組み込んであるNativeのサンプルゲームのプロジェクトをダウンロードできます。ゲームにOPENREC SDKを組み込む際にご参考ください。