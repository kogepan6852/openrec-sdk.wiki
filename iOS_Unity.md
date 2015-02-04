iOS_Unity


パッケージの内容2222
![パッケージの内容2222](https://github.com/openrec/openrec-ios-unity-sdk/wiki/images/android-1.png)

---

```c#
using UnityEngine;
using System.Collections;
using System;
using System.IO;

public class OpenRecTest : MonoBehaviour {
	
	// reletive path
	public string relPath = "Documents";
	// file name
	public string fileName = "recTest";
	
	GameObject sp;
	Light myLight;
	private float spectrum;
	GameObject music;
	GameObject[] spectrumObjects;
	Vector3 oldPos;
	OpenRecCaptureController controller;
	
	void Awake(){	

	}


/***
ゲームタイトル：ムクゲームテスト
非公開Key: 15af59e747b7cdff438fd552a23aecb9
公開Key: edeadacbbd2e94bec76f4e75d6c88200
***/
	// Use this for initialization
	void Start () {
	
		if (OpenRecCaptureController.GetInstance () != null) {

			controller = OpenRecCaptureController.GetInstance();
			 //controller.setDeveloperKey("84a6af9c073fe170683acece178607c2");
			controller.setDeveloperKey("edeadacbbd2e94bec76f4e75d6c88200");

			controller.setMetaInfo("test unity ios");
			controller.setNickname("muku");
			controller.OnStartedEvent += OnStarted;
			controller.OnStoppedEvent += OnStopped;
			controller.OnRecxFaceCameraSettingHidden += OnRecxFaceCameraSettingHidden;
		}
	}

	// Update is called once per frame
	void Update () {
	
	}

	/// <summary>
	/// Raises the destroy event.
	/// </summary>
	void OnDestroy(){

		controller.OnStartedEvent -= OnStarted;
		controller.OnStoppedEvent -= OnStopped;
		controller.OnRecxFaceCameraSettingHidden -= OnRecxFaceCameraSettingHidden;
	}

	/// <summary>
	/// Raises the start end recording event.
	/// </summary>
	/// <param name="sender">Sender.</param>
	/// <param name="args">Arguments.</param>
	private void OnStarted(object sender, EventArgs args){

		Debug.Log ("audio recording stared");
	}

	private void OnStopped(object sender, EventArgs args){

		Debug.Log ("audio recording stopped");
	}

	private void OnRecxFaceCameraSettingHidden (object sender, EventArgs args) {
		RecxFaceCameraSettingHiddenEventArgs eventArgs = (RecxFaceCameraSettingHiddenEventArgs)args;
		if ("1" == eventArgs.needRecordFaceCamera) {
			controller.StartRecording (true,true,RECXCaptureViewPosition.RECXCaptureViewPositionLeftTop,true,RECXCaptureViewPosition.RECXCaptureViewPositionRightTop);
		} else {
			controller.StartRecording(true,false,RECXCaptureViewPosition.RECXCaptureViewPositionLeftTop,true,RECXCaptureViewPosition.RECXCaptureViewPositionRightTop);
		}
	}

	void OnGUI() {

		if (controller == null) {
			return;
		}

		if (controller.IsRecording() == true) {

			GUI.Label(new Rect(200, 100, 200, 80), "recording...");
			if(GUI.Button(new Rect(220,10,200,60),"stop"))  
			{  
				controller.StopRecording();
			}
		}else{

			if(GUI.Button(new Rect(10,10,200,60),"start"))  
			{  
				controller.ShowFaceCameraSetting();
			}

			if(GUI.Button(new Rect(430, 10, 200, 60),"show UI"))  
			{  
				controller.ShowVideoView();
			}
			if(GUI.Button(new Rect(430, 200, 200, 60),"Home"))  
			{  
				controller.ShowMyPage();
			}
		}
	}

	/// <summary>
	/// Getis the phone documents path.
	/// </summary>
	/// <returns>The phone documents path.</returns>
	public string GetiPhoneDocumentsPath () 
	{ 
		// Your game has read+write access to /var/mobile/Applications/XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX/Documents 
		// Application.dataPath returns              
		// /var/mobile/Applications/XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX/myappname.app/Data 
		// Strip "/Data" from path 
		string path = Application.dataPath.Substring (0, Application.dataPath.Length - 5); 
		// Strip application name 
		path = path.Substring(0, path.LastIndexOf('/'));  
		return path; 
	}

	/// <summary>
	/// start to record
	/// </summary>
	public void StartRecording () {

		if (controller == null) {
			return;
		}

		if (controller.IsRecording() == true) {
			
			controller.StopRecording();
		}else{
			
			controller.StartRecording(true,true,RECXCaptureViewPosition.RECXCaptureViewPositionLeftTop,true,RECXCaptureViewPosition.RECXCaptureViewPositionRightTop);
		}
	}

	public void ShowVideoView (){

		if (controller == null) {
			return;
		}
		if (controller.IsRecording () == false) {

			controller.ShowVideoView();
		}
	}

}
```

ios0020
![ios0020](https://github.com/openrec/openrec-sdk/wiki/images/ios0020.png)

ios0001
![ios0001](https://github.com/openrec/openrec-sdk/wiki/images/ios0001.png)

ios0002
![ios0002](https://github.com/openrec/openrec-sdk/wiki/images/ios0002.png)

ios0003
![ios0003](https://github.com/openrec/openrec-sdk/wiki/images/ios0003.png)

ios0004
![ios0004](https://github.com/openrec/openrec-sdk/wiki/images/ios0004.png)

ios0005
![ios0005](https://github.com/openrec/openrec-sdk/wiki/images/ios0005.png)

ios0006
![ios0006](https://github.com/openrec/openrec-sdk/wiki/images/ios0006.png)

ios0007
![ios0007](https://github.com/openrec/openrec-sdk/wiki/images/ios0007.png)

ios0008
![ios0008](https://github.com/openrec/openrec-sdk/wiki/images/ios0008.png)

ios0009
![ios0009](https://github.com/openrec/openrec-sdk/wiki/images/ios0009.png)

ios0010
![ios0010](https://github.com/openrec/openrec-sdk/wiki/images/ios0010.png)

ios0011
![ios0011](https://github.com/openrec/openrec-sdk/wiki/images/ios0011.png)

ios0012
![ios0012](https://github.com/openrec/openrec-sdk/wiki/images/ios0012.png)

ios0013
![ios0013](https://github.com/openrec/openrec-sdk/wiki/images/ios0013.png)

ios0014
![ios0014](https://github.com/openrec/openrec-sdk/wiki/images/ios0014.png)

ios0015
![ios0015](https://github.com/openrec/openrec-sdk/wiki/images/ios0015.png)

ios0016
![ios0016](https://github.com/openrec/openrec-sdk/wiki/images/ios0016.png)

ios0017
![ios0017](https://github.com/openrec/openrec-sdk/wiki/images/ios0017.png)

ios0018
![ios0018](https://github.com/openrec/openrec-sdk/wiki/images/ios0018.png)

ios0019
![ios0019](https://github.com/openrec/openrec-sdk/wiki/images/ios0019.png)