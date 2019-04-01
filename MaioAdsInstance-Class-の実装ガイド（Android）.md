## もくじ
1. AdMob メディエーションで maio を連携 × maio を直接利用
2. SSP で maioを連携 × maio を直接利用
3. SSP で maioを連携 × AdMob メディエーションで maio を連携
4. SSP1 で maioを連携 × SSP2 で maioを連携
5. maio の直接利用でメディアIDを2つ以上使用する


## 1. AdMob メディエーションで maio を連携 × maio を直接利用

#### 1-1. maioSDK の導入
maioSDK は AdMob メディエーションで導入されたものを使います。新しく maioSDK を追加する必要はありません。

#### 1-2. 広告の表示方法
AdMob メディエーション の実装方法につきましては、AdMob メディエーションのドキュメントをご確認ください。  
- [スタートガイド](https://developers.google.com/admob/android/quick-start?hl=ja)  
- [動画リワード広告](https://developers.google.com/admob/android/rewarded-video?hl=ja)  
- [インタースティシャル広告](https://developers.google.com/admob/android/interstitial?hl=ja)  
- [maio と AdMobメディエーションの連携](https://developers.google.com/admob/android/mediation/maio?hl=ja)  


```java
// Maio のインポート
import jp.maio.sdk.android.FailNotificationReason;
import jp.maio.sdk.android.MaioAds;
import jp.maio.sdk.android.MaioAdsInstance;
import jp.maio.sdk.android.MaioAdsListener;
// GoogleMobileAds のインポート
import com.google.android.gms.ads.AdRequest;
import com.google.android.gms.ads.MobileAds;
import com.google.android.gms.ads.reward.RewardedVideoAd;

// maio から発行されるメディアID、ゾーンID に差し替えてください
// メディアID、ゾーンID は AdMob メディエーションで使用しているID とは別のID を使用してください
private final String MEDIA_ID = "DemoPublisherMediaForAndroid";
private final String ZONE_ID = "DemoPublisherZoneForAndroid";
// AdMob から発行される App ID、広告ユニットID に差し替えてください
private final String YOUR_ADMOB_APP_ID = "ca-app-pub-3940256099942544~1458002511";
private final String YOUR_ADMOB_AD_UNIT_ID = "ca-app-pub-3940256099942544/1712485313";

private MaioAdsInstance maio;

// AdMob を初期化します
MobileAds.initialize(this, YOUR_ADMOB_APP_ID);

// 例として動画リワード広告を初期化します
mRewardedVideoAd = MobileAds.getRewardedVideoAdInstance(this);
mRewardedVideoAd.setRewardedVideoAdListener(this);

// AdMob の動画をロードします
loadRewardedVideoAd();

private void loadRewardedVideoAd() {
    mRewardedVideoAd.loadAd(YOUR_ADMOB_AD_UNIT_ID,
            new AdRequest.Builder().build());
}

// AdMob のリスナー定義
@Override
public void onRewardedVideoAdLoaded() {
    Toast.makeText(this, "onRewardedVideoAdLoaded", Toast.LENGTH_SHORT).show();
    // 広告が表示可能ならトリガーを有効化
}

// maio を初期化します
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


## 2. SSP で maio を連携 × maio を直接利用

#### 2-1. maioSDK の設定
maioSDK は SSP で導入されたものを使います。新しく maioSDK を追加する必要はありません。

#### 2-2. 広告の表示方法
SSP の実装方法につきましては、各アドプラットフォームのドキュメントをご確認ください。

```java
// Maio のインポート
import jp.maio.sdk.android.FailNotificationReason;
import jp.maio.sdk.android.MaioAds;
import jp.maio.sdk.android.MaioAdsInstance;
import jp.maio.sdk.android.MaioAdsListener;

// maio から発行されるメディアID、ゾーンID に差し替えてください
// メディアID、ゾーンID は SSP で使用しているID とは別の ID を使用してください
private final String MEDIA_ID = "DemoPublisherMediaForAndroid";
private final String ZONE_ID = "DemoPublisherZoneForAndroid";

private MaioAdsInstance maio;

// SSP を初期化します
SSP.init();

// SSP をロードします
SSP.load();

// maio を初期化します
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

// SSP を表示する
if (SSPAd.isLoaded()) {
    SSPAd.show();
}

// maio を表示する
if(Maio.canShow(ZONE_ID)){
    Maio.show(ZONE_ID);
}

```


## 3. SSP で maio を連携 × AdMob メディエーションで maio を連携
AdMob メディエーションの maio 連携アダプターは複数のメディアIDにて maio が配信できるよう対応しておりますので、理論上は両方で maio 
が使用可能です。
実装方法はSSP の AdMob メディエーションとの連携方法を参照ください。


## 4. SSP1 で maioを連携 × SSP2 で maioを連携
複数のメディアIDにて maio が使用可能かどうか、SSP へお問い合わせください。


## 5. maio の直接利用でメディアIDを2つ以上使用する

#### 5-1. maioSDK の設定
maioSDK を 1つ導入してください。maioSDK の導入方法は[こちら](https://github.com/imobile-maio/maio-Android-SDK/wiki/Project-Setup---Android-Studio)

#### 5-2. 広告の表示方法
2つ以上のメディアIDを使用する場合は、`initWithNonDefaultMediaId()` で初期化します。  
既に`init()`で実装されている場合、既存のソースコードを変更する必要はありません。  
2つめ以降のメディアIDで `initWithNonDefaultMediaId()` をお使いください。

```java
// Maio のインポート
import jp.maio.sdk.android.FailNotificationReason;
import jp.maio.sdk.android.MaioAds;
import jp.maio.sdk.android.MaioAdsInstance;
import jp.maio.sdk.android.MaioAdsListener;

// maio から発行されるメディアID、ゾーンIDに差し替えてください
private final String MEDIA_ID = "DemoPublisherMediaForAndroid";
private final String MEDIA_ID2 = "DemoPublisherMediaForAndroid2";
private final String ZONE_ID = "DemoPublisherZoneForAndroid";
private final String ZONE_ID2 = "DemoPublisherZoneForAndroid2";

private MaioAdsInstance maio;
private MaioAdsInstance maio2;

// 1つめのメディアIDで初期化を開始します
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

// 2つめのメディアIDで初期化を開始します
maio2 = MaioAds.initWithNonDefaultMediaId(this, MEDIA_ID2, new MaioAdsListener() {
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

// 1つめのメディアIDに紐づくゾーンIDで表示する
if(Maio.canShow(ZONE_ID)){
    Maio.show(ZONE_ID);
}

// 2つめのメディアIDに紐づくゾーンIDで表示する
if(Maio2.canShow(ZONE_ID2)){
    Maio2.show(ZONE_ID2);
}

```


## リスナーについて
リスナーの設定方法に関しては、[こちら](https://github.com/imobile-maio/maio-Android-SDK/wiki/Implementation)を参照ください。
