# web

## ホームページ

- ocogames: https://ocogames.github.io/web/
- 一撃地雷リバーシ: https://ocogames.github.io/web/ichigeki-jirai-reversi/
- Draw & Battle: https://ocogames.github.io/web/draw-battle/
- app-ads.txt: https://ocogames.github.io/app-ads.txt

GitHub Pages は `main` ブランチのルートから公開します。既存の法務ページとJSON設定のURLを維持してください。

## 一撃地雷リバーシ

Android版プライバシーポリシーのURL：

https://ocogames.github.io/web/ichigeki-jirai-reversi/android/privacy-policy/

iOS版プライバシーポリシーのURL：

https://ocogames.github.io/web/ichigeki-jirai-reversi/ios/privacy-policy/

iOS版サポートURL：

https://ocogames.github.io/web/ichigeki-jirai-reversi/ios/support/

Android版利用規約のURL：

https://ocogames.github.io/web/ichigeki-jirai-reversi/android/terms/

GitHub Pages は `main` ブランチのルートから公開します。今後ページを追加する際も、このパスを変更しないでください。

## オンライン対戦の最低バージョン

設定JSON：

https://ocogames.github.io/web/ichigeki-jirai-reversi/version-policy.json

`ios.minVersion`／`android.minVersion`は数値の`major.minor.patch`形式。
各ストアで利用可能になったバージョンのみ設定してください。
`storeUrl`はそれぞれApp Store／Google PlayのHTTPS URLです。
この設定を読む機能がない古いアプリには反映されません。
Pagesの反映・キャッシュに遅延があるため、公開後はHTTP 200と内容を確認してください。

## オンライン対戦の障害告知

設定JSON：

https://ocogames.github.io/web/ichigeki-jirai-reversi/online-status.json

通常時は`active`を`false`にします。障害時は`active`を`true`にし、日本語・英語のタイトルと本文、UTCの有効期限（`yyyy-MM-ddTHH:mm:ssZ`）を設定して`main`へpushします。期限切れの告知はアプリで表示されません。復旧後は`active`を`false`に戻してください。
GitHub Pagesへの反映後、HTTP 200とJSONの内容を確認してください。
