# Automatic Mother

An interactive 3D demo of a smart bedroom that wakes you up. A sleep sensor, an adjustable bed, an air conditioner and a breakfast robot work together over six steps, from deep sleep to breakfast.

This is a design concept made for a school poster session. It is not a real product.

**Open the demo:** https://atsuya0624tano-design.github.io/automatic-mother/

## How to use

- Space: play or pause. Left and right arrow keys: previous or next step.
- D: details. H: how it works. R: reset the camera.
- Drag to look around. Scroll or pinch to zoom.
- Explore the room: W A S D to walk, Shift to run, Esc to go back.
- On a touch screen: use the stick at the bottom to walk, drag to look around, and tap a machine's card to talk to it.

## Notes

- The whole site is one file, `index.html`. Every object, texture and sound is made in code, so the page works without a network connection and does not load anything from other servers.
- You need a browser with WebGL 2. The demo is made for a laptop or desktop screen, and it also works with touch on a phone.
- The microphone button in the chat uses the speech recognition built into your browser. Depending on the browser, your voice may be handled by the browser maker's servers, and it may need a network connection. The speaker button reads the built-in answers aloud with your browser's own voice (some browsers use an online voice). The site itself sends and saves nothing.
- Built with [three.js](https://threejs.org/) (MIT license) and [Lucide](https://lucide.dev/) icons (ISC license). See `THIRD_PARTY_NOTICES.txt`.

---

# Automatic Mother（日本語）

朝を迎えるまでの6つのステップを、3Dの部屋で見られるデモです。睡眠センサー、角度が変わるベッド、エアコン、朝ごはんロボットの4つが力を合わせます。

学校の英語の授業のポスター発表のために作った、デザインの案です。実際の製品ではありません。

**デモを開く:** https://atsuya0624tano-design.github.io/automatic-mother/

## 操作

- Space: 再生・一時停止。左右の矢印キー: 前後のステップへ。
- D: 詳細。H: しくみ。R: カメラを戻す。
- ドラッグで見回す。スクロールかピンチでズーム。
- 部屋を歩く: W A S D で歩く、Shift で走る、Esc で戻る。
- スマホなどのタッチの画面では、下のスティックで歩き、ドラッグで見回し、機械のカードをタップすると話しかけられます。

## メモ

- サイトは `index.html` の1枚だけです。3Dの物も、質感も、音も、すべてコードでつくっているので、ネットにつながらなくても動きます。ほかのサーバーからは何も読み込みません。
- WebGL 2 が使えるブラウザが要ります。ノートPCやデスクトップの画面向けに作っていますが、スマホでもタッチで動かせます。
- チャットのマイクのボタンは、ブラウザに入っている音声認識を使います。ブラウザによっては、声がそのブラウザの会社のサーバーで処理されて、ネットへの接続が要ることもあります。スピーカーのボタンは、用意してある答えを、ブラウザの音声で読み上げます（ブラウザによっては、ネット上の音声を使います）。サイト自身は、何も送らず、何も保存しません。
- [three.js](https://threejs.org/)（MIT ライセンス）と、[Lucide](https://lucide.dev/) のアイコン（ISC ライセンス）で作っています。`THIRD_PARTY_NOTICES.txt` を見てください。
