 📈 ByBit Monitoring Service

Этот проект — Telegram-бот, который отслеживает изменения цен на криптовалюту через API Bybit и присылает уведомления в Telegram при достижении заданного процента изменения цены.
Данный проектик я писал в VsCode, поэтому если при использовании его в тругом IDE он не работает, это вина не разработчика!)) 

---

## 🚀 Возможности

- 📊 Мониторинг цен криптовалют на Bybit (Linear и Spot рынки)
- 🟢/🔴 Уведомления при росте/падении более заданного порога
- ⚙️ Поддержка настройки порога уведомлений для каждого пользователя, при помощи изменения процента ставки.
- 📦 Использование WebSocket для потоковых данных
- 💾 Сохранение пользователей и их тикеров в PostgreSQL в БД DBeaver
- 🛡️ Устойчивость к падениям: обёртка в `recover()` 

---

## 🛠️ Стек технологий

- Go 1.20
- Telegram Bot API(`github.com/go-telegram-bot-api/telegram-bot-api/v5`)
- Bybit WebSocket + REST API
- PostgreSQL (через GORM) \ Также для сохранения информации в БД, был использован DBeaver, в файле case.env указаны данные для локального подключения к БД.
- Вот так выглядит: DB_DSN=host=localhost user=postgres password=<DB_PASSWORD> dbname=postgres port=5432 sslmode=disable
- Goroutines, Context, WebSockets

После копирования проекта, требуется выполнить несколько шагов для его корректной работы, а именно: 
1. Установите зависимости: go mod tidy
2. Создайте файл .env (В моем проекте это case.env, там храниться токен бота, данные для подключения к БД и ссылка на бота, токен я на всякий удалил))
3. Соответственно можно запускать) go run main.go (Но в терминале надо обязательно зайти в корневую папку с проектом, где лежит main.go)

🧠 Автор
Telegram: @f_r_i_s_t_1

## Local security configuration

Copy `case.env.example` to an untracked `case.env` file and supply `TELEGRAM_BOT_TOKEN`, `DB_DSN` and any required `LINK`, or export them through your process environment. Never commit the populated file. Revoke any previously exposed Telegram bot token before using a replacement.
