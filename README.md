# api-setup-practice

## 概要
COACHTECH 教材 Tutorial 11-1「API開発環境の構築と疎通確認」で作成した成果物です。
API開発環境の構築とpostmanとの疎通確認

## 使用技術
- PHP 8.x
- Laravel 10.x
- REST API（JSONレスポンス）
- Postman（動作確認）


## 学んだこと
- Postmanと疎通確認するためのroutes/api.phpファイルの修正
- Getリクエストを受け付けるルート定義
- URLパスの指定、リクエストを処理するクロージャ指定
- JSON形式のレスポンス指定

## 動作確認
１.Postmanを起動する
2.「+」タブをクリックして新しいリクエストを作成
3.メソッド: GET
4.URL: http://localhost/api/hello
「Send」ボタンをクリック
