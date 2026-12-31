# Why a Telegram bot can reply twice after a restart

[По-русски](#почему-бот-ответил-дважды)

One copy of a polling bot can send two replies to the same message. We simulated a restart in one Python process. After the first send attempt, we interrupted the handler before it could save the next offset. We reloaded the polling state from disk and passed in the same update. The handler tried to send a second reply.

## Where the second reply comes from

Our [Python bot](https://github.com/motsell/motsell-telegram-bot-vps/blob/3d587f5e44427b5d0c3906d63c4209a4f6399daf/bot.py#L100-L119) handles update 702, calls `sendMessage`, then saves 703 in `offset.json`. The next [getUpdates request](https://core.telegram.org/bots/api#getupdates) with offset 703 tells Telegram that the bot has finished with update 702. Writing the file alone tells Telegram nothing.

We passed the same synthetic private message to the handler before and after reloading its state. Each row gave the same result in ten runs with Python 3.9.6. The counts include the first attempt. A local stand-in counted calls to sendMessage. We used no token or live chat.

| State at restart | Offset loaded | Send attempts in total |
| --- | ---: | ---: |
| Saved after the first reply | 703 | 1 |
| Interrupted just before the save | 702 | 2 |
| Restored the file from before the first reply | 702 | 2 |

A stale file alone cannot bring back an update the bot has already confirmed. The test shows what the handler does **if the update arrives again**.

## Moving the bot to a VPS

1. Disable automatic restarts on the old host and stop the old bot. Let the current handler finish before you take the final copy of the database and polling state.
2. Start one copy on the new host. Send a unique test message in a private chat. Check for one reply and, if the bot creates records, exactly one test record.
3. Restart the service once. Check that the previous action did not repeat, then send a second test message. If you need to roll back, stop the new copy and reconcile changes made since the move before restarting the old one.

For a bot that creates orders, store the bot ID and update ID with the order in one database transaction. A unique constraint on that pair prevents a replay from creating a second order for the same update. It cannot prevent a second Telegram reply.

[Compare polling and webhook requirements before choosing a VPS](https://motsell.com/en/guides/vps-for-bots?utm_source=github&utm_medium=repository&utm_campaign=bot_restart_20261231&utm_content=setup_en)

## Почему бот ответил дважды

Даже если бот запущен в одном экземпляре, он может дважды ответить на одно сообщение. В нашем [примере на Python](https://github.com/motsell/motsell-telegram-bot-vps/blob/3d587f5e44427b5d0c3906d63c4209a4f6399daf/bot.py#L100-L119) бот сначала отправляет ответ на обновление № 702, затем записывает в файл номер следующего обновления — 703.

Если процесс остановится между отправкой и записью, на диске останется 702. Telegram получит подтверждение, когда бот вызовет [getUpdates](https://core.telegram.org/bots/api#getupdates) с большим значением `offset`. Старый файл сам по себе не вернёт уже подтверждённое обновление.

Мы имитировали перезапуск в одном процессе Python. Дважды передали обработчику одно тестовое сообщение, а между вызовами загрузили состояние с диска. Вместо Telegram работал локальный имитатор. Каждый сценарий повторили десять раз.

| Что загрузили при перезапуске | Значение offset | Всего попыток ответить |
| --- | ---: | ---: |
| Файл после сохранения | 703 | 1 |
| Файл после остановки до записи | 702 | 2 |
| Копию файла, сделанную до первого ответа | 702 | 2 |

### Как проверить перенос

1. Отключите автоматический перезапуск старой службы. Остановите бота и дождитесь завершения обработки текущего сообщения. Затем скопируйте базу и файл состояния.
2. Запустите один экземпляр на новом сервере и отправьте в личный чат сообщение с уникальной пометкой. Проверьте, что ответ один. Если бот создаёт заявки, найдите в базе ровно одну тестовую заявку с этой пометкой.
3. Перезапустите службу. Убедитесь, что заявка не появилась повторно и бот отвечает на новое сообщение. Перед откатом остановите новую копию и сверьте записи, появившиеся после переноса.

Если бот создаёт заказ, запишите идентификаторы бота и обновления вместе с заказом в одной транзакции. Ограничение уникальности этой пары защитит от второго заказа при повторной обработке. Сам ответ в чате всё ещё может продублироваться.

Если ваш Python-бот работает на Linux, получает сообщения через long polling и использует SQLite или обходится без базы, [проверьте условия переноса на VPS MOTSELL](https://motsell.com/ru/perenos-telegram-bota?utm_source=github&utm_medium=repository&utm_campaign=bot_restart_20261231&utm_content=pilot_ru). Согласуйте перенос до оплаты. Для заявки достаточно описания проекта без токена, паролей и файлов базы.
