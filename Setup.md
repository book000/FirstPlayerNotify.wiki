# 初期設定

1. 必要な場合、[Discord Developer PortalのMy Applications](https://discordapp.com/developers/applications/)からアプリケーションを登録します。方法等について詳しくはGoogle等で調べてください。
2. Botを作成し、TOKENのCOPYからトークンをコピー(①)してください。
3. Discordの「ユーザー設定」から「テーマ」内の「開発者モード」をオンにしたうえで通知先のチャンネルを右クリックし、「IDをコピー」をクリックしチャンネルのIDをコピー(②)してください。
4. プラグインをダウンロード、pluginsフォルダに移動し、サーバを起動してください。
5. 起動し、ログに「コンフィグにDiscordAPITOKENが設定されておらず、初期設定のままです。」と出たらstopコマンドを実行しサーバを停止してください。
6. `plugins/FirstPlayerNotify/config.yml`をエディターで開き、`DiscordAPITOKEN: ENTER-YOUR-APITOKEN-HERE`の`ENTER-YOUR-APITOKEN-HERE`を先ほどコピーしたトークン(①)に置き換えてください。
7. さらに、同じファイル内の`DiscordNoticeChannelID: ENTER-NOTICE-CHANNEL-ID-HERE`の`ENTER-NOTICE-CHANNEL-ID-HERE`を先ほどコピーしたチャンネルのID(②)に置き換えてください。
8. 保存し、エディターを閉じます。
9. サーバを起動し、プラグインが正常に動作すれば完了です。
