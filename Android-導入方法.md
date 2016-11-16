# 導入方法

1. [Releaseページ](https://github.com/tkyaji/AdSwitcher/releases) から、**adswitcher-android-&lt;version&gt;.zip**、**adswitcher-android-adapters-&lt;version&gt;.zip** をダウンロードします

2. adswitcher-android-&lt;version&gt;.zip を展開し、**adswitcher.jar** をプロジェクトに追加します。

3. adswitcher-android-adapters-&lt;version&gt;.zip を展開し、必要なAdNetworkのAdapterをプロジェクトに追加します。

4. **各AdNetworkのSDK**をプロジェクトに追加します。AndroidManifest.xmlの設定も、各AdNetworkのマニュアルに従って設定してください。


# 使い方

## 設定ファイルの読み込み

最初に[Jsonの設定ファイル](設定ファイル)を読み込みます。

URLからJsonファイルを読み込む場合
```java
AdSwitcherConfigLoader.getInstance().startLoad(context, "http://yourdomain/adswitcher.json");
```

リソースからJsonファイルを読み込む場合
```java
String jsonString = "";  // TODO: resやassetsからJsonファイルを読み込む
AdSwitcherConfigLoader.getInstance().loadJson(jsonString);
```


## バナー広告の表示

`AdSwitcherBannerView`インスタンスを生成し、`addView`で追加します。<br>
`load`を実行することで、広告のロードを開始します。<br>
引数の`category`には、設定ファイルのJsonのキー値を指定してください。<br>
`testMode`を`true`にした場合、対応しているAdapterについては、テスト用の広告が表示されるようになります。

```java
AdSwitcherBannerView bannerView = new AdSwitcherBannerView(activity,
        AdSwitcherConfigLoader.getInstance(), "banner", BannerAdSize.SIZE_320X50, false);
parent.addView(bannerView);
bannerView.load();
```

### イベントの受信

以下のメソッドで、各イベント発生時のコールバックを登録できます。

* [setAdReceivedListener](net.adswitcher.AdSwitcherBannerView#void-setadreceivedlisteneradreceivedlistener-listener)
* [setAdShownListener](net.adswitcher.AdSwitcherBannerView#void-setadshownlisteneradshownlistener-listener)
* [setAdClickedListener](net.adswitcher.AdSwitcherBannerView#void-setadclickedlisteneradclickedlistener-listener)


## インタースティシャル広告の表示

`AdSwitcherInterstitial`インスタンスを生成します。広告のロードは自動で開始されます。<br>
引数の`category`には、設定ファイルのJsonのキー値を指定してください。<br>
`testMode`を`true`にした場合、対応しているAdapterについては、テスト用の広告が表示されるようになります。

```java
AdSwitcherInterstitial interstitial = new AdSwitcherInterstitial(
        activity, AdSwitcherConfigLoader.getInstance(), "interstitial", false);
```

広告のロード完了後に`show`を呼び出すことで、インタースティシャル広告が表示されます。

```java
interstitial.show();
```

### イベントの受信

以下のメソッドで、各イベント発生時のコールバックを登録できます。

* [setAdLoadedListener](net.adswitcher.AdSwitcherInterstitial#void-setadloadedlisteneradloadedlistener-listener)
* [setAdShownListener](net.adswitcher.AdSwitcherInterstitial#void-setadshownlisteneradshownlistener-listener)
* [setAdClosedListener](net.adswitcher.AdSwitcherInterstitial#void-setadclosedlisteneradclosedlistener-listener)
* [setAdClickedListener](net.adswitcher.AdSwitcherInterstitial#void-setadclickedlisteneradclickedlistener-listener)
