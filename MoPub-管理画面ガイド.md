## MoPubアカウントの作成

下記リンクより、MoPubアカウントを作成してください。<br/>
- [https://www.mopub.com/](https://www.mopub.com/)

## Appの登録

アカウント作成後、 Apps > New App より、 利用されるアプリの登録を行ってください。
- [https://app.mopub.com/apps](https://app.mopub.com/apps)

## ad unitの登録

App登録後、 Apps > App一覧より、登録したAppを選択 > New ad unit より、 ad unitの作成を行ってください。

・ ad unit Format対応一覧
ad unit作成時に、各広告に対応したFormatを選択してください。

| 広告種類        | 選択するFormat |
| ------------- |:-------------:|
| インライン広告      | Banner320x50 |
| インターステイシャル広告 | Fullscreen |
| インフィード AfiO広告 | Banner320x50 |
| インタースティシャル AfiO広告 | Fullscreen |

・ad unit作成後、表示されるAd unit IDを控えてください。（mediation実装時に、adUnitIdとして利用します。）<br/>

## Networksの登録

Networks > Custom networks > Custom networksからCustom SDK networkを選択し、AMoAdのネットワークを追加してください。<br/>
また、追加後に追加したネットワークのEnabledがONになっているか確認してください。

・ Eventとjsonデータの登録
広告種類によって、それぞれEventとjsonデータを登録してください。

| 広告種類        | Custom Event Class | Custom Event Class Data |
| ------------- |:-------------:| ------------- |
| インライン広告      | com.mopub.mobileads.AMoAdMoPubAdapterBanner | {"sid": "sidの値を入力してください"} |
| インターステイシャル広告 | com.mopub.mobileads.AMoAdMoPubAdapterInterstitial | {"sid": "sidの値を入力してください"} |
| インフィード AfiO広告 | com.mopub.mobileads.AMoAdMoPubAdapterInfeedAfio | {"sid": "sidの値を入力してください",　"file": "viewのファイル名を入力してください"} |
| インタースティシャル AfiO広告 | com.mopub.mobileads.AMoAdMoPubAdapterInterstitialAfio | {"sid": "sidの値を入力してください"} |

## Segmentの設定

Segments > Global Segment一覧で、作成したad unit一覧に対し、AMoAdのネットワークのEnabledがONになっているか確認してください。