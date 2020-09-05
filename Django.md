# Djang

## pythonインストール
* 環境パスを設定していないとコマンドでエラーとなる
* pyコマンドを使用する

## コマンド
py -m pip install Django
py -m pip 

pip install --upgrade pip
pip install -U pip

## 実行
py -m django-admin startproject プロジェクト名

cd プロジェクト名
py manage.py runserver

** 確認
-http://localhost:8000/

## サーバーの再起動
- Ctrl + Cで停止し、再起動する。
- py manage.py runserver


## 静的ファイルのロード
- CSSのロード
- {% load static %}
    * 静的ファイル関係が利用できるようにする

## Bootstrapを使う
- それなりにまとまったデザイン：スタイルシートのフレームワーク   

- <body class="container">
        Bootstrapの決まり文句

