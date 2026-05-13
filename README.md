Автобуска Станица — Систем за резервација на билети

Веб апликација за управување со резервации на билети за автобуска станица, изградена со **Notepad++ / IntelliJ Light** естетика.

---

##  Структура

```
avtobuska-app/
├── avtobuska-rezervacii.html     # Frontend (HTML/CSS/JS)
└── bus-backend/
    ├── server.js                 # Express сервер
    ├── seed.js                   # Иницијални податоци
    ├── middleware/
    │   └── auth.js               # JWT автентикација
    ├── models/
    │   ├── BusRoute.js           # Линии
    │   ├── Bus.js                # Возила
    │   ├── Departure.js          # Поласоци
    │   ├── Booking.js            # Резервации
    │   ├── Ticket.js             # Билети
    │   ├── Passenger.js          # Патници
    │   ├── Payment.js            # Плаќања
    │   └── User.js               # Корисници
    └── routes/
        ├── auth.js
        ├── busRoutes.js
        ├── buses.js
        ├── departures.js
        ├── bookings.js
        ├── tickets.js
        ├── passengers.js
        └── payments.js
```

---

## ⚙️ Инсталација

### Backend

```bash
cd bus-backend
npm install
```

Создај `.env` фајл:

```env
MONGODB_URI=mongodb://localhost:27017/bus_station
JWT_SECRET=твоја_тајна_лозинка
PORT=5000
```


Внеси тест податоци:
```bash
node seed.js
```

Стартај го серверот:

```bash
npm start
# или за development:
npm run dev
```

### Frontend

 `avtobuska-rezervacii.html`.

---

##  Логин (тест)

| Корисник | Лозинка  | Улога  |
|----------|----------|--------|
| admin    | admin123 | Admin  |
| agent1   | agent123 | Agent  |

---

##  API Рути

| Метод | Рута | Опис |
|-------|------|------|
| POST | `/api/auth/login` | Логин |
| GET | `/api/routes` | Сите линии |
| GET | `/api/departures?date=` | Поласоци по датум |
| GET | `/api/bookings` | Сите резервации |
| POST | `/api/bookings` | Нова резервација |
| DELETE | `/api/bookings/:id` | Откажи резервација |
| GET | `/api/tickets` | Сите билети |
| GET | `/api/buses` | Возила |
| GET | `/api/passengers` | Патници |
| GET | `/api/payments/summary` | Вкупен приход |

---

## Технологии

- **Frontend:** HTML, CSS, JavaScript (Vanilla)
- **Backend:** Node.js, Express.js
- **База:** MongoDB + Mongoose
- **Автентикација:** JWT

---

##  Автор

**jordandebarmaalo** — [github.com/jordandebarmaalo](https://github.com/jordandebarmaalo)
