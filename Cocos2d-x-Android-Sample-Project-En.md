#Cocos2d-x Android Sample Project

Developers can download sample project from the link below.

[Sample Project](https://s3-ap-northeast-1.amazonaws.com/openrec-sdk/manual/sample/cocos2d-x/android/cocos2d-x-OPENREC-Sample.zip)

This sample will run by referring a library needed. 

SDK key in this project is sample project, so do not release your apps before changing your keys to public key.

## How to build sample projects
1. Open Eclipse

2. Import openrec-android-sdk-release : ```openrec-android-sdk-release``` from 
 `File -> New -> Project... -> Android Project from Existing Code`. 

3. Import cocos2d-x: Uses ```cocos2d-x-3.4/cocos/platform/android/java``` project. Choose ```java``` from `File -> New -> Project... -> Android Project from Existing Code`.

4. Add Library Projects: Choose `OPENREC-UI-Library` from `Properties -> Android -> Add` in `libcocos2dx` projects.

5. Import androidSample: Uses ```cocos2d-x-3.4/projects/androidSample/proj.android```. Choose ```proj.android``` from `File -> New -> Project... -> Android Project from Existing Code`.

6. Add Library Projects: Choose `OPENREC-UI-Library` from  `Project -> Properties -> Android -> Add` in `androidSample` projects.

7. Connect Android to PC and run as  ```androidSample```.