### 1. maio SDK の導入

- Gradleで導入する場合は[こちら](https://github.com/imobile-maio/maio-Android-SDK#maio-sdk%E3%81%AE%E5%8F%96%E5%BE%97getting-maio-sdk)  
- 手動で導入する場合は[こちら](https://github.com/imobile-maio/maio-Android-SDK/wiki/Project-Setup---Android-Studio)


### 2. 広告の表示方法

2つ以上のメディアID を使用する場合は、`initWithNonDefaultMediaId()` で初期化します。  
以下は、2つのメディアIDを `initWithNonDefaultMediaId()` を使って初期化するサンプルコードです。

- `initWithNonDefaultMediaId()`は複数使用できます。
- `init()`と`initWithNonDefaultMediaId()`は一緒に使用できますが、`init()`は複数使用できません。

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
