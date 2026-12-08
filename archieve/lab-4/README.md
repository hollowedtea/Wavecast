# Лабораторна робота №4

**Тема.** Програмування на стороні клієнта. React та віртуальна DOM. AJAX та
асинхронне програмування.

Замість віджета погоди в проєкті зроблено музичний віджет: плеєр із чергою та
візуалізацією звукової хвилі. Дані надходять із власного REST API через `fetch`.

## Файли

| Файл | Роль |
|---|---|
| `api.js` | обгортка над `fetch`: базовий URL, JSON, токен, єдина обробка помилок |
| `Home.jsx` | головна сторінка: стрічка, рекомендований виконавець, історія |
| `Search.jsx` | пошук треків, профілів і плейлистів за запитом із URL |
| `Waveform.jsx` | завантаження аудіо, декодування, малювання хвилі на `canvas` |
| `PlayerContext.jsx` | стан плеєра: черга, відтворення, прогрес, гучність, історія |

## Запити до сервера

Усі звернення йдуть через один модуль (`archieve/lab-4/api.js:7-18`):

```js
async function request(path, options = {}) {
  const headers = { 'Content-Type': 'application/json', ...options.headers };
  const token = localStorage.getItem('wavecast_token');
  if (token) headers.Authorization = 'Bearer ' + token;

  const res = await fetch(API_BASE + path, { ...options, headers });
  const data = await res.json().catch(() => ({}));

  if (!res.ok) throw new Error(data.error || 'Request failed');
  return data;
}
```

Токен додається в одному місці, HTTP-помилка перетворюється на `Error` із
текстом сервера, а некоректний JSON не валить застосунок. Далі методи
згруповані в об'єкт `api` (`api.js:27-68`): авторизація, треки, коментарі,
завантаження, профілі, бібліотека, плейлисти.

## Головна сторінка

Два незалежні запити виконуються паралельно (`Home.jsx:37-57`):

```jsx
Promise.all([api.tracks(), api.profiles()])
  .then(([tracksRes, profilesRes]) => {
    setTracks(tracksRes?.tracks || []);
    const randomProfile = profilesRes.profiles[Math.floor(Math.random() * profilesRes.profiles.length)];
    setRecommendedArtist({ id: randomProfile.id, name: randomProfile.name, avatar: randomProfile.avatar || '' });
  })
  .catch(() => setTracks([]));
```

Якщо один із запитів падає, сторінка залишається в робочому стані з порожньою
стрічкою. Привітання й опис залежать від часу доби: `getDayPeriod()` повертає
`morning`, `afternoon`, `evening` або `night`
(`wavecast/src/lib/homeMessages.js:34-46`), а `Home.jsx:22-35` раз на хвилину
перевіряє, чи не змінився період, і оновлює текст.

## Пошук

Запит залежить від параметра `?q=` і від дій користувача
(`Search.jsx:20-47`):

```jsx
const requestRef = useRef(0);

const doSearch = (q) => {
  const term = (q || '').trim();
  const requestId = ++requestRef.current;

  if (!term) { setTracks([]); setProfiles([]); setPlaylists([]); setSearched(false); return; }

  api.search(term, 20)
    .then((data) => {
      if (requestRef.current !== requestId) return;
      setTracks(data.tracks || []);
      setProfiles(data.profiles || []);
      setPlaylists(data.playlists || []);
      setSearched(true);
    })
    .catch(() => { /* порожні результати, searched = true */ });
};

useEffect(() => { doSearch(urlQuery); }, [urlQuery]);
```

`requestRef` відсікає застарілі відповіді: якщо користувач встиг ввести новий
запит, результат попереднього ігнорується. Результати розбиті на три блоки —
треки, профілі, плейлисти.

## Візуалізація хвилі

`Waveform.jsx` завантажує аудіо й декодує його через Web Audio API
(`Waveform.jsx:46-60`):

```js
const res = await fetch(url);
const buffer = await res.arrayBuffer();
const context = new AudioCtx();
const decoded = await context.decodeAudioData(buffer);
```

Далі з вибірки рахуються 96 стовпчиків: середня гучність (RMS) і короткі піки
(`Waveform.jsx:64-88`). Результат кешується в `localStorage` і в `Map`, тому
повторні рендери вже не роблять запит (`Waveform.jsx:25-29,36-44,89`).
Малювання — на `canvas` з урахуванням `devicePixelRatio`, перемальовування на
`ResizeObserver` (`Waveform.jsx:114-155`). Якщо аудіо недоступне або немає
`AudioContext`, функція повертає `null`, і компонент показує рівні-заглушки
замість помилки.

## Плеєр

`PlayerContext.jsx` тримає глобальний стан: чергу, поточний трек, прогрес,
гучність та історію. Аудіоелемент слухає `play`, `pause`, `ended`, `error`,
`timeupdate`, `seeked`, `loadedmetadata`, `durationchange`
(`PlayerContext.jsx:81-133`). Черга реалізована в `playTrack`, `advance`,
`playQueue` (`PlayerContext.jsx:191-255`), перемотування й гучність — у
`seek` та `onVolume` (`PlayerContext.jsx:274-284`). Прослуховування
зараховується один раз, коли стає відома тривалість треку
(`PlayerContext.jsx:144-171`), а гучність зберігається між сеансами
(`PlayerContext.jsx:27-34`).

## Помилки та блокування інтерфейсу

| Ситуація | Поведінка |
|---|---|
| Трек або плейлист ще не завантажений | `Loading...` у `Track.jsx:103`, `Playlist.jsx:36` |
| Відправка коментаря | кнопка `disabled={commentBusy}` (`Track.jsx:157`) |
| Помилка запиту треку | окремий екран із текстом і кнопкою «BROWSE TRACKS» (`Track.jsx:94-102`) |
| Помилка пошуку | порожні списки й повідомлення «No tracks found» |
| Помилка аудіо | прогрес скидається, `playing` стає `false` (`PlayerContext.jsx:112-118`) |

## Чого бракує

- Запити йдуть на власний бекенд, а не на зовнішній сервіс в Інтернеті. Якщо
  вимога трактується буквально, потрібен окремий віджет погоди або статистики.
- Немає повноцінного лоадера чи скелетонів: інтерфейс лише показує текст
  `Loading...` і блокує окремі кнопки.
- Немає таймаутів і скасування запитів через `AbortController`.
- Немає порційного підвантаження (нескінченний скрол) і `Geolocation API` —
  останнє до теми не стосується.
- Замість Redux використано `Context API`.

## Висновок

Реалізовано React-застосунок із компонентним віджетом плеєра, асинхронними
запитами через `fetch`, динамічним пошуком, кешуванням аудіоданих і обробкою
помилок. Від методички відрізняється джерелом даних: це власний REST API, а не
зовнішній сервіс; для повної відповідності достатньо додати один зовнішній
віджет і лоадери.
