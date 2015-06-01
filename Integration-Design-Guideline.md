# 組み込みデザインガイド

このドキュメントでは、OPENREC SDKを最大限ご活用頂くための方法を解説しています。## 録画した動画を投稿するようユーザーに誘導動画投稿UIは、ユーザーが録画した動画のプレビューと編集を行い、シェアするためのUIとなります。この動画投稿UIを開くためのボタンを目立つ位置に設置することでたくさんのユーザーが動画をシェアすることが期待できます。  

<img src="https://github.com/openrec/openrec-sdk/wiki/images/man016.png" width="300"><img src="https://github.com/openrec/openrec-sdk/wiki/images/man020.png" width="300"><img src="https://github.com/openrec/openrec-sdk/wiki/images/man038.png" width="600">ボタンを表示するタイミングは多くの場合ステージクリア後が適切ですが、ステージの途中でも動画を投稿できるようにしてもよいでしょう。例えば、強いボスにチャレンジしてやられた時やネタプレイをした動画もシェアできるようにするとよいでしょう。

<img src="https://github.com/openrec/openrec-sdk/wiki/images/man041.png" width="300">## 動画コミュニティOPENRECではユーザーが動画を投稿しなくても、他のユーザーがシェアした動画を見てその動画にコメントをしたりできるユーザー同士のコミュニティの場を用意しています。
<スクショ>
動画コミュニティの画面を表示するボタンをユーザーが押しやすい位置に配置することで、コミュニティを活性化するとよいでしょう。<img src="https://github.com/openrec/openrec-sdk/wiki/images/man037.png" width="600">## プレイ中自画撮り機能の有効プレイ中の自画撮り機能を有効にすることで動画の楽しみ方が広がります。<img src="https://github.com/openrec/openrec-sdk/wiki/images/man014.png" width="600">プレイ中の自画撮りを行うかどうかはユーザーに選択させるようにするのがよいでしょう。自画撮りを行うかをユーザーに選択させるタイミングは、設定画面やステージ開始直前などが適切です。例えば、「ウチの姫さまがいちばんカワイイ」では設定画面で自画撮りを行うかどうかをユーザーに選択させています。<img src="https://github.com/openrec/openrec-sdk/wiki/images/man015.png" width="300">## メタデータの追加ユーザーが目的の動画を探しやすくするため、メタデータを適切に設定するといいでしょう。  動画の内容に関連したメタタグ（ステージ名やキャラクター名など）を設定してください。これらのメタタグはOPENREC UIの動画一覧でユーザーが動画を検索する際に使用されます。  

<スクショ>さらに、[Developerサイト]()で検索タグを設定すれば、検索ボックスの下に、タグを表示することができます。ユーザーはこれらのタグをタップすることで、動画を検索することも可能です。  <スクショ>