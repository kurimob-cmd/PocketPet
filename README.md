# ポケットペット PocketPet

ブラウザだけで遊べる育成ペット。卵を温めて孵化させ、ごはん・おやつ・あそび・おふろ・ねんねで育てよう。
QRコードで他の人のペットと通信して、交流したり交配したりできる。

▶ 遊ぶ: https://kurimob-cmd.github.io/PocketPet/

## 特徴

- 登録不要・無料。データは端末の中だけ（localStorage）
- もちもちぬいぐるみ質感のキャラクター画像（とり／くま／ねこ／うさぎ × ベビー／こども／おとな＋卵の13枚を単一HTMLに埋め込み）。系統色（もち／ゆめ／ほし／あめ）・模様・アクセサリーは遺伝子で決まります。種族は16種類、出会った種族が図鑑に登録されます
- 成長段階: たまご → ベビー → こども → おとな（実時間で成長）
- お世話: ごはん、おやつ、あそぶ（ほしキャッチ）、おふろ、ねんね、くすり
- ごはん・おやつは、けいさんマスター／かんじマスターで集めた星で買えます。高得点で高ランクの食事が解禁され、進化の条件は秘密です。よいごはんを食べさせて見守ってください
- 最大3匹まで同時に育てられる
- 日英切替

## つうしん（QRコード）

「つうしん」ボタンで自分のペットのQRコードを表示できる。
相手のQRコードをカメラで読み取るか、コードを貼り付けると相手のペットが来て、

- **交流**: 一緒に遊んでごきげんアップ。であいの記録に残る
- **交配**: おとな同士なら卵ができる。子の遺伝子は両親から受け継ぎ、たまに突然変異も

コードはXなどで共有することもできる（コードを読み込むと相手に会える）。

## 技術

単一の `index.html` のみ。QRコード生成には
[qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator)（MIT License, © Kazuhiko Arase）を同梱。
QR読み取りはブラウザの BarcodeDetector API（対応ブラウザのみ、非対応時はコード貼り付け）。

[English README](README.en.md)

## 作者の他のアプリ

- [けいさんマスター](https://kurimob-cmd.github.io/CalcMaster/) — 計算ゲーム（星がペットのごはんになります）
- [かんじマスター](https://kurimob-cmd.github.io/KanjiMaster/) — 忘却曲線で復習する漢字ゲーム（星がペットのごはんになります）
- [こえへんマスター](https://kurimob-cmd.github.io/VoiceChanger/) — 3秒録音して声を変える。声リンクで共有できます
- [料理の工程タイマー](https://kurimob-cmd.github.io/Timer/) — 工程ごとの火加減メモとタイマー

note： https://note.com/lucid_heron654 ／ Zenn： https://zenn.dev/kuri_cmd ／ X： https://x.com/NipponTimePrtcl
