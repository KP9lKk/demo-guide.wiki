# Простое руководство: как спроектировать свою базу данных на PostgreSQL

---

## 1. Что такое база данных

База — это набор **таблиц**. Каждая таблица — как лист Excel: есть **столбцы** (что храним) и **строки** (конкретные записи).

Пример таблицы `students`:

| student_id | full_name | group_name |
|---|---|---|
| 1 | Иванов Иван | ИС-21 |
| 2 | Петров Пётр | ИС-21 |

---

## 2. Главные правила

1. У каждой таблицы должен быть **первичный ключ** — уникальный номер строки.
2. Если таблица ссылается на другую — используем **внешний ключ**.
3. Сначала создаём таблицы-справочники, потом основные.

### Первичный ключ (PRIMARY KEY)
Уникальный id строки. Пишется так:
```sql
student_id INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY
```
Значение выдаётся автоматически: 1, 2, 3… Просто не указывайте его при вставке данных.

### Внешний ключ (FOREIGN KEY)
Ссылка на id из другой таблицы:
```sql
group_id INTEGER REFERENCES groups(group_id)
```
Нельзя вставить `group_id = 5`, если группы с таким id не существует.

---

## 3. Как проектировать: 4 шага

**Шаг 1. Выпишите сущности.**
Например, для магазина: товары, заказы, клиенты, категории.

**Шаг 2. Для каждой сущности — таблица.** В таблице только те поля, которые её описывают.

**Шаг 3. Выделите справочники.** Если поле имеет небольшой фиксированный набор значений (категория, статус, тип) — вынесите в отдельную таблицу.

**Шаг 4. Расставьте связи.** Где ссылка на другую сущность — внешний ключ.

---

## 4. Основные типы данных

| Тип | Для чего |
|---|---|
| `INTEGER` | целые числа (id, количество) |
| `VARCHAR(n)` | строки до n символов (имя, адрес) |
| `NUMERIC(10,2)` | деньги (цена: 10 цифр, 2 после запятой) |
| `DATE` | дата |
| `BOOLEAN` | да / нет |

**Ограничения:**
- `NOT NULL` — поле обязательно;
- `UNIQUE` — значения не повторяются (например, email);
- `DEFAULT 0` — значение по умолчанию;
- `CHECK (price >= 0)` — проверка.

---

## 5. Синтаксис создания таблицы

```sql
CREATE TABLE имя (
    столбец  ТИП  ОГРАНИЧЕНИЯ,
    ...
);
```

**Пример:**
```sql
CREATE TABLE students (
    student_id INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    full_name  VARCHAR(200) NOT NULL,
    email      VARCHAR(100) UNIQUE,
    group_id   INTEGER REFERENCES groups(group_id)
);
```

---

## 6. Три вида связи

### 6.1. Один-ко-многим (1 : N) — самая частая

Одна запись в таблице A связана с несколькими записями в таблице B, но каждая запись в B — только с одной записью в A.

**Пример 1: Группа и студенты.**
Одна группа — много студентов. У каждого студента — ровно одна группа.

```sql
CREATE TABLE groups (
    group_id   INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    group_name VARCHAR(50) NOT NULL UNIQUE
);

CREATE TABLE students (
    student_id INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    full_name  VARCHAR(200) NOT NULL,
    group_id   INTEGER NOT NULL REFERENCES groups(group_id)
);
```
Внешний ключ `group_id` стоит в таблице **«многие»** (у студентов).

**Пример 2: Автор и книги.**
Один автор — много книг. У каждой книги — один автор.

```sql
CREATE TABLE authors (
    author_id INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    full_name VARCHAR(200) NOT NULL
);

CREATE TABLE books (
    book_id   INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    title     VARCHAR(200) NOT NULL,
    author_id INTEGER NOT NULL REFERENCES authors(author_id)
);
```
Внешний ключ `author_id` — в таблице **«многие»** (у книг).

**Пример 3: Клиент и заказы.**
Один клиент — много заказов. У каждого заказа — один клиент.

```sql
CREATE TABLE customers (
    customer_id INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    full_name   VARCHAR(200) NOT NULL
);

CREATE TABLE orders (
    order_id    INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    order_date  DATE NOT NULL,
    customer_id INTEGER NOT NULL REFERENCES customers(customer_id)
);
```
Внешний ключ `customer_id` — в таблице **«многие»** (у заказов).

**Правило:** внешний ключ всегда ставится на стороне «многие».

### 6.2. Многие-ко-многим (N : M)

Студенты и курсы: один студент на многих курсах, на курсе много студентов. Одна таблица не может хранить такую связь — нужна **промежуточная таблица**.

```sql
CREATE TABLE enrollments (
    enrollment_id INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    student_id    INTEGER NOT NULL REFERENCES students(student_id),
    course_id     INTEGER NOT NULL REFERENCES courses(course_id),
    grade         INTEGER
);
```
Промежуточная таблица `enrollments` содержит **два внешних ключа** — на обе стороны связи.

### 6.3. Один-к-одному (1 : 1)

Редко нужна. Обычно такие данные просто хранят в одной таблице. Если всё-таки нужно — внешний ключ с ограничением `UNIQUE`.

---

## 7. Порядок создания

Сначала **родители**, потом **дети** (таблицы, которые на них ссылаются).

Правильный порядок для магазина:
1. Справочники: `categories`, `statuses`, `roles`.
2. Основные: `users`, `products`.
3. Зависимые: `orders`.
4. Связующие: `order_items`.

При удалении — **обратный** порядок.

---

## 8. Как заполнять и читать данные

**Вставить строку:**
```sql
INSERT INTO students (full_name, email, group_id)
VALUES ('Иванов Иван', 'ivanov@mail.ru', 1);
```
`student_id` не указываем — он подставится сам.

**Выбрать всё:**
```sql
SELECT * FROM students;
```

**С условием:**
```sql
SELECT * FROM students WHERE group_id = 1;
```

**Соединить две таблицы:**
```sql
SELECT s.full_name, g.group_name
FROM students s
JOIN groups g ON s.group_id = g.group_id;
```

---

## 9. Пример: готовая маленькая БД «Библиотека»

Разберём по шагам.

**Шаг 1. Сущности:** книги, авторы, читатели, выдачи.

**Шаг 2. Справочники:** жанры.

**Шаг 3. Скрипт:**

```sql
-- Подключение
-- CREATE DATABASE library;
-- \c library

-- Справочник
CREATE TABLE genres (
    genre_id   INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    genre_name VARCHAR(50) NOT NULL UNIQUE
);

-- Авторы
CREATE TABLE authors (
    author_id INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    full_name VARCHAR(200) NOT NULL
);

-- Читатели
CREATE TABLE readers (
    reader_id   INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    full_name   VARCHAR(200) NOT NULL,
    phone       VARCHAR(20) UNIQUE,
    email       VARCHAR(100) NOT NULL UNIQUE
);

-- Книги (ссылается на жанр — связь 1:N)
CREATE TABLE books (
    book_id   INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    title     VARCHAR(200) NOT NULL,
    year      INTEGER CHECK (year >= 1500),
    genre_id  INTEGER NOT NULL REFERENCES genres(genre_id)
);

-- Связь книга-автор (многие-ко-многим)
CREATE TABLE book_authors (
    book_id   INTEGER NOT NULL REFERENCES books(book_id) ON DELETE CASCADE,
    author_id INTEGER NOT NULL REFERENCES authors(author_id),
    PRIMARY KEY (book_id, author_id)
);

-- Выдачи книг (читатель и книга — связи 1:N)
CREATE TABLE loans (
    loan_id     INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    book_id     INTEGER NOT NULL REFERENCES books(book_id),
    reader_id   INTEGER NOT NULL REFERENCES readers(reader_id),
    loan_date   DATE NOT NULL DEFAULT CURRENT_DATE,
    return_date DATE,
    CHECK (return_date IS NULL OR return_date >= loan_date)
);
```

**Шаг 4. Заполнение:**
```sql
INSERT INTO genres (genre_name) VALUES ('Фантастика'), ('Роман'), ('Детектив');
INSERT INTO authors (full_name) VALUES ('Толстой Л.Н.'), ('Булгаков М.А.');
INSERT INTO books (title, year, genre_id) VALUES
    ('Война и мир', 1869, 2),
    ('Мастер и Маргарита', 1967, 2);

INSERT INTO book_authors (book_id, author_id) VALUES (1, 1), (2, 2);

INSERT INTO readers (full_name, phone, email) VALUES
    ('Сидоров А.А.', '+79001234567', 'sidorov@mail.ru');

INSERT INTO loans (book_id, reader_id) VALUES (1, 1);
```

**Шаг 5. Проверка:**
```sql
SELECT b.title, a.full_name AS author, g.genre_name
FROM books b
JOIN book_authors ba ON ba.book_id = b.book_id
JOIN authors a       ON a.author_id = ba.author_id
JOIN genres g        ON g.genre_id = b.genre_id;
```

---

## 10. Типичные ошибки

| Ошибка | Как исправить |
|---|---|
| Нет `PRIMARY KEY` | Добавить `id INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY` |
| Ссылка на несуществующую таблицу | Создавать родителей раньше детей |
| Вставил `id` вручную | Не указывать его в `INSERT` |
| Строка вместо числа для денег | Использовать `NUMERIC(10,2)` |
| Хранение статуса как текста | Вынести в справочник + `REFERENCES` |
| Забыл `ON DELETE CASCADE` в промежуточной таблице | Добавить, если дочерние записи не нужны без родителя |
| Внешний ключ поставил не на сторону «многие» | В связи 1:N `REFERENCES` пишется в таблице «многие» |

---

**Итог.** Чтобы спроектировать небольшую БД:
1. Выпишите сущности.
2. Сделайте по таблице на каждую.
3. Вынесите справочники.
4. Определите связи: 1:N — внешний ключ в «многих», N:M — промежуточная таблица.
5. Расставьте `PRIMARY KEY` и `REFERENCES`.
6. Создавайте в правильном порядке, заполните тестовыми данными, проверьте `JOIN`-запросом.