# kotlin-jda-startup

HerokuでKotlin/JDAを始めるテンプレート

# 使い方

### アプリを作成する

[Heroku Dashboard](https://dashboard.heroku.com/new-app) を開き、任意の名前で新しいアプリを作成します。

### Discord Bot Token を Heroku アプリに設定する

`app page` > `Setting` > `Config Vars` > `Reveal Config Vars` を開き、次の値を追加します。

- KEY: `DISCORD_BOT_TOKEN`
- VALUE: 自分の Discord Bot Token

入力後、`Add` をクリックします。

### デプロイする

まず `Use this template` から自分のリポジトリを作成し、リポジトリ名を控えます。

次に `app page` > `Deploy` > `Deployment method` で `GitHub` をクリックします。

`Connect to GitHub` の入力欄で自分のリポジトリ名を検索し、`connect` をクリックします。

デプロイしたい branch が選ばれていることを確認します。

`Enable Automatic Deploy` と `Deploy Branch` をクリックします。

数分後、Bot が起動します。
