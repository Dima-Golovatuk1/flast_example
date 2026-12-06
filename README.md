# Flask-SQLAlchemy: Шпаргалка


Детальнішу інформацію можна знайти в [офіційній документації Flask-SQLAlchemy](https://readthedocs.io).

---

## Швидкий старт

### 1. Встановлення
```bash
pip install Flask-SQLAlchemy
```

### 2. Базова конфігурація та створення моделі
У сучасних версіях (Flask-SQLAlchemy 3.1+ та SQLAlchemy 2.0+) використовується типізований декларативний підхід через `Mapped` та `mapped_column`:

```python
from datetime import datetime
from flask import Flask
from flask_sqlalchemy import SQLAlchemy
from sqlalchemy import String, Text, func
from sqlalchemy.orm import DeclarativeBase, Mapped, mapped_column

app = Flask(__name__)
# Підключення до локальної бази SQLite
app.config["SQLALCHEMY_DATABASE_URI"] = "sqlite:///project.db"

class Base(DeclarativeBase):
    pass

db = SQLAlchemy(app, model_class=Base)

# Опис таблиці у вигляді класу (моделі)
class User(db.Model):
    id: Mapped[int] = mapped_column(primary_key=True)
    username: Mapped[str] = mapped_column(String(50), unique=True, nullable=False)
    email: Mapped[str] = mapped_column(String(120))
    bio: Mapped[str | None] = mapped_column(Text)
    created_at: Mapped[datetime] = mapped_column(server_default=func.now())

# Створення таблиць у базі даних
with app.app_context():
    db.create_all()
```

---

## Основні типи даних

У сучасному синтаксисі SQLAlchemy 2.0 тип колонки часто визначається автоматично з анотації Python (`Mapped[...]`), але для точного налаштування (наприклад, обмеження довжини рядка) використовуються класи з модуля `sqlalchemy` або `db`.

| Тип у Python (`Mapped[...]`) | Тип у SQLAlchemy | Опис та призначення |
| :--- | :--- | :--- |
| `int` | `Integer` / `BigInteger` | Цілі числа. Використовується для ID, лічильників, кількості. |
| `str` | `String(length)` | Рядок фіксованої максимальної довжини (VARCHAR). Наприклад, `String(100)` для імені чи email. |
| `str` | `Text` | Довгий текст без жорсткого обмеження довжини. Підходить для статей, описів, коментарів. |
| `float` | `Float` | Числа з рухомою комою (наближені значення). |
| `Decimal` | `Numeric(precision, scale)` | Точні десяткові дроби. Обов'язково використовувати для грошей та фінансових розрахунків. |
| `bool` | `Boolean` | Логічне значення (`True` або `False`). Використовується для прапорців (наприклад, `is_active`). |
| `datetime` | `DateTime` | Дата та час (рік, місяць, день, години, хвилини, секунди). |
| `date` | `Date` | Тільки дата (рік, місяць, день), без часу. Наприклад, дата народження. |
| `bytes` | `LargeBinary` | Бінарні дані (наприклад, невеликі файли чи зображення). |
| `dict` / `list` | `JSON` | Зберігання структурованих даних у форматі JSON (підтримується більшістю сучасних БД). |
| `Optional[T]` або `T \| None` | *(параметр `nullable=True`)* | Дозволяє колонці приймати значення `NULL` (необов'язкове поле). |

---

## Основні CRUD-операції

### Створення (Create)
Додавання нового запису до сесії та збереження змін у базі:
```python
new_user = User(username="taras", email="taras@example.com")
db.session.add(new_user)
db.session.commit()
```

### Читання (Read)
Вибірка даних за допомогою нового синтаксису `db.select()`:
```python
# Отримати всіх користувачів
users = db.session.execute(db.select(User)).scalars().all()

# Знайти за ID
user = db.session.get(User, 1)

# Знайти за умовою
taras = db.session.execute(db.select(User).filter_by(username="taras")).scalar_one_or_none()
```

### Оновлення (Update)
Зміна атрибутів об'єкта та фіксація транзакції:
```python
user.email = "new_email@example.com"
db.session.commit()
```

### Видалення (Delete)
Вилучення об'єкта з бази:
```python
db.session.delete(user)
db.session.commit()
```

---

## Ключові переваги використання

* **Прив'язка до контексту.** Сесія створюється для кожного запиту і закривається автоматично після його завершення.
* **Незалежність від СУБД.** Для переходу з SQLite на PostgreSQL або MySQL достатньо змінити рядок `SQLALCHEMY_DATABASE_URI` та встановити відповідний драйвер.
* **Пагінація.** Вбудований метод `db.paginate()` дозволяє легко розбивати великі результати запитів на сторінки.
