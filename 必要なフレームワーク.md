手動で設定する場合は、[ProjectSettings] > [TARGETS] > [General] > [Linked Frameworks and Libraries] に下記を追加します。（maio iOS SDK v1.4.5 時点）

#### フレームワーク
* AdSupport
* AVFoundation
* CoreMedia
* Foundation
* MobileCoreServices
* SystemConfiguration
* StoreKit
* UIKit
* WebKit

#### ライブラリ

* libz

### 補足

なお、[ProjectSettings] > [TARGETS] > [Build Settings] > [Link Frameworks Automatically] が YES になっている場合は追加する必要はありません。
※デフォルトでは YES に設定されています。

![](https://github.com/imobile-maio/maio-iOS-SDK/blob/wiki/doc/images/Wiki_framework1.png)
