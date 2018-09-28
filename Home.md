<div>
<img width="172" height="61" src="https://www.amoad.com/images/logo.png">
</div>

# AMoAd MoPub Mediation for Android

## 対応バージョン
Android 4.1 ( API Level 16 ) 以降

## 対応広告一覧
| 広告種類        | 対応可否 |
| ------------- |:-------------:|
| インライン広告      | ○ |
| インターステイシャル広告 | ○ |
| ネイティブ HTML広告     | |
| インフィード広告 | |
| プリロール広告 | |
| インフィード AfiO広告 | ○ |
| インタースティシャル AfiO広告 | ○ |
| WebView広告 | |
| Playable広告 | |

## 事前準備

### STEP1: AMoAd SDKの導入

- [AMoAd SDK導入ガイド](https://github.com/amoad/amoad-android-sdk/wiki/SDK-%E5%B0%8E%E5%85%A5%E3%82%AC%E3%82%A4%E3%83%89) を参考に amoad-android-sdk を導入してください。

### STEP2: MoPub Android SDKの導入

- [MoPub Android SDK > Getting Started](https://developers.mopub.com/docs/android/getting-started/) を参考に MoPub Android SDK を導入してください。

### STEP3: AMoAdMoPubAdapterの導入

- app/src/source/java/以下に、com.mopub.mobileadsのpackageを作成し、
Modules フォルダ以下のファイルをすべてドラッグ＆ドロップしてください。

### STEP4: MoPub管理画面での各種設定

- 詳しくは [MoPub管理画面ガイド]( MoPub-管理画面ガイド ) を参考にしてください。

## 実装ガイド

- メディエーションの基本仕様として、

各Activityにおいて MoPub Android SDK を利用して広告枠を作成する。  
作成した広告枠をload -> CustomEventClass がcallされる。  
AMoAd SDKを利用してAMoAd広告枠を作成といった仕様となっております。  

- 実装に関しましては、下記リンク先の、MoPub Android SDK チュートリアル、amoad-android-sdk概要・実装ガイドをご参考にしてください。

- [MoPub Android SDK](https://developers.mopub.com/docs/android/)

- [AMoAd SDK for Android Wiki](https://github.com/amoad/amoad-android-sdk/wiki)

- また、amoad-android-mopub-mediation内の、AMoAdMoPubDemoを参考にしてください。

- Modulesの各CustomEventClassファイルは、ご要望に応じて編集可能となっております。

- AMoAd広告に対する各Propertyの割り当てなど、自由にカスタマイズして使用する事が可能となっております。

### Adapterファイル一覧

| 広告種類        | Classファイル名 |
| ------------- |:-------------:|
| インライン広告      | AMoAdMoPubAdapterBanner.kt |
| インターステイシャル広告 | AMoAdMoPubAdapterInterstitial.kt |
| インフィード AfiO広告 | AMoAdMoPubAdapterInfeedAfio.kt |
| インタースティシャル AfiO広告 | AMoAdMoPubAdapterInterstitialAfio.kt |

### 初期設定

- 初期設定については [MoPub Android SDK > MoPub SDK Initialization](https://developers.mopub.com/docs/android/initialization/) を参考に実装してください。  

- AndroidManifest.xml　において、必要な uses-permission、 activity を追加してください。

- 初期化に関して、下記のコードを参考に初期化処理を記述してください。

```
[例 kotlin, MainActivity]

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)
        val sdkConfiguration = SdkConfiguration.Builder("adUnitIdを指定してください").build()
        MoPub.initializeSdk(this, sdkConfiguration, initSdkListener())
    }

    private fun initSdkListener(): SdkInitializationListener {
        return SdkInitializationListener {
            // MoPub SDK initialized.
            Log.d("debug","SDK initialization complete")
        }
    }
```

### バナー広告に関して

- [MoPub Android SDK > Banner Ads](https://developers.mopub.com/docs/android/banner/) を参考に実装してください。

- AMoAd 管理画面の枠の設定で、「自動更新間隔(秒)」を 0 に設定してください。  
MoPub管理画面 > Apps > Ad unitsを選択 > Edit ad unit > Refresh intervalで設定した値でのローテーション間隔となります。

### インターステイシャル広告に関して

- [MoPub Android SDK > Interstitial Ads](https://developers.mopub.com/docs/android/interstitial/) を参考に実装してください。

- 画面回転に対応しているアプリの場合、InterstitialActivity > onDestroy() に下記のコードを追加してください。

```
[kotlin]

override fun onDestroy() {
    AMoAdMoPubAdapterInterstitial.readSid()?.let {
        AMoAdMoPubAdapterInterstitial.closeInterstitial(it)
    }
    super.onDestroy()
}
```

### インフィードAfio広告に関して

- [MoPub Android SDK > Banner Ads](https://developers.mopub.com/docs/android/banner/) を参考に実装してください。

- MoPubView、CustomEventBannerを利用した、バナー広告としての配信となります。
- AdMob管理画面 > 広告ユニット > 詳細設定 > 自動更新で設定した値でのローテーション間隔となります。
- Activityで生成した view Objectを AMoAdMoPubAdapterInfeedAfio Classに渡す仕様となっています。

```
[例 InfeedAfioActivity, kotlin]

// xmlからviewを生成
val view = LayoutInflater.from(this).inflate(R.layout.item_afio, LinearLayout(this) as ViewGroup)

// mapのkeyには AMoAdMoPubAdapterInfeedAfio.extrasKeyを指定してください。
val extras = mapOf(AMoAdMoPubAdapterInfeedAfio.extrasKey to view)

// localExtrasにextrasをセットしロード
infeedAfio.localExtras = extras
infeedAfio.loadAd()
```

### インターステイシャルAfio広告に関して

- [MoPub Android SDK > Interstitial Ads](https://developers.mopub.com/docs/android/interstitial/) を参考に実装してください。

## その他、関連ドキュメント
- [MoPub Android SDK](https://developers.mopub.com/docs/android/)