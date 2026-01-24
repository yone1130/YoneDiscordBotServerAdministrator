# Yone Discord Bot Server Administrator

[Read in English >](./README.md)

## 概要

Discordサーバー管理Botです。

## 利用方法

1. モジュールをインストールする

```
pip install -r requirements.txt
```

2. Config を設定する

- [必須] `src/data/config.py` の `token`, `logChannelId`, `ownerUserId`, `mainGuildId`, `databaseFilePath`, `reportPostChannelId` に適切な値を指定します。これらが正しく指定されていない場合は動作しません。  
- [推奨] 必要に応じて、その他の定数も指定します。

3. 実行

```
python -m src
```

## ライセンス

[Apache License 2.0](./LICENSE) のもとでライセンスされます。

Copyright © よね/Yone
