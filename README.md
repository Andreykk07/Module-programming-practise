# Module-programming-practise

Взаємодія з AI
Промпт: "Напиши оптимальний multi-stage Dockerfile для Express застосунку (порт 3000), де фінальний образ не містить devDependencies і запускається не від root. Також створи docker-compose.yml з цим сервісом та базою даних PostgreSQL із налаштованим healthcheck та збереженням даних через volume."

Аналіз відповіді AI:

Що прийнято: Структура розподілу образів на builder та production етап, використання базового образу node:20-alpine.

Що виправлено вручну: AI використав команду RUN npm install у фінальному стейджі, що могло призвести до випадкового встановлення новіших версій пакетів. Я замінив це на npm ci --only=production для строгої відповідності package-lock.json. Також у docker-compose було додано умову condition: service_healthy для depends_on, щоб Express не падав під час старту, поки база даних ще піднімається.
