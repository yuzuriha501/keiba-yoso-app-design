# 競馬予想アプリ 設計書

Muse のスペース（Web アプリ）と定期実行エージェントを組み合わせて、JRA 中央競馬の予想・答え合わせ・回収率検証を行うアプリの設計書です。

競馬予想の強化学習を行ったAIの提供というわけではないので、その点はあらかじめご了承ください。

情報収集は [8. データ取得元](https://github.com/yuzuriha501/keiba-yoso-app-design/blob/main/DESIGN.md#8-%E3%83%87%E3%83%BC%E3%82%BF%E5%8F%96%E5%BE%97%E5%85%83) で設定していますが、任意に変更して利用してください。<br>
データの取得の際は個人利用の範疇に収まる利用の域を超えないように留意し、引用元の利用規約の確認は必ず行うこと。

第三者の Muse が [DESIGN.md](DESIGN.md) のみを参照して、同等のアプリを導入・実装できることを目的としています。<br>
導入している UI系ライブラリ、OS環境、電話/タブレット端末の差により完成品も一意とならない場合があります。

設計書は次の2点です。

- [DESIGN.md](DESIGN.md): 競馬予想アプリ本体の設計書
- [SIMULATOR_DESIGN.md](SIMULATOR_DESIGN.md): 導入済みの競馬予想アプリへレース展開シミュレーター（展開予想画面）を追加するための別冊設計書

本体側の基本仕様は DESIGN.md、シミュレーター追加分は SIMULATOR_DESIGN.md を正とします。

- 実際に馬券を購入する機能は含みません。予算は仮定の購入額として扱います。
- 予想は「枠順確定版」「再予想」「当日最終版」を版管理し、結果と照合して的中率・回収率を検証します。
- Muse が取得した情報によっては、予想印の内容が導入者ごとにすべて異なる可能性があります。
- 定期実行により、予定組み込みから結果取得までを自動化します。
- レース展開シミュレーターは実装されているロジックによっては予想印に依存しますが、その試算結果が予想アプリ本体側の予想へは反映されない仕様です。<br>
  (予想印による重み付けでシミュレートした内容で再度、予想結果を変更すると情報が循環して参照されてしまうため)

　

# スクリーンショット

## 予想アプリ本体

<img width="320" alt="Screenshot_20261220-164004" src="https://github.com/user-attachments/assets/ec7cb439-7677-4f05-a956-9f37ca1b8464" />
　
<img width="320" alt="Screenshot_20261220-170508" src="https://github.com/user-attachments/assets/d6132645-7c4a-4e77-ad58-170a548945e5" />
　
<img width="320" alt="Screenshot_20261220-170546" src="https://github.com/user-attachments/assets/dbda8ac7-3d4f-40ac-a6b1-fe29d1512195" />
　
<img width="320" alt="Screenshot_20261220-170629" src="https://github.com/user-attachments/assets/7cb97cd2-4aeb-40ca-99a1-088d481b4a38" />
　
<img width="320" alt="Screenshot_20261220-170649" src="https://github.com/user-attachments/assets/fbd3bfa8-cd11-4fa0-84bb-9f56df5e3cd1" />

　

## レース展開予想シミュレーター追加版

<img width="320" alt="Screenshot_20261231-214655" src="https://github.com/user-attachments/assets/2be57ae8-e246-4952-9117-a7963dabf63b" />
　
<img width="320" alt="Screenshot_20261231-214858" src="https://github.com/user-attachments/assets/fc1e3be5-ee70-4e43-af26-fb0901fcc886" />
　
<img width="320" alt="Screenshot_20261231-214819" src="https://github.com/user-attachments/assets/d0bad693-d55d-45b2-aba9-cf8e691c8320" />
　
<img width="320" alt="Screenshot_20261231-214834" src="https://github.com/user-attachments/assets/49f75dc7-45b7-4391-a984-ba49710842c7" />
　
　

## ライセンス

より扱いやすい MIT No Attribution（MIT-0）を選択しています。

詳細は [LICENSE](LICENSE) および DESIGN.md の「ライセンスと免責」を参照してください。
