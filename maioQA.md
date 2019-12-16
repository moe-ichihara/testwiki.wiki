<a id="mokuji"></a>

```
注意：ここに記載された情報を社外の人に伝える場合は、慎重にお願いします
```

- **maio について**
    - <a href="#cache">キャッシュについて</a>
        - <a href="#cache-1">キャッシュされる動画の数は各ゾーン毎にいくつですか</a>
        - <a href="#cache-2">キャッシュされる動画の数はメディア毎だといくつですか</a>
        - <a href="#cache-3">キャッシュされている動画はどのくらいの間、キャッシュされますか</a>
        - <a href="#cache-4">キャッシュを削除する方法はありますか</a>
    - <a href="#playback">再生について</a>
        - <a href="#playback-1">有効期限切れの動画を再生してしまう事はありますか</a>
        - <a href="#playback-2">予算切れの動画を再生してしまう事はありますか</a>
    - <a href="#download">動画のダウンロードについて</a>
        - <a href="#download-1">再生する前に新しい動画を取得しますか</a>
        - <a href="#download-2">動画をダウンロードするのはどのような時ですか</a>
    - <a href="#Maio-Other">その他</a>
        - <a href="#Maio-Other-1">iOS／Androidの対応OSバージョンを教えてください</a>
        - <a href="#Maio-Other-2">Unityのバージョンはいくつから対応していますか</a>
        - <a href="#Maio-Other-3">maioの通信を止める機能はありますか</a>
        - <a href="#Maio-Other-4">maio SDKを入れるとアプリの容量はどの程度増えますか</a>
        - <a href="#Maio-Other-5">プレイアブルが配信可能なSDKバージョンはいくつからですか</a>
        - <a href="#Maio-Other-6">maioの"初期化"は他社に比べて時間がかかると言われてしまうのは何故ですか</a>
- **maio の実装**
    - <a href="#Implementation">実装方法</a>
        - <a href="#Implementation-1">maioを簡単に実装する方法を教えてください</a>
        - <a href="#Implementation-2">Swiftでのmaio実装方法を教えてください</a>
    - <a href="#Listener">リスナー(デリゲート)</a>
        - <a href="#Listener-1">canShowがTrueになりません</a>
        - <a href="#Listener-2">onChangeCanShow／maioDidChangeCanShowが呼ばれません</a>
        - <a href="#Listener-3">AndroidとiOSでリスナー(デリゲート)の仕様に違いはありますか</a>
    - <a href="#iOS">iOS</a>
        - <a href="#iOS-1">再生時にエラーが出て再生できません</a>
    - <a href="#Unity">Unity</a>
        - <a href="#Unity-1">リワード処理がAndroidでだけ呼ばれません</a>
    - <a href="#Multiple">複数メディアID</a>
        - <a href="#Multiple-1">複数メディアIDとなるパターンと実装方法を教えてください</a>
        - <a href="#Multiple-2">SSPでmaioを使っていますが、AdMobメディエーションでもmaioを配信できますか</a>
        - <a href="#Multiple-3">2つのSSPでmaioを配信できますか</a>
    - <a href="#Implementation-Other">その他</a>
        - <a href="#Implementation-Other-1">テストに使用できるメディアIDとゾーンIDはありますか</a>
        - <a href="#Implementation-Other-2">ゾーンはたくさん作っても問題ありませんか？</a>
- <a href="#AdMob">**AdMob**</a>
    - <a href="#AdMob-1">AdMobでmaioを配信する方法を教えてください</a>
    - <a href="#AdMob-2">現在maioを使用しています。AdMobに移行する方法を教えてください</a>
    - <a href="#AdMob-3">AdMobでmaioのメディアID、ゾーンIDはどうやって使いますか</a>
    - <a href="#AdMob-4">AdMobでmaioの再生をテストする方法を教えてください</a>
- <a href="#MoPub">**MoPub**</a>
    - <a href="#MoPub-1">MoPubでmaioを配信する方法を教えてください</a>
    - <a href="#MoPub-2">MoPubでmaioのメディアID、ゾーンIDはどうやって使いますか</a>
- <a href="#Support">**お問い合わせを頂いたら**</a>
    - <a href="#Support-1">ヒアリングシート</a>
    - <a href="#Support-2">技術的なお問い合わせはmaio techサポートフォームへ</a>

<a href="#mokuji">▲ Page Top</a>

---

## maio について

### <a id="cache">キャッシュについて</a>

#### <a id="cache-1">Q. キャッシュされる動画の数は各ゾーン毎にいくつですか</a>
- 各ゾーン毎に基本は1つです。ACPの [ゾーン情報] - [広告キャッシュ数] にて設定されています。

#### <a id="cache-2">Q. キャッシュされる動画の数はメディア毎だといくつですか</a>
- 各ゾーン毎に基本は1つですが、同じ動画を複数ダウンロードはしませんので、例えば、2つのゾーンで1回目に再生する動画が同じ場合、ダウンロードする動画の数は1つです。

#### <a id="cache-3">Q. キャッシュされている動画はどのくらいの間、キャッシュされますか</a>
- キャッシュが30MBを超えると削除されます。または、アプリをアンインストールする際にも削除されます。
- 30MBは初期値なので変更できます。[メディア情報] - [広告ｷｬｯｼｭｱｳﾄ閾値] にて設定されています。

#### <a id="cache-4">Q. キャッシュを削除する方法はありますか</a>
- maioの作成するキャッシュを任意に削除する手段は用意していません。
- なお、同キャッシュは一定の容量（デフォルトは30MB）まで貯まると削除するようになっています。
- アプリケーションを削除するとキャッシュも削除されます。

<a href="#mokuji">▲ Page Top</a>

### <a id="playback">再生について</a>

#### <a id="playback-1">Q. 有効期限切れの動画を再生してしまう事はありますか</a>
- 再生する直前に、動画の有効期限をチェックします。期限の切れた動画は再生せず、新しい動画を取得します。

#### <a id="playback-2">Q. 予算切れの動画を再生してしまう事はありますか</a>
- 10分毎に配信情報を更新しており、配信情報の更新の合間に予算が切れると発生する可能性があります。
- 予算切れに関しては、AndroidとiOSでチェックの頻度が異なる為、発生頻度には差が出る可能性があります。
    - Androidはアプリ復帰後のチェックが無い為、例えば、アプリがバックグラウンドに残り続けた場合、復帰後すぐに再生を行うと発生する可能性があります。
    - iOSは、アプリの復帰後すぐに更新のチェックが行われる為、予算切れは再生しません。

<a href="#mokuji">▲ Page Top</a>

### <a id="download">動画のダウンロードについて</a>

#### <a id="download-1">Q. 再生する前に新しい動画を取得しますか</a>
- 既にダウンロードされている動画を使用します。
- ただし、再生する動画の有効期限が切れている場合は、新しい動画をダウンロードしてから再生します。

#### <a id="download-2">Q. 動画をダウンロードするのはどのような時ですか</a>
- 初期化時
- （再生する動画が有効期限切れだった場合）再生直前
- 再生時（次の動画のダウンロード）
- 定期的に行うチェック時
    - 動画の配信情報は、取得してから10分以上経過したら最新を取得します。
    - 配信情報に変更があり、キャッシュに該当の動画が無い場合にダウンロードします。
- （iOSのみ）インターネット接続が復活した時
- （iOSのみ）アプリがアクティブになったとき（アプリが起動したときや、アプリを終了せず一旦iOSのホーム画面に戻り、再度アプリを開いたとき等）

<a href="#mokuji">▲ Page Top</a>

### <a id="Maio-Other">その他</a>

#### <a id="Maio-Other-1">Q. iOS／Androidの対応OSバージョンを教えてください</a>
- iOS 8.0+ (Xcode 9+)
- Anroid 4.1 以降

#### <a id="Maio-Other-2">Q. Unityのバージョンはいくつから対応していますか</a>
- 5.x 以降対応ですが、Unity Pluginのサンプルは5.5.4p5 以降で実行できます。

#### <a id="Maio-Other-3">Q. maioの通信を止める機能はありますか</a>
- ありません。

#### <a id="Maio-Other-4">Q. maio SDKを入れるとアプリの容量はどの程度増えますか</a>
(2018年1月時点)
- Android(v1.0.7)
    - maio Android SDK 導入によりおよそ74KB増
- iOS(v1.2.19)
    - maio iOS SDK 導入によりおおよそ190KB増

#### <a id="Maio-Other-5">Q. プレイアブルが配信可能なSDKバージョンはいくつからですか</a>
- iOS：v1.3.0～
- and：v1.1.6～

#### <a id="Maio-Other-6">Q. maioの"初期化"は他社に比べて時間がかかると言われてしまうのは何故ですか</a>
- 他社は手動で動画の取得を行うところがほとんどですが、maioは自動でダウンロードします。初期化時に動画のダウンロードも行っていますので、その分の時間がかかっています。
- メディアIDに紐づく有効なゾーンはすべて対象になりますので、不要なゾーンは無効にするか削除する事で初期化を早くする事ができます。

<a href="#mokuji">▲ Page Top</a>

## maio の実装

### <a id="Implementation">実装方法</a>

#### <a id="Implementation-1">Q. maioを簡単に実装する方法を教えてください</a>
- Quickstart をご確認ください。
    - Android  
    https://github.com/imobile-maio/maio-Android-SDK#quickstart
    - iOS  
    https://github.com/imobile-maio/maio-iOS-SDK#quick-start

#### <a id="Implementation-2">Q. Swiftでのmaio実装方法を教えてください</a>
- Swift上でObjective-Cコードのライブラリ等を使用する場合、Bridging Headerファイルを作成する必要があります。
- maioでは資料をご用意しておりませんので、下記を参考にお試しください。
    - Swift: Bridging-Header 作成・設定方法（Xcode 7.2 対応）  
    http://www.sirochro.com/note/swift-bridging-header-generate/

    - 【Swift】maioのSDKをswiftで組み込む【動画広告】  
    https://qiita.com/hatch/items/8bcfac2d603f661274c4

<a href="#mokuji">▲ Page Top</a>

### <a id="Listener">リスナー(デリゲート)</a>

#### <a id="Listener-1">Q. canShowがTrueになりません</a>
- canShow がTrueにならない理由は以下の通りです
    - 在庫が無い場合（maioDidFail:reason:やonFailedも発生する）
    - フリークエンシー／リーセンシーによる制限による場合
    - 広告のダウンロード中である場合
    - 広告の期限が切れた場合

#### <a id="Listener-2">Q. onChangeCanShow／maioDidChangeCanShowが呼ばれません</a>
- 初期化直後は False／No です
    - 再生できる状態は True／Yes です
    - 再生できない状態は False／No です
- 再生直後でも、次の動画が既に準備できている場合は呼ばれません
- onChangeCanShow／maioDidChangeCanShowを待って再生するよう実装を行うと、2回目以降の再生で呼ばれない事がある為、推奨しません
    - 例えば、demoIDを使用するとテスト広告が流れますが、テスト広告はダウンロードに時間がかからず3～4本のローテーションなので再生可能な状態が続きます
    - そのような場合、初期化直後の1回は呼ばれますが、何度再生しても2回目以降は呼ばれない状態になりやすいです

#### <a id="Listener-3">Q. AndroidとiOSでリスナー(デリゲート)の仕様に違いはありますか</a>
- 初期化を行った後、広告表示準備が完了したら呼ばれるリスナー(デリゲート)の呼ばれるタイミングが違います。
    - iOS ： maioDidInitialize()
        - 動画が配信可能になったら呼ばれる
    - Android ： onInitialized()
        - SDKの準備が完了したら（動画が配信可能でなくても）呼ばれる

<a href="#mokuji">▲ Page Top</a>

### <a id="iOS">iOS</a>

#### <a id="iOS-1">Q. 再生時にエラーが出て再生できません</a>
- 下記のようなエラーが出ていたら、`-ObjC`の追加が必要です。

```
-[UIView currentInterfaceOrientation]: unrecognized selector sent to instance 0x12f9063a0
*** Terminating app due to uncaught exception 'NSInvalidArgumentException', reason: '-[UIView currentInterfaceOrientation]: unrecognized selector sent to instance 0x12f9063a0'
```

- 設定方法
    - [ProjectSettings] >　[TARGETS] > [Build Settings] > [Other Linker Flags]の項目に`-ObjC`を追加します。

<a href="#mokuji">▲ Page Top</a>

### <a id="Unity">Unity</a>

#### <a id="Unity-1">Q. リワード処理がAndroidでだけ呼ばれません</a>
- maio Android SDKの既知の事象で、イベントハンドラがメインスレッドで呼ばれないというものがございます。

回避策として、以下はサンプルコードの例です。
 HandleOnChangedCanShowにて_mainQueueをlockして、_mainQueue.Enqueue(() => { }) の中で処理を行っています。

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

<a href="#mokuji">▲ Page Top</a>

### <a id="Multiple">複数メディアID</a>

#### <a id="Multiple-1">Q. 複数メディアIDとなるパターンと実装方法を教えてください</a>
- maioを複数経路で実装するガイド
    - [iOS](https://github.com/imobile-maio/maio-iOS-SDK/wiki/maio%E3%82%92%E8%A4%87%E6%95%B0%E7%B5%8C%E8%B7%AF%E3%81%A7%E5%AE%9F%E8%A3%85%E3%81%99%E3%82%8B%E3%82%AC%E3%82%A4%E3%83%89)

    - [Android](https://github.com/imobile-maio/maio-Android-SDK/wiki/maio%E3%82%92%E8%A4%87%E6%95%B0%E7%B5%8C%E8%B7%AF%E3%81%A7%E5%AE%9F%E8%A3%85%E3%81%99%E3%82%8B%E3%82%AC%E3%82%A4%E3%83%89)

- 複数メディアIDの実装ガイド
    - [Android](https://github.com/imobile-maio/maio-iOS-SDK/wiki/maio%E3%82%92%E8%A4%87%E6%95%B0%E7%B5%8C%E8%B7%AF%E3%81%A7%E5%AE%9F%E8%A3%85%E3%81%99%E3%82%8B%E3%82%AC%E3%82%A4%E3%83%89)

    - [iOS](https://github.com/imobile-maio/maio-Android-SDK/wiki/%E8%A4%87%E6%95%B0%E3%83%A1%E3%83%87%E3%82%A3%E3%82%A2ID%E3%81%AE%E5%AE%9F%E8%A3%85%E3%82%AC%E3%82%A4%E3%83%89)

#### <a id="Multiple-2">Q. SSPでmaioを使っていますが、AdMobメディエーションでもmaioを配信できますか</a>
- SSPとAdMobメディエーションでメディアIDは別のIDを使用してください。
- その他の実装方法、注意事項等につきましてはAdMobメディエーション、各SSPの実装ガイドに従ってください。

#### <a id="Multiple-3">Q. 2つのSSPでmaioを配信できますか</a>
- どちらか片方のSSPが複数メディアIDの実装に対応している場合、実装が可能です。

<a href="#mokuji">▲ Page Top</a>

### <a id="Implementation-Other">その他</a>

#### <a id="Implementation-Other-1">Q. テストに使用できるメディアIDとゾーンIDはありますか</a>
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

#### <a id="Implementation-Other-2">Q. ゾーンはたくさん作っても問題ありませんか？</a>
- ゾーンの数によってmaioの初期化に時間がかかってしまう為、必要な分だけ作成してください。
- アプリ内で使用していなくても、作成したゾーンはすべて初期化の対象になります。

<a href="#mokuji">▲ Page Top</a>

## <a id="AdMob">AdMob</a>

#### <a id="AdMob-1">Q. AdMobでmaioを配信する方法を教えてください</a>
- maioはAdMobと正式連携しております。AdMobの連携ガイドをご確認ください
    - Android  
    https://developers.google.com/admob/android/mediation/maio
    - iOS  
    https://developers.google.com/admob/ios/mediation/maio
    - Unity  
    https://developers.google.com/admob/unity/mediation/maio

#### <a id="AdMob-2">Q. 現在maioを使用しています。AdMobに移行する方法を教えてください</a>
1. 既存のmaioに関する記述はすべて削除し、AdMobを実装します。  
（Unityの場合、maio Unity Pluginも不要ですので、導入されている場合は外してからAdMobを実装してください）
2. AdMobとmaioの連携ガイドに従ってmaioを連携します。

- AdMobの実装ガイド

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


**AdMobのAndroidに関する仕様変更**

- Androidのアダプターv1.1.8.0以降、dependenciesにアダプターのみ記述する仕様になりました。v1.1.8.0未満をお使いのデベロッパーにv1.1.8.0以上の更新をお願いする場合は、アダプターにmaio SDKが同梱されている旨をお伝えし、maio SDKのimplementationは削除して頂いてください。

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

#### <a id="AdMob-3">Q. AdMobでmaioのメディアID、ゾーンIDはどうやって使いますか</a>
- AdMobのダッシュボードに設定して使用します。
- ソースコードには、maioを設定したメディエーショングループの広告ユニットIDを記述します。

#### <a id="AdMob-4">Q. AdMobでmaioの再生をテストする方法を教えてください</a>
- 「テスト端末を有効にする」方法と、「メディエーション テストスイートを使う」方法があります。
- メディエーション テストスイートはAndroidの動画リワードで正常に動作しない報告があります。（調査中）

- AdMob のテスト端末を有効にする
    - maioのテスト動画が流れます
        - AdMob テスト広告（Google Developers）
            - iOS：https://developers.google.com/admob/ios/test-ads?hl=ja#enable_test_devices
            - Android：https://developers.google.com/admob/android/test-ads?hl=ja#enable_test_devices

- メディエーション テストスイートを使う
    - コードの記述を行って無くても使用でき、SDKとアダプターが正しく導入されているかを確認できます
    - maioの本番動画が流れます（調査中）
        - メディエーション テストスイート（Google Developers）
            - iOS：https://developers.google.com/admob/ios/mediation-test-suite?hl=ja
            - Android：https://developers.google.com/admob/android/mediation-test-suite?hl=ja

<a href="#mokuji">▲ Page Top</a>

## <a id="MoPub">MoPub</a>

#### <a id="MoPub-1">Q. MoPubでmaioを配信する方法を教えてください</a>
- MoPubでmaioを配信する為のアダプターをご用意しております。
    - Android  
    https://github.com/imobile-maio/maio-Android-MoPubMediationAdapter
    - iOS  
    https://github.com/imobile-maio/maio-iOS-MoPubMediationAdapter

#### <a id="MoPub-2">Q. MoPubでmaioのメディアID、ゾーンIDはどうやって使いますか</a>
- MoPubのダッシュボードに設定して使用します。
- ソースコードには、maioを設定した広告ユニットID（Ad unit ID）を記述します。

<a href="#mokuji">▲ Page Top</a>

## <a id="Support">お問い合わせを頂いたら</a>

#### <a id="Support-1">ヒアリングシート</a>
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

#### <a id="Support-2">技術的なお問い合わせはmaio tech サポートフォームへ</a>
- maio tech サポート 問い合わせ  
https://maio.jp/techsupport/index.html

<a href="#mokuji">▲ Page Top</a>