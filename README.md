# MPC-UT

**曲が変わっても、演奏はそのまま。**　Windows x64 用の音楽・動画プレーヤー

ライブ盤の拍手が続く途中や、ノンストップミックスでビートが続いている途中。そこでファイルが切り替わるたびに一瞬止まると、演奏の流れも途切れてしまいます。MPC-UT は MPC-HC をベースに、**分割された MP3 をひと続きに聴くギャップレス再生**を中心に作りました。

[▶ 10秒ずつ聴き比べる](https://lu-ci-el.github.io/MPC-UT/#listen-ja)　·　[日本語の取扱説明書](GUIDE.ja.md)　·　[English](#english)　·　[Listen in English](https://lu-ci-el.github.io/MPC-UT/#listen-en)

![MPC-UT 0.0.5.1 のダークテーマ。左にジャケット表示エリア、右にプレイリスト、下に再生操作と DJ、EQ、SN](media/player-ja.png)

*実際の再生画面。右側のプレイリストは移動や切り離しができます。テーマ、起動ロゴ、操作ボタンの並びも変更できます。*

## つながっているアルバムを聴く

**DJ はオフのまま**、パソコンにあるアルバムのフォルダーを開き、曲順を確認して標準速度で再生します。対応する MP3 では次の曲を先読みし、曲名が変わっても同じ音声出力に続けて送ります。ギャップレス専用のスイッチはありません。

一続きの演奏を 2 ファイルに分け、両方のプレーヤーで同じ順に再生しました。**5 秒付近のドラムと鍵盤**に注目してください。

| 10 秒の試聴 | 今回の録音で聴ける違い |
| --- | --- |
| [▶ MPC-HC 2.8.5](https://lu-ci-el.github.io/MPC-UT/media/album-hc.mp3) | 曲の境目で演奏に短い間が入ります。 |
| [▶ MPC-UT 0.0.5.1 · ギャップレス](https://lu-ci-el.github.io/MPC-UT/media/album-ut.mp3) | 音が続いたまま次のファイルに移ります。 |

## 別々の曲を DJ でつなぐ

曲の最後がフェードアウトする場合は、もともと音源に入っている静かな部分も再生されます。別の曲をそこへ重ねたいときは **DJ** をオンにします。曲末と次の曲の冒頭を解析し、条件が合うと短くミックスします。準備ができた区間はシークバーに青緑色で表示されます。

| 同じ 2 曲を使った 10 秒の試聴 | 聴きどころ |
| --- | --- |
| [▶ MPC-UT · DJ オフ](https://lu-ci-el.github.io/MPC-UT/media/mix-ut.mp3) | 最初の曲が弱くなり、約 5 秒で次の曲に移ります。 |
| [▶ MPC-UT · DJ オン](https://lu-ci-el.github.io/MPC-UT/media/mix-dj.mp3) | 約 3.5 秒から次の曲が入り、約 1.5 秒間重なります。 |

DJ は実験機能です。重ねる長さは曲によって変わり、条件が合わない場合は通常再生で進みます。試聴は専用に作った音源を使った、この環境での実再生例です。[録音条件と測定結果](GUIDE.ja.md#試聴の条件)

## 音と画面を自分に合わせる

| 機能 | できること |
| --- | --- |
| **EQ** | 曲に合う音色を自動で選びます。手動の 3 バンド EQ や、VST3 を組み合わせたセットも使えます。 |
| **SN** | 音の小さい曲を、曲ごとに聴きやすい音量に調整します。曲の中の強弱は保ちます。 |
| **再生速度** | 対応する音声では、キーを維持したままテンポを変えられます。 |
| **映像と字幕** | 動画の拡大、音声や字幕の切り替え、副字幕の表示ができます。 |
| **カスタマイズ** | カバーアートやプレイリストを表示し、外観を保存して別の PC に持ち運べます。 |

**起動方法**　配布用 ZIP をすべて展開し、`MPC-UT` フォルダーの **MPC-UT.exe** を開きます。`Support` は本体の隣に置きます。付属の `Guide.html` には、オフラインで読める日英の説明書と試聴サンプルが入っています。

## English

**Gapless MP3 playback for live albums and continuous mixes.** MPC-UT is a portable music and video player for Windows x64, based on MPC-HC 2.8.5. When an album splits a performance across files, MPC-UT reads ahead and feeds compatible tracks to the same audio output. Leave **DJ off**, open the album folder in running order and play at normal speed.

[▶ Compare the four recordings](https://lu-ci-el.github.io/MPC-UT/#listen-en) · [English user guide](GUIDE.en.md)

![MPC-UT 0.0.5.1 in the light theme with the playlist docked on the right and the playback controls below](media/player-en.png)

*Actual playback window. Move or detach the playlist, customize the toolbar and save your own appearance.*

| Ten-second samples | What to listen for |
| --- | --- |
| [MPC-HC 2.8.5](https://lu-ci-el.github.io/MPC-UT/media/album-hc.mp3) · [MPC-UT gapless](https://lu-ci-el.github.io/MPC-UT/media/album-ut.mp3) | A single performance split across two MP3s. Listen to the drums and keys at five seconds. The brief pause in the MPC-HC recording is absent in this MPC-UT recording. |
| [DJ off](https://lu-ci-el.github.io/MPC-UT/media/mix-ut.mp3) · [DJ on](https://lu-ci-el.github.io/MPC-UT/media/mix-dj.mp3) | Two separate songs. With DJ on, the second comes in around 3.5 seconds and overlaps the fading first track for 1.5 seconds. |

DJ is experimental. Timing varies, and incompatible pairs continue with normal playback. **EQ** selects a sound profile, with manual three-band control and VST3 effects available. **SN** lifts quiet tracks while preserving the dynamics within each song. You can also change speed while retaining pitch, display cover art, switch subtitle tracks and customize the player.

**Start**　Extract the portable ZIP and open **MPC-UT.exe** inside the `MPC-UT` folder. Keep `Support` beside it. Open `Guide.html` for offline instructions and audio samples.

---

**MPC-UT 0.0.5.1 · Luciel**　[日本語](GUIDE.ja.md) · [English](GUIDE.en.md)

GitHub の自動生成アーカイブには説明書・画面例・試聴素材が入っています。プレーヤーのライセンスは配布用 ZIP 内の `Support/Runtime/COPYING.txt` を参照してください。

GitHub’s automatic repository archives contain the documentation, screenshots and samples. See `Support/Runtime/COPYING.txt` and the notices included with the individual components in the portable package.
