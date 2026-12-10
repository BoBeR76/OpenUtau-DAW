# 📖 OpenUtau DAW ガイド

[← ホーム](README.ja.md)

🌍 [Русский](GUIDE.md) · [English](GUIDE-en.md) · [Українська](GUIDE-uk.md) · **日本語** · [Español](GUIDE-es.md) · [Deutsch](GUIDE-de.md) · [Français](GUIDE-fr.md) · [Italiano](GUIDE-it.md) · [Português](GUIDE-pt.md) · [Polski](GUIDE-pl.md) · [Čeština](GUIDE-cs.md) · [Türkçe](GUIDE-tr.md) · [简体中文](GUIDE-zh.md) · [한국어](GUIDE-ko.md)

> [!NOTE]
> このガイドは機械翻訳で作成しました。作者は日本語を話せません。不自然な箇所があれば [Issues](https://github.com/BoBeR76/OpenUtau-DAW/issues) で修正をお知らせください。

OpenUtau DAW は、歌声合成エディター OpenUtau を Cubase のプラグインウィンドウの中に組み込みます。ここではプラグインが追加する機能を説明します。OpenUtau 自体の使い方は通常どおりです。

## インストール

1. [Releases](https://github.com/BoBeR76/OpenUtau-DAW/releases/latest) から `OpenUtauDAW-Setup-2.8.1.exe` をダウンロードします。
2. **Cubase を終了します。** 起動中の場合、インストーラーが終了して「再試行」を押すよう求めます。
3. 最初のページで言語を選びます。OpenUtau とプラグインバーの言語にもなります。
4. 使用許諾契約のチェックボックスをオンにします。オンにしないと「次へ」は押せません。

インストールされるもの: プラグイン **OpenUtau DAW**（VST3 と CLAP）、テンポブリッジ **OpenUtau DAW Bridge**（ARA2）、`C:\OpenUtau-DAW` の DAW 用 OpenUtau。

| | |
|---|---|
| ![言語の選択](media/en/installer-welcome.png) | ![使用許諾](media/en/installer-license.png) |

> **アップデート。** 新しいバージョンは古いバージョンに上書きでインストールされます。OpenUtau の設定、音源、プロジェクトはそのまま残ります。

## はじめに

1. Cubase で **OpenUtau DAW** プラグインを挿した **Instrument トラック** を追加します。
2. **OpenUtau がプラグインウィンドウの中に開き**、このプラグイン用の空のトラックが自動で作られます。
3. 歌手を選べば、すぐに書き始められます。

![OpenUtau DAW トラックの追加](media/en/01.gif)

> プラグインが一覧にない場合: *Studio → VST Plug-in Manager → 再スキャン*。

## プラグインバー

プラグインウィンドウで OpenUtau の上にあるバー:

![プラグインバー](media/en/panel.png)

| 表示 | 意味 |
|---|---|
| 🟢 **接続済み** | 準備完了。音がノートと一致しています |
| 🟡 **レンダリング 45%** | OpenUtau が音を準備中 |
| 🔴 **⚠ …** | 問題があり、内容が表示されます。例:「トラック 1 に歌手がいません — OpenUtau で選んでください」 |
| **110.00 BPM** | OpenUtau が受け取っている Cubase のテンポ |
| **MIDI 同期** | 再生中に Cubase のノートを取り込みます（下記参照） |
| **⚙** | プラグインの設定 |

![歌手なし — 赤いメッセージ、歌手を選択 — 緑の丸](media/en/02.gif)

## Cubase と OpenUtau の間でノートをやり取りする

### ドラッグ＆ドロップ

- **Cubase → OpenUtau:** Cubase のプロジェクトウィンドウから MIDI パートを OpenUtau のウィンドウへ、目的のトラックと小節にドラッグします。
- **OpenUtau → Cubase:** OpenUtau のパートをつかみ、**プラグインウィンドウの外へ**ドラッグして、Cubase のトラックの**空いている場所**で離します。

![MIDI を Cubase から OpenUtau へ、そして戻す](media/en/04.gif)

> Cubase がパートを新しいトラックに置いてしまう場合: *Edit → Preferences → MIDI → MIDI File* →「**Import Dropped File as Single Part**」をオンにします。

### 再生中の同期

1. 「OpenUtau DAW」トラックの MIDI パートにノートを書きます。
2. プラグインバーの「**MIDI 同期**」をオンにして、その部分を再生します。
3. ノートが OpenUtau に現れます。**入力済みの歌詞はそのまま残る**ので、歌詞を失わずに Cubase でメロディーを直せます。
4. 終わったら「MIDI 同期」をオフにします。

### 鍵盤が光る

押しているノートが、Cubase のエディターと同じように OpenUtau のピアノロールに表示されます:

- **MIDI キーボード**を弾くか、Cubase のエディターの鍵盤をクリックすると、その鍵盤が **OpenUtau で光ります**。
- OpenUtau のピアノロールの鍵盤をクリックすると、ノートがプラグインの出力から **Cubase 経由で**鳴ります。

![押している鍵盤が OpenUtau に表示される](media/keys.gif)

## トランスポートとテンポ

![OpenUtau のトランスポート](media/en/transport.png)

- OpenUtau の**再生・停止・先頭へ戻る**（および `Space`、`Home`）で Cubase を操作できます。ボーカルだけでなく曲全体が鳴ります。
- OpenUtau は **テンポと拍子** を Cubase から受け取ります。BPM を変えれば OpenUtau も追従します。

## テンポブリッジ OpenUtau DAW Bridge

**曲の途中でテンポが変わる**場合はブリッジを追加します。これで OpenUtau がテンポと小節の全体マップを把握します。プロジェクトごとに 1 回:

1. オーディオトラックを作り、曲の長さいっぱいに任意のオーディオイベントを置いてミュートします。
2. そのイベントを選択 → *Audio → Extensions →*「**OpenUtau DAW Bridge**」。

VOCALOID と同じ仕組みです。

![OpenUtau DAW Bridge](media/en/10.gif)

## 複数の声

**Cubase の「OpenUtau DAW」トラックはそれぞれ別の声**で、すべて 1 つの OpenUtau ウィンドウにまとまります。

- Cubase で「OpenUtau DAW」トラックを追加 → OpenUtau に空のトラックが追加されます。
- OpenUtau の **「+」** → **Cubase にも**トラックが追加されます（プラグインの ⚙ メニューでオンにした場合。既定ではオフ）。

![OpenUtau の「+」で Cubase にトラックができる](media/en/11.gif)

- Cubase のトラックの**名前と色**が OpenUtau に反映されます。

![Cubase のトラックの色が OpenUtau に反映される](media/en/13.gif)

### ⚙「+」と Cubase のトラック

> [!TIP]
> **既定では、OpenUtau の「+」は OpenUtau の中だけに声を追加します。** その声は同じプラグインの別出力 **「Track N」** で鳴ります（**F11** で有効にします）。プロジェクトのトラックを増やしたくないときや、出力ごとにミックスするときに便利です。
>
> **「+」で Cubase にもトラックを作るには、** プラグインバー右端の **⚙** をクリックし、**OpenUtau の「+」ボタンで Cubase にもトラックを追加** にチェックを入れます。

![プラグインの ⚙ メニュー](media/en/gear-menu.png)

## 保存とバックアップ

- **ボーカルは Cubase のプロジェクトと一緒に自動で保存されます。**
- **直近 10 個のバージョン**が保管されます。復元: *ファイル →*「**バックアップから復元**」。

## ちょっとうれしいこと

- 🔁 **自動再起動。** OpenUtau が落ちても、プラグインが再起動します。ボーカルは失われません。
- 🔔 **新しいバージョン。** 更新が出ると、プラグインバーに「⬆ 更新」ボタンが表示され、ダウンロードページを開けます。⚙ でオフにできます。
- 🪟 **プラグインの上に開くウィンドウ。** OpenUtau の設定、歌手、メッセージはプラグインウィンドウの上に開くので、Cubase に隠されません。
- 🎚 **個別出力。** OpenUtau のトラックごとに 1 つ、ステレオ出力「Track 1…8」が 8 つ（F11 で有効化）。
- ⏳ **書き出しはレンダリングを待ちます。** OpenUtau がまだ音を準備中なら、Audio Mixdown は待機します。
- ⚡ **余計なウィンドウなし。** Cubase 内では OpenUtau はスタートページを出さず、すぐにプロジェクトのボーカルを開きます。
- 🌍 **14 言語**に対応し、プラグインバーも OpenUtau と同じ言語になります。

## トラックエフェクト

![トラックエフェクト：8 つのエフェクトのペダルボード](pedalboard.png)

- エフェクトはボード上のペダルです: LOW CUT（低いノイズを除去）、EQ、COMPRESSOR、SATURATOR（暖かさ）、DE-ESSER（きつい「s」「sh」）、DOUBLER（2 テイク、声が広がる）、DELAY（曲のテンポのエコー）、REVERB。
- ペダルはフットスイッチでオンにします — LED が点きます。上の POWER でボード全体をオン/オフします。
- IN / OUT — エフェクトの前と後のレベル。赤はクリップ。GAIN RED. と GR — コンプレッサーとディエッサーが今どれだけ声を下げているか。
- 下のライブラリ: 用意された設定「Soft vocal」「Bright pop」「Rap」「Backing vocals」と自分の設定（「保存...」）。
- 音は常にこの順に流れます: Low Cut → EQ → Compressor → Saturator → De-esser → Doubler → Delay → Reverb。ボードのケーブルは見た目だけです。
- Cubase 内の OpenUtau は専用のグレーのテーマ「Cubase」を使います。変更: ツール → 設定。

## まだできないこと

- **Cubase 内蔵のエディターでノートを書くこと**（VOCALOID のように）と、リアルタイムの双方向ノート同期。これは ARA 3 待ちです。Celemony が公開したら対応します。
- Cubase のマーカーはプラグインから取得できないため、OpenUtau には表示されません。

## よくある質問

**インストーラーに Cubase が起動中と表示される。** Cubase を完全に終了し（ウィンドウを閉じてもプロセスが数秒残ります）、「再試行」を押してください。

**音が出ない。** プラグインバーの丸印を確認してください。🔴 — 横に原因が表示されています。🟡 — レンダリングの完了を待ってください。

**プラグインが一覧にない。** *Studio → VST Plug-in Manager → 再スキャン*。

**「OpenUtau は別のプラグインウィンドウで開いています」と表示される。** メッセージをクリックすると、OpenUtau がこのウィンドウに移ります。
