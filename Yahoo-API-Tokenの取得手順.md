鳩botでは雨雲情報を取得するため、[YOLP(地図):気象情報API - Yahoo!デベロッパーネットワーク](https://developer.yahoo.co.jp/webapi/map/openlocalplatform/v1/weather.html) を使用しています。  
今回は、このAPIを使うためのTokenを取得する手順を説明します。

## 取得手順

1. Yahoo! JAPAN IDを取得します。(既に持っている場合はスキップ可)
2. [新しいアプリケーションを開発](https://e.developer.yahoo.co.jp/register) で情報を入力します。
    * アプリケーションの種類は `クライアントサイド` を選択します。
    * アプリケーション名は好きな名前を入力します。(例えば、鳩bot雨雲情報用)
3. ガイドラインに同意するにチェックを入れて `確認` ボタンをクリックします。
4. 発行されたClientIDをコピーします。

## 参考サイト
* [ご利用ガイド - Yahoo!デベロッパーネットワーク](https://developer.yahoo.co.jp/start/)