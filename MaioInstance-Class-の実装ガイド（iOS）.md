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
- [スタートガイド](https://developers.google.com/admob/ios/quick-start?hl=ja)  
- [動画リワード広告](https://developers.google.com/admob/ios/rewarded-video?hl=ja)  
- [インタースティシャル広告](https://developers.google.com/admob/ios/interstitial?hl=ja)  
- [maio と AdMobメディエーションの連携](https://developers.google.com/admob/ios/mediation/maio?hl=ja)  

#### AdMobメディエーションで maio を配信する場合（iOSのみ）
AdMob メディエーションと maio を併用する場合、maioSDK v1.3.0 以降、メディアID を分けずに使用できます。  
再生時やデリゲート使用時はゾーンIDを確認して、正しく実装を行ってください。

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


```objc
// AppDelegate.m

// Maio.framework をインポート
#import <Maio/Maio.h>
// GoogleMobileAds をインポート
#import <GoogleMobileAds/GoogleMobileAds.h>

// ... 略 ...

// maio から発行されるメディアIDに差し替えてください
// メディアID は AdMob メディエーションで使用しているID と同じものを使用できます
// ゾーンID は AdMob メディエーションで使用しているID とは別のID を使用してください
NSString * const MAIO_MEDIA_ID = @"DemoPublisherMedia";
// AdMob から発行される App ID に差し替えてください
NSString * const YOUR_ADMOB_APP_ID = @"ca-app-pub-3940256099942544~1458002511";

- (BOOL) application: (UIApplication *) application didFinishLaunchingWithOptions: (NSDictionary *) launchOptions {
    ViewController *viewController = (ViewController *)self.window.rootViewController;

    // AdMob を初期化します
    [GADMobileAds configureWithApplicationID:YOUR_ADMOB_APP_ID];
    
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
// AdMob から発行される広告ユニットID に差し替えてください
NSString * const YOUR_ADMOB_AD_UNIT_ID = @"ca-app-pub-3940256099942544/1712485313";

// AdMob のイベント通知の設定
[GADRewardBasedVideoAd sharedInstance].delegate = self;
// 動画リワード広告をリクエストする
[[GADRewardBasedVideoAd sharedInstance] loadRequest:[GADRequest request] withAdUnitID:YOUR_ADMOB_AD_UNIT_ID];

// AdMob を表示する
- (IBAction) startAdMobButton : (id) sender {
    // isReady プロパティがYESの場合に、動画広告を表示します
    if ([[GADRewardBasedVideoAd sharedInstance] isReady]) {
        [[GADRewardBasedVideoAd sharedInstance] presentFromRootViewController:self];
    }
}

- (IBAction) startmaioButton : (id) sender {
    // canShowAtZoneId プロパティがYESの場合に、動画広告を表示します
    if([self.maioInstance canShowAtZoneId:MAIO_ZONE_ID]) {
        [self.maioInstance showAtZoneId:MAIO_ZONE_ID];
    }
}

// AdMob のデリゲート定義
- (void)rewardBasedVideoAdDidReceiveAd:(GADRewardBasedVideoAd *)rewardBasedVideoAd {
  NSLog(@"Reward based video ad is received.");
  // 広告が表示可能ならトリガーを有効化
}

// 広告表示完了時に呼び出すデリゲートを設定します  
// これによって、SDKからのイベント通知を取得することが可能になります  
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

#### 2-1. maioSDK の設定
maioSDK は SSPで導入されたものを使います。新しく maioSDK を追加する必要はありません。

#### 2-2. 広告の表示方法
SSP の実装方法につきましては、各アドプラットフォームのドキュメントをご確認ください。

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

#### 5-1. maioSDK の設定
maioSDK を 1つ導入してください。maioSDK の導入方法は[こちら](https://github.com/imobile-maio/maio-Android-SDK/wiki/Project-Setup---Android-Studio)

#### 5-2. 広告の表示方法
2つ以上のメディアIDを使用する場合は、`startWithNonDefaultMediaId:delegate:` で初期化します。  
既に`startWithMediaId:delegate:`で実装されている場合、既存のソースコードを変更する必要はありません。  
2つめ以降のメディアIDで `startWithNonDefaultMediaId:delegate:` をお使いください。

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
// これによって、maioSDKからのイベント通知を取得することが可能になります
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
デリゲートの設定方法に関しては、[こちら](https://github.com/imobile-maio/maio-iOS-SDK/wiki/Get-Started)を参照ください。
