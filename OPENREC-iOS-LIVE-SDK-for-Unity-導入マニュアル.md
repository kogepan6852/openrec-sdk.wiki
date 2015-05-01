# OPENREC LIVE SDK for Unity 導入マニュアル

- [導入準備](#1)
  - [SDK Keyの発行](#1.0)
  - [OPENRECフレームワークの構成](#1.1)
- [インストール手順](#2)
    - [SDKのUnityパッケージのインストール](#2.1)
    - [prefabの追加](#2.2)
    - [録画処理の実装](#2.3)
    - [ターミナルでコマンドを実行](#2.4)
    - [iOSプロジェクトのエクスポート](#2.5)
    - [その他、留意事項](#2.6)


----

<a name="1"></a>

## 導入準備

<a name="1.0"></a>

### SDK Keyの発行

OPENREC SDKをご利用いただくには、開発者向けページで取得したデベロッパキーが必要となります。
SDK Keyの取得手順については、[OPENREC デベロッパーサイトの利用方法](https://github.com/openrec/openrec-web-developer/wiki)をご参照ください。  
もしくは、既に弊社より直接SDK Keyを送付している場合にはそちらをご利用ください。

<a name="1.1"></a>

### OPENRECフレームワーク構成

OPENRECフレームワークは以下のファイルで構成されています。

* OPENRECLiveSDK.unitypackage

<a name="2"></a>

## インストール手順 

<a name="2.1"></a>

### 1. SDKのUnityパッケージのインストール
メニューの`Assets->Import Package->Custom Package...`から`OPENRECLiveSDK.unitypackage`を選択し、インポートしてください。

![パッケージファイル](https://raw.githubusercontent.com/wiki/openrec/openrec-sdk/images/iOS_Unity_Live001.png)

<a name="2.2"></a>

### 2. prefabの追加

Projectファイルの`Assets->Scripts->OpenRec`にあるRecordControllerという名称のprefabをシーンに追加してください。

![RecordController の prefab をシーンに追加する](https://raw.githubusercontent.com/wiki/openrec/openrec-sdk/images/iOS_Unity_Live002.png)

<a name="2.3"></a>

### 3. 録画処理の実装

OpenRecCaptureController クラスを利用し、録画処理の制御を行います。  
各メソッドの説明は以下の通りです。

**1. OPENREC録画インスタンスの取得**  
```c#
OpenRecCaptureController.GetInstance()
```  

**2. SDK Keyの設定**   
デベロッパーサイトの登録済アプリ一覧画面からSDK Keyを取得し、1で取得した録画インスタンスにSDK Keyを設定してください。
```c#
controller.setDeveloperKey("84a6af9c073fe170683acece178607c2");
```  

**3. ライブ配信開始時のコールバックイベントの設定**
```c#
public event EventHandler<EventArgs> OnStartedEvent;  
```  

**4. ライブ配信終了時のコールバックイベントの設定**  
```c#
public event EventHandler<EventArgs> OnStoppedEvent;
```  

**5. ライブ設定画面の表示完了時のコールバックイベントの設定**  
```c#
public event EventHandler<EventArgs> OnRecxLiveStartViewShown;
```  

※ OPENREC の UI 画面を表示する前にゲーム側の BGM などを終了することをお勧めします。

**6. ライブ設定画面を閉じた時のコールバックイベントの設定**  
```c#
public event EventHandler<EventArgs> OnRecxLiveStartViewHidden;
```  

**7. ライブ配信の終了**
```c#
controller.StopLive();
```  

**8. ライブ配信中の判断**  
戻り値がtrueの場合はライブ配信中です。falseの場合は、ライブ配信中ではない、もしくはライブ配信が終了している状態です。  
```c#
controller.IsRecording();
```  

**9. ライブ設定画面の表示**
```c#
controller.ShoLiveStartView();
```  

これらのメソッドの実装例を以下に記します。
```c#
public class OpenRecTest : MonoBehaviour { 
  OpenRecCaptureController controller; 
  // Use this for initialization
  void Start () {
    if (OpenRecCaptureController.GetInstance () != null) {
      // 1. OPENREC録画インスタンスの取得
      controller = OpenRecCaptureController.GetInstance();
      // 2. SDK Keyの設定を行う
      controller.setDeveloperKey("84a6af9c073fe170683acece178607c2"); 
      // 3. ライブ配信開始時のコールバックイベントの設定
      controller.OnStartedEvent += OnStarted;
      // 4. ライブ配信終了時のコールバックイベントの設定
      controller.OnStoppedEvent += OnStopped;
      // 5. ライブ設定画面の表示完了時のコールバックイベントの設定
      controller.OnRecxLiveStartViewShown += OnRecxLiveStartViewShown;
      // 6. ライブ設定画面を閉じた時のコールバックイベントの設定
      controller.OnRecxLiveStartViewHidden += OnRecxLiveStartViewHidden;
    }  
  }

  // Update is called once per frame
  void Update () {}
  // 3で設定した録画開始時のコールバックイベント
  private void OnStarted(object sender, EventArgs args){
    Debug.Log ("live started"); 
  }
  // 4で設定した録画終了時のコールバックイベント
  private void OnStopped(object sender, EventArgs args){ 
    Debug.Log ("live stopped");
  }
  // 5で設定したライブ設定画面の表示完了時のコールバックイベント
  private void OnRecxLiveStartViewShown(object sender, EventArgs args){
    Debug.Log ("live view shown"); 
  }
  // 6で設定したライブ設定画面を閉じた時のコールバックイベント
  private void OnRecxLiveStartViewHidden(object sender, EventArgs args){ 
    Debug.Log ("live view hidden");
  }
  
	void OnGUI() {
	
		if (controller == null) {
			return;
		}
	
		// 8. ライブ配信中の判断
		if (controller.IsRecording() == true) {
	
			GUI.Label(new Rect(200, 100, 200, 80), "recording...");
			if(GUI.Button(new Rect(220,10,200,60),"stop"))  
			{  
				// 7. ライブ配信の終了
				controller.StopLive();
			}
		}else{
	
			if(GUI.Button(new Rect(10,10,200,60),"Live"))  
			{  
				// 9. ライブ設定画面の表示
				controller.ShowLiveStartView();
			}
	
		}
	}
  
  
}
```

<a name="2.4"></a>

### 4 ターミナルでコマンドを実行
```c#
$ sudo -E gem install xcodeproj -v 0.4.0
```  

※上記のコマンド実行時に「ERROR: Failed to build gem native extension」というエラーが出る場合はXcodeのコマンドラインツールがインストールされていない可能性があるので下記を実施して、インストールを行ってください。

```c#
$ xcode-select --install
```  
<a name="2.5"></a>

### 5 iOSプロジェクトのエクスポート
通常のUnityプロジェクトと同様にiOSのXcodeプロジェクトを生成してください。  

<a name="2.6"></a>

### 6 その他、留意事項

**1. Unity上での実行について**  
OPENREC SDKはUnity上で実行時の動作をサポートしておりません。その為、以下の例のようにUnity上で実行時には、OPENREC SDKの処理を実行しないようにしてください。  

```c#  
#if !UNITY_EDITOR
// OPENREC SDKの処理
#endif
```  

**2. iOS5系を含むiOSをターゲットにする場合**  
iOS5系を含むiOSをターゲットにする場合は、以下のようにOPENREC.frameworkとUIKit.frameworkのStatusをrequiredからoptionalに設定してください。  

![iOS5系を含むiOSをターゲットにする場合](https://raw.githubusercontent.com/wiki/openrec/openrec-sdk/images/iOS_Unity_Live003.png)
