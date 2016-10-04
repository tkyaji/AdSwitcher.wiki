# 導入方法

1. [Releaseページ](https://github.com/tkyaji/AdSwitcher/releases) から、**adswitcher-ios-&lt;version&gt;.zip**、**adswitcher-ios-adapters-&lt;version&gt;.zip** をダウンロードします

2. adswitcher-ios-&lt;version&gt;.zip を展開し、**AdSwitcher**ディレクトリをXcodeプロジェクトに追加します。

3. adswitcher-ios-adapters-&lt;version&gt;.zip を展開し、必要なAdNetworkのAdapterをXcodeプロジェクトに追加します。

4. AdNetworkのSDKをXcodeプロジェクトに追加します。<br>
なお、AdNetworkによっては**Build Settings**の設定が必要なものがありますので、SDKのマニュアルに従って設定してください。


# 使い方

## 設定ファイルの読み込み

最初に[Jsonの設定ファイル](設定ファイル)を読み込みます。

URLからJsonファイルを読み込む場合
```objective-c
#import "AdSwitcherConfigLoader.h"

NSURL *url = [NSURL URLWithString:@"http://yourdomain/adswitcher.json"];
[[AdSwitcherConfigLoader sharedInstance] startLoad:url];
```

リソースからJsonファイルを読み込む場合
```objective-c
#import "AdSwitcherConfigLoader.h"

NSString *path = [[NSBundle mainBundle] pathForResource:@"adswitcher" ofType:@"json"];
NSData *jsonData = [NSData dataWithContentsOfFile:path];
[[AdSwitcherConfigLoader sharedInstance] loadJson:jsonData];
```


## バナー広告の表示

`AdSwitcherBannerView`インスタンスを生成し、`addSubview`で追加します。<br>
`load`を実行することで、広告のロードを開始します。<br>
引数の`category`には、設定ファイルのJsonのキー値を指定してください。<br>
`testMode`を`YES`にした場合、対応しているAdapterについては、テスト用の広告が表示されるようになります。

```objective-c
#import "AdSwitcherBannerView.h"

AdSwitcherBannerView *bannerView =
[[AdSwitcherBannerView alloc] initWithConfigLoader:viewController
                                      configLoader:[AdSwitcherConfigLoader sharedInstance]
                                          category:@"banner"
                                            adSize:BannerAdSize_320x50
                                          testMode:NO];
[viewController.view addSubview:bannerView];
[bannerView load];
```

### イベントの受信

以下のメソッドで、各イベント発生時のコールバックを登録できます。

* [setAdReceivedHandler:](%5BiOS%5D-AdSwitcherBannerView#setadreceivedhandler)
* [setAdShownHandler:](%5BiOS%5D-AdSwitcherBannerView#setadshownhandler)
* [setAdClickedHandler:](%5BiOS%5D-AdSwitcherBannerView#setadclickedhandler)



## インタースティシャル広告の表示

`AdSwitcherInterstitial`インスタンスを生成します。広告のロードは自動で開始されます。<br>
引数の`category`には、設定ファイルのJsonのキー値を指定してください。<br>
`testMode`を`YES`にした場合、対応しているAdapterについては、テスト用の広告が表示されるようになります。

```objective-c
#import "AdSwitcherInterstitial.h"

AdSwitcherInterstitial *interstitial =
[[AdSwitcherInterstitial alloc] initWithConfigLoader:viewController
                                        configLoader:[AdSwitcherConfigLoader sharedInstance]
                                            category:@"interstitial"
                                            testMode:NO];
```

広告のロード完了後に`show`を呼び出すことで、インタースティシャル広告が表示されます。

```objective-c
[interstitial show];
```


### イベントの受信

以下のメソッドで、各イベント発生時のコールバックを登録できます。
https://github.com/tkyaji/AdSwitcher/wiki/
* [setAdLoadedHandler:](%5BiOS%5D-AdSwitcherBannerView#setadreceivedhandler)
* [setAdShownHandler:](%5BiOS%5D-AdSwitcherInterstitial#setadshownhandler)
* [setAdClosedHandler:](%5BiOS%5D-AdSwitcherInterstitial#setadclosedhandler)
* [setAdClickedHandler:](%5BiOS%5D-AdSwitcherInterstitial#setadclickedhandler)
