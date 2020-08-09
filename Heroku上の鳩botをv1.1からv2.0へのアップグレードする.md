1. Heroku CLIを使って stackをcontainerへ変更します。
```
$ ~ heroku stack
=== ⬢ hatbot Available Stacks
  cedar-14
  container
  heroku-16
* heroku-18
$ ~ heroku stack:set container
Setting stack to container... done
You will need to redeploy ⬢ hatbot for the change to take effect.
Run git push heroku main to create a new release on ⬢ hatbot.
```

2. SettingsのConfig Varsに `SLACK_API_TOKEN` と `SLACK_SIGNING_SECRET` を追加します。

3. HerokuへDeployします。

4. ResourceのFree Dynosを有効化します。