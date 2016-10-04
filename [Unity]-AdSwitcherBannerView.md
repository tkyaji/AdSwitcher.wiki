バナー広告を表示するためのViewクラス。

<hr>

## AdSwitcherBannerView(AdSwitcherConfigLoader configLoader, string category, BannerAdSize adSize, BannerAdAlign adAlign, BannerAdMargin adMargin, bool testMode)

`AdSwitcherConfigLoader`からインスタンスを初期化するコンストラクタ

### Parameters

#### configLoader
`AdSwitcherConfigLoader`のシングルトンインスタンス

#### category
`configLoader`でロードした[設定ファイル(Json)](設定ファイル)のcategory文字列。

#### adSize
バナーのサイズ(BannerAdSize)

#### adAlign
バナーの位置(BannerAdAlign)

#### adMargin
バナー位置の余白(BannerAdMargin)

#### testMode
表示するAdNetworkのAdapterがテストモード表示に対応している場合、テスト用広告が表示される。


<hr>

## AdSwitcherBannerView(AdSwitcherConfig adSwitcherConfig, BannerAdSize adSize, BannerAdAlign adAlign, BannerAdMargin adMargin = default(BannerAdMargin), bool testMode = false)

`AdSwitcherConfig`からインスタンスを初期化するコンストラクタ

### Parameters

#### adSwitcherConfig
`AdSwitcherConfig`インスタンス

#### adSize
バナーのサイズ(BannerAdSize)

#### adAlign
バナーの位置(BannerAdAlign)

#### adMargin
バナー位置の余白(BannerAdMargin)

#### testMode
表示するAdNetworkのAdapterがテストモード表示に対応している場合、テスト用広告が表示される。

<hr>

## void Show

広告のロードを開始し、指定した位置に広告を表示する。

<hr>

## void Hide

表示中の広告を削除し、非表示状態にする。

<hr>

## void SwitchAd

表示中の広告を削除し、再ロードする。

<hr>

## boolean IsLoaded

広告のロードが完了しているかどうかを返却する。

### Return Value

ロードが完了している場合、`true`を返却

<hr>

## Vector2 GetSize

指定されている広告のサイズをVector2で返却する

### Return Value

広告のサイズ(Vector2)

<hr>


## Vector2 GetScreenSize

スクリーンサイズをネイティブから取得する。Androidの場合、dpi単位で返却する。

### Return Value

スクリーンサイズ(Vector2)

<hr>

## void SetAdReceivedHandler(Action<AdConfig, bool> handler)

バナー広告の受信した際に呼び出されるコールバックを登録する。

### Parameters

#### handler

コールバックで呼び出されるAction。
Actionの第１引数に広告情報、第２引数に受信結果が渡される。
Androidの場合、このActionはUnityスレッド外で実行される。

<hr>

## void SetAdShownHandler(Action<AdConfig> handler)

バナー広告を表示した際に呼び出されるコールバックを登録する。

### Parameters

#### handler

コールバックで呼び出されるAction。Actionの引数に広告情報が渡される。
Androidの場合、このActionはUnityスレッド外で実行される。

<hr>

## void SetAdClickedHandler(Action<AdConfig> handler)

バナー広告をクリックした際に呼び出されるコールバックを登録する。

### Parameters

#### handler

コールバックで呼び出されるAction。Actionの引数に広告情報が渡される。<br>
Androidの場合、このActionはUnityスレッド外で実行される。
