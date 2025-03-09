## docker desktopが無い場合はインストール
https://www.docker.com/ja-jp/products/docker-desktop/

## 情報
- 3/3時点では、開発環境用にDockerは作成されています。 Dockerを利用することで重くなり開発速度に影響が出る場合はとりあえずDockerを利用せずローカルのDBを利用してください

## 隠蔽する情報
アカウントなどの外部に漏れてはいけない情報はgithub上に載せないよう注意。


## コンテナを起動、停止
Docker Desktopからも操作が可能です
docker-composeファイルなので、docker-composeコマンドを使用します  
docker-compose.ymlだけの場合はファイル名を省略できます。  
コンテナを起動  
`docker-compose <ファイル名> up -d --build  # up: 起動, -d: バックグランド　--build: イメージの再ビルド`

コンテナを落とす  
`docker-compose <ファイル名> down   # down: 停止, -v: ボリューム削除`

.env や config/ の設定を変更したが、反映されないとき  
`php artisan config:clear`  

## 初回だけ確認
1. .env.exampleをコピーして.envを作成
2. envファイルの中のDBの項目を変更
```
DB_CONNECTION=mysql
# コンテナ名
DB_HOST=127.0.0.1
# コンテナのポート
DB_PORT=3304
DB_DATABASE= Dockerで設定したDBの名前
DB_USERNAME= Dockerで作成したユーザー
DB_PASSWORD= Dockerで設定したユーザーのパスワード
```
3. docker-compose.ymlのDBに必要なアカウント情報を用意  
```
仮でこのようにしています
開発環境: env.development
本番環境

env.development
MYSQL_ROOT_PASSWORD=""
MYSQL_DATABASE="ecommerce_app"
MYSQL_USER="ecommerce_user"
MYSQL_PASSWORD=""

```
4. docker-composeを起動  
`docker-compose -f docker-compose.local.yml up -d --build`

5. ローカルからコンテナのDBに接続できるか確認  
`mysql -h 127.0.0.1 -P 3304 -u root又はsuername -p`

6. laravelから確認
```
php artisan ticker
DB::connection()->getDatabaseName(); -> 設定したdbNameが取得できるか

sqliteやエラーになる場合は、一度　php artisan config:clear　を試してみる
```
7. migrateを実行
` php artisan migrate `

8. テーブルが作成されているか確認  
外部ツール又は、ターミナルから確認
```
use database_name;
show tables;
```




