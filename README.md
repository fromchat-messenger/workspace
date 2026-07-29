# Наш workspace в VSCode

Здесь хранится файл workspace для VSCode/Cursor. Там уже настроены все задачи и папки.

## Настройка

Выполните эти команды в терминале:

```bash
mkdir FromChat
cd FromChat

wget https://raw.githubusercontent.com/fromchat-messenger/workspace/refs/heads/main/FromChat.code-workspace
git clone https://github.com/fromchat-messenger/web
git clone https://github.com/fromchat-messenger/app
git clone https://github.com/fromchat-messenger/backend
git clone https://github.com/fromchat-messenger/deployment
```

Дальше откройте VSCode/Cursor и в меню _File_ > _Open Workspace from File..._ выберите вашу папку FromChat и там будет файл `FromChat.code-workspace`. Откройте его.
