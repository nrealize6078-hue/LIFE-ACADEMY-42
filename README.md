# LIFE Academy 42 統合版

この配布版は、電子書籍本体をルートの `index.html` 一つに統合しています。

## 統合済みの内容

- 全42章の本文
- 6部・42章の固定目次
- 表紙画像
- デザインCSS
- 目次開閉、文字サイズ変更、配色切替、読書進捗表示
- スマートフォン、タブレット、PC向けレスポンシブ表示

`index.html`は外部ファイルを参照しないため、ファイル単体でも閲覧できます。

## GitHub Pagesで公開する方法

1. このフォルダーの中身をGitHubリポジトリのルートへアップロードします。
2. GitHubの **Settings → Pages** を開きます。
3. **Build and deployment → Source** で **GitHub Actions** を選択します。
4. `main`ブランチへ反映すると、自動で公開されます。

GitHub Actionsを使わず、ブランチから直接公開する場合も、公開対象のルートに`index.html`を置けば表示されます。
