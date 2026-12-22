# Word Order アプリ(Android用)

これまでとは別のリポジトリ(word-order)を作って、このフォルダの6つのファイルをGitHub Pagesに置くと、Androidのスマートフォンにアプリとしてインストールできます。

- index.html(アプリ本体)
- manifest.webmanifest(アプリの名前・アイコンの設定)
- sw.js(オフラインで動かすための仕組み)
- icon-192.png / icon-512.png / icon-maskable-512.png(アイコン)

## 1. GitHubに置く(パソコンで行うのがおすすめ)

1. https://github.com でアカウントを作り、ログインします。
2. 右上の「+」→「New repository」を選びます。
3. Repository name に `word-order` と入れ、「Public」を選んで「Create repository」を押します。
4. 次の画面で「uploading an existing file」を押し、6つのファイルをまとめてドラッグして、「Commit changes」を押します。
5. リポジトリの「Settings」→ 左の「Pages」を開きます。
6. 「Branch」で `main` と `/ (root)` を選び、「Save」を押します。
7. 1〜2分待つと、上に `https://(ユーザー名).github.io/word-order/` というアドレスが出ます。

## 2. お子さんのAndroidにインストールする

1. スマートフォンのChromeで、上のアドレスを開きます。
2. 右上の「︙」→「アプリをインストール」(または「ホーム画面に追加」→「インストール」)を選びます。
3. ホーム画面に「Word Order」のアイコン(濃い灰色)ができます。
4. 一度開いて、「Voice」で英語の声(English (United States) など)を選んでください。

一度開けば、そのあとはインターネットにつながっていなくても使えます。

## 3. 結果を見る

アプリのホーム画面で「結果を送る」を押すと、解いたセットの点数と、まだ練習が必要な文をLINEなどで送れます。

## 4. 問題を直したとき

新しい index.html を同じリポジトリに上書きアップロードします(「Add file」→「Upload files」)。
スマートフォンがインターネットにつながっているときにアプリを開くと、新しい版になります。
解いた記録はスマートフォンに残ったままです。

## 注意

- Publicのリポジトリなので、アドレスを知っている人は誰でも開けます。中身は単語クイズだけで、お子さんの名前や結果はスマートフォンの中にしか保存されません。
- アプリを削除したり、Chromeの「サイトのデータ」を消したりすると、記録も消えます。
