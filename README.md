# mainichi-ai-lab-posts（毎日AI実験室 投稿パッケージ置き場）

SNS「毎日AI実験室」（Instagram `@mainichi_ai.lab`・TikTok `@mainichi_ai_lab`・YouTube）の、**投稿する素材だけ**を置く場所です。

- 作る人: SPEC情報局（Claude）。制作・品質確認・最終承認を済ませてから置きます。
- 投稿する人: ChatGPT（Metricool のブラウザ画面で予約）。手順は [`CHATGPT_INSTRUCTIONS.md`](CHATGPT_INSTRUCTIONS.md)。
- ここには、SNSで公開するもの（画像・動画・本文）だけを置きます。社内の書類・お金・鍵・パスワードは置きません。

## フォルダ
```
packages/
  YYYY-MM-DD/          その日の投稿パッケージ（日本時間）
    posts.json         投稿の一覧（時刻・媒体・本文・ファイル・YouTubeの設定）
    *.jpg / *.mp4      投稿する画像・動画
  example/             書き方の見本（投稿しない）
```

## posts.json の決まり
- `status` が `"ready"` のパッケージだけ投稿します。`"draft"`・`"hold"` は投稿しません。
- `date` はそのフォルダ名と同じ日付です。違っていたら投稿しません。
- 1つの `post` が、1つの時刻・1つの媒体の投稿です（同じ作品でも媒体ごとに別の行）。
- `media` のファイルは、同じフォルダにあります。並び順がそのまま投稿の順（カルーセルの1枚目〜）です。
- 本文（`caption`・`title`・`description`）は **一字一句そのまま** 使います。
