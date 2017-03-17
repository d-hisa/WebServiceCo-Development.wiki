MySQLを使う場合のセットアップ方法など。
## Macの場合
### install
brewで一発。brewがわからない人はググろう。
```bash
brew install mysql
```
### usage
```bash
mysql.server start # start mysqld
mysql.server stop  # stop  mysqld
mysql -uroot       # デフォルトパスワードは無し
alter user root@localhost identified by 'hoge' # rootに適当なパスワードを設定する
create database enzemi # エンゼミ用データベースを作る
```
## Windowsの場合
### install
公式ページからインストーラをDLしてくるか、Chocolatyでインストールする。
### usage
パスが通っていれば、
```cmd
net start mysql56
```
とかで起動するらしい。ｋｗｓｋは調べて
## CentOSの場合
M&Eでやっているので割愛
## DjangoでMysqlを使うには
mysqlを使うモジュールが必要。conda環境では、
```bash
conda install pymysql
```
でおｋ。
`runserver`したときにそんなパッケージねーよ的エラーが出たら`manage.py`の頭の方に
```py
import pymysql
pymysql.install_as_MySQLdb()
```
を足すとよいかも。
その後
```bash
python manage.py migrate
python manage.py createsuperuser
```
とかでenzemiテーブルにレコードが増えてればOK。