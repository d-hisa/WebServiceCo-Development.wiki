mariaDBのセットアップとか。
## Install
### Macの場合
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
### Windowsの場合
公式からインストーラをDLしてきて入れる。詳しくは下記を参照するとよいかも。（未検証）
- [CakePHP3のためのWindows環境構築（MariaDB編 ～Windows7 64bit＋MariaDB5.5～）](https://www.marineroad.com/staff-blog/11072.html)

## Initial settings
```bash
# DBの初期化。必須ではない
$ mysql_install_db
# 初期設定をインタラクティブに行う。
$ mysql_secure_installation
~
Enter current password for root (enter for none):    #### Enter
Set root password? [Y/n] Y    #### yes
New password:hoge                 #### any password
Re-enter new password:hgoe        #### re-enter password
~
Remove anonymous users? [Y/n] Y        #### yes
~
Disallow root login remotely? [Y/n] Y  #### yes
~
Remove test database and access to it? [Y/n] Y    #### yes
~
Reload privilege tables now? [Y/n] Y   #### yes
```
