[Implementation](https://github.com/imobile-maio/maio-Android-SDK/wiki/Implementation) では Maio Class を使用していますが、Maio Class で2つ以上のメディアIDを使用する事はできません。  
2つ以上のメディアIDを使う場合は、MaioInstance Class を使用します。（※メディアIDが2つ以上になる例は[こちら](https://github.com/moe-ichihara/testwiki/wiki/%E8%A4%87%E6%95%B0%E3%81%AE%E3%83%A1%E3%83%87%E3%82%A3%E3%82%A8%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3-%E3%82%B5%E3%83%BC%E3%83%93%E3%82%B9-%E3%82%82%E3%81%97%E3%81%8F%E3%81%AF-SSP-%E3%81%A7maio%E3%82%92%E9%85%8D%E4%BF%A1%E3%81%99%E3%82%8B%E6%96%B9%E6%B3%95%EF%BC%88Android%EF%BC%89)）


### 5-1. maio SDK の導入

- Gradleで導入する場合は[こちら](https://github.com/imobile-maio/maio-Android-SDK#maio-sdk%E3%81%AE%E5%8F%96%E5%BE%97getting-maio-sdk)  
- 手動で導入する場合は[こちら](https://github.com/imobile-maio/maio-Android-SDK/wiki/Project-Setup---Android-Studio)


### 広告の表示方法

MaioInstance Class を使用する場合は、`initWithNonDefaultMediaId()` で初期化します。  

既に片方のメディアIDを`init()`で初期化している場合、既存のソースコードを変更する必要はありません。  
2つめ以降のメディアIDで `initWithNonDefaultMediaId()` をお使いください。

```java
// Maio のインポート
import jp.maio.sdk.android.FailNotificationReason;
import jp.maio.sdk.android.MaioAds;
import jp.maio.sdk.android.MaioAdsInstance;
import jp.maio.sdk.android.MaioAdsListener;

public class MainActivity extends AppCompatActivity {

    // maio から発行されるメディアID 、ゾーンID に差し替えてください
    private final String MEDIA_ID = "DemoPublisherMediaForAndroid";
    private final String ZONE_ID = "DemoPublisherZoneForAndroid";

    private final String MEDIA_ID2 = "DemoPublisherMediaForAndroid2";
    private final String ZONE_ID2 = "DemoPublisherZoneForAndroid2";

    private MaioAdsInstance maio;
    private MaioAdsInstance maio2;

    Button maioShow;
    Button maioShow2;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        maioInit();
        maioInit2();

        // 1つめのメディアID に紐づくゾーンID で表示する
        maioShow = findViewById(R.id.button1);
        maioShow.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View view) {
                if (maio.canShow(ZONE_ID)) {
                    maio.show(ZONE_ID);
                }
            }
        });

        // 2つめのメディアID に紐づくゾーンID で表示する
        maioShow2 = findViewById(R.id.button2);
        maioShow2.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View view) {
                if (maio2.canShow(ZONE_ID2)) {
                    maio2.show(ZONE_ID2);
                }
            }
        });
    }

    private void maioInit() {

        // 1つめのメディアID で初期化を開始します
        maio = MaioAds.initWithNonDefaultMediaId(MainActivity.this,MEDIA_ID, new MaioAdsListener() {

            @Override
            //変更時の処理
            public void onChangedCanShow(String zoneEid, boolean newValue) {
                // 広告が表示可能ならトリガーを有効化
                if(zoneEid.equals(ZONE_ID)) {
                    maioShow.setEnabled(newValue);
                }
            }

            @Override
            //再生終了時に呼ばれる処理
            public void onFinishedAd(int playtime, boolean skipped, int duration, String zoneEid) {
                // ユーザへのリワード付与処理
            }
        });
    }

    private void maioInit2() {

        // 2つめのメディアID で初期化を開始します
        maio2 = MaioAds.initWithNonDefaultMediaId(MainActivity.this,MEDIA_ID2, new MaioAdsListener() {

            @Override
            //変更時の処理
            public void onChangedCanShow(String zoneEid, boolean newValue) {
                // 広告が表示可能ならトリガーを有効化
                if(zoneEid.equals(ZONE_ID2)) {
                    maioShow2.setEnabled(newValue);
                }
            }

            @Override
            //再生終了時に呼ばれる処理
            public void onFinishedAd(int playtime, boolean skipped, int duration, String zoneEid) {
                // ユーザへのリワード付与処理
            }
        });
    }
}
```


## リスナーについて
リスナーの設定方法に関しては、[こちら](https://github.com/imobile-maio/maio-Android-SDK/wiki/Implementation)を参照ください。
