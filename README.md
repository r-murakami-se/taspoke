# タスク管理 Web アプリケーション

## 環境情報

- データベース: MySQL

- サーバーサイド言語: PHP7.4 以上

- CSSフレームワーク: [Bootstrap 5.0.2](https://getbootstrap.jp/docs/5.0/getting-started/introduction/)

- PHPパッケージ管理: [composer](https://weblabo.oscasierra.net/php-composer-windows-install)

## 構築手順

1. Git クローンする。

1. `config/app.default.php`をコピーし、`config/app.php`にリネームする。

1. `config/app.php`の`url`をローカル環境に合わせて変更する。

1. ローカル環境にデータベースを作成する（database: `taspoke`, charset: `utf8mb4`）。

1. `config/db.default.php`をコピーし、`config/db.php`にリネームする。

1. `config/db.php`の`user`, `password`をローカルデータベース環境に合わせて変更する（必要な場合のみ）。

1. コンソール（PowerShell やコマンドプロンプト等）を使用し、`composer install`コマンドを実行する。(ローカル環境に Composer がインストールされていない場合は[インストール](https://weblabo.oscasierra.net/php-composer-windows-install/)する)

1. コンソール（PowerShell やコマンドプロンプト等）を使用し、PHP コマンドで`php ./bin/setup.php`を実行する。

1. `public_html`をドキュメントルートに設定する。

1. Web ブラウザからアクセスし、動作確認を行う。
