鳩botをMac OS上にインストールする方法について記載します。

## 対象バージョン

* Version 1.0.3

## 必要なもの
* Git、Python3、Pipenv、Dockerが動作するPC
* Slack API Token ([Slack API Tokenの取得方法](https://github.com/nakkaa/hato-bot/wiki/Slack-API-Token%E3%81%AE%E5%8F%96%E5%BE%97%E6%96%B9%E6%B3%95))
* Yahoo APIのトークン([Yahoo API Tokenの取得方法](https://github.com/nakkaa/hato-bot/wiki/Yahoo-API-Token%E3%81%AE%E5%8F%96%E5%BE%97%E6%96%B9%E6%B3%95))

## インストール手順

1. このリポジトリをcloneします。Gitが使えない場合は最新の安定版を[Releases · nakkaa/hato-bot](https://github.com/nakkaa/hato-bot/releases)からダウンロードし解凍します。
```
git clone git@github.com:nakkaa/hato-bot.git
cd hato-bot
```

2. Pipenvで仮想環境を作成します。
```
pipenv install
```

3. `.env` ファイルを作成し、SlackのAPI TokenとPostgreSQLの認証情報、Yahoo APIのトークンを記述します。
```
SLACKBOT_API_TOKEN=xoxb_xxxxxxxxx
DATABASE_URL=postgres://postgres:password@localhost:5432/
YAHOO_API_TOKEN=xxxxxxxxx
```

4. PostgreSQLを起動します。(Dockerの場合は以下のコマンドを実行します。)
```
cd ./setup
docker-compose up -d
cd ..
```

5. ターミナル上で、 `pipenv run python ./create_env.py` を実行しPostgreSQLにテーブルを作成します。

6. ターミナル上で、 `pipenv run python ./run.py` を実行します。