**もくじ**

[TOC]

**注意**

- この情報を社外の人に伝える場合は、慎重にお願いします


--- 

## **❏ maio について**

--- 

### キャッシュに関する質問

--- 

#### **Q. キャッシュされる動画の数は各ゾーン毎にいくつですか**

- 各ゾーン毎に基本は1つです。ACP の [ゾーン情報] - [広告キャッシュ数] にて設定されています。


#### **Q. キャッシュされる動画の数はメディア毎だといくつですか**

- 各ゾーン毎に基本は1つですが、同じ動画を複数ダウンロードはしませんので、例えば、2つのゾーンで1回目に再生する動画が同じ場合、ダウンロードする動画の数は1つです。


#### **Q. キャッシュされている動画はどのくらいの間、キャッシュされますか**

- キャッシュが30MBを超えると削除されます。または、アプリをアンインストールする際にも削除されます。
- 30MBは初期値なので変更できます。[メディア情報] - [広告ｷｬｯｼｭｱｳﾄ閾値] にて設定されています。


#### **Q. キャッシュを削除する方法はありますか**

- maio の作成するキャッシュを任意に削除する手段は用意していません。
- なお、同キャッシュは一定の容量（デフォルトは30MB）まで貯まると削除するようになっています。
- アプリケーションを削除するとキャッシュも削除されます。


---

### 動画の再生に関する質問

---

#### **Q. 有効期限切れの動画を再生してしまう事はありますか**

- 再生する直前に、動画の有効期限をチェックします。期限の切れた動画は再生せず、新しい動画を取得します。


#### **Q. 予算切れの動画を再生してしまう事はありますか**

- 10分毎に配信情報を更新しており、配信情報の更新の合間に予算が切れると発生する可能性があります。
- 予算切れに関しては、Android と iOS でチェックの頻度が異なる為、発生頻度には差が出る可能性があります。
    - Android はアプリ復帰後のチェックが無い為、例えば、アプリがバックグラウンドに残り続けた場合、復帰後すぐに再生を行うと発生する可能性があります。
    - iOS は、アプリの復帰後すぐに更新のチェックが行われる為、予算切れは再生しません。


---

### 動画のダウンロードに関する質問

---

#### **Q. 再生する前に新しい動画を取得しますか**

- 既にダウンロードされている動画を使用します。
- ただし、再生する動画の有効期限が切れている場合は、新しい動画をダウンロードしてから再生します。


#### **Q. 動画をダウンロードするのはどのような時ですか**

- 初期化時
- （再生する動画が有効期限切れだった場合）再生直前
- 再生時（次の動画のダウンロード）
- 定期的に行うチェック時
    - 動画の配信情報は、取得してから10分以上経過したら最新を取得します。
    - 配信情報に変更があり、キャッシュに該当の動画が無い場合にダウンロードします。
- （iOSのみ）インターネット接続が復活した時
- （iOSのみ）アプリがアクティブになったとき（アプリが起動したときや、アプリを終了せず一旦iOSのホーム画面に戻り、再度アプリを開いたとき等）


---

### その他

---

#### **Q. iOS／Androidの対応OSバージョンを教えてください**

- iOS 8.0+ (Xcode 9+)
- Anroid 4.1 以降


#### **Q. Unity のバージョンはいくつから対応していますか**

- 5.x 以降対応ですが、Unity Plugin のサンプルは5.5.4p5 以降ないと実行できません。


#### **Q. maio の通信を止める機能はありますか**

- ありません。


#### **Q. maio SDKを入れるとアプリの容量はどの程度増えますか**

(2018年1月時点)

- Android(v1.0.7)
maio Android SDK 導入によりおよそ74KB増

- iOS(v1.2.19)
maio iOS SDK 導入によりおおよそ190KB増


#### **Q. プレイアブルが配信可能なSDKバージョンはいくつからですか**

- iOS：v1.3.0～
- and：v1.1.6～


---

## **❏ maio の実装**

---

### テスト用のID

---

#### **Q. テストに使用できるメディアIDとゾーンIDを教えてください**

- Android
    - [demo android media](https://maio.jp/admincp/publisher/1/media/861)
        - メディアID
            - DemoPublisherMediaForAndroid
        - ゾーンID
            - DemoPublisherZoneForAndroid（リワード動画　スキップなし）
            - DemoPublisherZoneSkippableForAndroid（インタースティシャル動画　スキップあり）
            - DemoPublisherZonePlayableForAndroid（リワード動画　スキップなし）　※プレイアブルのみ

    - [demo android media 2](https://maio.jp/admincp/publisher/1/media/1431)
        - メディアID
            - DemoPublisherMediaForAndroid2
        - ゾーンID
            - DemoPublisherZoneForAndroid2（インタースティシャル動画　スキップあり）

- iOS
    - [demo ios media](https://maio.jp/admincp/publisher/1/media/1)
        - メディアID
            - DemoPublisherMedia
        - ゾーンID
            - DemoPublisherZone（リワード動画　スキップなし）
            - DemoPublisherZoneSkippable（インタースティシャル動画　スキップあり）
            - DemoPublisherZonePlayableForiOS（リワード動画　スキップなし）　※プレイアブルのみ

    - [demo ios media 2](https://maio.jp/admincp/publisher/1/media/1091)
        - メディアID
            - DemoPublisherMedia2
        - ゾーンID
            - DemoPublisherZone3（リワード動画　スキップなし）

---

### maio の初期化

---

#### **Q. maio の"初期化"は他社に比べて時間がかかると言われてしまうのは何故ですか**

- 他社は手動で動画の取得を行うところがほとんどですが、maio は自動でダウンロードします。初期化時に動画のダウンロードも行っていますので、その分の時間がかかっています。
- メディアIDに紐づく有効なゾーンはすべて対象になりますので、不要なゾーンは無効にするか削除する事で初期化を早くする事ができます。


---

### ゾーンについて

---

#### **Q. ゾーンはたくさん作っても問題ありませんか？**

- ゾーンの数によってmaio の初期化に時間がかかってしまう為、必要な分だけ作成してください。
　アプリ内で使用していなくても、作成したゾーンはすべて初期化の対象になります。


---

### 再生について

---

#### **Q. canShow がTrueになりません**

- canShow がTrueにならない理由は以下の通りです
    - 在庫が無い場合（maioDidFail:reason:やonFailedも発生する）
    - フリークエンシー／リーセンシーによる制限による場合
    - 広告のダウンロード中である場合
    - 広告の期限が切れた場合

#### **Q. onChangeCanShow／maioDidChangeCanShow（広告の配信可能状態が変更されたら呼ばれるリスナー(デリゲート)）が呼ばれません**

- 初期化直後は False／No です
    - 再生できる状態は True／Yes です
    - 再生できない状態は False／No です

- 再生直後でも、次の動画が既に準備できている場合は呼ばれません

- onChangeCanShow／maioDidChangeCanShow を待って再生するよう実装を行うと、2回目以降の再生で呼ばれない事がある為、推奨しません
    - 例えば、demoIDを使用するとテスト広告が流れますが、テスト広告はダウンロードに時間がかからず3～4本のローテーションなので再生可能な状態が続きます
    - そのような場合、初期化直後の1回は呼ばれますが、何度再生しても2回目以降は呼ばれない状態になりやすいです


---

### 実装方法

---

#### **Q. maio を簡単に実装する方法を教えてください**

- Quickstart をご確認ください。

    - Android  
    https://github.com/imobile-maio/maio-Android-SDK#quickstart
    - iOS  
    https://github.com/imobile-maio/maio-iOS-SDK#quick-start


#### **Q. Swiftでのmaio 実装方法を教えてください**

- Swift 上で Objective-C コードのライブラリ等を使用する場合、Bridging Header ファイルを作成する必要があります。
- maioでは資料をご用意しておりませんので、下記を参考にお試しください。
    - Swift: Bridging-Header 作成・設定方法（Xcode 7.2 対応）  
    http://www.sirochro.com/note/swift-bridging-header-generate/

    - 【Swift】maioのSDKをswiftで組み込む【動画広告】  
    https://qiita.com/hatch/items/8bcfac2d603f661274c4


---

### APIについて

---

#### **Q. Android と iOS で違いはありますか**

- 初期化を行った後、広告表示準備が完了したら呼ばれるリスナー(デリゲート)の呼ばれるタイミングが違います。

    - iOS ： maioDidInitialize()
        - 動画が配信可能になったら呼ばれる
    - Android ： onInitialized()
        - SDKの準備が完了したら（動画が配信可能でなくても）呼ばれる

---

### iOS

---

#### **Q. 再生時にエラーが出て再生できません**

- 下記のようなエラーが出ていたら、`-ObjC`の追加が必要です。

```
-[UIView currentInterfaceOrientation]: unrecognized selector sent to instance 0x12f9063a0
*** Terminating app due to uncaught exception 'NSInvalidArgumentException', reason: '-[UIView currentInterfaceOrientation]: unrecognized selector sent to instance 0x12f9063a0'
```

- 設定方法
    - [ProjectSettings] >　[TARGETS] > [Build Settings] > [Other Linker Flags]の項目に`-ObjC`を追加します。


---

### Unity

---

#### **Q. Unityでリワード処理がAndroidでだけ呼ばれません**

- maio Android SDK の既知の事象で、イベントハンドラがメインスレッドで呼ばれないというものがございます。

回避策として、以下はサンプルコードの例です。
 HandleOnChangedCanShow にて _mainQueue を lock して、_mainQueue.Enqueue(() => { }) の中で処理を行っています。

例：
```
    /// 表示が可否が変更された際に呼ばれます。
    public void HandleOnChangedCanShow(string zoneId, bool newValue)
    {
        Debug.LogFormat("Maio.OnChangedCanShow('{0}', {1})", zoneId, newValue);
        lock (_mainQueue) {
            _mainQueue.Enqueue(() => {
                showAdButtonText.text = "Play Ad";
                showAdButton.interactable = newValue;
            });
        }
    }
```

参考：[イベントハンドラからUnity APIを利用する際の注意点（Get Started · imobile-maio/maio-Unity-Plugin Wiki）](https://github.com/imobile-maio/maio-Unity-Plugin/wiki/Get-Started#%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%83%8F%E3%83%B3%E3%83%89%E3%83%A9%E3%81%8B%E3%82%89unity-api%E3%82%92%E5%88%A9%E7%94%A8%E3%81%99%E3%82%8B%E9%9A%9B%E3%81%AE%E6%B3%A8%E6%84%8F%E7%82%B9)


---

### 複数メディアID

---

#### **Q. SSP で maio を使っていますが、AdMobメディエーションでも maio を配信できますか**

- SSP と AdMobメディエーションでメディアIDは別のIDを使用してください。
- その他の実装方法、注意事項等につきましては AdMobメディエーション、各 SSP の実装ガイドに従ってください。


#### **Q. 2つのSSP で maio を配信できますか**

- どちらか片方の SSP が 複数メディアIDの実装 に対応している場合、実装が可能です。


#### **Q. 複数メディアIDとなるパターンと実装方法を教えてください**

- maioを複数経路で実装するガイド
    - [iOS](https://github.com/imobile-maio/maio-iOS-SDK/wiki/maio%E3%82%92%E8%A4%87%E6%95%B0%E7%B5%8C%E8%B7%AF%E3%81%A7%E5%AE%9F%E8%A3%85%E3%81%99%E3%82%8B%E3%82%AC%E3%82%A4%E3%83%89)

    - [Android](https://github.com/imobile-maio/maio-Android-SDK/wiki/maio%E3%82%92%E8%A4%87%E6%95%B0%E7%B5%8C%E8%B7%AF%E3%81%A7%E5%AE%9F%E8%A3%85%E3%81%99%E3%82%8B%E3%82%AC%E3%82%A4%E3%83%89)

- 複数メディアIDの実装ガイド
    - [Android](https://github.com/imobile-maio/maio-iOS-SDK/wiki/maio%E3%82%92%E8%A4%87%E6%95%B0%E7%B5%8C%E8%B7%AF%E3%81%A7%E5%AE%9F%E8%A3%85%E3%81%99%E3%82%8B%E3%82%AC%E3%82%A4%E3%83%89)

    - [iOS](https://github.com/imobile-maio/maio-Android-SDK/wiki/%E8%A4%87%E6%95%B0%E3%83%A1%E3%83%87%E3%82%A3%E3%82%A2ID%E3%81%AE%E5%AE%9F%E8%A3%85%E3%82%AC%E3%82%A4%E3%83%89)


---

## ❏ AdMob

---

### AdMob 実装方法

---

#### **Q. AdMob で maio を配信する方法を教えてください**

- maio は AdMob と正式連携しております。AdMob の連携ガイドをご確認ください

    - Android  
    https://developers.google.com/admob/android/mediation/maio
    - iOS  
    https://developers.google.com/admob/ios/mediation/maio
    - Unity  
    https://developers.google.com/admob/unity/mediation/maio


#### **Q. 現在 maio を使用しています。AdMob に移行する方法を教えてください**

1. 既存のmaio に関する記述はすべて削除し、AdMob を実装します。  
（Unity の場合、maio Unity Plugin も不要ですので、導入されている場合は外してから AdMob を実装してください）
2. AdMob と maio の連携ガイドに従って maio を連携します。

- AdMob の実装ガイド

    - Android  
    https://developers.google.com/admob/android/quick-start
    - iOS  
    https://developers.google.com/admob/ios/quick-start
    - Unity  
    https://developers.google.com/admob/unity/start

- AdMob と maio の連携ガイド

    - Android  
    https://developers.google.com/admob/android/mediation/maio
    - iOS  
    https://developers.google.com/admob/ios/mediation/maio
    - Unity  
    https://developers.google.com/admob/unity/mediation/maio


**AdMob のAndroid に関する仕様変更**

- Android のアダプター v1.1.8.0 以降、dependenciesにアダプターのみ記述する仕様になりました。v1.1.8.0 未満をお使いのデベロッパーに v1.1.8.0 以上の更新をお願いする場合は、アダプターにmaio SDK が同梱されている旨をお伝えし、maio SDK のimplementation は削除して頂いてください。

- v1.1.8.0 以降

```
dependencies {

   implementation 'com.google.ads.mediation:maio:1.1.8.0'
}
```

- v1.1.8.0 未満

```
dependencies {

   implementation 'com.maio:android-sdk:1.1.7'
   implementation 'com.google.ads.mediation:maio:1.1.7.0'
}
```


#### **Q. AdMob で maio のメディアID、ゾーンIDはどうやって使いますか**

- AdMob のダッシュボードに設定して使用します。
- ソースコードには、maio を設定したメディエーショングループの広告ユニットIDを記述します。


---

### AdMob テスト方法

---

#### **Q. AdMob で maio の再生をテストする方法を教えてください**

- 「テスト端末を有効にする」方法と、「メディエーション テストスイートを使う」方法があります。
- メディエーション テストスイートはAndroid の動画リワードで正常に動作しない報告があります。（調査中）

- AdMob のテスト端末を有効にする
    - maio のテスト動画が流れます
        - AdMob テスト広告（Google Developers）
            - iOS：https://developers.google.com/admob/ios/test-ads?hl=ja#enable_test_devices
            - Android：https://developers.google.com/admob/android/test-ads?hl=ja#enable_test_devices

- メディエーション テストスイートを使う
    - コードの記述を行って無くても使用でき、SDKとアダプターが正しく導入されているかを確認できます
    - maio の本番動画が流れます（調査中）
        - メディエーション テストスイート（Google Developers）
            - iOS：https://developers.google.com/admob/ios/mediation-test-suite?hl=ja
            - Android：https://developers.google.com/admob/android/mediation-test-suite?hl=ja


---

## ❏ MoPub

---

### MoPub 実装方法

---

#### **Q. MoPub で maio を配信する方法を教えてください**

- MoPub で maio を配信する為のアダプターをご用意しております。

    - Android  
    https://github.com/imobile-maio/maio-Android-MoPubMediationAdapter
    - iOS  
    https://github.com/imobile-maio/maio-iOS-MoPubMediationAdapter


#### **Q. MoPub で maio のメディアID、ゾーンIDはどうやって使いますか**

- MoPub のダッシュボードに設定して使用します。
- ソースコードには、maio を設定した広告ユニットID（Ad unit ID）を記述します。


---

## ❏ さいごに

---

### お問い合わせを頂いたら

---

#### **ヒアリングシート**

以下の内容を可能でしたら頂いてください

- パブリッシャー名：
- 対象APP：
- APP URL：
- メディアID：
- ゾーンID：
- 対象OS：
    - iOS
    - Android
- 対象OSバージョン：  
（iOS 9.3.3/Android 6.0 など）
- 対象機種：  
（iPhone6S/Galaxy S7 edge など）
- maioSDKバージョン：  
（iOS SDK 1.0.9/Android SDK 1.0.2 など）
- 開発ツール：  
    - Xcode
    - Unity
    - Cocos2d-x
- 開発ツールバージョン：  
（Unity 5.3.5/Cocos2d-x v3.10 など）
- 通信環境：
    - Wi-Fi
    - LTE
    - 4G
    - 3G
- 現象発生の日時：
- 発生頻度：  
（毎回必ず起こるのか、稀にしか起こらないのか、また稀に起こる場合はどの程度の頻度なのか等）
- 現象の詳細：
- スクリーンショット：
- 現象発生時とその前後のログ：
- 現象再現用のサンプルプロジェクト一式：  
（本番用のプロジェクトそのものを添付する事はご遠慮下さい）  
（再現できない等により難しい場合には、maio SDK を呼び出している箇所とその周辺コードをご教示下さい）
- 現象発生時のキャプチャ動画：  
（現象の発生フローが確認できるもの）


#### **技術的なお問い合わせはmaio tech サポートフォームへ**

- maio tech サポート 問い合わせ  
https://maio.jp/techsupport/index.html