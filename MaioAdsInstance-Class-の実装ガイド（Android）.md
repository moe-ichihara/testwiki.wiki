## もくじ

1. [AdMob メディエーションで maio を連携 × maio を直接利用](https://github.com/moe-ichihara/testwiki/wiki/MaioAdsInstance-Class-%E3%81%AE%E5%AE%9F%E8%A3%85%E3%82%AC%E3%82%A4%E3%83%89%EF%BC%88Android%EF%BC%89#1-admob-%E3%83%A1%E3%83%87%E3%82%A3%E3%82%A8%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%A7-maio-%E3%82%92%E9%80%A3%E6%90%BA--maio-%E3%82%92%E7%9B%B4%E6%8E%A5%E5%88%A9%E7%94%A8)
2. [SSP で maio を連携 × maio を直接利用](https://github.com/moe-ichihara/testwiki/wiki/MaioAdsInstance-Class-%E3%81%AE%E5%AE%9F%E8%A3%85%E3%82%AC%E3%82%A4%E3%83%89%EF%BC%88Android%EF%BC%89#2-ssp-%E3%81%A7-maio-%E3%82%92%E9%80%A3%E6%90%BA--maio-%E3%82%92%E7%9B%B4%E6%8E%A5%E5%88%A9%E7%94%A8)
3. [SSP で maio を連携 × AdMob メディエーションで maio を連携](https://github.com/moe-ichihara/testwiki/wiki/MaioAdsInstance-Class-%E3%81%AE%E5%AE%9F%E8%A3%85%E3%82%AC%E3%82%A4%E3%83%89%EF%BC%88Android%EF%BC%89#3-ssp-%E3%81%A7-maio-%E3%82%92%E9%80%A3%E6%90%BA--admob-%E3%83%A1%E3%83%87%E3%82%A3%E3%82%A8%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%A7-maio-%E3%82%92%E9%80%A3%E6%90%BA)
4. [SSP1 で maio を連携 × SSP2 で maio を連携](https://github.com/moe-ichihara/testwiki/wiki/MaioAdsInstance-Class-%E3%81%AE%E5%AE%9F%E8%A3%85%E3%82%AC%E3%82%A4%E3%83%89%EF%BC%88Android%EF%BC%89#4-ssp1-%E3%81%A7-maio%E3%82%92%E9%80%A3%E6%90%BA--ssp2-%E3%81%A7-maio%E3%82%92%E9%80%A3%E6%90%BA)
5. [maio の直接利用でメディアIDを2つ以上使用する](https://github.com/moe-ichihara/testwiki/wiki/MaioAdsInstance-Class-%E3%81%AE%E5%AE%9F%E8%A3%85%E3%82%AC%E3%82%A4%E3%83%89%EF%BC%88Android%EF%BC%89#5-maio-%E3%81%AE%E7%9B%B4%E6%8E%A5%E5%88%A9%E7%94%A8%E3%81%A7%E3%83%A1%E3%83%87%E3%82%A3%E3%82%A2id%E3%82%922%E3%81%A4%E4%BB%A5%E4%B8%8A%E4%BD%BF%E7%94%A8%E3%81%99%E3%82%8B)

## 1. AdMob メディエーションで maio を連携 × maio を直接利用
AdMob メディエーションで maio を配信する方法は、AdMob のドキュメントをご確認ください。

#### AdMob の実装方法
- [スタートガイド](https://developers.google.com/admob/android/quick-start?hl=ja)  
- [動画リワード広告](https://developers.google.com/admob/android/rewarded-video?hl=ja)  
- [インタースティシャル広告](https://developers.google.com/admob/android/interstitial?hl=ja)  

#### AdMob メディエーションと maio の連携方法
- [maio と AdMobメディエーションの統合](https://developers.google.com/admob/android/mediation/maio?hl=ja)  

### 1-1. maio SDK の導入

#### AdMob メディエーション導入済みプロジェクトに maio を追加する
[maio と AdMobメディエーションの統合 の "Step 3: Import the maio SDK and adapter"](https://developers.google.com/admob/android/mediation/maio?hl=ja#step_3_import_the_maio_sdk_and_adapter) にて maio SDK とアダプターを導入済みの場合、追加で maio SDK の導入は不要です。

```
dependencies {

   implementation 'com.maio:android-sdk:1.1.7'
   implementation 'com.google.ads.mediation:maio:1.1.7.0'
}
```

※maio SDK と AdMob メディエーションアダプターは最新版をお使いください。  
※AdMob メディエーションアダプターのバージョン管理方式は`<maio SDK のバージョン>.<adapter patch version>`です。
maio SDK が新しいSDKバージョンをリリースした場合、その新しいSDKに対してテストされた後、新しいアダプタバージョンが[Bintray](https://bintray.com/google/mobile-ads-adapters-android/com.google.ads.mediation.maio/#files)にリリースされます。
AdMob メディエーションアダプターのバージョンとmaio SDKのバージョンが異なる場合、正しく動作しない可能性がございます。

#### maio 導入済みプロジェクトにAdMob メディエーションを追加する
[maio と AdMobメディエーションの統合 の "Step 3: Import the maio SDK and adapter"](https://developers.google.com/admob/android/mediation/maio?hl=ja#step_3_import_the_maio_sdk_and_adapter) にてアダプターのみ導入してください。

```
dependencies {

   implementation 'com.google.ads.mediation:maio:1.1.7.0'
}
```

※maio SDK と AdMob メディエーションアダプターは最新版をお使いください。  
※AdMob メディエーションアダプターのバージョン管理方式は`<maio SDK のバージョン>.<adapter patch version>`です。
maio SDK が新しいSDKバージョンをリリースした場合、その新しいSDKに対してテストされた後、新しいアダプタバージョンが[Bintray](https://bintray.com/google/mobile-ads-adapters-android/com.google.ads.mediation.maio/#files)にリリースされます。
AdMob メディエーションアダプターのバージョンとmaio SDKのバージョンが異なる場合、正しく動作しない可能性がございます。

#### AdMob メディエーションも maio もこれから導入する
AdMob メディエーションにて maio が正しく配信できるかご確認ください。  
その後、[1-2. 広告の表示方法](https://github.com/moe-ichihara/testwiki/wiki/MaioAdsInstance-Class-%E3%81%AE%E5%AE%9F%E8%A3%85%E3%82%AC%E3%82%A4%E3%83%89%EF%BC%88Android%EF%BC%89/_edit#1-2-%E5%BA%83%E5%91%8A%E3%81%AE%E8%A1%A8%E7%A4%BA%E6%96%B9%E6%B3%95) にて実装を行ってください。追加で maio SDK の導入は不要です。

### 1-2. 広告の表示方法

例として、動画インタースティシャルに AdMob メディエーションを使用し、動画リワードでは AdMob メディエーションを介さず、maio を直接呼び出して使用したい場合などに参考にして頂く事を目的としています。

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
private final String ADMOB_APP_ID = "ca-app-pub-3940256099942544~3347511713";
private final String ADMOB_AD_UNIT_ID = "ca-app-pub-3940256099942544/5224354917";

private MaioAdsInstance maio;

// AdMob を初期化します
MobileAds.initialize(this, ADMOB_APP_ID);

// 例として動画リワード広告を初期化します
mRewardedVideoAd = MobileAds.getRewardedVideoAdInstance(this);
mRewardedVideoAd.setRewardedVideoAdListener(this);

// AdMob の動画をロードします
loadRewardedVideoAd();

private void loadRewardedVideoAd() {
    mRewardedVideoAd.loadAd(ADMOB_AD_UNIT_ID,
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

### 2-1. maio SDK の設定
maio SDK は SSP で導入されたものを使います。新しく maio SDK を追加する必要はありません。

### 2-2. 広告の表示方法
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

### 5-1. maio SDK の設定
maio SDK を 1つ導入してください。maio SDK の導入方法は[こちら](https://github.com/imobile-maio/maio-Android-SDK/wiki/Project-Setup---Android-Studio)

### 5-2. 広告の表示方法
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
