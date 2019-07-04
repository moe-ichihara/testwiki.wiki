maio は AdMobメディエーション などいくつかのメディエーション サービス や SSP と連携しています。  

複数のメディエーション サービス や SSP をアプリ内で併用し、それぞれのネットワーク経路で maio を利用する場合は、以下を参考にしてください。（maio と連携している SSP は[こちら](https://github.com/moe-ichihara/testwiki/wiki/%E9%80%A3%E6%90%BA%E3%83%91%E3%83%BC%E3%83%88%E3%83%8A%E3%83%BC%EF%BC%88Android%EF%BC%89)）


## もくじ

1. [AdMobメディエーションで maio を連携 × maio を直接利用](https://github.com/moe-ichihara/testwiki/wiki/%E8%A4%87%E6%95%B0%E3%81%AE%E3%83%A1%E3%83%87%E3%82%A3%E3%82%A8%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3-%E3%82%B5%E3%83%BC%E3%83%93%E3%82%B9%E3%80%81SSP-%E3%81%A7-maio-%E3%82%92%E9%85%8D%E4%BF%A1%E3%81%99%E3%82%8B%EF%BC%88Android%EF%BC%89#1-admob%E3%83%A1%E3%83%87%E3%82%A3%E3%82%A8%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%A7-maio-%E3%82%92%E9%80%A3%E6%90%BA--maio-%E3%82%92%E7%9B%B4%E6%8E%A5%E5%88%A9%E7%94%A8)
2. [SSP で maio を連携 × maio を直接利用](https://github.com/moe-ichihara/testwiki/wiki/%E8%A4%87%E6%95%B0%E3%81%AE%E3%83%A1%E3%83%87%E3%82%A3%E3%82%A8%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3-%E3%82%B5%E3%83%BC%E3%83%93%E3%82%B9%E3%80%81SSP-%E3%81%A7-maio-%E3%82%92%E9%85%8D%E4%BF%A1%E3%81%99%E3%82%8B%EF%BC%88Android%EF%BC%89#2-ssp-%E3%81%A7-maio-%E3%82%92%E9%80%A3%E6%90%BA--maio-%E3%82%92%E7%9B%B4%E6%8E%A5%E5%88%A9%E7%94%A8)
3. [SSP で maio を連携 × AdMobメディエーションで maio を連携](https://github.com/moe-ichihara/testwiki/wiki/%E8%A4%87%E6%95%B0%E3%81%AE%E3%83%A1%E3%83%87%E3%82%A3%E3%82%A8%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3-%E3%82%B5%E3%83%BC%E3%83%93%E3%82%B9%E3%80%81SSP-%E3%81%A7-maio-%E3%82%92%E9%85%8D%E4%BF%A1%E3%81%99%E3%82%8B%EF%BC%88Android%EF%BC%89#3-ssp-%E3%81%A7-maio-%E3%82%92%E9%80%A3%E6%90%BA--admob%E3%83%A1%E3%83%87%E3%82%A3%E3%82%A8%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%A7-maio-%E3%82%92%E9%80%A3%E6%90%BA)
4. [SSP1 で maio を連携 × SSP2 で maio を連携](https://github.com/moe-ichihara/testwiki/wiki/%E8%A4%87%E6%95%B0%E3%81%AE%E3%83%A1%E3%83%87%E3%82%A3%E3%82%A8%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3-%E3%82%B5%E3%83%BC%E3%83%93%E3%82%B9%E3%80%81SSP-%E3%81%A7-maio-%E3%82%92%E9%85%8D%E4%BF%A1%E3%81%99%E3%82%8B%EF%BC%88Android%EF%BC%89#4-ssp1-%E3%81%A7-maio%E3%82%92%E9%80%A3%E6%90%BA--ssp2-%E3%81%A7-maio%E3%82%92%E9%80%A3%E6%90%BA)


## 1. AdMobメディエーションで maio を連携 × maio を直接利用
メディアIDは AdMobメディエーションと maio の直接利用で別のIDを使用してください。

### 1-1. maio SDK の導入

#### AdMobメディエーション導入済みプロジェクトで maio を直接利用する場合

[maio と AdMobメディエーションの統合](https://developers.google.com/admob/android/mediation/maio?hl=ja) の"Step 3: Import the maio SDK and adapter" にて maio SDK とアダプターを導入済みの場合、追加で maio SDK の導入は不要です。

#### maio 導入済みプロジェクトに AdMobメディエーションを追加する場合

AdMobメディエーションと maio の連携方法は以下のガイドをご利用ください。

- AdMob の実装
    - [スタートガイド（Android）](https://developers.google.com/admob/android/quick-start?hl=ja)  
    - [動画リワード広告（Android）](https://developers.google.com/admob/android/rewarded-video?hl=ja)  
    - [インタースティシャル広告（Android）](https://developers.google.com/admob/android/interstitial?hl=ja)  

- AdMobメディエーションと maio の連携 
    - [maio と AdMobメディエーションの統合（Android）](https://developers.google.com/admob/android/mediation/maio?hl=ja)  
※ "Step 3: Import the maio SDK and adapter" はアダプターのみ導入してください。  
※ maio SDK とアダプターはバージョンを合わせてお使いください。新しい maio SDK がリリースされた後、対応したアダプターが maio SDK のバージョンと合わせてリリースされる為です。

**maio SDK と maio AdMob Mediation Adapter のバージョン（maio SDK v1.1.8の場合）**
```gradle
dependencies {
   implementation 'com.maio:android-sdk:1.1.8'
   implementation 'com.google.ads.mediation:maio:1.1.8.0'
}
```

### 1-2. 広告の表示方法

この例では動画リワードで AdMobメディエーション、動画インタースティシャルで maio を表示しています。  
maio の直接利用では、`initWithNonDefaultMediaId()`を使用して maio SDK を初期化しています。  

```java
// Maio のインポート
import jp.maio.sdk.android.FailNotificationReason;
import jp.maio.sdk.android.MaioAds;
import jp.maio.sdk.android.MaioAdsInstance;
import jp.maio.sdk.android.MaioAdsListener;

// GoogleMobileAds のインポート
import com.google.android.gms.ads.MobileAds;
import com.google.android.gms.ads.AdRequest;
import com.google.android.gms.ads.reward.RewardItem;
import com.google.android.gms.ads.reward.RewardedVideoAd;
import com.google.android.gms.ads.reward.RewardedVideoAdListener;

public class MainActivity extends AppCompatActivity {

    // maio から発行されるメディアID、ゾーンID に差し替えてください
    // メディアID、ゾーンID は AdMobメディエーションで使用しているID とは別のID を使用してください
    private final String MEDIA_ID = "DemoPublisherMediaForAndroid";
    private final String ZONE_ID = "DemoPublisherZoneSkippableForAndroid";

    // この例では AdMob のテスト広告ユニットID を使用しています
    // AdMob から発行される App ID、広告ユニットID に差し替えてください
    // テストデバイスを有効にすると、AdMob から発行される App ID、広告ユニットID で maio のテスト広告が流れます。
    private final String ADMOB_APP_ID = "ca-app-pub-3940256099942544~3347511713";
    private final String ADMOB_AD_UNIT_ID = "ca-app-pub-3940256099942544/5224354917";

    private RewardedVideoAd mRewardedVideoAd;
    private MaioAdsInstance maio;

    Button maioShow;
    Button AdMobShow;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        AdMobInit();
        maioInit();

        // AdMob を表示します
        AdMobShow = findViewById(R.id.button1);
        AdMobShow.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View view) {
                if (mRewardedVideoAd.isLoaded()) {
                    mRewardedVideoAd.show();
                }
            }
        });

        // AdMob の動画をロードします
        loadRewardedVideoAd();

        // maio を表示します
        maioShow = findViewById(R.id.button2);
        maioShow.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View view) {
                if (maio.canShow(ZONE_ID)) {
                    maio.show(ZONE_ID);
                }
            }
        });
    }

    private void AdMobInit() {

        // AdMob を初期化します
        MobileAds.initialize(this, ADMOB_APP_ID);

        // 動画リワード広告を初期化します
        mRewardedVideoAd = MobileAds.getRewardedVideoAdInstance(this);
        mRewardedVideoAd.setRewardedVideoAdListener(new RewardedVideoAdListener() {

            @Override
            public void onRewardedVideoAdLoaded() {
                // 広告が表示可能ならトリガーを有効化
                AdMobShow.setEnabled(true);
            }

            @Override
            public void onRewardedVideoAdClosed() {
                // 動画リワード広告を表示した後に新しい動画リワード広告を読み込む
                loadRewardedVideoAd();
            }
        });
    }

    private void loadRewardedVideoAd() {
        mRewardedVideoAd.loadAd(ADMOB_AD_UNIT_ID,
                new AdRequest.Builder().build());
    }

    private void maioInit() {

        // maio を初期化します
        maio = MaioAds.initWithNonDefaultMediaId(MainActivity.this,MEDIA_ID, new MaioAdsListener() {

            @Override
            //広告の配信可能状態が変更されたら呼ばれます

            /// <summary></summary>
            public void onChangedCanShow(String zoneEid, boolean newValue) {
                // 広告の配信可能状態が変更されたらトリガーの使用可否を切り替えます
                if(zoneEid.equals(ZONE_ID)) {
                    maioShow.setEnabled(newValue);
                }
            }

            @Override
            //広告の再生が終了したら呼ばれます
            public void onFinishedAd(int playtime, boolean skipped, int duration, String zoneEid) {
                // ユーザへのリワード付与処理
            }
        });

    @Override
    public void onResume() {
        mRewardedVideoAd.resume(this);
        super.onResume();
    }

    @Override
    public void onPause() {
        mRewardedVideoAd.pause(this);
        super.onPause();
    }

    @Override
    public void onDestroy() {
        mRewardedVideoAd.destroy(this);
        super.onDestroy();
    }
}

```


## 2. SSP で maio を連携 × maio を直接利用

### 2-1. maio SDK の導入
maio SDK は SSP で導入されたものを使います。新しく追加する必要はありません。

### 2-2. 広告の表示方法
SSP の実装方法につきましては、各 SSP のドキュメントをご確認ください。  
（maio と連携している SSP は[こちら](https://github.com/moe-ichihara/testwiki/wiki/%E9%80%A3%E6%90%BA%E3%83%91%E3%83%BC%E3%83%88%E3%83%8A%E3%83%BC%EF%BC%88Android%EF%BC%89)）

maio を実装する際は`initWithNonDefaultMediaId()`を使用して SDK を初期化します。  

メディアIDは SSP と maio の直接利用で別のIDを使用してください。  
実装方法については以下を参考に実装してください。

- [initWithNonDefaultMediaId()（API Reference）](https://github.com/imobile-maio/maio-Android-SDK/wiki/API-Reference#initwithnondefaultmediaidactivity-activity-string-mediaid-maioadslistener-listener)
- [MaioAdsInstance Class の実装ガイド](https://github.com/moe-ichihara/testwiki/wiki/MaioAdsInstance-Class-%E3%81%AE%E5%AE%9F%E8%A3%85%E3%82%AC%E3%82%A4%E3%83%89%EF%BC%88Android%EF%BC%89)


## 3. SSP で maio を連携 × AdMobメディエーションで maio を連携
AdMobメディエーションの maio 連携アダプターは複数のメディアIDにて maio が配信できるよう対応しておりますので、それぞれの実装ガイドに従って実装を行ってください。  

メディアIDは SSP と AdMobメディエーションで別のIDを使用してください。  

- maio と連携している SSP は[こちら](https://github.com/moe-ichihara/testwiki/wiki/%E9%80%A3%E6%90%BA%E3%83%91%E3%83%BC%E3%83%88%E3%83%8A%E3%83%BC%EF%BC%88Android%EF%BC%89)

- AdMob の実装方法と maio 連携方法は[こちら](https://github.com/moe-ichihara/testwiki/wiki/%E8%A4%87%E6%95%B0%E3%81%AE%E3%83%A1%E3%83%87%E3%82%A3%E3%82%A8%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3-%E3%82%B5%E3%83%BC%E3%83%93%E3%82%B9%E3%80%81SSP-%E3%81%A7-maio-%E3%82%92%E9%85%8D%E4%BF%A1%E3%81%99%E3%82%8B%EF%BC%88Android%EF%BC%89#maio-%E5%B0%8E%E5%85%A5%E6%B8%88%E3%81%BF%E3%83%97%E3%83%AD%E3%82%B8%E3%82%A7%E3%82%AF%E3%83%88%E3%81%AB-admob%E3%83%A1%E3%83%87%E3%82%A3%E3%82%A8%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%82%92%E8%BF%BD%E5%8A%A0%E3%81%99%E3%82%8B%E5%A0%B4%E5%90%88)


## 4. SSP1 で maioを連携 × SSP2 で maioを連携
どちらか片方の SSP が MaioAdsInstance Class に対応している場合、実装が可能です。

※MaioAdsInstance Class については[こちら](https://github.com/moe-ichihara/testwiki/wiki/MaioAdsInstance-Class-%E3%81%AE%E5%AE%9F%E8%A3%85%E3%82%AC%E3%82%A4%E3%83%89%EF%BC%88Android%EF%BC%89)

maioでは、各 SSP が MaioAdsInstance Class に対応しているかどうかを把握しておりませんので、お使いの SSP が 対応しているかどうかにつきましては、お手数ですが各 SSP へお問い合わせください。  
（maio と連携している SSP は[こちら](https://github.com/moe-ichihara/testwiki/wiki/%E9%80%A3%E6%90%BA%E3%83%91%E3%83%BC%E3%83%88%E3%83%8A%E3%83%BC%EF%BC%88Android%EF%BC%89)）


## リスナーについて
リスナーの設定方法に関しては、[こちら](https://github.com/imobile-maio/maio-Android-SDK/wiki/Implementation)を参照ください。