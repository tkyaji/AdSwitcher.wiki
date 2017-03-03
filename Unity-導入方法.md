# 導入方法

1. [Releaseページ](https://github.com/tkyaji/AdSwitcher/releases) から、**adswitcher-unity-&lt;version&gt;.zip**、**adswitcher-unity-adapters-&lt;version&gt;.zip** をダウンロードします

2. adswitcher-unity-&lt;version&gt;.zip を展開し、**AdSwitcher.unitypackage**をUnityプロジェクトにインポートします。

3. adswitcher-unity-adapters-&lt;version&gt;.zip を展開し、必要なAdNetworkの**.unitpackage**をインポートします。

4. 各AdNetworkのSDKをUnityプロジェクトに追加します。iOS、AndroidそれぞれのSDKが必要になります。<br>
iOSのSDKについては、`Assets/Plugins/iOS/AdSwitcher`配下に配置してください。(ビルド時にリソースファイルがコピーされます)

5. Androidに**Switch Platform**した状態で、メニューの<br>
`AdSwitcher -> Jar Resolve` を実行します。<br>
実行すると、必要なjar/aarファイルが `Assets/Plugins/Android` 配下に配置されます。


## Android版FiveAdapterについて

Android版の**Five**を使用する場合、AndroidManifest.xmlで、`android:hardwareAccelerated="true"`を設定する必要があります。<br>
そのため、`Assets/Plugins/Android/AndroidManifest.xml` に、以下のようなAndroidManifest.xmlを配置します。

```xml
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android" package="com.company.product">
  <application android:icon="@drawable/app_icon" android:label="@string/app_name">
    <activity android:name="com.unity3d.player.UnityPlayerActivity"
             android:label="@string/app_name"
             android:configChanges="fontScale|keyboard|keyboardHidden|locale|mnc|mcc|navigation|orientation|screenLayout|screenSize|smallestScreenSize|uiMode|touchscreen"
             android:hardwareAccelerated="true">
        <intent-filter>
            <action android:name="android.intent.action.MAIN" />
            <category android:name="android.intent.category.LAUNCHER" />
        </intent-filter>
    </activity>
  </application>
</manifest>
```

## iOS版MoPubについて

MoPubのiOS向けSDKに含まれる、`MRAID.bundle` には、`mraid.js`というJavascriptファイルが入っているため、
そのままUnityに入れてしまうとこのjsファイルでコンパイルエラーが発生します。
そのため、`MRAID.bundle`については、`Assets/StreamingAssets` ディレクトリ配下に配置することをお勧めします。


# 使い方

## 設定ファイルの読み込み

最初に[Jsonの設定ファイル](設定ファイル)を読み込みます。

URLからJsonファイルを読み込む場合
```csharp
AdSwitcherConfigLoader.Instance.StartLoad("http:/yourdomain/adswitcher.json");
```

リソースからJsonファイルを読み込む場合
```csharp
var textAsset = Resources.Load<TextAsset>("adswitcher.json");
AdSwitcherConfigLoader.Instance.LoadJson(textAsset.text);
```


## バナー広告の表示

`AdSwitcherBannerView`インスタンスを生成します。引数でサイズ、位置、マージンを指定できます。
`show`を実行することで、広告のロードを開始します。<br>
引数の`category`には、設定ファイルのJsonのキー値を指定してください。<br>
`testMode`を`true`にした場合、対応しているAdapterについては、テスト用の広告が表示されるようになります。

```csharp
var bannerView = new AdSwitcherBannerView(AdSwitcherConfigLoader.Instance,
		                                  "banner",
		                                  BannerAdSize.Size_320x50,
		                                  BannerAdAlign.BottomCenter,
		                                  BannerAdMargin.Zero,
		                                  false);
bannerView.Load(true);
```

### イベントの受信

以下のメソッドで、各イベント発生時のコールバックを登録できます。

* [SetAdReceivedHandler](%5BUnity%5D-AdSwitcherBannerView#void-setadreceivedhandleraction-handler)
* [SetAdShownHandler](%5BUnity%5D-AdSwitcherBannerView#void-setadshownhandleraction-handler)
* [SetAdClickedHandler](%5BUnity%5D-AdSwitcherBannerView#void-setadclickedhandleraction-handler)



## インタースティシャル広告の表示

`AdSwitcherInterstitial`インスタンスを生成します。広告のロードは自動で開始されます。<br>
引数の`category`には、設定ファイルのJsonのキー値を指定してください。<br>
`testMode`を`true`にした場合、対応しているAdapterについては、テスト用の広告が表示されるようになります。

```csharp
var interstitial = new AdSwitcherInterstitial(AdSwitcherConfigLoader.Instance,
                                              "interstitial", false);
```

広告のロード完了後に`Show`を呼び出すことで、インタースティシャル広告が表示されます。

```csharp
interstitial.Show();
```


### イベントの受信

以下のメソッドで、各イベント発生時のコールバックを登録できます。

* [SetAdLoadedHandler](%5BUnity%5D-AdSwitcherInterstitial#void-setadloadedhandleraction-handler)
* [SetAdShownHandler](%5BUnity%5D-AdSwitcherInterstitial#void-setadshownhandleraction-handler)
* [SetAdClosedHandler](%5BUnity%5D-AdSwitcherInterstitial#void-setadclosedhandleraction-handler)
* [SetAdClickedHandler](%5BUnity%5D-AdSwitcherInterstitial#void-setadclickedhandleraction-handler)