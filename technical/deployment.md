# Deployment Guide: AutoMarket Used

## Требования к окружению
| Компонент | Версия |
|-----------|--------|
| Python | 3.12 |
| Node.js | 20.x |
| PostgreSQL | 16.x |
| Docker | 24.x+ |

## Локальный запуск
### Шаг 1. Клонирование
```bash
git clone [https://github.com/example/automarket-used.git](https://github.com/example/automarket-used.git)
cd automarket-used

# Backend
pip install -r backend/requirements.txt
# Frontend
cd frontend && npm install

cp .env.example .env
# Заполнить .env (DATABASE_URL, REDIS_URL, S3_*, JWT_SECRET)

uvicorn backend.main:app --reload
# в отдельном терминале:
cd frontend && npm run dev

Шаг 5. Проверка

Открыть http://localhost:3000
Ожидаемый результат: Открывается главная страница каталога AutoMarket Used, доступны фильтры и карточки авто.

Запуск через Docker
docker-compose up -d