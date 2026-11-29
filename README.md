# OMNIS · Задачи — Mini App

Страница Mini App бота @omnistasks_bot. Публикуется через GitHub Pages:
https://sardormusaev-max.github.io/omnis-tasks-app/

- Только статическая страница (`index.html`): ни ключей, ни данных. Все данные — через API
  `https://pdtgvrpqgyiqrhrkqcyx.supabase.co/functions/v1/app` с проверкой подписи Telegram (initData).
- Без подписи Telegram страница ничего не показывает.
- Код API и бота — приватный репозиторий `sardormusaev-max/omnis-tasks`.
- Открыть задачу напрямую: `?t=<номер>`.
