# ミント鯖 運営対応ガイド

ミント鯖の運営メンバー向けに、規約違反への対応、注意・警告、運営内共有、BANの承認手順、緊急時対応、異議申し立ての流れをまとめた静的Webページです。

## ファイル構成

```text
MintServer-OperatorGuide/
├── index.html   # ガイド本体（GitHub Pagesのトップページ）
├── README.md    # この説明書
└── .nojekyll    # GitHub PagesでJekyll処理を行わないためのファイル
```

## 公開前に必ず確認

このガイドは運営内部向けの情報を含みます。運営内の対応手順、担当者名、Discordの内部チャンネルへのリンクなどが掲載されています。

- 公開リポジトリにすると、ソースファイルを誰でも閲覧できます。
- GitHub PagesのWebサイトもインターネット上に公開されます。リポジトリを非公開にしても、Pagesのサイト自体は公開される場合があります。
- GitHub FreeでGitHub Pagesを利用する場合、リポジトリは公開設定である必要があります。

**運営メンバーだけに見せる目的なら、このまま公開せず、内容を確認してから公開範囲を決めてください。** 内部情報を公開したくない場合は、公開前に該当箇所やリンクを削除するか、アクセス制限に対応した別の共有方法を利用してください。

## GitHub Pagesで公開する手順

1. GitHubで新しいリポジトリを作成します。
2. このフォルダー内の `index.html`、`README.md`、`.nojekyll` をリポジトリの最上位（root）にアップロードします。
3. リポジトリの **Settings** を開き、左側の **Pages** を選びます。
4. **Build and deployment** の **Source** で **Deploy from a branch** を選びます。
5. Branchを `main`、Folderを `/(root)` にして **Save** を押します。
6. Pagesの設定画面に表示されるURLから公開状態を確認します。

GitHub公式ガイド：
- https://docs.github.com/pages/getting-started-with-github-pages/creating-a-github-pages-site
- https://docs.github.com/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site

## 更新方法

ガイドを更新するときは `index.html` を差し替えて、GitHubへコミット・プッシュしてください。ブランチ公開を設定している場合、選択したブランチとフォルダーへの変更がPagesへ反映されます。

## 動作・技術情報

- HTML / CSS / JavaScriptのみで構成しています。
- 外部ライブラリ、ビルドツール、サーバー処理は使用していません。
- PC・スマートフォン表示に対応しています。
- ページ内検索、共有用テンプレートのコピー、印刷に対応しています。

## ライセンス

このリポジトリにはライセンスファイルを含めていません。再利用・改変・再配布の条件は、公開者が別途決定してください。
