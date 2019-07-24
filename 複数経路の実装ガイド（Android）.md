## maio 使用パターン
1. [AdMobメディエーション（maio） × maio 実装](https://github.com/moe-ichihara/testwiki/wiki/%E8%A4%87%E6%95%B0%E3%83%A1%E3%83%87%E3%82%A3%E3%82%A8%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3-%E3%82%B5%E3%83%BC%E3%83%93%E3%82%B9%E3%80%81SSP%E3%81%AE%E5%AE%9F%E8%A3%85%E3%82%AC%E3%82%A4%E3%83%89%EF%BC%88Android%EF%BC%89#1-admob%E3%83%A1%E3%83%87%E3%82%A3%E3%82%A8%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3maio--maio-%E5%AE%9F%E8%A3%85)  

<!-- [AdMobメディエーション（maio） × maio 実装](#1-adMobメディエーションmaio--maio-実装) -->
<!-- <a href="#1-adMobメディエーションmaio--maio-実装">AdMobメディエーション（maio） × maio 実装</a> -->

<a href="#a">AdMobメディエーション（maio） × maio 実装（おためし）</a>

2. [SSP（maio） × maio 実装](https://github.com/moe-ichihara/testwiki/wiki/%E8%A4%87%E6%95%B0%E3%83%A1%E3%83%87%E3%82%A3%E3%82%A8%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3-%E3%82%B5%E3%83%BC%E3%83%93%E3%82%B9%E3%80%81SSP%E3%81%AE%E5%AE%9F%E8%A3%85%E3%82%AC%E3%82%A4%E3%83%89%EF%BC%88Android%EF%BC%89#2-sspmaio--maio-%E5%AE%9F%E8%A3%85)
3. [SSP（maio） × AdMobメディエーション（maio） 実装](https://github.com/moe-ichihara/testwiki/wiki/%E8%A4%87%E6%95%B0%E3%83%A1%E3%83%87%E3%82%A3%E3%82%A8%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3-%E3%82%B5%E3%83%BC%E3%83%93%E3%82%B9%E3%80%81SSP%E3%81%AE%E5%AE%9F%E8%A3%85%E3%82%AC%E3%82%A4%E3%83%89%EF%BC%88Android%EF%BC%89#3-sspmaio--admob%E3%83%A1%E3%83%87%E3%82%A3%E3%82%A8%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3maio-%E5%AE%9F%E8%A3%85)
4. [SSP1（maio） × SSP2（maio） 実装](https://github.com/moe-ichihara/testwiki/wiki/%E8%A4%87%E6%95%B0%E3%83%A1%E3%83%87%E3%82%A3%E3%82%A8%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3-%E3%82%B5%E3%83%BC%E3%83%93%E3%82%B9%E3%80%81SSP%E3%81%AE%E5%AE%9F%E8%A3%85%E3%82%AC%E3%82%A4%E3%83%89%EF%BC%88Android%EF%BC%89#4-ssp1maio--ssp2maio-%E5%AE%9F%E8%A3%85)

## <a id="a">0. AdMobメディエーション（maio） × maio 実装（おためし）</a>

## 1. AdMobメディエーション（maio） × maio 実装

### 1-1. maio SDK の導入

#### AdMobメディエーション導入済みプロジェクトで maio を直接利用する場合
[maio と AdMobメディエーションの統合](https://developers.google.com/admob/android/mediation/maio?hl=ja) の"Step 3: Import the maio SDK and adapter" にて maio SDK とアダプターを導入済みの場合、追加で maio SDK の導入は不要です。

#### maio 導入済みプロジェクトに AdMobメディエーションを追加する場合
AdMobメディエーションに maio を導入する方法は以下のガイドをご利用ください。

- AdMob の実装
    - [スタートガイド](https://developers.google.com/admob/android/quick-start?hl=ja)  
    - [動画リワード広告](https://developers.google.com/admob/android/rewarded-video?hl=ja)  
    - [インタースティシャル広告](https://developers.google.com/admob/android/interstitial?hl=ja)  

- AdMobメディエーションに maio を導入する
    - [maio と AdMobメディエーションの統合](https://developers.google.com/admob/android/mediation/maio?hl=ja)  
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


## 2. SSP（maio） × maio 実装

このガイドでは、前提として、既にSSPでmaioを配信している方を対象とします。

### 2-1. maio SDK の導入
maio SDK は SSP で導入されたものを使います。新しく追加する必要はありません。

### 2-2. 広告の表示方法
maio を実装する際は `init()` ではなく `initWithNonDefaultMediaId()` を使用して SDK を初期化します。  
実装方法については以下を参考にしてください。  
SSP と maio の直接利用でメディアIDは別のIDを使用してください。  

- [initWithNonDefaultMediaId()（API Reference）](https://github.com/imobile-maio/maio-Android-SDK/wiki/API-Reference#initwithnondefaultmediaidactivity-activity-string-mediaid-maioadslistener-listener)
- [複数メディアIDの実装ガイド](https://github.com/moe-ichihara/testwiki/wiki/%E8%A4%87%E6%95%B0%E3%83%A1%E3%83%87%E3%82%A3%E3%82%A2ID%E3%81%AE%E5%AE%9F%E8%A3%85%E3%82%AC%E3%82%A4%E3%83%89%EF%BC%88Android%EF%BC%89)


## 3. SSP（maio） × AdMobメディエーション（maio） 実装
SSP と AdMobメディエーションでメディアIDは別のIDを使用してください。  
その他の実装方法、注意事項等につきましては各 SSP の実装ガイドに従ってください。  

- [maio と連携している SSP](https://github.com/moe-ichihara/testwiki/wiki/%E9%80%A3%E6%90%BA%E3%83%91%E3%83%BC%E3%83%88%E3%83%8A%E3%83%BC%EF%BC%88Android%EF%BC%89)
- [maio と AdMobメディエーションの統合](https://developers.google.com/admob/android/mediation/maio?hl=ja)


## 4. SSP1（maio） × SSP2（maio） 実装
どちらか片方の SSP が [複数メディアIDの実装](https://github.com/moe-ichihara/testwiki/wiki/%E8%A4%87%E6%95%B0%E3%83%A1%E3%83%87%E3%82%A3%E3%82%A2ID%E3%81%AE%E5%AE%9F%E8%A3%85%E3%82%AC%E3%82%A4%E3%83%89%EF%BC%88Android%EF%BC%89) に対応している場合、実装が可能です。

お使いの SSP が 対応しているかどうかにつきましては各 SSP へお問い合わせください。  
（maio と連携している SSP は[こちら](https://github.com/moe-ichihara/testwiki/wiki/%E9%80%A3%E6%90%BA%E3%83%91%E3%83%BC%E3%83%88%E3%83%8A%E3%83%BC%EF%BC%88Android%EF%BC%89)）


## リスナーについて
リスナーの設定方法に関しては、[こちら](https://github.com/imobile-maio/maio-Android-SDK/wiki/Implementation)を参照ください。