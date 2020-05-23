鳩botを[Heroku](https://www.heroku.com/)で動かす手順です。  
Herokuを使うことで面倒な環境構築をすることなく鳩botを使うことができます。

## 対象バージョン

Version 1.0.3

## 必要なもの
鳩Botを動かすために、以下の3つを準備する必要があります。
* Herokuのアカウント
* Slack API Token ([Slack API Tokenの取得方法](https://github.com/nakkaa/hato-bot/wiki/Slack-API-Token%E3%81%AE%E5%8F%96%E5%BE%97%E6%96%B9%E6%B3%95))
* Yahoo API Token ([Yahoo API Tokenの取得方法 · nakkaa/hato-bot Wiki](https://github.com/nakkaa/hato-bot/wiki/Yahoo-API-Token%E3%81%AE%E5%8F%96%E5%BE%97%E6%96%B9%E6%B3%95))

## 実施手順

1. ブラウザで [README](https://github.com/nakkaa/hato-bot/blob/master/README.md) を開きます。
1. 紫色の `Deploy to Heroku` ボタンを押下します。
1. Herokuの画面が開いたら以下の項目を入力します。
    * App name: Heroku上の名前です。適当な名前を入力します。(例えば、hato-bot-2020)
    * SLACKBOT_API_TOKEN: Slack API Tokenを入力します。
    * YAHOO_API_TOKEN: Yahoo API Tokenを入力します。
1. 一番下にある `Deploy app` ボタンをクリックします。