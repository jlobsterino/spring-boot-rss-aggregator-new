# spring-boot-rss-aggregator

REST API сервис на Spring Boot для агрегации новостей из RSS-лент. Периодически опрашивает настроенные источники, нормализует записи и предоставляет единый HTTP-интерфейс для клиентов.

## Описание

Сервис подписывается на произвольный набор RSS/Atom-лент, сохраняет статьи в базу данных и отдаёт их через REST API с поддержкой фильтрации по источнику, дате и ключевым словам. Обновление лент происходит по расписанию через Spring Integration.

Покрытие бизнес-логики юнит-тестами — >80% (JUnit 5 + Mockito). Сервис упакован в Docker-контейнер и готов к деплою.

## Стек технологий

- **Java 17**
- **Spring Boot 3** — основной фреймворк
- **Spring Integration** — планировщик опроса RSS
- **Spring Security** — базовая аутентификация для API
- **Spring Data MongoDB** — хранение статей
- **Flapdoodle Embedded MongoDB** — MongoDB для тестов
- **Maven**
- **Docker**

## Быстрый старт

### Требования

- Java 17+
- Maven 3.8+
- Docker (опционально)

### Сборка

```bash
git clone https://github.com/jlobsterino/spring-boot-rss-aggregator-new.git
cd spring-boot-rss-aggregator
mvn clean package
```

### Запуск

```bash
mvn spring-boot:run
```

Или через Docker:

```bash
docker build -t rss-aggregator .
docker run -p 8080:8080 rss-aggregator
```

### Запуск тестов

```bash
mvn test
```

## API

После запуска сервис доступен на `http://localhost:8080`.

| Метод | Endpoint | Описание |
|---|---|---|
| `GET` | `/api/articles` | Список всех статей |
| `GET` | `/api/articles?source=lenta` | Фильтр по источнику |
| `GET` | `/api/articles?q=технологии` | Поиск по ключевым словам |
| `GET` | `/api/feeds` | Список подключённых RSS-лент |
| `POST` | `/api/feeds` | Добавить новую RSS-ленту |
| `DELETE`| `/api/feeds/{id}` | Удалить ленту |

## Конфигурация

В `src/main/resources/application.yml`:

```yaml
rss:
  feeds:
    - name: lenta
      url: https://lenta.ru/rss/news
    - name: habr
      url: https://habr.com/ru/rss/articles/
  poll-interval: 600000   # интервал опроса в мс (10 минут)

spring:
  data:
    mongodb:
      uri: mongodb://localhost:27017/rss_db
```

## Структура проекта

```
src/
├── main/java/com/rss/
│   ├── controller/
│   │   └── ArticleController.java    # REST-эндпоинты
│   ├── service/
│   │   ├── FeedService.java          # Логика опроса RSS
│   │   └── ArticleService.java       # Бизнес-логика статей
│   ├── model/
│   │   ├── Article.java
│   │   └── Feed.java
│   └── repository/
│       └── ArticleRepository.java    # Spring Data MongoDB
└── test/java/com/rss/
    ├── FeedServiceTest.java
    └── ArticleControllerTest.java
```

## Лицензия

Apache License 2.0
