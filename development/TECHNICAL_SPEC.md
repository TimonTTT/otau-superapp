# ТЗ для Аблы и Claude
Инициализировать Next.js + TypeScript в корне, не удаляя документацию. Использовать package-lock или другой единый lockfile; документировать npm run dev/build/lint. .env.example без ключей.
Модели: profiles, listings, household, household_members, conversations, messages, bills, bill_shares, payment_events, shopping_items. Схема уточняется миграциями. RLS: доступ только к своим домам/чатам; владелец редактирует свои объявления.
API (предварительно): GET /api/listings, POST /api/households, GET/POST /api/messages, POST /api/bills, POST /api/payments/confirm, POST /api/assistant. Уточнить тела/ответы и ошибки в docs/API.md.
Платёж: аренда делится по долям с точным округлением, сумма долей равна сумме счёта; участники отдельно разрешают автоплатёж. Mock подтверждение идемпотентно, обновляет статус, передаёт событие mock 1С. Без реальных денег.
AI tools: searchListings, findRoommates, calculateSplit, getHouseholdBills, addShoppingItem (с разрешением пользователя). Платёж только через интерфейс подтверждения; проверять авторизацию и входные данные сервером.
Демо: фиксированные объявления, дом и участники; режим mock явно подписан. Проверить поиск, доступ к чужому дому, повтор платежа, округление, недоступность AI и мобильную сборку.
