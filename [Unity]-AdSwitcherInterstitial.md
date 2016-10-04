インタースティシャル広告を表示するためのクラス。

<hr>

## AdSwitcherInterstitial(AdSwitcherConfigLoader configLoader, string category, bool testMode = false)

`AdSwitcherConfigLoader`からインスタンスを初期化するコンストラクタ

### Parameters

#### configLoader
`AdSwitcherConfigLoader`のシングルトンインスタンス

#### category
`configLoader`でロードした[設定ファイル(Json)](設定ファイル)のcategory文字列。

#### testMode
表示するAdNetworkのAdapterがテストモード表示に対応している場合、テスト用広告が表示される。

<hr>

## AdSwitcherInterstitial(AdSwitcherConfig adSwitcherConfig, bool testMode = false)

`AdSwitcherConfig`からインスタンスを初期化する

### Parameters

#### adSwitcherConfig
`AdSwitcherConfig`インスタンス

#### testMode
表示するAdNetworkのAdapterがテストモード表示に対応している場合、テスト用広告が表示される。

<hr>

## void Show

インタースティシャル広告を表示する。

<hr>

## bool IsLoaded

広告のロードが完了しているかどうかを返却する。

### Return Value

ロードが完了している場合、`true`を返却

<hr>

## void SetAdLoadedHandler(Action<AdConfig, bool> handler)

インタースティシャル広告をロードした際に呼び出されるコールバックを登録する。

### Parameters

#### handler

コールバックで呼び出されるAction。
Actionの第1引数に広告情報、第２引数にロード結果が渡される。
Androidの場合、このActionはUnityスレッド外で実行される。


<hr>

## void SetAdShownHandler(Action<AdConfig> handler)

インタースティシャル広告を表示した際に呼び出されるコールバックを登録する。

### Parameters

#### handler

コールバックで呼び出されるAction。Actionの引数に広告情報が渡される。
Androidの場合、このActionはUnityスレッド外で実行される。

<hr>

## void SetAdClosedHandler(Action<AdConfig, bool, bool> handler)

インタースティシャル広告を閉じた際に呼び出されるコールバックを登録する。<br>
広告の表示に失敗した場合でも必ず実行出される。その場合、`AdConfig`に空のオブジェクトが渡される場合がある。<br>

### Parameters

#### handler

コールバックで呼び出されるAction。
Actionの第1引数に広告情報、第２引数にロード結果、第3引数にスキップしたか（動画の場合）が渡される。

<hr>

## void SetAdClickedHandler(Action<AdConfig> handler)

インタースティシャル広告をクリックした際に呼び出されるコールバックを登録する。

### Parameters

#### handler

コールバックで呼び出されるAction。Actionの引数に広告情報が渡される。
Androidの場合、このActionはUnityスレッド外で実行される。

