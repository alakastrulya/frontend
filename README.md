# Платформа услуг специалистов — React + Express

Веб-приложение, где пользователи заказывают услуги специалистов по категориям. Фронтенд на **React**, бэкенд — **Express**-сервер, данные хранятся в `db.json`.

## Роли

| Роль | Что может |
|---|---|
| **Пользователь** | регистрация, выбор специалиста, заказы (`/my-orders`), оценка |
| **Специалист** | профиль с резюме и аватаром, входящие заказы (`/orders`), смена статуса |
| **Модератор** | панель модерации (`/moderator`), скрытие отзывов |
| **Администратор** | категории: создание, изменение, удаление; активация специалистов (`/admin`) |

## Технологии

**Фронтенд:** React · React Router · Redux (`authReducer`, `ordersReducer`) · React Bootstrap · Recharts · Framer Motion · React Toastify

**Бэкенд:** Node.js · Express · Multer (загрузка аватаров и резюме) · bcryptjs (хеширование паролей) · CORS

## Структура

```
App.jsx                  # маршруты и доступ по ролям
Login.jsx, Register.jsx  # вход и регистрация
AdminPanel.jsx, AddCategory.jsx, UpdateCategory.jsx, DeleteCategory.jsx
ModeratorDashboard.jsx
Orders.jsx, UserOrders.jsx
AddPeople.jsx, UpdatePeople.jsx, DeletePeople.jsx   # специалисты
store.js, authReducer.js, ordersReducer.js           # Redux
Server/server.js         # Express API (порт 3001)
Server/hashPasswords.js  # хеширование паролей в db.json
db.json                  # данные: категории, услуги, специалисты, пользователи, заказы, отзывы
```

## API сервера (порт 3001)

`POST /login` · `POST /users` · `GET /specialists` · `POST/PUT /specialists` · `GET/POST /orders` · `POST /orders/:id/update-status` · `POST /orders/:id/rate-user` · `POST /admin/toggle-active/:id` · `POST /moderator/reviews/:id/toggle-hidden` и другие.

## Запуск

```bash
npm install
npm start        # одновременно сервер (3001) и клиент (3000)
```

Файлы лежат в корне, а не в `src/` и `public/`, как ждёт `react-scripts`. Перед запуском их нужно разложить по стандартной структуре Create React App.
