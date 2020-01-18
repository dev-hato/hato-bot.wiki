鳩botをMac OS上にインストールする方法について記載します。

## 対象バージョン

* Version 0.2.0

## 必要なもの
* Slack API Token
* Python3が動作すること

## インストール手順

1. このリポジトリをcloneします。
```
git clone git@github.com:nakkaa/hato-bot.git
cd hato-bot
```

2. virtualenvを作成します。
```
pip3 install virtualenv
virtualenv --no-site-packages hato
source ./hato/bin/activate
```

3. `pip3 install -r requirements.txt` を実行します。

4. `.env` ファイルを作成し、SlackのAPI Tokenを記述します。
```
SLACKBOT_API_TOKEN=xoxb_xxxxxxxxx
```
または `export SLACKBOT_API_TOKEN=xoxb_xxxxxxxxx` のように環境変数を指定しても動作します。

5. `python3 ./run.py` します。