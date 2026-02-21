# Exam Prep Hub — Express + PostgreSQL (JWT Auth + Exam Prep)

Учебный итоговый проект по **HTML / CSS / JavaScript** (Малая академия программисты).  
Тема: подготовка к экзаменам **IELTS / TOEFL / SAT**.  
Проект включает регистрацию/вход (JWT), работу с **PostgreSQL (pgAdmin)**, тест-тренажёр на вопросах из БД, CRUD материалов и словарных карточек.  
Фронтенд лежит в `public/` и раздаётся через `express.static("public")`, поэтому **CORS не нужен**.

---

## Возможности

### 1) Авторизация (JWT)
- Регистрация пользователя
- Вход и получение JWT-токена
- Профиль текущего пользователя: `GET /api/userus/me`

### 2) Тест-тренажёр (вопросы из PostgreSQL)
- Загрузка случайных вопросов по экзамену (IELTS/TOEFL/SAT)
- Прохождение теста (выбор ответа/пропуск)
- Сохранение результата в БД (attempts)

### 3) Материалы (CRUD)
- Создание / редактирование / удаление материалов
- Поиск и фильтрация (exam/category + строка поиска)
- Видимость: `public` и `private`

### 4) Словарь (Flashcards CRUD)
- CRUD карточек слов
- Поиск по слову/значению
- Внешний Dictionary API (fetch) для определения слова

### 5) Админка (роль admin)
- CRUD вопросов для тестов (таблица `questions`)
- Доступ только пользователям с ролью `admin` (роль ставится через pgAdmin)

### 6) PostgreSQL
- `updated_at` обновляется автоматически через **trigger** (materials/flashcards/questions)

---

## Соответствие критериям (12/12)

- ✅ **6+ страниц** (index/auth/tests/materials/vocabulary/profile/admin)  
- ✅ Семантика HTML (`header/nav/main/section/...`)  
- ✅ Адаптив (mobile/tablet/desktop), Flex/Grid, UI-состояния  
- ✅ **6+ JS сценариев** (auth, guard, тест, results, CRUD, search/filter, модалки, Dictionary API)  
- ✅ `fetch`, `async/await`, `try/catch`, loading/error  
- ✅ **LocalStorage** (JWT token + preferences)  
- ✅ GitHub (структура репо, осмысленные коммиты) + README + презентация

---

## Стек

- **Backend:** Node.js, Express
- **DB:** PostgreSQL
- **Auth:** JWT (`jsonwebtoken`), пароль через `bcrypt`
- **Frontend:** HTML / CSS / JS (без фреймворков)
- **Client storage:** LocalStorage

---

## Структура проекта


exam-prep-hub/
index.js
db.js
package.json
middleware/
auth.js
adminOnly.js
routes/
userus.routes.js
questions.routes.js
materials.routes.js
flashcards.routes.js
attempts.routes.js
public/
index.html
auth.html
tests.html
materials.html
vocabulary.html
profile.html
admin.html
styles.css
app.js
api.js
ui.js
auth.js
tests.js
materials.js
vocabulary.js
profile.js
admin.js


---

## Установка и запуск

### 1) Установить зависимости
```bash
npm i
2) PostgreSQL: база и таблицы (через pgAdmin)

Создай базу:

CREATE DATABASE examdb;

Подключись к examdb и выполни:

CREATE EXTENSION IF NOT EXISTS citext;

CREATE TABLE IF NOT EXISTS users (
  id SERIAL PRIMARY KEY,
  email CITEXT UNIQUE NOT NULL,
  password_hash TEXT NOT NULL,
  name TEXT NOT NULL,
  role TEXT NOT NULL DEFAULT 'student' CHECK (role IN ('student','admin')),
  created_at TIMESTAMP NOT NULL DEFAULT NOW()
);

CREATE TABLE IF NOT EXISTS materials (
  id SERIAL PRIMARY KEY,
  exam TEXT NOT NULL CHECK (exam IN ('IELTS','TOEFL','SAT')),
  category TEXT NOT NULL,
  title TEXT NOT NULL,
  content TEXT DEFAULT '',
  url TEXT DEFAULT '',
  visibility TEXT NOT NULL DEFAULT 'private' CHECK (visibility IN ('private','public')),
  owner_id INT NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  created_at TIMESTAMP NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMP NOT NULL DEFAULT NOW()
);

CREATE TABLE IF NOT EXISTS flashcards (
  id SERIAL PRIMARY KEY,
  word TEXT NOT NULL,
  meaning TEXT DEFAULT '',
  example TEXT DEFAULT '',
  owner_id INT NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  created_at TIMESTAMP NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMP NOT NULL DEFAULT NOW()
);

CREATE TABLE IF NOT EXISTS attempts (
  id SERIAL PRIMARY KEY,
  exam TEXT NOT NULL CHECK (exam IN ('IELTS','TOEFL','SAT')),
  score INT NOT NULL CHECK (score >= 0),
  total INT NOT NULL CHECK (total > 0),
  percent INT NOT NULL CHECK (percent >= 0 AND percent <= 100),
  duration_sec INT NOT NULL DEFAULT 0,
  owner_id INT NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  created_at TIMESTAMP NOT NULL DEFAULT NOW()
);

CREATE TABLE IF NOT EXISTS questions (
  id SERIAL PRIMARY KEY,
  exam TEXT NOT NULL CHECK (exam IN ('IELTS','TOEFL','SAT')),
  section TEXT NOT NULL,
  prompt TEXT NOT NULL,
  a TEXT NOT NULL,
  b TEXT NOT NULL,
  c TEXT NOT NULL,
  d TEXT NOT NULL,
  correct CHAR(1) NOT NULL CHECK (correct IN ('A','B','C','D')),
  explanation TEXT DEFAULT '',
  visibility TEXT NOT NULL DEFAULT 'public' CHECK (visibility IN ('public','private')),
  owner_id INT NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  created_at TIMESTAMP NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMP NOT NULL DEFAULT NOW()
);

CREATE OR REPLACE FUNCTION set_updated_at()
RETURNS TRIGGER AS $$
BEGIN
  NEW.updated_at = NOW();
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

DROP TRIGGER IF EXISTS trg_materials_updated_at ON materials;
CREATE TRIGGER trg_materials_updated_at
BEFORE UPDATE ON materials
FOR EACH ROW EXECUTE FUNCTION set_updated_at();

DROP TRIGGER IF EXISTS trg_flashcards_updated_at ON flashcards;
CREATE TRIGGER trg_flashcards_updated_at
BEFORE UPDATE ON flashcards
FOR EACH ROW EXECUTE FUNCTION set_updated_at();

DROP TRIGGER IF EXISTS trg_questions_updated_at ON questions;
CREATE TRIGGER trg_questions_updated_at
BEFORE UPDATE ON questions
FOR EACH ROW EXECUTE FUNCTION set_updated_at();

Если citext не создаётся — замени email CITEXT на email TEXT.

3) Настройка подключения к базе (db.js)

Проверь параметры подключения:

const pool = new Pool({
  user: "postgres",
  password: "123",     // твой пароль
  host: "localhost",
  port: 5432,
  database: "examdb",
});
4) Запуск сервера
node index.js

Открыть:

http://localhost:3000

Проверка:

http://localhost:3000/health
 → {"ok":true}

Как сделать доступ к админке

Зарегистрируй пользователя в auth.html

В pgAdmin выполни:

UPDATE users SET role='admin' WHERE email='твой_email';

Перезайди в аккаунт — откроется admin.html

API (эндпоинты)

Важно: в проекте используется путь userus вместо users.

Auth

POST /api/userus/register

POST /api/userus/login

GET /api/userus/me (нужен токен)

Questions

GET /api/questions?exam=IELTS&limit=8 (нужен токен)

GET /api/questions/all (admin only)

POST /api/questions (admin only)

DELETE /api/questions/:id (admin only)

Materials (нужен токен)

GET /api/materials?q=&exam=&category=

POST /api/materials

PUT /api/materials/:id

DELETE /api/materials/:id

Flashcards (нужен токен)

GET /api/flashcards?q=

POST /api/flashcards

PUT /api/flashcards/:id

DELETE /api/flashcards/:id

Attempts (нужен токен)

GET /api/attempts

POST /api/attempts

Примеры запросов
Регистрация

POST /api/userus/register

{
  "email": "a@a.com",
  "password": "1234",
  "name": "Alex"
}
Логин

POST /api/userus/login

{
  "email": "a@a.com",
  "password": "1234"
}

В ответ приходит token. Его нужно передавать:

Authorization: Bearer <token>
LocalStorage

На клиенте сохраняется:

exam_token — JWT токен

exam_prefs — настройки (например последний экзамен)

Частые ошибки
Cannot find module ...

Файл не создан или не в той папке

На Windows часто бывает *.js.txt — включи расширения файлов

EADDRINUSE :3000

Порт занят. Поменяй порт или закрой процесс, который занял 3000.

password authentication failed

Неверный пароль/логин в db.js.

relation "users" does not exist

Таблицы не созданы в нужной базе (выполни SQL внутри examdb).

Автор

Автор: (впиши своё имя)
