インタースティシャル広告を表示するためのクラス。

<hr>

## AdSwitcherInterstitial(Activity activity, AdSwitcherConfig adSwitcherConfig, boolean testMode)

`AdSwitcherConfigLoader`からインスタンスを初期化するコンストラクタ

### Parameters

#### activity
基準となる`Activity`

#### configLoader
`AdSwitcherConfigLoader`のシングルトンインスタンス

#### category
`configLoader`でロードした[設定ファイル(Json)](設定ファイル)のcategory文字列。

#### testMode
表示するAdNetworkのAdapterがテストモード表示に対応している場合、テスト用広告が表示される。

<hr>

## AdSwitcherInterstitial(Activity activity, AdSwitcherConfigLoader configLoader, String category, boolean testMode)

`AdSwitcherConfig`からインスタンスを初期化する

### Parameters

#### activity
基準となる`Activity`

#### adSwitcherConfig
`AdSwitcherConfig`インスタンス

#### testMode
表示するAdNetworkのAdapterがテストモード表示に対応している場合、テスト用広告が表示される。

<hr>

## void show

インタースティシャル広告を表示する。

<hr>

## boolean isLoaded

広告のロードが完了しているかどうかを返却する。

### Return Value

ロードが完了している場合、`true`を返却

<hr>

## void setAdLoadedListener(AdLoadedListener listener)

インタースティシャル広告をロードした際に呼び出されるコールバックを登録する。

### Parameters

#### listener

コールバックで呼び出されるListener。ロード結果が渡される。


<hr>

## void setAdShownListener(AdShownListener listener)

インタースティシャル広告を表示した際に呼び出されるコールバックを登録する。

### Parameters

#### handler

コールバックで呼び出されるListener。

<hr>

## void setAdClosedListener(AdClosedListener listener)

インタースティシャル広告を閉じた際に呼び出されるコールバックを登録する。<br>
広告の表示に失敗した場合でも必ず実行出され、その場合、`config`に空のオブジェクトが渡される場合がある。<br>
動画インタースティシャル広告をスキップした場合、`isSkipped`に`true`が渡される。

### Parameters

#### listener

コールバックで呼び出されるListener。

<hr>

## void setAdClickedListener(AdClickedListener listener)

インタースティシャル広告をクリックした際に呼び出されるコールバックを登録する。

### Parameters

#### listener

コールバックで呼び出されるListener。

