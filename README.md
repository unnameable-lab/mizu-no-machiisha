# 水の町医者

内水氾濫の総合情報サイト「水の町医者」のトップページです（最終形はいさぼうネットのような情報ポータル）。

- 窓口・現場：株式会社テイデイイー（山形県酒田市）
- 卓上の診断：Unnameable Lab

## 入っているファイル

- `index.html`：ページ本体（絵はすべてこの中に入っている）
- `fly_talk.mp4`：ハエの動画。これがないと動画が再生できない
- `ogp.jpg`：SNSなどでリンクを貼ったときに出る絵
- `kawanishi/index.html`：下層ページ「川西町 水と雪の年表」（暫定版）。トップページからはまだリンクしていない。URLは `https://unnameable-lab.github.io/mizu-no-machiisha/kawanishi/`

3つとも同じ場所（リポジトリの直下）に置きます。防災ゲームと Samidare は、公開中の別ページを呼び出しているので追加のファイルはありません。

## 公開のしかた（GitHub Pages）

1. 組織 `unnameable-lab` に公開（Public）リポジトリ `mizu-no-machiisha` を作り、3つのファイルと `README.md` を直下に置く
2. Settings → Pages → Branch を `main` / `(root)` にして保存
3. 数分後に `https://unnameable-lab.github.io/mizu-no-machiisha/` で表示される

## 公開前に直すところ

- 相談窓口（`index.html` の `TODO` のコメント箇所）：電話番号・メールアドレスが仮のまま
- リポジトリ名を変える場合は、`index.html` の先頭にある `og:image`・`og:url`・`canonical` の3か所のURLも書きかえる
- センサーのメーカー名・価格を載せてよいか（先方に確認）
- 観測所の数字、カルテの事例の出し方（地名は伏せている。県との共同実証の件は公開してよいか確認）
- ハエの「28／100匹」は数え直していない。説明の言い回しも確認
- 料金は「年30万円から（税別）」のみ記載。竹・松の金額は載せていない

フォントは Google Fonts（しっぽり明朝 B1、Zen Kaku Gothic New）を読み込んでいます。
