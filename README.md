# 就活プロフィールサイト

HTML・CSS のみで作成した日本語の静的サイトです。ブラウザーで `index.html` を開くと表示できます。

## 編集方法

- `index.html` の「氏名を入力」「大学名・学部・学科を入力」を実際の情報に変更してください。
- 紹介文、学習分野、興味、各制作物の説明は実際の経験に合わせて編集してください。AIスマートグラスは構想として記載しています。
- 制作物の図は説明用の SVG 概念図です。実物写真を載せる場合は画像をリポジトリ内の `images` フォルダーに置き、該当する `div.diagram` の中の SVG を `<img src="images/project.jpg" alt="写真の説明">` に置き換えてください。必要に応じて CSS に `.diagram img { width: 100%; height: auto; display: block; }` を追加してください。
- GitHub のリンクは `https://github.com/sswk382` に設定済みです。メールを公開する場合のみ、連絡先の HTML コメント内の例を編集してコメントを外してください。公開情報は誰でも閲覧できます。
- 配色と画面幅ごとのレイアウトは `style.css` で変更できます。

## GitHub Pages で公開

1. GitHub に公開リポジトリ `my-profile` を作成します。
2. このフォルダーの中身（`index.html`、`style.css`、`README.md`）を `main` ブランチのルートに置きます。
3. Settings → Pages → Build and deployment の Source を「Deploy from a branch」にし、Branch を `main` / `/(root)` にして Save を押します。
4. デプロイ完了後、`https://sswk382.github.io/my-profile/` を開いてください。

公開前に仮の文章を差し替え、制作物の説明が実際の取り組みと一致することを確認してください。

