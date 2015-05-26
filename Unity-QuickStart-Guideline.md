# Unity(iOS + Android) クイックスタートガイド

- [開発者用アカウントの作成](#1)
- [SDKのダウンロード](#2)
- [SDKのインストール](#3)
- [Prefabの追加](#4)
- [動画の録画とアップロード](#5)

----

このクイックスタートガイドに従えば、OPENRECを簡単にゲームに組み込み、ゲームを録画し、動画をアップロードすることができます。

<a name="1"></a>

## 開発者用アカウントの作成

もし、デベロッパー登録を行っていないのであれば、OPENRECデベロッパーサイトでデベロッパー登録を行ってください

* [OPENRECデベロッパーサイト](http://openrec.jp/developer/top)でデベロッパー登録を行ってください。
* OPENRECデベロッパーサイトにログインし、左メニューの「アプリの登録と編集」から新規アプリを登録し、SDK Keyを取得してください。

<a name="2"></a>

## SDKのダウンロード


<a name="3"></a>

## SDKのインストール

ダウンロードしたZipファイルを解凍すると、展開したフォルダの中にOpenRecSDK.unitypackageがあります。このパッケージファイルをUnity上部のメニューから、[Assets] -> [Import Package] -> [Custom Package...]で指定し、Unityプロジェクトへインポートしてください。  
インポートするパッケージファイルを選択する際に、以下のようなダイアログが表示されますので、すべての項目をチェックし、[Import]ボタンを押してください。

<img src="https://github.com/openrec/openrec-sdk/wiki/images/man001.png" width="600">

<a name="4"></a>

## Prefabの追加

パッケージファイルのインポートが完了しましたら、Scripts/OpenRec/RecordControllerプレハブを、ゲームの一番最初のシーンのHierarchyビューに追加してください。

<img src="https://github.com/openrec/openrec-sdk/wiki/images/man002.png" width="600">

<a name="5"></a>

## 動画の録画とアップロード

Scripts/OpenRec/TestCaptureプレハブを、先ほどRecordControllerプレハブを追加したシーンのHierarchyビューに追加することで、録画と動画のアップロードの動作確認を簡単に行うことができます。  

<img src="https://github.com/openrec/openrec-sdk/wiki/images/man003.png" width="600">

TestCaptureプレハブを追加すると、そのシーンに、録画の開始・停止、ならびに動画をシェアするためのボタンが配置されます。  
次に、Scripts/OpenRec/OpenRecTest.csの中の以下のメソッドの引数と、開発者アカウントの作成(リンク)で取得したSDK Keyに書き換えてください。  

```c#
controller.setDeveloperKey("xxxxxxxxxxxxxxxxx");
```


実機で動作させると、以下のように録画の開始・停止、ならびに動画をシェアするためのボタンが表示されます。  

<img src="https://github.com/openrec/openrec-sdk/wiki/images/man004.png" width="600">

以上がOPENREC SDKの動作確認を行う簡単な方法となります。TestCaptureプレハブはOPENREC SDKの動作確認を簡単に行うためのものとなりますので、実際にはゲームに合わせて実装を行っていく必要があります。OPENREC SDKを最大限活用するため、以下のリンクをご覧ください。  

* [機能と設定](Unity-Settings): OPENREC SDKに用意された各機能の説明と実装方法について解説しています。

* [組み込みデザインガイド](): ゲーム内でユーザーに録画を行いシェアをしてもらうためのベストプラクティスについて解説しています。

* [UIカスタマイズガイド](): OPENREC SDKに用意された各種UI画面を、ゲームの雰囲気に合わせてカスタマイズすることが可能です。そのための方法について解説しています。

* [OPENRECコミュニティガイド]():
