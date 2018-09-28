## MoPub 管理画面

[MoPub管理画面リンク](https://app.mopub.com)

## STEP1 Appの登録

- Apps > New App より、 利用されるアプリの登録を行ってください。

## STEP2 ad unitの登録

- Apps > App一覧より、登録したAppを選択 > New ad unit より、 ad unitを作成してください。

- ad unit作成時に、各広告に対応したFormatを選択してください。

### ad unit Format対応一覧
| 広告種類        | 選択するFormat |
| ------------- |:-------------:|
| インライン広告      | Banner320x50 |
| インターステイシャル広告 | Fullscreen |
| インフィード AfiO広告 | Banner320x50 |
| インタースティシャル AfiO広告 | Fullscreen |

- ad unit作成後、表示されるAd unit IDを控えてください。  
（メディエーション実装時に、adUnitIdとして利用します。）  

### Segmentの設定

- Segments > Global Segment一覧で、作成したad unit一覧のEnabledがONになっているか確認してください。

- eCPMの指定によって、配信比率が変わります。数値が高いほど広告が出やすくなります

## STEP3 Networksの登録

- Networks > New networks > Custom SDK networkを選択し、ネットワークを追加してください。

- また、追加後にネットワークのEnabledがONになっているか確認してください。

### App & ad unit setup

- Networks > 作成したNetworkを選択　> Manage Network > App & ad unit setupにおいて、  
Custom Event Class ・ Custom Event Class Dataの登録を行ってください。

- Custom Event Class に Package名.CustomEventClass名を指定してください。
- Custom Event Class Dataにはjsonフォーマットでデータを登録してください。

| 広告種類        | Custom Event Class | Custom Event Class Data |
| ------------- |:-------------:| ------------- |
| インライン広告      | Package名.AMoAdMoPubAdapterBanner | {"sid": "AMoAd広告枠sidを入力してください"} |
| インターステイシャル広告 | Package名.AMoAdMoPubAdapterInterstitial | {"sid": "AMoAd広告枠sidを入力してください"} |
| インフィード AfiO広告 | Package名.AMoAdMoPubAdapterInfeedAfio | {"sid": "AMoAd広告枠sidを入力してください"} |
| インタースティシャル AfiO広告 | Package名.AMoAdMoPubAdapterInterstitialAfio | {"sid": "AMoAd広告枠sidを入力してください"} |

- その他、詳しくは [MoPub Android SDK](https://developers.mopub.com/docs/android/) を参考にしてください。
