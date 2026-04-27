# Готовый сайт маркетингового агентства для GitHub Pages

Это готовый Vite + React сайт с hash-routing для GitHub Pages.

## Быстрый запуск локально

```bash
npm install
npm run dev
```

## Сборка

```bash
npm run build
npm run preview
```

## Где менять контакты

Откройте `src/App.jsx` и найдите блок:

```js
const CONTACTS = {
  phone: "+7 (999) 000-00-00",
  email: "hello@agency.ru",
  telegram: "https://t.me/your_agency",
  whatsapp: "https://wa.me/79990000000",
};
```

Замените данные на свои.

## Как работает форма

На GitHub Pages нет backend. Поэтому форма:
1. проверяет поля;
2. сохраняет заявку в localStorage браузера;
3. открывает email-клиент через mailto.

Для настоящих заявок в Telegram/CRM нужен backend, Formspree, Netlify Forms или Telegram Bot API.
