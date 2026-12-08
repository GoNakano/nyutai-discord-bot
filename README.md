# nyutai-discord-bot

> [!NOTE]
> このリポジトリは、外部APIを使っていた旧版の記録です。塾の入退室管理システムが切り替わり、旧版の運用を終了しました。現在は、CSVを取得する方式に作り直した後継のBot [takeda-log-discord-bot](https://github.com/GoNakano/takeda-log-discord-bot) が塾で使われています。

塾の入退室記録をDiscordで確認するためのPython製のBotです（2025年5月作成）。  
入退室管理サービスのAPIから生徒一覧と入退室記録を取得し、Discordのスラッシュコマンドで、生徒ごとの直近1週間の記録を表示していました。Google Compute Engine上で常に動かしていました。

## 作った理由

塾では、生徒の入退室を確かめるたびに専用のシステムを開く必要があり、手間がかかっていました。そこで、普段使っているDiscordから、コマンドだけで記録を確認できるようにしました。

## 主な機能

- `/log 生徒名` で、生徒名の一部から生徒を検索していました。
- 検索結果を選択メニューに表示し、対象の生徒を選べるようにしていました（表示は最大25件）。
- 直近1週間の入退室記録を、日付・曜日・入室時刻・退室時刻・滞在時間で表示していました。
- 合計の滞在時間も表示していました。退室していない記録は「未退室」「滞在中」と表示し、合計には含めていません。
- Bot TokenとAPI Tokenは `.env` ファイルで管理し、コードには書いていません。

## 使用技術

- Python、discord.py、requests、python-dotenv
- Discord Bot API
- Google Compute Engine（`tmux` で常時起動）
- Git / GitHub

## ファイル構成

```text
nyutai-discord-bot/
├── bot.py
├── requirements.txt
├── README.md
├── .env.example
└── .gitignore
```
