# Лабораторна робота №2

**Тема.** Принципи семантичного дизайну та розмітки. Каскадні таблиці стилів.
Таблична та сіткова верстка. Box model.

Макет зібраний на чистому HTML і CSS, без фреймворків та бібліотек. Точка
входу — `archieve/lab-2/index.html`.

## Склад макета

```
lab-2/
├── index.html              головна сторінка
├── pages/                  9 внутрішніх сторінок
│   ├── login.html          вхід
│   ├── register.html       реєстрація
│   ├── playlist.html       плейлист
│   ├── saved-tracks.html   збережені треки
│   ├── search.html         пошук
│   ├── search-tracks.html  результати: треки
│   ├── search-playlists.html
│   ├── search-profiles.html
│   └── track.html          сторінка треку
├── components/             header, footer, sidebar для копіювання
├── templates/page.html     шаблон нової сторінки
└── css/
    ├── style.css           каркас і спільні компоненти
    ├── base/var.css        кольори та розміри
    └── pages/              стилі окремих сторінок
```

Сторінки пов'язані відносними гіперпосиланнями: сайдбар веде на збережені треки
та плейлисти, картки треків — на `pages/track.html`, пошук — на
`pages/search.html`, кнопка акаунта — на `pages/login.html`.

## Каркас і семантика

Головна сторінка побудована на семантичних елементах
(`archieve/lab-2/index.html`):

- `<aside class="sidebar">` — рядок 12;
- `<header class="header">` — рядок 55;
- `<main class="main">` — рядок 65;
- `<section class="box hero">` — рядок 67;
- `<article class="box track">` — рядки 79, 97, 115;
- `<footer class="player">` — рядок 170.

Сторінки плейлиста, збережених треків і результатів пошуку мають такий самий
каркас: `aside`, `header`, `main`, `section`, `footer`. Сторінка треку додає
`article` для коментарів.

Сторінки входу й реєстрації семантичного каркаса не мають — там лише `<form>`
у `<body>` (`pages/login.html:12-42`, `pages/register.html:12-51`).

## Сітка та box model

Каркас зроблено на CSS Grid з іменованими областями
(`css/style.css:44-53`):

```css
.layout {
  display: grid;
  grid-template-columns: var(--sidebar-w) minmax(0, 1fr);
  grid-template-rows: var(--header-h) 1fr;
  grid-template-areas:
    "side head"
    "side main";
  min-height: 100vh;
  padding-bottom: var(--player-h);
}
```

Всередині — flexbox: сайдбар (`css/style.css:55-69`), хедер
(`css/style.css:90-102`), стрічка треків (`css/style.css:145-154`), плеєр
(`css/style.css:169-186`). Рядки табличного вигляду в плейлисті й пошуку
зібрані окремою сіткою з фіксованими колонками
(`css/pages/playlist.css:42`):

```css
.tl { grid-template-columns: 36px 40px minmax(0, 1fr) 90px 70px 56px 56px; }
```

Вирівнювання виконано засобами box model: `padding`, `margin`, `gap`,
`min-height`, `min-width: 0` у flex-нащадків. Глобально ввімкнено
`box-sizing: border-box` (`css/style.css:4`), тому розміри включають поля й
рамки. Абсолютне та фіксоване позиціонування використане лише там, де елемент
справді має бути прикріплений до вікна: сайдбар і плеєр.

## Стилі та селектори

Зовнішній файл стилів підключений у кожній сторінці:

```html
<link rel="stylesheet" href="css/style.css">
```

`style.css` імпортує змінні та шрифт (`css/style.css:1-2`), а кольори й розміри
зібрані в `css/base/var.css:1-26`.

| Що використано | Приклад | Місце |
|---|---|---|
| Універсальний селектор | `* { box-sizing: border-box; }` | `css/style.css:4` |
| Клас | `.layout`, `.track__row`, `.ph--pink` | `css/style.css` |
| Псевдоклас | `:focus-visible`, `:hover`, `:focus-within`, `:active` | `css/style.css:15,35,117,212` |
| Псевдоелемент | `input::placeholder`, `textarea::placeholder` | `css/style.css:115`, `css/pages/track.css:60` |
| Нащадок | `.right .box`, `.pl-item:hover .pl-cover` | `css/style.css:157,210` |
| Дочірній | `.tl > .ph:not(.tl__cover)` | `css/pages/playlist.css:49` |
| Функціональний | `:not(.tl__cover)` | `css/pages/playlist.css:49` |
| Змінні | `var(--sidebar-w)`, `var(--line)` | `css/base/var.css` |

Окремо є переходи для hover-ефектів (`css/style.css:207-212`) і плавний скрол
(`css/style.css:206`).

## Форми та поля вводу

| Сторінка | Що є |
|---|---|
| `index.html:56-58` | форма пошуку з `input[type=search]` |
| `pages/login.html:15-31` | `input[type=email]`, `input[type=password]` |
| `pages/register.html:15-40` | додається `input[type=text]` для нікнейма |
| `pages/track.html:108-112` | форма коментаря з `<textarea>` і кнопкою |
| `pages/track.html:174` | `<textarea>` у блоці модерації |

Усього п'ять різних типів полів: `search`, `email`, `password`, `text`,
`textarea`.

## Адаптивність і доступність

Медіазапити на 900 і 640 px (`css/style.css:188-205`): на вузькому екрані
колонки складаються в одну, сайдбар ховається, плеєр переноситься на два рядки.

З ARIA використано `role="search"` на формі пошуку (`index.html:56`),
`aria-label` на полях і кнопках без видимого тексту (`index.html:57,152`,
`pages/playlist.html:118`), `role="alert"` для повідомлень про помилки
(`pages/login.html:33`, `pages/register.html:42`). Контур фокуса заданий
окремо (`css/style.css:15`), щоб навігація з клавіатури була помітною.

## Чого немає в цьому зрізі

Частина формальних вимог методички в макеті не закрита:

- немає `<table>` — рядки треків зроблені на `div` із grid;
- немає `<ul>`/`<ol>` — навігація сайдбара на `<a>` та `<div>`;
- немає елементів із `float` — замість них grid, flex і `position: fixed`;
- графіка — кольорові блоки `.ph`, тому немає `<img>` і карти посилань `<map>`;
- немає селекторів за `id` та атрибутних селекторів;
- немає `<select>`.

Дрібні дефекти: у `index.html:38` третій плейлист веде на `href="c"`, а в
`pages/login.html:44` залишився зайвий закриваючий `</div>`.

Щоб закрити ці пункти, достатньо локальних правок: таблиця характеристик на
сторінці треку, списки в сайдбарі, демонстраційний блок із трьома `float`,
`<img usemap>` з `<map>`, `id="player"` для плеєра, `input[type="search"]` в
CSS і `<select>` для сортування коментарів.

## Як переглянути

```bash
start archieve/lab-2/index.html
```

або через локальний сервер, щоб коректно працювали відносні шляхи:

```bash
cd archieve/lab-2
python -m http.server 8080
```

Зовнішніх залежностей немає, крім шрифту Google Fonts; без нього верстка не
ламається.

## Висновок

Зібрано семантичний каркас десяти сторінок, зовнішні стилі зі змінними,
сіткову та flex-верстку, адаптивність і ARIA-атрибути. Формальні вимоги щодо
таблиці, списків, `float`, карти посилань і частини селекторів у поточному
зрізі не покриті; конкретні кроки для цього наведені вище.
