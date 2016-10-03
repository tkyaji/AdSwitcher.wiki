インタースティシャル広告を表示するためのクラス。

<hr>

## initWithConfigLoader:configLoader:category:testMode:

```objective-c
- (instancetype)initWithConfigLoader:(UIViewController *)viewController
                        configLoader:(AdSwitcherConfigLoader *)configLoader
                            category:(NSString *)category
                            testMode:(BOOL)testMode;
```

`AdSwitcherConfigLoader`からインスタンスを初期化する

### Parameters

#### viewController
バナーを表示する対象の`UIViewController`

#### configLoader
`AdSwitcherConfigLoader`のシングルトンインスタンス

#### category
`configLoader`でロードした[設定ファイル(Json)](設定ファイル)のcategory文字列。

#### testMode
表示するAdNetworkのAdapterがテストモード表示に対応している場合、テスト用広告が表示される。


### Return Value
instancetype

<hr>

## initWithConfig:config:adSize:testMode:

```objective-c
- (instancetype)initWithConfig:(UIViewController *)viewController
                        config:(AdSwitcherConfig *)adSwitcherConfig
                        adSize:(BannerAdSize)adSize
                      testMode:(BOOL)testMode;
```

`AdSwitcherConfig`からインスタンスを初期化する

### Parameters

#### viewController
バナーを表示する対象の`UIViewController`

#### adSwitcherConfig
`AdSwitcherConfig`インスタンス

#### testMode
表示するAdNetworkのAdapterがテストモード表示に対応している場合、テスト用広告が表示される。

### Return Value
instancetype

<hr>

## show

```objective-c
- (void)show
```

インタースティシャル広告を表示する。

<hr>

## isLoaded

```objective-c
- (BOOL)isLoaded
```

広告のロードが完了しているかどうかを返却する。

### Return Value

ロードが完了している場合、`YES`を返却

<hr>

## setAdLoadedHandler:

```objective-c
- (void)setAdLoadedHandler:(void (^)(AdConfig *config, BOOL result))handler
```

インタースティシャル広告をロードした際に呼び出されるコールバックを登録する。

### Parameters

#### handler

コールバックで呼び出されるブロック。`result`にロード結果が渡される。


<hr>

## setAdShownHandler:

```objective-c
- (void)setAdShownHandler:(void (^)(AdConfig *config))handler
```

インタースティシャル広告を表示した際に呼び出されるコールバックを登録する。

### Parameters

#### handler

コールバックで呼び出されるブロック。

<hr>

## setAdClosedHandler:

```objective-c
- (void)setAdClosedHandler:(void (^)(AdConfig *config, BOOL result, BOOL isSkipped))handler
```

インタースティシャル広告を閉じた際に呼び出されるコールバックを登録する。<br>
広告の表示に失敗した場合でも必ず実行出され、その場合、`config`に空のオブジェクトが渡される場合がある。<br>
動画インタースティシャル広告をスキップした場合、`isSkipped`に`YES`が渡される。

### Parameters

#### handler

コールバックで呼び出されるブロック。

<hr>

## setAdClickedHandler:

```objective-c
- (void)setAdClickedHandler:(void (^)(AdConfig *config))handler
```

インタースティシャル広告をクリックした際に呼び出されるコールバックを登録する。

### Parameters

#### handler

コールバックで呼び出されるブロック。

