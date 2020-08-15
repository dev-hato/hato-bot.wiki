Slack Botを動かすためのAPI Tokenを発行する手順を説明します。

**このドキュメントはVersion 1.1以前向けの手順です。Version 2.0以上を使う場合はREADMEを参照してください。**

## 前提条件
* Slackのユーザであること。

## 発行手順

1. [https://api.slack.com/apps?new_classic_app=1](https://api.slack.com/apps?new_classic_app=1) へアクセスします。
2. `App Name` にはお好きなアプリ名(例えば `hato` )、　`Development Slack Workspace` にBotを動かしたいワークスペースを選択します。
3. `Create App` をクリックします。
4. Add features and functionality から `Bot` を選択します。
5. App Homeページに遷移したら、 First, add a legacy bot user の `Add Legacy Bot User` をクリックします。
6. Display Name (Bot Name)とDefaut usernameを入力します。(お好きな名前で良いですが、今回はどちらも `hato` と入れます。)
7. OAuth & Permissions ページへ移動し、 `Install App to Workspace` をクリックします。
8. 下の `Bot User OAuth Access Token` の値をコピーします。

## 参考
* [RTM is deprecated: not_allowed_token_type · Issue #217 · lins05/slackbot](https://github.com/lins05/slackbot/issues/217)