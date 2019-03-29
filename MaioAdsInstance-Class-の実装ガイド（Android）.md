## もくじ
1. AdMob メディエーションで maio を連携 × maio 直実装　　※全パターン図を入れるかも
2. SSP で maioを連携 × maio 直実装
3. SSP で maioを連携 × AdMob メディエーションで maio を連携
4. SSP1 で maioを連携 × SSP2 で maioを連携
5. maio のメディアIDを2つ使用


## maio と提携しているアドプラットフォーム（連携パートナー）
- Ad Generation
- Adstir
- アドフリくん
- Geniee
- viidle
- fluct
- AdMobメディエーション
- Ironsourse
- mopub


## 1. AdMob メディエーションで maio を連携 × maio 直実装

#### 1-1. maioSDK の設定
maioSDK は AdMob メディエーションで導入されたものを使います。新しく maioSDK を追加する必要はありません。

#### 1-2. 広告の表示方法
AdMob メディエーション の実装方法につきましては、AdMob メディエーションのドキュメントをご確認ください。
[スタートガイド（Android）](https://developers.google.com/admob/android/quick-start?hl=ja)
[動画リワード広告](https://developers.google.com/admob/android/rewarded-video?hl=ja)
[インタースティシャル広告](https://developers.google.com/admob/android/interstitial?hl=ja)
[maio と AdMobメディエーションの連携](https://developers.google.com/admob/android/mediation/maio?hl=ja)


```java
// Maio.frameworkのインポート
import jp.maio.sdk.android.FailNotificationReason;
import jp.maio.sdk.android.MaioAds;
import jp.maio.sdk.android.MaioAdsInstance;
import jp.maio.sdk.android.MaioAdsListener;

// maio から発行されるメディアID、ゾーンIDに差し替えてください。
// メディアID、ゾーンIDはAdMobメディエーションで使用しているIDとは別のIDを使用してください。
private final String MEDIA_ID = "DemoPublisherMediaForAndroid";
private final String ZONE_ID = "DemoPublisherZoneForAndroid";

private MaioAdsInstance maio;

// AdMobのSDKを初期化します。
MobileAds.initialize(this, "YOUR_ADMOB_APP_ID");

// 例として動画リワード広告を初期化します。
mRewardedVideoAd = MobileAds.getRewardedVideoAdInstance(this);
mRewardedVideoAd.setRewardedVideoAdListener(this);

// AdMobの動画をロードします。
loadRewardedVideoAd();

private void loadRewardedVideoAd() {
    mRewardedVideoAd.loadAd("YOUR_ADMOB_AD_UNIT_ID",
            new AdRequest.Builder().build());
}

// AdMobのリスナー定義
@Override
public void onRewardedVideoAdLoaded() {
    Toast.makeText(this, "onRewardedVideoAdLoaded", Toast.LENGTH_SHORT).show();
    // 広告が表示可能ならトリガーを有効化
}

// maioを初期化します。
maio = MaioAds.initWithNonDefaultMediaId(this, MEDIA_ID, new MaioAdsListener() {
    @Override
    //変更時の処理
    public void onChangedCanShow(String zoneId, boolean newValue) {
        // 広告が表示可能ならトリガーを有効化
    }
    @Override
    //再生終了時に呼ばれる処理
    public void onFinishedAd(int playtime, boolean skipped, int duration, String zoneId) {
        // ユーザへのリワード付与処理
    }
});

// AdMobを表示する
if (mRewardedVideoAd.isLoaded()) {
    mRewardedVideoAd.show();
}

// maioを表示する
if(Maio.canShow(ZONE_ID)){
    Maio.show(ZONE_ID);
}

```


## 2. SSP で maioを連携 × maio 直実装

#### 2-1. maioSDK の設定
maioSDK は SSPで導入されたものを使います。新しく maioSDK を追加する必要はありません。

#### 2-2. 広告の表示方法
SSP の実装方法につきましては、各アドプラットフォームのドキュメントをご確認ください。

```java
// Maio.frameworkのインポート
import jp.maio.sdk.android.FailNotificationReason;
import jp.maio.sdk.android.MaioAds;
import jp.maio.sdk.android.MaioAdsInstance;
import jp.maio.sdk.android.MaioAdsListener;

// maio から発行されるメディアID、ゾーンIDに差し替えてください。
// メディアID、ゾーンIDはSSPで使用しているIDとは別のIDを使用してください。
private final String MEDIA_ID = "DemoPublisherMediaForAndroid";
private final String ZONE_ID = "DemoPublisherZoneForAndroid";

private MaioAdsInstance maio;

// SSPのSDKを初期化します。
SSP.init();

// SSPのSDKをロードします。
SSP.load();

// SSPのリスナー定義
public void SSPAdLoaded(String id) {
    // 広告が表示可能ならトリガーを有効化
}

// maioを初期化します。
maio = MaioAds.initWithNonDefaultMediaId(this, MEDIA_ID, new MaioAdsListener() {
    @Override
    //変更時の処理
    public void onChangedCanShow(String zoneId, boolean newValue) {
        // 広告が表示可能ならトリガーを有効化
    }
    @Override
    //再生終了時に呼ばれる処理
    public void onFinishedAd(int playtime, boolean skipped, int duration, String zoneId) {
        // ユーザへのリワード付与処理
    }
});

// SSPを表示する
if (SSPAd.isLoaded()) {
    SSPAd.show();
}

// maioを表示する
if(Maio.canShow(ZONE_ID)){
    Maio.show(ZONE_ID);
}

```


## 3. SSP で maioを連携 × AdMob メディエーションで maio を連携
AdMob メディエーションの maio 連携アダプターは複数のメディアIDにて maio が配信できるよう対応しており、仕様上は両方で maio が再生可能です。
- 実装方法はSSP のAdMob メディエーションとの連携方法を参照ください。
- SSP の実装方法につきましては、SSP のドキュメントをご確認ください。
- AdMob メディエーション の実装方法につきましては、AdMob メディエーションのドキュメントをご確認ください。


## 4. SSP1 で maioを連携 × SSP2 で maioを連携
各 SSP　が複数のメディアIDにて maio が配信できるよう対応しているかどうか把握しておりません。
各 SSP へお問い合わせください。


## 5. maio のメディアIDを2つ使用

#### 5-1. maioSDK の設定
maioSDK を 1つ導入してください。maioSDK の導入方法は[こちら](https://github.com/imobile-maio/maio-Android-SDK/wiki/Project-Setup---Android-Studio)

#### 5-2. 広告の表示方法
2つ以上のメディアIDを使用する場合は、`initWithNonDefaultMediaId()` で初期化します。
既にinit()で実装されている場合、既存のソースコードを変更する必要はありません。
2つめ以降のメディアIDで `initWithNonDefaultMediaId()` をお使いください。

```java
// Maio.frameworkのインポート
import jp.maio.sdk.android.FailNotificationReason;
import jp.maio.sdk.android.MaioAds;
import jp.maio.sdk.android.MaioAdsInstance;
import jp.maio.sdk.android.MaioAdsListener;

// maio から発行されるメディアID、ゾーンIDに差し替えてください。
private final String MEDIA_ID = "DemoPublisherMediaForAndroid";
private final String MEDIA_ID2 = "DemoPublisherMediaForAndroid2";
private final String ZONE_ID = "DemoPublisherZoneForAndroid";
private final String ZONE_ID2 = "DemoPublisherZoneForAndroid2";

private MaioAdsInstance maio;
private MaioAdsInstance maio2;

// 広告の配信テスト設定を行います。アプリをリリースする際にはコメントアウトして下さい。
MaioAds.setAdTestMode(true);

// 1つ目のメディアIDでMaioAdsInstance Classの初期化を開始します。
maio = MaioAds.initWithNonDefaultMediaId(this, MEDIA_ID, new MaioAdsListener() {
    @Override
    //変更時の処理
    public void onChangedCanShow(String zoneId, boolean newValue) {
         // 広告が表示可能ならトリガーを有効化
        if (zoneEid.equals(ZONE_ID)) {
            btnMedia2Show.setEnabled(newValue);
        }
    }
    @Override
    //再生終了時に呼ばれる処理
    public void onFinishedAd(int playtime, boolean skipped, int duration, String zoneId) {
    }
});

// 2つ目のメディアIDでMaioAdsInstance Classの初期化を開始します。
maio2 = MaioAds.initWithNonDefaultMediaId(this, MEDIA_ID2, new MaioAdsListener() {
    @Override
    //変更時の処理
    public void onChangedCanShow(String zoneId, boolean newValue) {
         // 広告が表示可能ならトリガーを有効化
        if (zoneEid.equals(ZONE_ID2)) {
            btnMedia2Show.setEnabled(newValue);
        }
    }
    @Override
    //再生終了時に呼ばれる処理
    public void onFinishedAd(int playtime, boolean skipped, int duration, String zoneId) {
    }
});

// 広告を表示する
if(Maio.canShow(ZONE_ID)){
    Maio.show(ZONE_ID);
}

if(Maio2.canShow(ZONE_ID2)){
    Maio2.show(ZONE_ID2);
}

```


## リスナーについて
リスナーの設定方法に関しては、[こちら](https://github.com/imobile-maio/maio-Android-SDK/wiki/Implementation)を参照ください。

  - 広告表示準備完了時に呼ばれるメソッド

    ```java
    public void onInitialized(){
        // SDKの準備完了時の処理
    }
    ```

  - 広告配信可能状態の変更時に呼ばれるメソッド

    広告の配信可能状態が変更されたら呼ばれます。

    ```java
    /**
     * @param String zoneId 広告の配信状態が変更されたゾーンの識別子
     * @param boolean newValue 変更後のゾーンの状態。 trueなら配信可能。
     */
     public void onChangedCanShow(String zoneId, boolean newValue){
         // 広告が表示可能ならトリガーを有効化
        if (zoneEid.equals(ZONE_ID)) {
            btnMediaShow.setEnabled(newValue);
        }
     }
    ```

  - 動画広告再生直前に呼ばれるメソッド

    広告が再生される直前に呼ばれます。  
    ※最初の再生開始の直前にのみ呼ばれ、リプレイ再生の直前には呼ばれません。

    ```java
    /**
     * @param zoneId String 広告が表示されるゾーンの識別子
     */
     public void onOpenAd(String zoneId) {
         //再生直前に呼ばれる処理
     }
    ```

  - 広告再生終了時に呼ばれるメソッド

    広告の再生が終了したら呼ばれます。  
    最初の再生終了時にのみ呼ばれ、リプレイ再生の終了時には呼ばれません。

    ```java
    /**
     * @param playtime Int 実際に再生された時間（秒）
     * @param skipped Boolean 動画がスキップされていたらtrue, それ以外なら false
     * @param duration Int 動画の再生時間（秒）
     * @param zoneId String 広告がクリックされたゾーンの識別子
     */
     public void onFinishedAd(int playtime, boolean skipped, int duration, String zoneId) {
        //再生終了時に呼ばれる処理
     }
    ```

  - 広告がクリックされた際に呼ばれるメソッド

    広告がクリックされ、 PlayStore や外部リンクに遷移した際に呼ばれます。

    ```java
    /**
     * @param zoneId String 広告がクリックされたゾーンの識別子
     */
     public void onClickAd(String zoneId) {
         // 広告クリック時に呼ばれる処理
     }
    ```

  - 広告が閉じられた際に呼ばれるメソッド

    広告が閉じられた際に呼ばれます。

    ```java
    /**
     * @param zoneId String 広告が閉じられたゾーンの識別子 
     */
     public void onClosedAd(String zoneId) {
       //広告が閉じられた際の処理
     }
    ```

  - エラー時に呼ばれるメソッド

    ```java
    /**
     * @param zoneId String エラーに関するゾーンの識別子
     * @param reason Enum エラーの理由を示す列挙値
     * https://github.com/imobile-maio/maio-Android-SDK/wiki/API-Reference#failnotificationreason-enum-1
     */
     public void onFailed(FailNotificationReason reason, String zoneId) {
         //エラー時に呼ばれる処理
     }
    ```