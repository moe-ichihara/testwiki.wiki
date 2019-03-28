Get Started に記載された実装例は MaioAds Class を使用していますが、MaioAds Class で2つ以上のメディアIDを使用する事はできません。  
複数のメディアIDを使う場合は、MaioAdsInstance Class を使用します。  

例として、下記のような実装をする場合に参考になるガイドです。

* SSP もしくはメディエーションサービスと maio を連携しながら、直接 maio も呼び出して使う場合
* 複数の SSP もしくはメディエーションサービスで maio を使う場合
* メディアID を1つのアプリで複数使う場合


## 1. メディアID を分けて作成する

メディアIDを分けて作成する事で、デリゲートを正しく管理する事ができます。  
SSP もしくはメディエーションサービスにて maio を使用する場合、メディアIDはお使いになるアドプラットフォーム毎に作成してください。


## 2. maioSDK の設定

#### SSP もしくはメディエーションサービスと maio を連携しながら、直接 maio も呼び出して使う場合
maioSDK は SSP もしくはメディエーションサービス側で導入されたものを使います。新しく maio を追加する必要はありません。

※　**図1　挿入予定**

| app |           |      |         |
-----|-----------|-----|----------
|     | mediation | maio | maioSDK |
|     |           | ADNW |         |
|     |           | ADNW |         |
|     |   maio    |      |         |

#### 複数の SSP もしくはメディエーションサービスで maio を使う場合
※SSP もしくはメディエーションサービスが MaioAdsInstance Class に対応していないと複数のアドプラットフォームにて maio は使用できません。
 以下は MaioAdsInstance Class に対応している事を前提とします。  
※AdMob メディエーションの maio アダプターは MaioAdsInstance Class に対応しています。

- 各アドプラットフォームの導入手順に従って maioSDK を導入してください。
- maioSDK がプロジェクト内に複数存在しても使用するのはいずれか1つです。
- プロジェクト内に複数の maioSDK を導入する場合は、同じ maioSDK バージョンをお使いください。  
  maioSDK バージョンは、新しいバージョンをお使い頂く事をお勧めします。
- AdMob メディエーション以外のメディエーションサービスもしくは SSP にて maio が正しく動作しない場合、各アドプラットフォームにお問い合わせください。


## 3. 広告の表示方法

- SSP もしくはメディエーションサービスの maioSDK 導入方法につきましては、各アドプラットフォームの導入手順に従ってください。
- maioSDK を直接使用する場合は、`initWithNonDefaultMediaId()` で初期化し、MaioAdsInstance Class を使ってください。  
  ※AdMob メディエーションの場合、MaioAds Class の実装方法でも動作します。
  Maio Class の実装方法は[Get Started](https://github.com/moe-ichihara/testwiki/wiki/Get-Started)をご参照ください。
  
- 以下は複数のメディアIDを MaioAdsInstance Class で使用する場合の実装例です。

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

// 広告を表示する
if(Maio.canShow(ZONE_ID)){
    Maio.show(ZONE_ID);
}

if(Maio2.canShow(ZONE_ID2)){
    Maio2.show(ZONE_ID2);
}

```


## 4. リスナーで各種イベントを受け取る

  アプリにリスナーを設定することで、 SDK からのイベント通知を取得することが可能になります。  
  リスナーの設定方法に関しては、「3. 広告の表示方法」を参照ください。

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