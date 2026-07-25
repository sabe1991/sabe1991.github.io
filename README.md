# sabe1991.github.io

GitHub の**ユーザーサイト**（`https://sabe1991.github.io/` のルートを配信するリポジトリ）です。

## なぜこのリポジトリが必要か

Android の TWA アプリ（`AB Operations`）で URL バーを消すには、**ドメインのルート直下**に
`/.well-known/assetlinks.json` を置いて「このドメインと、この署名鍵で署名された Android アプリは
同一人物のものだ」と宣言する必要があります（Digital Asset Links という仕組み）。

`sabe1991.github.io/ABOperations/` のようなプロジェクトページ配下では条件を満たせないため、
ルートを配信するこのリポジトリを用意しています。

## ファイル

| ファイル | 役割 |
|---|---|
| `.well-known/assetlinks.json` | Android アプリ `com.aboperations.app` との紐づけ宣言 |
| `.nojekyll` | GitHub Pages の Jekyll 処理を無効化。**これが無いと `.` で始まる `.well-known` が配信されない** |
| `index.html` | ルートの簡易ページ |

## 署名鍵を作り直したときは

`assetlinks.json` の `sha256_cert_fingerprints` を新しい鍵の SHA-256 指紋に差し替えて push してください。
指紋は次のコマンドで確認できます。

```sh
keytool -list -v -keystore android.keystore -alias android
```
