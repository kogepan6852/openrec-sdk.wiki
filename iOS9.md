## iOS9の対応に関して

OPENREC SDKをXcode7.0以降でiOS9を対象にしているアプリでビルドする場合は、ATSが適用されますので下記の設定が必要になります。

### App Transport Securityを無効にする設定
ATSを有効にしている場合はATSを無効にする設定を行ってください。

* ATSを無効にする。

```
<key>NSAppTransportSecurity</key>
     <dict>
         <key>NSAllowsArbitraryLoads</key>
         <true/>
     </dict>
```

### Bitcodeを無効にする設定
OPENREC SDKでは現状Bitcodeに対応しておりません。
「Build Settings」から「Enable Bitcode」の設定を「NO」に設定してください。

