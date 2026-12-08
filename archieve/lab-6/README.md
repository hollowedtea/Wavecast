# Лабораторна робота №6

**Тема.** Програмування на стороні сервера. REST API та обмін даними між
клієнтом і сервером.

API побудоване на ресурсах: `/tracks`, `/playlists`, `/comments`, `/profiles`,
`/saved-tracks`. Відповіді у JSON, стан не зберігається на сервері — клієнт
щоразу передає токен у заголовку `Authorization: Bearer`.

## Маршрути клієнта

`App.jsx:14-31` описує всі сторінки. Частина маршрутів рендериться без каркаса,
решта — всередині `Layout` із хедером, сайдбаром і плеєром:

```jsx
<Routes>
  <Route path="/login"    element={<Login />} />
  <Route path="/register" element={<Register />} />
  <Route path="/upload"   element={<Upload />} />
  <Route element={<Layout />}>
    <Route path="/"             element={<Home />} />
    <Route path="/search"       element={<Search />} />
    <Route path="/track"        element={<Track />} />
    <Route path="/playlist"     element={<Playlist />} />
    <Route path="/saved-tracks" element={<SavedTracks />} />
    <Route path="/account"      element={<Account />} />
    <Route path="/profile"      element={<Profile />} />
    <Route path="/profile/:id"  element={<Profile />} />
  </Route>
</Routes>
```

`main.jsx:8-17` обгортає застосунок у `BrowserRouter` і два провайдери
контексту — бібліотеку та плеєр.

## Ендпоінти

### Авторизація

| Метод | Шлях | Доступ | Опис |
|---|---|---|---|
| POST | `/api/register` | публічний | реєстрація, повертає токен і користувача |
| POST | `/api/login` | публічний | вхід |
| POST | `/api/logout` | токен | видалення сесії |
| GET | `/api/me` | токен | поточний користувач |

Обробка — `server.js:358-382`, логіка — `auth.js`.

### Треки

| Метод | Шлях | Доступ | Опис |
|---|---|---|---|
| GET | `/api/tracks` | публічний | усі треки, новіші першими |
| GET | `/api/tracks/:id` | публічний | один трек |
| POST | `/api/tracks/:id/play` | публічний | зарахувати прослуховування |
| DELETE | `/api/tracks/:id` | адміністратор | видалити трек разом із файлами |

`POST /api/tracks/:id/play` приймає `{ duration }` і повертає
`{ plays, counted, retry_after }`. Повторне зарахування блокується, доки не
мине тривалість треку (`server.js:403-452`).

### Коментарі

| Метод | Шлях | Доступ | Опис |
|---|---|---|---|
| GET | `/api/tracks/:id/comments` | публічний | останні 200 коментарів |
| POST | `/api/tracks/:id/comments` | токен | додати коментар, до 2000 символів |
| DELETE | `/api/comments/:id` | автор | видалити свій коментар |

Коди й перевірки — `server.js:479-555`.

### Пошук

| Метод | Шлях | Параметри | Опис |
|---|---|---|---|
| GET | `/api/search` | `q`, `limit` (1–100) | пошук по треках, профілях і плейлистах |

Пошук не залежить від регістру, розбиває запит на слова (до 10), екранує `%` і
`_` та повертає три масиви (`server.js:558-623`).

### Профілі та акаунт

| Метод | Шлях | Доступ | Опис |
|---|---|---|---|
| GET | `/api/profiles` | публічний | список профілів |
| GET | `/api/profiles/:id` | публічний | профіль, його треки й плейлисти |
| PUT | `/api/account` | токен | змінити нікнейм або аватар |
| POST | `/api/account/password` | токен | змінити пароль |

### Бібліотека

| Метод | Шлях | Доступ | Опис |
|---|---|---|---|
| GET | `/api/saved-tracks` | токен | збережені треки |
| POST | `/api/saved-tracks` | токен | зберегти трек |
| DELETE | `/api/saved-tracks?trackId=` | токен | прибрати трек |

### Плейлисти

| Метод | Шлях | Доступ | Опис |
|---|---|---|---|
| GET | `/api/playlists` | токен | власні плейлисти |
| POST | `/api/playlists` | токен | створити |
| GET | `/api/playlists/:id` | публічний | плейлист із треками |
| PUT | `/api/playlists/:id` | власник | змінити назву, опис, обкладинку |
| DELETE | `/api/playlists/:id` | власник | видалити |
| POST | `/api/playlists/:id/tracks` | власник | додати трек |
| DELETE | `/api/playlists/:id/tracks?trackId=` | власник | прибрати трек |

### Файли та статика

| Метод | Шлях | Доступ | Опис |
|---|---|---|---|
| POST | `/api/upload` | токен | аудіо й обкладинка в base64, метадані |
| POST | `/api/images` | токен | зберегти зображення |
| GET | `/music/*`, `/covers/*`, `/images/*` | публічний | файли з `backend/public` |
| GET | інші шляхи | публічний | `index.html` для React Router |

## Коди відповідей

`200` — успіх, `201` — створено, `204` — preflight, `400` — некоректні дані,
`401` — немає або прострочений токен, `403` — недостатньо прав, `404` — об'єкт
не знайдено. CORS дозволяє `Content-Type` та `Authorization`
(`server.js:65-78`).

## Приклади запитів

```bash
# реєстрація
curl -X POST http://localhost:10000/api/register \
  -H "Content-Type: application/json" \
  -d '{"email":"demo@example.com","username":"demo","password":"password123"}'

# вхід
curl -X POST http://localhost:10000/api/login \
  -H "Content-Type: application/json" \
  -d '{"email":"demo@example.com","password":"password123"}'

# стрічка
curl http://localhost:10000/api/tracks

# пошук
curl "http://localhost:10000/api/search?q=lofi&limit=10"

# коментар
curl -X POST http://localhost:10000/api/tracks/1/comments \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <TOKEN>" \
  -d '{"body":"Nice track!"}'
```

Приклад відповіді `GET /api/tracks`:

```json
{
  "tracks": [
    {
      "id": 12,
      "title": "Kilmer",
      "artist": "Yuu Miyashita",
      "profile_id": 3,
      "genre": "indie",
      "tags": "chill,guitar",
      "plays": 42,
      "duration": 214.5,
      "comment_count": 5,
      "cover": "/covers/1712345678_cover.jpg",
      "src": "/music/1712345678_track.mp3"
    }
  ]
}
```

## Сторінка, що працює через API

`Track.jsx` після відкриття `/track?id=…` робить три запити й оновлює сторінку
без перезавантаження (`Track.jsx:26-41`):

```jsx
api.track(id).then((data) => {
  setTrack(data.track);
  api.comments(id).then((r) => setComments(r.comments || []));
  if (data.track.profile_id) {
    api.profile(data.track.profile_id).then((p) => setMore(p.tracks));
  }
});
```

Додавання коментаря надсилає `POST` і локально оновлює список
(`Track.jsx:61-77`). Пошук звертається до `/api/search?q=…` (`Search.jsx:31`),
головна — до `/api/tracks` і `/api/profiles` паралельно (`Home.jsx:37-57`),
акаунт і бібліотека — до відповідних методів `api.js:27-68`.

## Чого бракує

- Усі маршрути зібрані в одному `server.js`. Вимога «принаймні три файли, що
  генерують дані» формально не виконана: `auth.js` і `db.js` — це шар даних, а
  не окремі route-модулі.
- Немає Swagger або OpenAPI-опису.
- Немає пагінації для `/api/tracks` і коментарів.
- Тіла запитів перевіряються вручну, без JSON Schema.
- Немає обмеження частоти для `/api/login` і `/api/register`.

Щоб закрити перші два пункти, достатньо винести маршрути у
`routes/auth.js`, `routes/tracks.js`, `routes/playlists.js` і додати
`openapi.yaml` зі сторінкою `/api/docs`.

## Як перевірити

```bash
cd backend
npm start

curl http://localhost:10000/api/tracks
```

Для захищених маршрутів спочатку виконати `register` або `login`, скопіювати
`token` і передати його в заголовку `Authorization`.

Файли `server.js`, `auth.js`, `db.js`, `Track.jsx` та `api.js` у каталогах
`lab-5` і `lab-6` однакові: це той самий код, описаний з різних боків. У lab-5
акцент на взаємодії клієнта й сервера та авторизації, у lab-6 — на REST API,
маршрутизації й форматі обміну даними.

## Висновок

Реалізовано REST API з ресурсними маршрутами, HTTP-дієсловами, кодами стану,
Bearer-авторизацією та JSON-обміном. Клієнтська маршрутизація побудована на
React Router, а сторінки `Track`, `Search`, `Home`, `Account` отримують і
надсилають дані через AJAX.
