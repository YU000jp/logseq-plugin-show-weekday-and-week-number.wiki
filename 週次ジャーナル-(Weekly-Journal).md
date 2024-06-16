- 1週間ごとの振り返りをしやすくするためのしくみを提供します。
- 新機能が追加されました。また、ナビゲーションが追加され、前の週や次の週にアクセスしやすくなりました。

サンプル:

![image](https://github.com/YU000jp/logseq-plugin-show-weekday-and-week-number/assets/111847207/f351430c-be5e-4975-99c9-c6f5ba125a8b)

### 「週次ジャーナル」にアクセスする方法

- 週番号のリンクをクリックして開いて、ページを生成します。

![image](https://github.com/YU000jp/logseq-plugin-show-weekday-and-week-number/assets/111847207/9d9fa7ce-30f0-4139-b857-30ad59edcef8)

### 「週次ジャーナル」ページタイトルの形式オプション
1. yyyy-Www -> 2024-W01
1. *四半期ごとの分類を有効にする場合* yyyy/qqq/Www -> 2024/Q1/W01 **
1. yyyy/Www -> 2024/W01 **
> **階層をもつページタイトルとして有効

### 「週次ジャーナル」ページにユーザーテンプレートを適用する方法

- Logseqで通常の手順で、どこかのページの配下にテンプレートブロックを作成します。
  > 箇条書き「・」を右クリックしてコンテキストメニューから「テンプレート作成」を選択
- プラグイン設定でテンプレート名を設定します。
- `[[2023-W25]]`のように週番号のページにコンテンツがない場合、テンプレートが挿入されます。プラグイン設定でテンプレート名を設定します。

![image](https://github.com/YU000jp/logseq-plugin-show-weekday-and-week-number/assets/111847207/71b3d421-c09c-41a9-aafc-0277dcdcebf8)

- テンプレートに[高度なクエリ](https://hub.logseq.com/features/av5LyiLi5xS7EFQXy4h4K8/getting-started-with-advanced-queries/8xwSRJNVKFJhGSvJUxs5B2)を挿入することで柔軟性が増します。
> 注: 週番号、日付、曜日などの計算は困難です。良い提案があれば、Discussionsで受け付けています。「ヘッドライン」のように、ページを生成する際にクエリを組み込むことが可能です。
- テンプレートにレンダリングを含めるには
     - [Full house Templates plugin](https://github.com/stdword/logseq13-full-house-plugin) ([ISO週番号を取得するためにday.js関数を呼び出す方法? #31](https://github.com/stdword/logseq13-full-house-plugin/discussions/31))

---

🆕 新機能:

### ヘッドライン

- 各ジャーナルに「ヘッドライン」プロパティの値を入力すると、テーブルに追加されます。`headline:: 今日は非常に暑い日でした。` のように。
- これはその日の要約をするための機能です。テキストだけでなく、参照、埋め込み、画像を配置することもできます。
> 注: テーブルが拡大されるので注意してください。また、テーブル内での編集はできません。

![image](https://github.com/YU000jp/logseq-plugin-show-weekday-and-week-number/assets/111847207/560aa50f-32cf-4860-91e8-f26691a6f8e0)

---

### 「この週」セクション

- その週の日付にアクセスするリンクですが、ネストすると参照として有効になります。また、ホバー時にツールチップが表示されることも覚えておいてください。
- プラグイン設定でこれを変更することができ、いくつかのパターンがあります。曜日または曜日リンクを表示するオプションや、日付リンクの代わりに埋め込みを配置するオプションがあります。
- セクションブロック自体をサイドバーで開くと、シンプルなミニ日誌が表示されます。

![image](https://github.com/YU000jp/logseq-plugin-show-weekday-and-week-number/assets/111847207/a8aaebb9-bfaf-4c0e-8978-1a0724c760df)

- 画面右下のページ埋め込みを展開すると、ページを移動せずに各ジャーナルを編集および表示できます。これは、サイドバーで開くオプションとは異なります。

![image](https://github.com/YU000jp/logseq-plugin-show-weekday-and-week-number/assets/111847207/c29acade-57f2-4e2a-9c52-8fc3ff79ecbb)
