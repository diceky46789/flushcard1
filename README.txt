英単語・熟語・コロケーション単語帳アプリ

GitHub Pagesでの使い方
1. このZIPを解凍します。
2. index.html、style.css、app.js、README.txt をGitHubリポジトリにアップロードします。
3. GitHubの Settings → Pages で Branch を main、Folder を /root にして保存します。
4. 表示されたURLを開くとアプリが使えます。

主な機能
・1語句につき4枚カード構成
・日本語→英語→日本語例文→英語例文
・英語→日本語→英語例文→日本語例文 への切り替え
・4枚目に解説ボタン
・タップで次の面へ移動
・左右フリックで前後の問題へ移動
・CSV追加
・CSVテンプレートのダウンロード
・階層式フォルダ管理
・スライダーで問題移動
・スライドショー再生
・表示秒数、問題間隔、音声回数の設定
・品詞、意味分類、タグ、本文検索

CSV列
id, category, part_of_speech, semantic_type, tags, jp, en, jp_example, en_example, explanation

列の意味
id: 管理番号
category: 分類。例 医学英語、日常英語、学会発表
part_of_speech: 品詞。例 名詞、動詞、形容詞、熟語、コロケーション
semantic_type: 意味分類。例 時間、場所、原因、結果、手段、程度、頻度
tags: 検索用タグ。カンマ区切り可
jp: 日本語の単語・表現
en: 英語の単語・表現
jp_example: 日本語例文
en_example: 英語例文
explanation: 解説

注意
データはブラウザのlocalStorageに保存されます。
別端末や別ブラウザには自動同期されません。
