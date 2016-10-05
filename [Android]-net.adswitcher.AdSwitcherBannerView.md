バナー広告を表示するためのViewクラス。

<hr>

## AdSwitcherBannerView(Activity activity, AdSwitcherConfigLoader configLoader, String category, BannerAdSize adSize, boolean testMode)

`AdSwitcherConfigLoader`からインスタンスを初期化するコンストラクタ

### Parameters

#### activity
基準となる`Activity`

#### configLoader
`AdSwitcherConfigLoader`のシングルトンインスタンス

#### category
`configLoader`でロードした[設定ファイル(Json)](設定ファイル)のcategory文字列。

#### adSize
バナーのサイズ(BannerAdSize)

#### testMode
表示するAdNetworkのAdapterがテストモード表示に対応している場合、テスト用広告が表示される。


<hr>

## AdSwitcherBannerView(Activity activity, AdSwitcherConfig adSwitcherConfig, BannerAdSize adSize, boolean testMode)

`AdSwitcherConfig`からインスタンスを初期化するコンストラクタ

### Parameters

#### activity
基準となる`Activity`

#### adSwitcherConfig
`AdSwitcherConfig`インスタンス

#### adSize
バナーのサイズ(BannerAdSize)

#### testMode
表示するAdNetworkのAdapterがテストモード表示に対応している場合、テスト用広告が表示される。

<hr>

## void load

広告のロードを開始する。

<hr>

## void hide

表示中の広告を削除し、非表示状態にする。

<hr>

## void switchAd

表示中の広告を削除し、再ロードする。

<hr>

## boolean isLoaded

広告のロードが完了しているかどうかを返却する。

### Return Value

ロードが完了している場合、`true`を返却

<hr>

## float getDpiWidth

初期化時に指定した広告の幅を、DPI単位で返却する

### Return Value

バナー広告の幅(dpi)

<hr>

## float getDpiHeight

初期化時に指定した広告の高さを、DPI単位で返却する

### Return Value

バナー広告の高さ(dpi)

<hr>

## float getPxWidth

初期化時に指定した広告の幅を、Pixel単位で返却する

### Return Value

バナー広告の幅(px)

<hr>

## float getPxHeight

初期化時に指定した広告の高さを、Pixel単位で返却する

### Return Value

バナー広告の高さ(px)

<hr>

## void setAdReceivedListener(AdReceivedListener listener)

バナー広告の受信した際に呼び出されるコールバックを登録する。

### Parameters

#### listener

コールバックで呼び出されるListener。受信結果が渡される。


<hr>

## void setAdShownListener(AdShownListener listener)

バナー広告を表示した際に呼び出されるコールバックを登録する。

### Parameters

#### listener

コールバックで呼び出されるListener。

<hr>

## void setAdClickedListener(AdClickedListener listener)

バナー広告をクリックした際に呼び出されるコールバックを登録する。

### Parameters

#### listener

コールバックで呼び出されるListener。

