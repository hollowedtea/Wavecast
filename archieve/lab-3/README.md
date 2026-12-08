# Лабораторна робота №3

**Тема.** Програмування на стороні клієнта. JavaScript. Маніпуляції DOM та події.

У цьому зрізі дві сторінки авторизації — `Login.jsx` і `Register.jsx`. Логіка
винесена в окремі модулі, підключені через `import`, а не написана всередині
HTML.

## Вхід

Обробник форми в `archieve/lab-3/Login.jsx:14-28`:

```jsx
const submit = async (e) => {
  e.preventDefault();
  const form = e.target;

  try {
    const data = await api.login({
      email: form.email.value.trim(),
      password: form.password.value
    });
    localStorage.setItem('wavecast_token', data.token);
    localStorage.setItem('wavecast_user', JSON.stringify(data.user));
    refresh();
    navigate('/');
  } catch (err) {
    setError(err.message || 'Login failed.');
  }
};
```

Що тут відбувається:

- `e.preventDefault()` (рядок 15) скасовує стандартну відправку форми, тому
  сторінка не перезавантажується;
- дані читаються безпосередньо з полів `form.email.value` і
  `form.password.value`;
- після успішного входу токен і користувач зберігаються в `localStorage`,
  бібліотека перечитується (`refresh()`), а перехід на головну робить
  `navigate('/')`;
- у разі помилки текст потрапляє в стан `error`, і React перемальовує лише
  блок повідомлення.

Сама форма (`Login.jsx:34-41`) підписана на подію `onSubmit={submit}`. Поля
мають `type="email"`, `type="password"`, `required` і `minLength="8"`, тому
частину перевірок браузер виконує сам. Повідомлення про помилку виводиться в
`<p className="form-error" role="alert" hidden={!error}>` (рядок 38): коли
`error` порожній, елемент прихований.

## Реєстрація

`archieve/lab-3/Register.jsx:14-38` додає перевірку збігу паролів до запиту на
сервер:

```jsx
if (form.password.value !== form.passwordconfirm.value) {
  setError("Passwords don't match");
  return;
}

const data = await api.register({
  email: form.email.value.trim(),
  password: form.password.value,
  username: form.username.value.trim()
});
```

Якщо паролі не збігаються, запит не виконується, а користувач одразу бачить
повідомлення. Форма має чотири поля: `email`, `password`, `passwordconfirm`,
`username` (`Register.jsx:44-49`). Після успішної реєстрації користувач
автоматично входить: зберігається токен, викликається `refresh()` і
`navigate('/')`.

## Які події обробляються

| Подія | Файл | Дія |
|---|---|---|
| `submit` форми входу | `Login.jsx:34` | перевірка полів, запит на `/api/login`, збереження сесії, перехід |
| `submit` форми реєстрації | `Register.jsx:44` | перевірка збігу паролів, запит на `/api/register`, автологін |

Обидва обробники змінюють сторінку без перезавантаження: повідомлення про
помилку або перехід на інший маршрут відбуваються через стан React і
клієнтський роутер.

## Висновок

Реалізовано дві інтерактивні сторінки з обробкою `submit`, читанням полів,
клієнтською валідацією, виведенням помилок без перезавантаження та переходом
через клієнтський роутер.
