#Cocos2d-x Android 샘플 프로젝트

OPENREC SDK를 통합 Cocos2d-x의 샘플 프로젝트를 아래 URL에서 다운로드 할 수 있습니다.

[샘플 프로젝트](https://s3-ap-northeast-1.amazonaws.com/openrec-sdk/manual/sample/cocos2d-x/android/cocos2d-x-OPENREC-Sample.zip)

이 샘플 프로젝트는 추가의 구현 및 설정이 필요없이 바로 작동 상태로되어 있습니다. 샘플 프로젝트의 OPENREC SDK의 구현 방법을 확인하려면 「OPENREC」로 검색하십시오.  
 
또한 이 프로젝트에 설정되어있는 SDK Key는 샘플 프로젝트하므로, OPENREC SDK 도입 예정인 게임이 SDK Key를 설정하고 동영상을 게시하지 않도록 주의를 부탁드립니다.
또한 다른 개발자에 의해서 샘플 프로젝트에 게시한 동영상도 플레이 동영상 목록 화면에 표시될수 있으므로 양해 바랍니다.  

## 예제 빌드 방법

1. Eclipse를 시작합니다.

2. openrec-android-sdk-release 가져 오기 : `File -> New -> Project ... -> Android Project from Existing Code`에서 `openrec-android-sdk-release`를 선택합니다.

3. cocos2d-x 가져 오기 : `cocos2d-x-3.4/cocos/platform/android/java`에 저장되어있는 폴더를 사용합니다. `File -> New -> Project ... -> Android Project from Existing Code`에서 `java`를 선택합니다.

4. 라이브러리 프로​​젝트를 추가 : `libcocos2dx` 프로젝트의 `Properties -> Android -> Add` 표시되는 화면에서 `OPENREC-UI-Library` 프로젝트를 선택하고 OK 버튼을 누르십시오.

5. androidSample 가져 오기 : `cocos2d-x-3.4/projects/androidSample/proj.android`에 저장되어있는 폴더를 사용합니다. `File -> New -> Project ... -> Android Project from Existing Code`보다 `proj.android`을 선택합니다.

6. 라이브러리 프로​​젝트를 추가 : `androidSample` 프로젝트의 `Project -> Properties -> Android -> Add` 표시되는 화면에서 `OPENREC-UI-Library` 프로젝트를 선택하고 OK 버튼을 누르십시오.

7. Android 단말을 PC에 연결하여 `androidSample`를 실행합니다.
