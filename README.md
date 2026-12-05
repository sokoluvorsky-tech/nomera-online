# На блатных номерах

Статический интерфейс Telegram Mini App. Загрузить index.html в новый репозиторий nomera-online, включить Settings → Pages → Deploy from a branch → main / root. Полученный HTTPS-адрес указать в BotFather как Mini App. Без Telegram initData действия недоступны.

Сервер: Supabase Edge Function nomera-api. В Edge Functions → Secrets добавить BOT_TOKEN (только новый токен BotFather). Не помещать токен или service role key в GitHub. Backend проверяет HMAC Telegram initData и использует server-only RPC.

Платежи по умолчанию выключены. До включения PAYMENTS_ENABLED=true требуется отдельный случайный TELEGRAM_WEBHOOK_SECRET (от 32 символов, допустимые Telegram символы A-Z a-z 0-9 _ -), зарегистрировать webhook на /functions/v1/nomera-api/webhook с secret_token, проверить платежи в тестовой среде, реализовать восстановление зависшего checkout, возвраты и /paysupport. Не использовать реальные Stars до проверки. SQL-тесты не являются тестами живой оплаты.
