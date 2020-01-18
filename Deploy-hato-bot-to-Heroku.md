鳩botをHerokuへデプロイする方法を説明します。
Herokuを使うことで面倒な環境構築をすることなく鳩botを使うことができます。

# 対象バージョン
このドキュメントは鳩botの以下のバージョン向けです。

Version 0.2.0

# 必要なもの

* Herokuのアカウント(登録が完了していること)
* Slack API Token

# デプロイ手順

1. ブラウザでGitHub上の [README](https://github.com/nakkaa/hato-bot/blob/master/README.md) を開きます。
1. 紫色の「Deploy to Heroku」ボタンを押下します。
1. Herokuの画面が開いたら以下の項目を入力します。
    * App name: 適当な名前を入力してください。(例えば、hato-bot-2020)
    * SLACKBOT_API_TOKEN: Slack API Tokenを入力してください。
1. 「Deploy app」ボタンを押下します。