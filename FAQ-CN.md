# FAQ

- [OPENREC是否支持sound middleware CRI ADX™2？](#1)
- [OPENREC支持哪些platform？](#2)
- [OPENREC支持哪些OS版本？](#3)
- [OPENREC錄製的動畫的解析度是多少？](#4)
- [OPENREC錄製的動畫的比特率是多少？](#5)
- [導入了OPENREC SDK之後APP的size增加了多少？](#6)
- [能夠錄製的動畫的時長和文件size是否存在限制？](#7)
- [用作測試的動畫能否以非公開形式上傳？](#8)
- [在上傳動畫的時候，可以運行遊戲麼？](#9)
- [錄製過程中disk容量被用完，會發生甚麼？](#10)

----

<a name="1"></a>

## Q. OPENREC是否支持sound middleware CRI ADX™2？
**A:** 支持。敬請在[OPENREC咨詢網頁](http://www.openrec.jp/developer/contact)咨詢詳細情況。敝公司負責人會在稍後予以答覆。

<a name="2"></a>

## Q. OPENREC支持哪些platform？
**A:** 支持下表中的platform。

|Platform|iOS|Android|
|---|---|---|
|Unity|4.3以上（4.5.3除外）|4.3以上|
|Cocos2d-x|2.1.0以上|2.1.4以上|
|OpenGL|支持|支持|

<a name="3"></a>

## Q. OPENREC支持哪些OS版本？
**A:** 支持iOS 7.0以上，Android 4.3以上的OS。

<a name="4"></a>

## Q. OPENREC錄製的動畫的解析度是多少？
**A:** 使用iOS的情況下，解析度為880 * 496。使用Android的情況下，解析度與用來錄製的Android smart phone的解析度一致。

<a name="5"></a>

## Q. OPENREC錄製的動畫的比特率是多少？
**A:** 使用iOS的情況下，比特率約為3.2Mbps。使用Android的情況下，比特率約為2.5Mbps。

<a name="6"></a>

## Q. 導入了OPENREC SDK之後APP的size增加了多少？
**A:** iOS約增加2MB，Android約增加5MB。

<a name="7"></a>

## Q. 能夠錄製的動畫的時長和文件size是否存在限制？
**A:** 雖然iOS，Android都對錄製的動畫的時長沒有限制，但能夠上傳的動畫時長上限為30分鐘。錄製的動畫時長超過30分鐘時，用戶需要對動畫進行剪輯。傳達這一要旨的message會在用戶嘗試上傳30分鐘以上的動畫，按下「投稿動畫」按鈕時，如下圖所示被顯示出來。

<img src="https://github.com/openrec/openrec-sdk/wiki/images/man033.png" width="600">

<a name="8"></a>

## Q. 用作測試的動畫能否以非公開形式上傳？
**A:** 能。設定非公開用的SDK Key後，上傳到OPENREC服務器的動画即是非公開的。具體而言，雖然在OPENREC UI的my page和play動畫一覽中會顯示使用非公開SDK Key上傳的動畫，但在設定了公開用SDK Key的APP的OPENREC UI裡，這些動畫不會被顯示。需要注意的是，即便是設定了非公開SDK Key的情況下，share到Facebook、Twitter、Youtube、niconico動畫上的動畫也會被公開顯示。

<a name="9"></a>

## Q. 在上傳動畫的時候，可以運行遊戲麼？
**A:** 可以。因為動畫上傳的處理都是在background實行，在上傳動畫的同時，用戶也可以運行遊戲，並可錄製新的動畫。

<a name="10"></a>

## Q. 錄製過程中disk容量被用完，會發生甚麼？
**A:** iOS的情況，OS命令會彈出disk剩餘空間不足的message，該message彈出的時點動畫錄製會自動停止。Android的情況，disk剩餘空間不足100MB的時點，動畫錄製會自動停止。再次開始錄製時，iOS・Android都會刪除上一次錄製的動畫，新開動畫錄製的處理。

