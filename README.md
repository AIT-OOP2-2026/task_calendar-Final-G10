# アプリ名：Task Calendar

## フォルダ構成

```text
task_calendar-Final-G10/
├── app.py               # アプリケーションの起動
├── README.md            # アプリケーションの説明
├── .gitignore           # Gitの追跡対象外ファイルの設定
├── calendar_views/      # カレンダーに関する処理
│   └── __init__.py
├── events/              # 予定の登録や管理に関する処理
│   └── __init__.py
├── job/                 # アルバイトや給与計算に関する処理
│   └── __init__.py
├── models/              # データベースに関する処理
│   └── __init__.py
├── routes/              # ルーティングに関する処理
│   └── __init__.py
├── static/              # CSSやJavaScriptなどの管理
│   └── style.css
└── templates/           # HTMLファイルの管理
    └── index.html
```