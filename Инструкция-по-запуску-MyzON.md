# 1. Требования
- Node.js 16+;
- MySQL 8.0+;
- Любой браузер (Chrome, Firefox, Edge).

# 2. Установка и запуск
## 2.1) Клонирование репозитория
git clone https://github.com/Vildan2912/MusicWebSite.git
cd MusicWebSite 

## 2.2) Настройка backend
cd backend
npm install express cors mysql2 jsonwebtoken bcryptjs multer dotenv
node server.js
При успехе:
Server listening on port 3000
Successfully connected to DB

## 2.3) Настройка frontend
### Вариант 1: VS Code Live Server (рекомендуется)
1.	Открыть папку frontend в VS Code
2.	Нажать правой кнопкой на index.html
3.	Выбрать "Open with Live Server"
4.	Откроется http://127.0.0.1:5500/

### Вариант 2: Через браузер (без Live Server)
Открыть любой браузер (Chrome, Firefox, Edge, Yandex)
В адресной строке ввести путь к файлу:
Для главной страницы: D:\...\MusicWebSite\frontend\index.html
Или через файловый менеджер дважды кликнуть на index.html

⚠️ Внимание: При открытии через файловую систему (без Live Server) могут не работать некоторые функции (CORS, API запросы). Рекомендуется использовать Live Server.

### Вариант 3: Вручную через терминал
cd frontend
npx live-server --port=5500

# 3. Проверка функций
Страница	  Файл
Регистрация	  pages/register.html

Вход	          pages/login.html

Каталог	          pages/music.html

Плейлисты	  pages/listener-cabinet.html

Кабинет артиста	  нужна роль artist

Админ-панель	  нужна роль admin → admin-panel.html

# 4. Тестовые входы
Админ: admin@myzon.com / admin123

Артист: andrianova@yandex.ru / lovemusic100

Слушатель: admin@myzon.com / admin123

# 5. Частые проблемы
Cannot find module => запусти npm install в backend

Ошибка БД => проверь .env (DB_NAME, DB_USER, DB_PASSWORD)

404 API => убедись, что сервер запущен

Нет кнопки входа => расскомментируй const API_URL в js/auth.js
