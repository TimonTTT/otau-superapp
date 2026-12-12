# API-контракт (черновик)
Абла фиксирует фактические схемы перед подключением UI. JSON, идентификаторы UUID, суммы в целых тиынах, валюта KZT, даты ISO 8601. Ошибки: {error:{code,message}}. Не возвращать секреты.
GET /api/listings — фильтры city, maxPrice, petsAllowed, householdType; массив карточек.
POST /api/households — создание дома; POST /api/bills — счёт и доли; POST /api/payments/confirm — billShareId и ключ идемпотентности; GET/POST /api/messages — сообщения разрешённого чата.
POST /api/assistant — message и идентификатор контекста; ответ с текстом и безопасными структурированными действиями. Точный контракт согласовать перед реализацией.
