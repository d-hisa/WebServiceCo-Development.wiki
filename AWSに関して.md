# AWSに関して
## 既知の問題
### AWS上でrunserverするとyasudampleの表示が大きく崩れる
#### 原因
`adminlte.css`が読めてない
#### 対処法
`app/enzemi/template/head.html`内の下記を修正する
```html
<!--Before-->
<link rel="stylesheet" type="text/css" href="{% static 'plugins/adminlte/adminlte.css' %}" />
<!--After-->
<link rel="stylesheet" type="text/css" href="{% static 'plugins/adminlte/AdminLTE.css' %}" />
```

## Tips
### トンネルしてrunserver時にブラウザでページを見る
AWS接続時に
```bash
ssh -L 8080:127.0.0.1:適当なポート -i "秘密鍵" アカウント名@AWS_IP
```
したあと、runserverした状態でブラウザに`localhost:適当なポート`でアクセス。