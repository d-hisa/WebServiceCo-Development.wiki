mariaDBのセットアップとか。
## Macの場合
### install
```bash
brew install mariadb
```
ただし、Mysqlが入っているとコンフリクトエラーがでるので、どちらかを選ぶ必要がある。  
既にmysqlを入れている場合、構成ファイルのコンフリクトが起きるので、`/usr/local/var/mysql`ディレクトリを消しておく必要がある。
```bash
$ brew remove mysql
$ rm -r /usr/local/var/mysql
$ brew install mariadb
```

## Windowsの場合
公式からインストーラをDLしてきて入れる。詳しくは下記を参照するとよいかも。（未検証）
- [CakePHP3のためのWindows環境構築（MariaDB編 ～Windows7 64bit＋MariaDB5.5～）](https://www.marineroad.com/staff-blog/11072.html)