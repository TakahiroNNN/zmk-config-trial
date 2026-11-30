[torabo-tsuki LP](https://github.com/sekigon-gonnoc/torabo-tsuki-lp)用のZMKファームウェア

左手に4方向スイッチ、右手にトラックボールを配置する構成用です。GitHub Actionsでは下記の左右2つのUF2を生成します。

* _centralがついているuf2を右手のトラックボール側に、_peripheralを左手の4方向スイッチ側に書き込んでください
* USBでキーボードとして認識されるのはcentral側です。peripheral側だけをUSB接続しても入力デバイスとしては動きません
* キーマップはkeymap-editorおよびzmk-studioで編集できます

## 左に4方向スイッチ、右にトラックボールを使う場合

この構成では、次の **2つをセットで** 書き込んでください。右側も4方向スイッチの5入力を含むレイアウトでビルドする必要があります。

| 書き込み先 | ファイル |
| --- | --- |
| 左手（4方向スイッチ、peripheral） | `torabo_tsuki_lp_left_4_direction_peripheral.uf2` |
| 右手（トラックボール、central） | `torabo_tsuki_lp_right_trackball_4_direction_central.uf2` |

上下左右はそれぞれ同じ方向へのスクロール、中央押し込みはマウス右クリックです。全4レイヤーで同じ動作をします。倒している間はZMK標準の3倍の速度設定でスクロールが継続します。

ZMK Studioでは、動作の選択欄に **Scroll Up / Scroll Down / Scroll Left / Scroll Right / Right Click** が個別に表示されます。この5項目は追加の数値入力なしで選択できます。ZMK v0.3の標準 `Mouse Scroll` にはStudio用の方向パラメーター情報がないため、この構成では方向を固定した動作として登録しています。標準のマウスボタン動作を直接使う場合、右クリックのボタン値は **MB2** です。

4方向スイッチの5入力はM Layoutの52キーに続く位置52〜56にあります。右トラックボールを動かすと、操作中のレイヤーのままカーソルが移動します。レイヤー3の機能を使う場合は、Studioでレイヤー3への切り替えキーを割り当ててください。

### ビルドと書き込み

1. GitHub Actionsの `Build ZMK firmware` が成功した実行から、`firmware` アーティファクトをダウンロードして展開します。
2. 左右をそれぞれブートローダーモードにして、上の表にあるuf2を書き込みます。
3. 右手側をUSB接続し、既存キーと4方向スクロール・右クリックを確認します。
4. 物理レイアウトは **M Layout** を使ってください。ファームウェアの初期割り当てに戻したい場合は、ZMK Studioで接続中キーボード名（`torabo-tsuki` の横の下向き矢印）を開き、**Restore Stock Settings** を選びます。確認画面でも同名のボタンを押すと、Studioで保存した割り当てが消え、ファームウェアに埋め込んだ配列へ戻ります。

Studioで動作を選んでも別のキーをクリックしたときに元へ戻る場合は、動作に必要なパラメーターが未選択の可能性があります。4方向スイッチには上記5項目を使ってください。キー配置図の追加5入力が上・下・左・右・押し込みの順に割り当てられていることを確認し、変更後は **Save** を押します。入力が一方向しか反応しない場合は、Studio上の編集可否とは別に実機の入力確認が必要です。

通常の更新では、ZMK Studioで保存したキーマップを引き継いで使えます。[ZMK公式ドキュメント](https://v0-3-branch.zmk.dev/docs/features/studio)

4方向スイッチは左側のFPC端子に接続します。同じ左側の端子へトラックボールやトラックパッドを同時接続する構成には対応しません。GPIOは提供元の定義に合わせ、上=P0.19、下=P0.18、左=P0.19とP0.18の同時入力、右=P0.16、押し込み=P0.20です。方向は[モジュールの説明](https://github.com/sekigon-gonnoc/4-direction-switch-module#ピン配置)にある取り付け向きが基準です。

### 取り込んだ提供元の更新

2026-11-08時点の[提供元の最新ソース](https://github.com/sekigon-gonnoc/zmk-keyboard-torabo-tsuki-lp/tree/c3dfa3c963456b550845b29cf01f549531a0c05e)から、共通レイアウト定義と4方向スイッチ用スニペットを取り込んでいます。提供元の標準L Layoutではなく、このリポジトリのM Layoutを既定のまま維持しています。

ZMKは提供元に合わせて `v0.3` を使います。[最新リリース](https://github.com/sekigon-gonnoc/zmk-keyboard-torabo-tsuki-lp/releases/tag/latest)に記載された2026-08-15の省電力更新は、既存のBMP Boost `v0.2` に含まれています。そのコミット `7dc3f9e4d344db0d1916170ac1a87a937dd717d9` を明示して固定しました。追加ドライバも `2329edb80a589fdf4245b4edace0e9c1d3424b83` に固定しています。
