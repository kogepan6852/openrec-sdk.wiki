# iOS デザインカスタマイズ設定

##1.カスタマイズで出来る事
OPENRECには画面の色などを変更するために、画像の変更とカラーの指定によるカスタマイズ機能があります。

カスタマイズ機能を使えば、アプリに追加されるOPENREC画面の色などを組み込むアプリに合わせる事が出来ます。

カスタマイズで出来る事は２つあり、カラーの変更と画像ファイルの変更が出来ます。

###フォントとバックグラウンドカラーの変更
指定されたplistファイルの値を変更するとカラーが変更されます。

###画像ファイルの変更

画像ファイルの変更は、画像ファイルの有無で行います。
カスタマイズされた画像ファイルをXcodeへ追加すると変更されます。
追加しない場合は、デフォルトの画像を使って画面を表示します。

カスタマイズ可能な画面は、以下の６画面です。

1. 動画設定ポップアップ 01\_record\_setting\_popup2. アップロード画面 02\_video\_upload3. 動画編集画面 03\_edit\_video4. 利用規約画面 04\_rules5. アップロード完了ポップアップ video\_upload\_poppu6. マイページ画面 06\_mypage

##2.準備

以下のURLよりzipファイルをダウンロードして解凍してください。
解凍したらフォルダー名は**openrec\_my\_img**となります。

ダウンロードURL [https://github.com/openrec/openrec-sdk/wiki/sample/openrec\_my\_img.zip](https://github.com/openrec/openrec-sdk/wiki/sample/openrec_my_img.zip)

組み込む対象のXcodeのゲームアプリのプロジェクトを用意します。

##3.ゲームプロジェクトのXcodeでの作業


###openrec\_my\_imgをプロジェクトに追加

zipファイルをダウンロードして解凍して作成されたフォルダー**openrec\_my\_img**をXcodeのプロジェクトにドラッグします。
****
![Mou icon](https://raw.githubusercontent.com/openrec/openrec-ios-sdk/master/images/palette/ss\_pc/04.png)

Copy items if needed にチェックを付けてFinishをクリックします。 

![Mou icon](https://raw.githubusercontent.com/openrec/openrec-ios-sdk/master/images/palette/ss\_pc/05.png)

###フォントとバックグラウンドカラーの変更

解凍した**openrec\_my\_img**内のopenrec.plistファイルをXcode上で開きます。

フォントカラーの変更は、textColorのValueを変更します。

バックグラウンドカラーの変更は、backgroundColorのValueを変更します。

openrec.plistファイルを開いた画面を以下に示します。

![Mou icon](https://raw.githubusercontent.com/openrec/openrec-ios-sdk/master/images/palette/ss\_pc/06.png)

フォントカラーが青色、バックグラウンドカラーがオレンジ色に変更されました。

![Mou icon](https://github.com/openrec/openrec-sdk/wiki/images/man001_pallete.jpg)

###画像ファイルの変更方法

フォルダーを追加後ビルドして実行すると、サンプルの画像に変更されています。

変更する画像ファイルは、画面ごとにサブフォルダーに格納していますので必要なファイルのみ**openrec\_my\_img**以下のフォルダーに置いてください。


　画面名 | ディレクトリ名 | 
------------ | ------------- | 
動画設定ポップアップ | 01\_record\_setting\_popup  |
アップロード画面 | 02\_video\_upload  | 
動画編集画面 | 03\_edit\_video  | 
利用規約画面 | 04\_Rules  | 
アップロード完了ポップアップ | 05\_video\_upload\_poppu  | 
マイページ画面 | 06\_mypage  | 

###画像ファイルのサイズ
画像のファイルサイズを以下に示します。

####01\_record\_setting\_popup
ファイル名 | サイズ | 
------------ | ------------- | 
my\_openrec\_record\_setting\_screen.png | 28x28  |
my\_openrec\_record\_setting\_check\_on.png | 64x64  |
my\_openrec\_record\_setting\_check\_off.png | 64x64  |
my\_openrec\_record\_setting\_camera.png | 28x28  |
my\_openrec\_record\_setting\_voice.png | 28x28  |
my\_openrec\_record\_setting\_goplay.png | 242x100  |

####02\_video\_upload
ファイル名 | サイズ | 
------------ | ------------- | 
my\_openrec\_video\_upload\_cancel.png | 44x44  |my\_openrec\_video\_upload\_mic.png | 60x60  |my\_openrec\_video\_upload\_upload.png | 180x180  |my\_openrec\_video\_upload\_facebook\_off.png | 64x64  |my\_openrec\_video\_upload\_facebook\_on.png | 64x64  |my\_openrec\_video\_upload\_twitter\_off.png | 64x64  |my\_openrec\_video\_upload\_twitter\_on.png | 64x64  |my\_openrec\_video\_upload\_youtube\_off.png | 64x64  |my\_openrec\_video\_upload\_youtube\_on.png | 64x64  |my\_openrec\_video\_upload\_niconico\_off.png | 64x64  |my\_openrec\_video\_upload\_niconico\_on.png | 64x64  |my\_openrec\_video\_upload\_tv\_off.png | 64x64  |my\_openrec\_video\_upload\_tv\_on.png | 64x64  |my\_openrec\_video\_upload\_background\_la.png | 1136x640  |my\_openrec\_video\_upload\_background\_po.png | 640x1136  |
####03\_edit\_videoファイル名 | サイズ | 
------------ | ------------- | 
my\_openrec\_edit\_video\_ok.png | 70x70  |my\_openrec\_edit\_video\_play.png | 100x100  |my\_openrec\_edit\_video\_mic\_go.png | 90x90  |my\_openrec\_edit\_video\_camera\_go.png | 90x90  |my\_openrec\_edit\_video\_popup\_cancel.png | 90x90  |my\_openrec\_edit\_video\_mic\_pause.png | 90x90  |my\_openrec\_edit\_video\_check.png | 90x90  |my\_openrec\_edit\_video\_mic\_back.png | 90x90  |my\_openrec\_edit\_video\_pause.png | 100x100  |####04\_rulesファイル名 | サイズ | 
------------ | ------------- | 
my\_openrec\_terms\_cancel.png | 44x44  |
####05video\_upload\_poppuファイル名 | サイズ | 
------------ | ------------- | 
my\_openrec\_video\_upload\_line.png | 64x64  |my\_openrec\_video\_upload\_wechat.png | 64x64  |my\_openrec\_video\_upload\_url.png | 64x64  |my\_openrec\_video\_upload\_tv.png | 64x64  |my\_openrec\_popup\_backgame.png | 240x90  |my\_openrec\_popup\_gohome.png | 240x90  |
####06\_mypage
ファイル名 | サイズ | 
------------ | ------------- | 
my\_openrec\_globalheader\_mypage\_off.png | 320x88  |my\_openrec\_globalheader\_mypage\_on.png | 320x88  |my\_openrec\_globalheader\_videolist\_off.png | 320x88  |my\_openrec\_globalheader\_videolist\_on.png | 320x88  |my\_openrec\_globalheader\_return.png | 241x57  |my\_openrec\_globalheader\_reload.png | 50x48  |

####07play_movie
ファイル名 | サイズ | 
------------ | ------------- | 
my\_openrec\_play\_video\_footer.png | 960x135  |my\_openrec\_play\_video\_goback_disable.png | 75x75  |my\_openrec\_play\_video\_goback_enable.png | 75x75  |my\_openrec\_play\_video\_goforward_disable.png | 75x75  |
my\_openrec\_play\_video\_goforward_enable.png | 75x75  |



###カスタマイズ事例
カスタマイズ画像を適用したスクリーンショットを以下に示します。<BR>

---
1.動画設定ポップアップ
![Mou icon](https://github.com/openrec/openrec-sdk/wiki/images/man002_pallete.jpg)

---
2.アップロード画面

![Mou icon](https://github.com/openrec/openrec-sdk/wiki/images/man003_pallete.jpg)

---
3.動画編集画面
![Mou icon](https://github.com/openrec/openrec-sdk/wiki/images/man004_pallete.jpg)

---
4.利用規約画面
![Mou icon](https://github.com/openrec/openrec-sdk/wiki/images/man005_pallete.jpg)

---
5.アップロード完了ポップアップ
![Mou icon](https://github.com/openrec/openrec-sdk/wiki/images/man006_pallete.jpg)

---
6.マイページ画面
![Mou icon](https://github.com/openrec/openrec-sdk/wiki/images/man007_pallete.jpg)

---
7.プレイ動画画面
![Mou icon](https://github.com/openrec/openrec-sdk/wiki/images/man008_pallete.jpg)


---