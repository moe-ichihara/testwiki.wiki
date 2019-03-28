下記のような実装をする場合に参考になるガイドです。

* SSP もしくはメディエーションサービスと連携し maio を使用しながら、直接 maio も呼び出して使う場合
* 複数の SSP もしくはメディエーションサービスで maio を使う場合
* メディアID を1つのアプリで複数使う場合


## 1. メディアID を分けて作成する

メディアIDを分けて作成する事で、デリゲートを分けて管理する事ができます。  
SSP もしくはメディエーションサービスにて maio を使用する場合、メディアIDはお使いになるアドプラットフォーム毎に作成してください。

#### AdMobメディエーションで maio を配信する場合（iOSのみ）

AdMob メディエーションと maio を併用する場合、maioSDK v1.3.0 以降、メディアID を分けずに運用できます。  
実装方法は特に変わりません。正しくデリゲートを設定して実装を行ってください。（詳細はAPI Referenceを参照）


## 2. maioSDK の設定

#### SSP もしくはメディエーションサービスと連携し maio を使用しながら、直接 maio も呼び出して使う場合
SSP もしくはメディエーションサービス側で導入された maioSDK を使います。新しく追加する必要はありません。

※　**図1　挿入予定**

| app |           |      |         |
-----|-----------|-----|----------
|     | mediation | maio | maioSDK |
|     |           | ADNW |         |
|     |           | ADNW |         |
|     |   maio    |      |         |

#### 複数の SSP もしくはメディエーションサービスで maio を使う場合（非推奨）
- 各アドプラットフォームの導入手順に従って maioSDK を導入してください。  
　maioSDK が正しい場所にないと、正常に動作しない可能性がございます。  
　正しく動作しない場合は、SSP もしくはメディエーションサービスの各相談窓口にお問い合わせください。  
- maioSDK がプロジェクト内に複数存在しても使用するのは1つです。
- プロジェクト内に複数の maioSDK を導入する場合は、同じ maioSDK バージョンをお使いください。  
　maioSDK バージョンは、新しいバージョンをお使い頂く事をお勧めします。

※　**図2　挿入予定**

| app |     |      |         |
-----|-----|------|----------
|     | SSP | maio | maioSDK |
|     |     | ADNW |         |
|     |     | ADNW |         |
|     | SSP | maio | maioSDK |
|     |     | ADNW |         |

## 3. 広告の表示方法

Get Started に記載された実装例は Maio Class を使用していますが、Maio Class で2つ以上のメディアIDを使用する事はできません。
複数のメディアIDを使う場合は、MaioInstance Class を使用します。  
MaioInstance Classを使用する際は、startWithNonDefaultMediaId:delegate:で初期化を行ってください。

#### SSP もしくはメディエーションサービスと連携し maio を使用しながら、直接 maio も呼び出して使う場合
- SSP もしくはメディエーションサービスの maioSDK 導入方法につきましては、各アドプラットフォームにお問い合わせください。
- maioSDK をサードパーティSDK を使用せず再生する場合は、`startWithNonDefaultMediaId:delegate:` で初期化し、MaioInstance Class を使ってください。

#### 複数の SSP もしくはメディエーションサービスで maio を使う場合（非推奨）
- SSP もしくはメディエーションサービスと maio を連携するアダプターがMaioInstance Class に対応していない場合、複数のサードパーティSDK にて maio を使用する事はできません。  
  
  
以下、MaioInstance Class の実装例です。

```objc
// AppDelegate.m

// Maio.frameworkをインポート
#import <Maio/Maio.h>

// ... 略 ...

// maio から発行されるメディアIDに差し替えてください。
NSString * const MAIO_MEDIA_ID = @"DemoPublisherMedia";
NSString * const MAIO_MEDIA_ID2 = @"DemoPublisherMedia2";

- (BOOL) application: (UIApplication *) application didFinishLaunchingWithOptions: (NSDictionary *) launchOptions {
    ViewController *viewController = (ViewController *)self.window.rootViewController;

    // 広告の配信テスト設定を行います。アプリをリリースする際にはコメントアウトして下さい。
    [Maio setAdTestMode:YES];
    
    // MaioInstance Classの初期化を開始します。
    viewController.maioInstance = [Maio startWithNonDefaultMediaId:MAIO_MEDIA_ID delegate:viewController];
    viewController.maioInstance2 = [Maio startWithNonDefaultMediaId:MAIO_MEDIA_ID2 delegate:viewController];

}
```

デリゲートの宣言を行います。

```objc
// ViewController.h

// Maio.frameworkをインポート
#import <Maio/Maio.h>

// デリゲートの設定を行います。
// これによって、SDKからのイベント通知を取得することが可能になります。
@interface ViewController : UIViewController <MaioDelegate>

@prppaty (nonatomic) MaioInstance *maioInstance;
@prppaty (nonatomic) MaioInstance *maioInstance2;

}
```

再生ボタンの実装と、動画再生後のリワードを付与する処理を宣言します。

```objc
// ViewController.m

@implementation viewController

// ... 略 ...

// maio から発行されるゾーンIDに差し替えてください。
NSString * const MAIO_ZONE_ID = @"DemoPublisherZone";
NSString * const MAIO_ZONE_ID2 = @"DemoPublisherZone3";

// ストーリーボード上のこのメソッドに紐付けられたボタンがタップされた際に呼び出されます。
- (IBAction) startButton : (id) sender {
    // canShowプロパティがYESの場合に、動画広告を表示します。
    if([self.maioInstance canShowAtZoneId:MAIO_ZONE_ID]) {
        [self.maioInstance showAtZoneId:MAIO_ZONE_ID];
    }
}

- (IBAction) start2Button : (id) sender {
    // canShowプロパティがYESの場合に、動画広告を表示します。
    if([self.maioInstance2 canShowAtZoneId:MAIO_ZONE_ID2]) {
        [self.maioInstance2 showAtZoneId:MAIO_ZONE_ID2];
    }
}

// 広告表示完了時に呼び出すデリゲートを設定します。
// これによって、SDKからのイベント通知を取得することが可能になります。
// 本メソッドは、ユーザが動画を見終わった直後に呼び出されます。  
// ”skipped”が”NO”であれば最後まで動画が再生された事を示しますので、  
// その際にユーザに報酬を付与する事が可能になります。  
- (void) maioDidFinishAd: (NSString *) zoneId 
                playtime: (NSInteger) playtime
                 skipped: (BOOL) skipped 
             rewardParam: (NSString *) rewardParam {

}

// ... 略 ...

}
```


## 4. デリゲートで各種イベントを受け取る

アプリにデリゲートを設定することで、 SDK からのイベント通知を取得することが可能になります。
デリゲートの設定方法に関しては、「3. 広告の表示方法」のコード実装例をご参照ください。
複数

- 広告表示準備完了時に呼ばれるメソッド

```objective-c
/**
  * 全てのゾーン（広告スポット）の広告表示準備が完了した際に呼ばれます。
  */
- (void) maioDidInitialize {
    // 広告表示準備完了時の処理
}
```

- 広告配信可能状態の変更時に呼ばれるメソッド

```objective-c
/**
  * 広告の配信可能状態が変更された際に呼ばれます。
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
```

- 動画広告再生直前に呼ばれるメソッド

```objective-c
/**
  * 動画が再生される直前に呼ばれます。  
  * 最初の再生開始の直前にのみ呼びだされ、リプレイ再生の直前には呼ばれません。
  *
  * @param zoneId NSString 広告が表示されるゾーンの識別子
  */
- (void) maioWillStartAd: (NSString *) zoneId {
    // 再生直前に呼ばれる処理
}
```

- 広告再生終了時に呼ばれるメソッド

```objective-c
/**
  * 広告の再生が終了したら呼ばれます。
  * 最初の再生終了時にのみ呼ばれ、リプレイ終了時には呼ばれません。
  *
  * @param zoneId NSString 広告を表示したゾーンの識別子
  * @param playtime NSInteger 動画の再生時間（秒）
  * @param skipped BOOL 動画がスキップされているかどうか。されていたらYES,それ以外ではNO
  * @param rewardParam NSString ゾーン（広告枠）の広告タイプがリワード型に設定されている場合、
  *        予め管理画面にて設定してある任意の文字列パラメータが渡されます。
  *        それ以外の場合はnilが渡されます。
  */
- (void) maioDidFinishAd: (NSString *) zoneId 
                playtime: (NSInteger) playtime 
                 skipped: (BOOL) skipped 
             rewardParam: (NSString *) rewardParam {
    // 再生終了時に呼ばれる処理
}
```

- 広告がクリックされた際に呼ばれるメソッド

```objective-c
/**
  * 広告がクリックされ、AppStoreや外部リンクへ遷移した際に呼ばれます。
  *
  * @param zoneId NSString 広告がクリックされたゾーンの識別子
  */
- (void) maioDidClickAd: (NSString *) zoneId {
    // 広告がクリックされた際に呼び出される処理
}
```

- 広告が閉じられた際に呼ばれるメソッド

```objective-c
/**
  *  広告が閉じられた際に呼び出されます。
  *
  * @param zoneId NSString 広告が閉じられたゾーンの識別子
  */
- (void) maioDidCloseAd: (NSString *) zoneId {
}
```

- エラー時に呼ばれるメソッド

```objective-c
/**
  *  エラーが発生した際に呼び出されます。
  *
  *  @param zoneId NSString エラーに関連するゾーンの識別子
  *  @param reason MaioFailReason エラーの理由を示す列挙値
  *  https://github.com/imobile-maio/maio-iOS-SDK/wiki/API-Reference#maiofailreason-enum-1
  */
- (void) maioDidFail: (NSString *) zoneId reason: (MaioFailReason) reason {
    NSLog(@"%d", reason);
}
```
