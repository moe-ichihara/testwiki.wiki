## もくじ
1. [AdMob メディエーションで maio を連携 × maio を直接利用](https://github.com/moe-ichihara/testwiki/wiki/MaioInstance-Class-%E3%81%AE%E5%AE%9F%E8%A3%85%E3%82%AC%E3%82%A4%E3%83%89%EF%BC%88iOS%EF%BC%89#1-admob-%E3%83%A1%E3%83%87%E3%82%A3%E3%82%A8%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%A7-maio-%E3%82%92%E9%80%A3%E6%90%BA--maio-%E3%82%92%E7%9B%B4%E6%8E%A5%E5%88%A9%E7%94%A8)
2. [SSP で maioを連携 × maio を直接利用](https://github.com/moe-ichihara/testwiki/wiki/MaioInstance-Class-%E3%81%AE%E5%AE%9F%E8%A3%85%E3%82%AC%E3%82%A4%E3%83%89%EF%BC%88iOS%EF%BC%89#2-ssp-%E3%81%A7-maio-%E3%82%92%E9%80%A3%E6%90%BA--maio-%E3%82%92%E7%9B%B4%E6%8E%A5%E5%88%A9%E7%94%A8)
3. [SSP で maioを連携 × AdMob メディエーションで maio を連携](https://github.com/moe-ichihara/testwiki/wiki/MaioInstance-Class-%E3%81%AE%E5%AE%9F%E8%A3%85%E3%82%AC%E3%82%A4%E3%83%89%EF%BC%88iOS%EF%BC%89#3-ssp-%E3%81%A7-maio-%E3%82%92%E9%80%A3%E6%90%BA--admob-%E3%83%A1%E3%83%87%E3%82%A3%E3%82%A8%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%A7-maio-%E3%82%92%E9%80%A3%E6%90%BA)
4. [SSP1 で maioを連携 × SSP2 で maioを連携](https://github.com/moe-ichihara/testwiki/wiki/MaioInstance-Class-%E3%81%AE%E5%AE%9F%E8%A3%85%E3%82%AC%E3%82%A4%E3%83%89%EF%BC%88iOS%EF%BC%89#4-ssp1-%E3%81%A7-maio%E3%82%92%E9%80%A3%E6%90%BA--ssp2-%E3%81%A7-maio%E3%82%92%E9%80%A3%E6%90%BA)
5. [maio の直接利用でメディアIDを2つ以上使用する](https://github.com/moe-ichihara/testwiki/wiki/MaioInstance-Class-%E3%81%AE%E5%AE%9F%E8%A3%85%E3%82%AC%E3%82%A4%E3%83%89%EF%BC%88iOS%EF%BC%89#5-maio-%E3%81%AE%E7%9B%B4%E6%8E%A5%E5%88%A9%E7%94%A8%E3%81%A7%E3%83%A1%E3%83%87%E3%82%A3%E3%82%A2id%E3%82%922%E3%81%A4%E4%BB%A5%E4%B8%8A%E4%BD%BF%E7%94%A8%E3%81%99%E3%82%8B)


## 1. AdMob メディエーションで maio を連携 × maio を直接利用

AdMob メディエーションで maio を配信する方法は、AdMob のドキュメントをご確認ください。

**AdMob の実装方法**
- [スタートガイド](https://developers.google.com/admob/ios/quick-start?hl=ja)  
- [動画リワード広告](https://developers.google.com/admob/ios/rewarded-video?hl=ja)  
- [インタースティシャル広告](https://developers.google.com/admob/ios/interstitial?hl=ja)  

**AdMob メディエーションと maio の連携方法**
- [maio と AdMobメディエーションの統合](https://developers.google.com/admob/ios/mediation/maio?hl=ja)  

以降は、AdMob メディエーションにて maio が配信できるプロジェクトに maio をメディエーション無しで直接呼び出して使用する為の手順です。

### 1-1. maioSDK の導入
[maio と AdMobメディエーションの統合](https://developers.google.com/admob/ios/mediation/maio?hl=ja) の "Step 3: Import the maio SDK and adapter" にて maioSDK とアダプターを導入済みの場合、追加で maioSDK の導入は不要です。  

### 1-2. 広告の表示方法
※AdMob メディエーションと maio を併用する場合、maioSDK v1.3.0 以降、メディアID を分けずに使用できます。**（※iOSのみ）**  

**ゾーンを複数使用する場合は、再生時やデリゲート使用時にゾーンIDを確認して実装するようにしてください。**

この例では ViewController が MaioDelegateの通知を受け、MaioInstance を保持します。

```objc
// ViewController.h

// Maio をインポート
#import <Maio/Maio.h>
// GoogleMobileAds をインポート
#import <GoogleMobileAds/GoogleMobileAds.h>

// maio のデリゲートの設定を行います
// これによって、maioSDK からのイベント通知を取得することが可能になります
@interface ViewController : UIViewController <MaioDelegate>

@property (nonatomic) MaioInstance *maioInstance;

@end
```

初期化を行うコードを追加します。

```objc
// AppDelegate.m

// Maio.framework をインポート
#import <Maio/Maio.h>
// GoogleMobileAds をインポート
#import <GoogleMobileAds/GoogleMobileAds.h>

// ... 略 ...

// maio から発行されるメディアIDに差し替えてください
// メディアID は AdMob メディエーションで使用しているID と同じものを使用できます
// ゾーンID は 新しく作成してください
NSString * const MAIO_MEDIA_ID = @"DemoPublisherMedia";
// AdMob から発行される App ID に差し替えてください
NSString * const ADMOB_APP_ID = @"ca-app-pub-3940256099942544~1458002511";

- (BOOL) application: (UIApplication *) application didFinishLaunchingWithOptions: (NSDictionary *) launchOptions {
    ViewController *viewController = (ViewController *)self.window.rootViewController;

    // AdMob を初期化します
    [GADMobileAds configureWithApplicationID:ADMOB_APP_ID];
    
    // Maio を初期化します
    viewController.maioInstance = [Maio startWithNonDefaultMediaId:MAIO_MEDIA_ID delegate:viewController];

}
```

再生ボタンの実装と、動画再生後のリワードを付与する処理を実装します。

```objc
// ViewController.m

@implementation viewController

// ... 略 ...

// maio から発行されるゾーンID に差し替えてください
NSString * const MAIO_ZONE_ID = @"DemoPublisherZone";
// AdMob から発行される広告ユニットID に差し替えてください
NSString * const ADMOB_AD_UNIT_ID = @"ca-app-pub-3940256099942544/1712485313";

// AdMob のイベント通知の設定
[GADRewardBasedVideoAd sharedInstance].delegate = self;
// 動画リワード広告をリクエストする
[[GADRewardBasedVideoAd sharedInstance] loadRequest:[GADRequest request] withAdUnitID:ADMOB_AD_UNIT_ID];

// AdMob を表示する
- (IBAction) startAdMobButton : (id) sender {
    // isReady プロパティがYESの場合に、動画広告を表示します
    if ([[GADRewardBasedVideoAd sharedInstance] isReady]) {
        [[GADRewardBasedVideoAd sharedInstance] presentFromRootViewController:self];
    }
}

// maio を表示する
- (IBAction) startmaioButton : (id) sender {
    // canShowAtZoneId プロパティがYESの場合に、動画広告を表示します
    if([self.maioInstance canShowAtZoneId:MAIO_ZONE_ID]) {
        [self.maioInstance showAtZoneId:MAIO_ZONE_ID];
    }
}

// AdMob のデリゲート定義
- (void)rewardBasedVideoAdDidReceiveAd:(GADRewardBasedVideoAd *)rewardBasedVideoAd {
  // 広告が表示可能ならトリガーを有効化
}

// 広告表示完了時に呼び出すデリゲートを設定します  
// これによって、maioSDK からのイベント通知を取得することが可能になります  
// 本メソッドは、ユーザが動画を見終わった直後に呼び出されます  
// ”skipped”が”NO”であれば最後まで動画が再生された事を示しますので、  
// その際にユーザに報酬を付与する事が可能になります  
- (void) maioDidFinishAd: (NSString *) zoneId 
                playtime: (NSInteger) playtime
                 skipped: (BOOL) skipped 
             rewardParam: (NSString *) rewardParam {
    // ユーザへのリワード付与処理

}

/**
  * 広告の配信可能状態が変更された際に呼ばれます
  *
  * @param zoneId NSString 広告の配信可能状態が変更されたゾーンの識別子
  * @param BOOL newValue 変更後のゾーンの状態 ※YESの場合配信可能
  */
- (void) maioDidChangeCanShow: (NSString *) zoneId newValue: (BOOL) newValue {
    // 広告が表示可能ならトリガーを有効化
}

// ... 略 ...

@end
```


## 2. SSP で maio を連携 × maio を直接利用

### 2-1. maioSDK の設定
maioSDK は SSPで導入されたものを使います。新しく maioSDK を追加する必要はありません。

### 2-2. 広告の表示方法
SSP の実装方法につきましては、各アドプラットフォームのドキュメントをご確認ください。  
**ゾーンを複数使用する場合は、再生時やデリゲート使用時にゾーンIDを確認して実装するようにしてください。**

この例では ViewController が MaioDelegateの通知を受け、MaioInstance を保持します。

```objc
// ViewController.h

// Maio をインポート
#import <Maio/Maio.h>

// maio のデリゲートの設定を行います
// これによって、maioSDK からのイベント通知を取得することが可能になります
@interface ViewController : UIViewController <MaioDelegate>

@property (nonatomic) MaioInstance *maioInstance;

@end
```

初期化を行うコードを追加します。

```objc
// AppDelegate.m

// Maio をインポート
#import <Maio/Maio.h>

// ... 略 ...

// maio から発行されるメディアIDに差し替えてください
// メディアID、ゾーンID は SSP で使用しているID とは別の ID を使用してください
NSString * const MAIO_MEDIA_ID = @"DemoPublisherMedia";

- (BOOL) application: (UIApplication *) application didFinishLaunchingWithOptions: (NSDictionary *) launchOptions {
    ViewController *viewController = (ViewController *)self.window.rootViewController;

    // SSP の初期化を開始します
    [SSP AppID:@"APP_ID"];
    
    // Maio の初期化を開始します
    viewController.maioInstance = [Maio startWithNonDefaultMediaId:MAIO_MEDIA_ID delegate:viewController];

}
```

再生ボタンの実装と、動画再生後のリワードを付与する処理を実装します。

```objc
// ViewController.m

@implementation viewController

// ... 略 ...

// maio から発行されるゾーンID に差し替えてください
NSString * const MAIO_ZONE_ID = @"DemoPublisherZone";

// SSP のロード
[SSP load];

// SSP を表示する
- (IBAction) startAdMobButton : (id) sender {
    if (SSP isReady]) {
        [SSP Show];
    }
}

// maio を表示する
- (IBAction) startmaioButton : (id) sender {
    // canShowAtZoneId プロパティがYESの場合に、動画広告を表示します
    if([self.maioInstance canShowAtZoneId:MAIO_ZONE_ID]) {
        [self.maioInstance showAtZoneId:MAIO_ZONE_ID];
    }
}

// 広告表示完了時に呼び出すデリゲートを設定します  
// これによって、maioSDK からのイベント通知を取得することが可能になります  
// 本メソッドは、ユーザが動画を見終わった直後に呼び出されます  
// ”skipped”が”NO”であれば最後まで動画が再生された事を示しますので、  
// その際にユーザに報酬を付与する事が可能になります  
- (void) maioDidFinishAd: (NSString *) zoneId 
                playtime: (NSInteger) playtime
                 skipped: (BOOL) skipped 
             rewardParam: (NSString *) rewardParam {
    // ユーザへのリワード付与処理

}

/**
  * 広告の配信可能状態が変更された際に呼ばれます
  *
  * @param zoneId NSString 広告の配信可能状態が変更されたゾーンの識別子
  * @param BOOL newValue 変更後のゾーンの状態 ※YESの場合配信可能
  */
- (void) maioDidChangeCanShow: (NSString *) zoneId newValue: (BOOL) newValue {
    // 広告が表示可能ならトリガーを有効化
}

// ... 略 ...

@end
```


## 3. SSP で maio を連携 × AdMob メディエーションで maio を連携
AdMob メディエーションの maio 連携アダプターは複数のメディアIDにて maio が配信できるよう対応しておりますので、理論上は両方で maio 
が使用可能です。
実装方法はSSP のAdMob メディエーションとの連携方法を参照ください。


## 4. SSP1 で maioを連携 × SSP2 で maioを連携
複数のメディアIDにて maio が使用可能かどうか、SSP へお問い合わせください。


## 5. maio の直接利用でメディアIDを2つ以上使用する

### 5-1. maioSDK の設定
maioSDK は 1つ導入してください。
- CocoaPodsで導入する場合は[こちら](https://github.com/imobile-maio/maio-iOS-SDK#quick-start)　　
- 手動で導入する場合は[こちら](https://github.com/imobile-maio/maio-iOS-SDK/wiki/Get-Started#12-sdk-%E3%82%92%E3%83%97%E3%83%AD%E3%82%B8%E3%82%A7%E3%82%AF%E3%83%88%E3%81%AB%E8%BF%BD%E5%8A%A0%E3%81%99%E3%82%8B)

### 5-2. 広告の表示方法
2つ以上のメディアIDを使用する場合は、`startWithNonDefaultMediaId:delegate:` で初期化します。  
既に`startWithMediaId:delegate:`で実装されている場合、既存のソースコードを変更する必要はありません。  
2つめ以降のメディアIDでは `startWithNonDefaultMediaId:delegate:` をお使いください。

**ゾーンを複数使用する場合は、再生時やデリゲート使用時にゾーンIDを確認して実装するようにしてください。**

この例では1つの ViewController が MaioDelegateの通知を受け、2つの MaioInstance を保持します。

```objc
// ViewController.h

// Maio をインポート
#import <Maio/Maio.h>

// デリゲートの設定を行います  
// これによって、maioSDK からのイベント通知を取得することが可能になります
@interface ViewController : UIViewController <MaioDelegate>

@property (nonatomic) MaioInstance *maioInstance;

@end
```

初期化を行うコードを追加します。

```objc
// AppDelegate.m

// Maio をインポート
#import <Maio/Maio.h>

// ... 略 ...

// maio から発行されるメディアIDに差し替えてください
NSString * const MAIO_MEDIA_ID = @"DemoPublisherMedia";
NSString * const MAIO_MEDIA_ID2 = @"DemoPublisherMedia2";

- (BOOL) application: (UIApplication *) application didFinishLaunchingWithOptions: (NSDictionary *) launchOptions {
    ViewController *viewController = (ViewController *)self.window.rootViewController;
    
    // Maio の初期化を開始します
    viewController.maioInstance = [Maio startWithNonDefaultMediaId:MAIO_MEDIA_ID delegate:viewController];
    viewController.maioInstance2 = [Maio startWithNonDefaultMediaId:MAIO_MEDIA_ID2 delegate:viewController];

}
```

再生ボタンの実装と、動画再生後のリワードを付与する処理を実装します。

```objc
// ViewController.m

@implementation viewController

// ... 略 ...

// maio から発行されるゾーンIDに差し替えてください
NSString * const MAIO_ZONE_ID = @"DemoPublisherZone";
NSString * const MAIO_ZONE_ID2 = @"DemoPublisherZone3";

// ストーリーボード上のこのメソッドに紐付けられたボタンがタップされた際に呼び出されます
- (IBAction) startButton : (id) sender {
    // canShowプロパティがYESの場合に、動画広告を表示します
    if([self.maioInstance canShowAtZoneId:MAIO_ZONE_ID]) {
        [self.maioInstance showAtZoneId:MAIO_ZONE_ID];
    }
}

- (IBAction) start2Button : (id) sender {
    // canShowプロパティがYESの場合に、動画広告を表示します
    if([self.maioInstance2 canShowAtZoneId:MAIO_ZONE_ID2]) {
        [self.maioInstance2 showAtZoneId:MAIO_ZONE_ID2];
    }
}

// 広告表示完了時に呼び出すデリゲートを設定します
// これによって、maioSDK からのイベント通知を取得することが可能になります
// 本メソッドは、ユーザが動画を見終わった直後に呼び出されます  
// ”skipped”が”NO”であれば最後まで動画が再生された事を示しますので、  
// その際にユーザに報酬を付与する事が可能になります  
- (void) maioDidFinishAd: (NSString *) zoneId 
                playtime: (NSInteger) playtime
                 skipped: (BOOL) skipped 
             rewardParam: (NSString *) rewardParam {
    // ユーザへのリワード付与処理

}

/**
  * 広告の配信可能状態が変更された際に呼ばれます
  *
  * @param zoneId NSString 広告の配信可能状態が変更されたゾーンの識別子
  * @param BOOL newValue 変更後のゾーンの状態 ※YESの場合配信可能
  */
- (void) maioDidChangeCanShow: (NSString *) zoneId newValue: (BOOL) newValue {
    // 広告が表示可能ならトリガーを有効化
    if ([MAIO_ZONE_ID isEqualToString:zoneId]) {
        self.startButton.enabled = newValue;
    }
    else if ([MAIO_ZONE_ID2 isEqualToString:zoneId]) {
        self.start2Button.enabled = newValue;
    }
}

// ... 略 ...

@end
```


## デリゲートについて

デリゲート使用時はゾーンIDを確認して、正しく実装を行ってください。  
デリゲートの設定方法に関しては、[こちら](https://github.com/imobile-maio/maio-iOS-SDK/wiki/Get-Started#3-%E3%83%87%E3%83%AA%E3%82%B2%E3%83%BC%E3%83%88%E3%81%A7%E5%90%84%E7%A8%AE%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%82%92%E5%8F%97%E3%81%91%E5%8F%96%E3%82%8B)を参照ください。
