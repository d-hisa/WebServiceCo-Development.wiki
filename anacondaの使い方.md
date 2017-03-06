# Anaconda(miniconda)の使い方
## コマンドとか
だいたいUNIX前提のお話。
### 今の環境の確認
```bash
$ conda info -e
----------[表示内容]----------
# conda environments:
#
Py3D                  *  /Users/daikihisazawa/.pyenv/versions/miniconda3-4.0.5/envs/Py3D
root                     /Users/daikihisazawa/.pyenv/versions/miniconda3-4.0.5
```
-----------------------------
`*`がついている環境が現在選択されている環境

### 仮想環境を作る
```bash
$ conda create -n ENV_NAME python=P_VER PACKAGE_NAME
ex.
$ conda create -n django_env python=3.5 django
```
- `ENV_NAME`:作成したい仮想環境名
- `PY_VER`:仮想環境上のPythonのバージョン
- `PACKAGE_NAME`:作成する環境にプリインストールしておきたいパッケージ名

### 仮想環境を有効化（アクティベート）する
```bash
$ source PYENV_ROOT/versions/minicondaX-X.X.X/bin/activate ENV_NAME
```
- `PYENV_ROOT`:pyenvのルートディレクトリのパス
- `ENV_NAME`:アクティベートしたい仮想環境名

毎度打つのは面倒なので以下のように`.bash_profile`に書いておくとよい。
```bash
[.bash_profile]
# 記載例
alias condaactivate='source ~/.pyenv/versions/miniconda3-4.0.5/bin/activate $1'

[使い方]
`condaactivate django_env`
```
### 仮想環境を無効化（ディアクティベート）する
```bash
$ source deactivate
```
シェルを再起動しても一旦ディアクティベートされる。
