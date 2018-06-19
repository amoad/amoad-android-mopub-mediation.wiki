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

## 事前準備

### STEP1: AMoAd SDKの導入
- <a href="https://github.com/amoad/amoad-android-sdk/wiki/SDK-%E5%B0%8E%E5%85%A5%E3%82%AC%E3%82%A4%E3%83%89">AMoAd SDK導入ガイド</a>

### STEP2: mopub-android-sdkの導入
- <a href="https://github.com/mopub/mopub-android-sdk">mopub-android-sdk導入 参考</a>
- Bridging Header の設定 (Swift) （ mopub-android-sdk導入後、 AMoAd SDK用に用意した Bridging Header に
@import MoPub; を追加してください。　）

### STEP3: MoPubAdapterの導入
- Project Navigator を開き、 Modules フォルダ以下のファイルをすべてドラッグ＆ドロップします。

### STEP4: MoPub管理画面での各種設定
- [MoPub管理画面ガイド]( MoPub-管理画面ガイド )

## 実装ガイド

### 対応Adapter一覧
| 広告種類        | 対応可否 |
| ------------- |:-------------:|
| インライン広告      | AMoAdMoPubAdapterBanner.kt |
| インターステイシャル広告 | AMoAdMoPubAdapterInterstitial.kt |
| インフィード AfiO広告 | AMoAdMoPubAdapterInfeedAfio.kt |
| インタースティシャル AfiO広告 | AMoAdMoPubAdapterInterstitialAfio.kt |

- 各Adapterファイルにおいて、AMoAd SDKによって生成されるViewに対して、property等を割り当てたり、カスタマイズして使用する事が可能となっております。<br/>
- 詳しくは下記のリンク先の、amoad-android-sdk概要・実装ガイドをご参考にしてください。
- [AMoAd SDK for Android Wiki](https://github.com/amoad/amoad-android-sdk/wiki)

## その他、関連ドキュメント
- [MoPub Android SDK](https://developers.mopub.com/docs/android/)