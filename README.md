# Lingua Latina Medica — деплой на Vercel

Готовый оффлайн-пакет (PWA) для деплоя на Vercel.

## Способ 1: через GitHub + Vercel (без терминала)
1. Распакуй этот архив.
2. Создай новый репозиторий на GitHub и загрузи в корень все файлы (`index.html`, `manifest.json`, `sw.js`, `vercel.json`, `icon.svg`, `icon-192.png`, `icon-512.png`).
3. Открой [vercel.com/new](https://vercel.com/new), выбери созданный репозиторий и нажми **Deploy**.

## Способ 2: через Vercel CLI
Распакуй архив, открой папку в терминале и выполни:
```bash
npx vercel --prod
```

## Установка на телефон (PWA, работает без интернета)
- **iPhone (Safari):** открой ссылку `*.vercel.app` → кнопка «Поделиться» → **«На экран „Домой“»**.
- **Android (Chrome):** открой ссылку → меню `⋮` → **«Установить приложение»**.
