# 組み込みデザインガイド

このドキュメントでは、OPENREC SDKを最大限ご活用頂くための方法を解説しています。## 録画した動画を投稿するようユーザーに誘導動画投稿UIは、ユーザーが録画した動画のプレビューと編集を行い、シェアするためのUIとなります。この動画投稿UIを開くためのボタンを目立つ位置に設置することでたくさんのユーザーが動画をシェアすることが期待できます。  

<img src="https://github.com/openrec/openrec-sdk/wiki/images/man016.png" width="300"><img src="https://github.com/openrec/openrec-sdk/wiki/images/man020.png" width="300"><img src="https://github.com/openrec/openrec-sdk/wiki/images/man038.png" width="600">ボタンを表示するタイミングは多くの場合ステージクリア後が適切ですが、ステージの途中でも動画を投稿できるようにしてもよいでしょう。例えば、強いボスにチャレンジしてやられた時やネタプレイをした動画もシェアできるようにするとよいでしょう。

<img src="https://github.com/openrec/openrec-sdk/wiki/images/man041.png" width="300">## 動画コミュニティOPENRECではユーザーが動画を投稿しなくても、他のユーザーがシェアした動画を見てその動画にコメントをしたりできるユーザー同士のコミュニティの場を用意しています。
<img src="https://github.com/openrec/openrec-sdk/wiki/images/man045.png" width="300"><img src="https://github.com/openrec/openrec-sdk/wiki/images/man046.png" width="300">
動画コミュニティの画面を表示するボタンをユーザーが押しやすい位置に配置することで、コミュニティを活性化するとよいでしょう。<img src="https://github.com/openrec/openrec-sdk/wiki/images/man037.png" width="600">## プレイ中自画撮り機能の有効プレイ中の自画撮り機能を有効にすることで動画の楽しみ方が広がります。<img src="https://github.com/openrec/openrec-sdk/wiki/images/man014.png" width="600">プレイ中の自画撮りを行うかどうかはユーザーに選択させるようにするのがよいでしょう。自画撮りを行うかをユーザーに選択させるタイミングは、設定画面やステージ開始直前などが適切です。例えば、「ウチの姫さまがいちばんカワイイ」では設定画面で自画撮りを行うかどうかをユーザーに選択させています。<img src="https://github.com/openrec/openrec-sdk/wiki/images/man015.png" width="300">## メタデータの追加ユーザーが目的の動画を探しやすくするため、メタデータを適切に設定するとよいでしょう。  メタデータの一つに「メタタグ」があります。メタタグはOPENREC UIの動画一覧でユーザーが動画を検索する際に使用されます。メタタグは`setMetaTags`メソッドで設定することができ、このメソッドの引数に動画の内容に関連した文字列（ステージ名やキャラクター名など）を半角スペース区切りで設定してください。  例えば、動画を投稿する際、`setMetaTags`メソッドで以下のようにメタタグを設定したとします。  
|動画No.|メタタグ|
|---|---|
|1|ステージ1 キャラA|
|2|ステージ3 キャラB|
|3|ステージ3 ボスB キャラB ボス戦|
|4|ステージ4 ボスB キャラC ボス戦|
|5|ステージ5 ボスB キャラC ボス戦|

以上の動画が投稿されている状態で、ユーザーがプレイ動画画面の検索ボックスに「ステージ3」と入力して検索したとすると、上表の動画No.2と3の動画が一覧に表示されます。  
<img src="https://github.com/openrec/openrec-sdk/wiki/images/man042.png" width="300">
さらに、[Developerサイト](http://openrec.jp/developer/top)で予め以下のように検索タグを設定したとします。  
<img src="https://github.com/openrec/openrec-sdk/wiki/images/man044.png" width="600">

この検索タグの設定を行うことで、プレイ動画画面の検索ボックスの下に、これらの検索タグを表示することができます。ユーザーはこれらのタグをタップすることで、動画を検索することが可能です。例えば、「ステージ3」で検索を行い、検索タグの「ボス戦」をタップすると、上表の動画No.3の動画が一覧に表示されます。
<img src="https://github.com/openrec/openrec-sdk/wiki/images/man043.png" width="300">