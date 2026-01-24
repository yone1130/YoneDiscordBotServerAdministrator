# Yone Discord Bot Server Administrator

[日本語で読む >](./README_JP.md)

## Overview

Discord server administration bot.

## Usage

1. Install modules

```
pip install -r requirements.txt
```

2. Setup Config

- [Required] Set appropriate values for `token`, `logChannelId`, `ownerUserId`, `mainGuildId`, `databaseFilePath`, and `reportPostChannelId` in `src/data/config.py`. If these are not correctly configured, the bot will not work.
- [Recommended] Set other constants as needed.

3. Run

```
python -m src
```

## License

Licensed under the [Apache License 2.0](./LICENSE).

Copyright © よね/Yone
