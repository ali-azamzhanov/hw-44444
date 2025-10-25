# Product + Review API (Django + Django REST Framework)

Проект реализует модели `ProductModel`, `Product` и `Review` и API для управления ими.

## Что реализовано
- Модели:
  - ProductModel (серия/бренд)
  - Product (связь с ProductModel)
  - Review (FK → Product): user_name, text, rating (1-5), created_at
- CRUD для всех сущностей через DRF.
- ReviewViewSet реализован с помощью GenericViewSet + mixins.
- Вложенные маршруты для отзывов по продукту:
  - `GET /api/products/<product_pk>/reviews/` — список отзывов продукта
  - `POST /api/products/<product_pk>/reviews/` — создать отзыв для продукта
  - `GET /api/products/<product_pk>/reviews/<id>/` — детальный просмотр
  - `PUT/PATCH/DELETE` — редактирование/удаление отзыва
- `average_rating` вычисляется в ProductSerializer (среднее по отзывам), возвращается как поле с точностью до 2 знаков или `null` если отзывов нет.

## Установка и запуск
```bash
python -m venv .venv
# Linux/macOS
source .venv/bin/activate
# Windows PowerShell
.\.venv\Scripts\activate

pip install -r requirements.txt
python manage.py migrate
python manage.py createsuperuser  # опционально
python manage.py runserver
```

## Примеры
- Список продуктов:
```
curl http://127.0.0.1:8000/api/products/
```
- Список отзывов продукта (id=1):
```
curl http://127.0.0.1:8000/api/products/1/reviews/
```
- Добавить отзыв:
```
curl -X POST http://127.0.0.1:8000/api/products/1/reviews/ -H "Content-Type: application/json" -d '{"user_name":"Ivan","text":"Great","rating":5}'
```

