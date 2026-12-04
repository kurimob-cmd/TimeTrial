# タイムトライアル（TimeTrial）

[English README](README.en.md)

ドリルにかかった時間を測って、記録して、褒めるためのアプリです。問題そのものは市販のドリルやプリントを使い、このアプリは「タイムアタックの記録と称賛」だけを担当します。ブラウザだけで動き、サーバは使いません。記録はブラウザ内（localStorage）に保存されます。画面右上のボタンで日本語／英語を切り替えられます（表示だけの切り替えで、保存データは変わりません）。

**アプリはこちら: https://kurimob-cmd.github.io/TimeTrial/** （ソース: [index.html](index.html)）

## 使い方

1. プレイヤーを選ぶ（最大6人まで追加でき、記録はプレイヤーごとに分かれます。兄弟で別々に記録できます）
2. ドリルを選ぶ（プリセット：百マス たし算／ひき算／かけ算。ドリル名は自由に追加できます＝市販ドリルの名前をそのまま付けられます）
3. スタートを押してドリル開始、終わったらストップ。タイムは自動で記録されます
4. ベスト更新で紙吹雪とファンファーレ、「前回より○秒はやい！」の表示、毎回スタンプが1つ貯まります
5. 「📊 きろく」では、ドリルごとにベスト／前回／平均／回数と、タイムの推移グラフ、履歴が見られます（履歴は1件ずつ消せます）

## 仕組み

- 単一の `index.html` のみ。プレイヤー・ドリル・記録は localStorage に保存
- 効果音は WebAudio で生成（音声ファイルなし）

関連アプリ: [CalcMaster](https://github.com/kurimob-cmd/CalcMaster)（計算練習） / [KanjiMaster](https://github.com/kurimob-cmd/KanjiMaster)（漢字の読み練習） / [DontPushTheButton](https://github.com/kurimob-cmd/DontPushTheButton)（絶対に押すなボタン）
