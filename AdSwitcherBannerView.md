バナー広告を表示するためのViewクラス。

<hr>

## initWithConfigLoader:configLoader:category:testMode:adSize:

```objective-c
- (instancetype)initWithConfigLoader:(UIViewController *)viewController
                        configLoader:(AdSwitcherConfigLoader *)configLoader
                            category:(NSString *)category
                            testMode:(BOOL)testMode
                              adSize:(BannerAdSize)adSize;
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

#### adSize
バナーのサイズ(BannerAdSize)


### Return Value
instancetype

<hr>

## initWithConfig:config:testMode:adSize:

```objective-c
- (instancetype)initWithConfig:(UIViewController *)viewController
                        config:(AdSwitcherConfig *)adSwitcherConfig
                      testMode:(BOOL)testMode
                        adSize:(BannerAdSize)adSize;
```

`AdSwitcherConfig`からインスタンスを初期化する

### Parameters

#### viewController
バナーを表示する対象の`UIViewController`

#### adSwitcherConfig
`AdSwitcherConfig`インスタンス

#### testMode
表示するAdNetworkのAdapterがテストモード表示に対応している場合、テスト用広告が表示される。

#### adSize
バナーのサイズ(BannerAdSize)


### Return Value
instancetype

<hr>

## load

```objective-c
- (void)load
```

広告のロードを開始する。

<hr>

## hide

```objective-c
- (void)hide
```

表示中の広告を削除し、非表示状態にする。

<hr>

## switchAd

```objective-c
- (void)switchAd
```

表示中の広告を削除し、再ロードする。

<hr>

## isLoaded

```objective-c
- (BOOL)isLoaded
```

広告のロードが完了しているかどうかを返却する。

### Return Value

ロードが完了している場合、`YES`を返却

<hr>

## getSize

```objective-c
- (CGSize)getSize
```

初期化時に指定した広告のサイズを、`CGSize`で返却する

### Return Value

バナー広告のサイズ

<hr>

## setAdReceivedHandler:

```objective-c
- (void)setAdReceivedHandler:(void (^)(AdConfig *config, BOOL result))handler
```

バナー広告の受信した際に呼び出されるコールバックを登録する。

### Parameters

#### handler

コールバックで呼び出されるブロック。`result`に受信結果が渡される。


<hr>

## setAdShownHandler:

```objective-c
- (void)setAdShownHandler:(void (^)(AdConfig *config))handler
```

バナー広告を表示した際に呼び出されるコールバックを登録する。

### Parameters

#### handler

コールバックで呼び出されるブロック。

<hr>

## setAdClickedHandler:

```objective-c
- (void)setAdClickedHandler:(void (^)(AdConfig *config))handler
```

バナー広告をクリックした際に呼び出されるコールバックを登録する。

### Parameters

#### handler

コールバックで呼び出されるブロック。

