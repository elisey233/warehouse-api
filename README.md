# Warehouse API

REST API сервис для управления складскими запасами.

## 🚀 Функционал
- CRUD по товарам (Product)
- CRUD по складам (Warehouse)
- Перемещение товара между складами (transfer endpoint)
- Проверка остатков (Stock)
- Обработка ошибок с логированием

## 🛠️ Стек
Java 17 • Spring Boot • Spring Web • Spring Data JPA • H2 (in-memory) • Swagger (springdoc)

## ▶️ Запуск
- Сборка и запуск: `mvn spring-boot:run`
- Swagger UI: `http://localhost:8080/swagger-ui/index.html`
- H2 Console: `http://localhost:8080/h2-console` (JDBC URL: jdbc:h2:mem:warehouse)

## 📄 API (основные эндпоинты)
- `GET /api/products` - список продуктов
- `POST /api/products` - создать продукт
- `PUT /api/products/{id}` - обновить
- `DELETE /api/products/{id}` - удалить

- `GET /api/warehouses`
- `POST /api/warehouses`

- `GET /api/stocks`
- `POST /api/stocks` - создать/обновить запас (body: Stock JSON)
- `POST /api/stocks/transfer` - перемещение (body: { productId, fromWarehouseId, toWarehouseId, quantity })

## 🔧 Примечания
- Проект использует H2 in-memory БД для быстрой проверки. Для работы с PostgreSQL — раскомментируйте настройки в application.properties и установите PostgreSQL.
