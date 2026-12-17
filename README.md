# Landing — BrewLab

Лендинг кофейного бренда **BrewLab**, собранный на компонентах из собственной
библиотеки [Ui-Kit](https://github.com/username/ui-kit).

## Идея

Одностраничный сайт для вымышленной кофейни, продающей кофе моносортов.
Задача — показать, что все компоненты Ui-Kit работают вместе как единая
дизайн-система.

## Структура страницы (5 секций)

| Секция | Что используется из Ui-Kit |
|---|---|
| **Шапка** | `Button` (variant `ghost`) |
| **Hero** | `Button` (variant `primary`, size `lg`) |
| **Преимущества / товары** | `Card` × 3 (изображение + заголовок + цена + кнопка) |
| **FAQ** | `Accordion` (3 вопроса) |
| **Подвал / подписка** | `Input` + `Button` |
| **Модальное окно** | `Modal` (открывается по «联系我们» / «开始订购») |

## Стек

- React 18 + TypeScript + Vite
- `@username/ui-kit` — собственная библиотека компонентов (NPM-зависимость)

## Установка и запуск

```bash
# 1. Клонировать репозиторий
git clone https://github.com/username/landing.git
cd landing

# 2. Установить зависимости (включая @username/ui-kit из npm)
npm install

# 3. Запустить dev-сервер
npm run dev
```

Откроется на `http://localhost:5173`.

### Сборка

```bash
npm run build      # результат в dist/
npm run preview    # локальный предпросмотр сборки
```

## Зависимость от Ui-Kit

```json
{
  "dependencies": {
    "@username/ui-kit": "^1.0.0"
  }
}
```

Импорт компонентов:

```tsx
import { Button, Input, Accordion, Card, Modal } from '@username/ui-kit'
```

Если пакет ещё не опубликован в npm, для локальной разработки можно временно
подключить его по пути:

```json
"@username/ui-kit": "file:../ui-kit"
```

> ⚠️ При использовании `file:`-зависимости убедитесь, что в `vite.config.ts`
> библиотеки `react` и `react-dom` вынесены в `external` — иначе возможна
> ошибка «два экземпляра React».

## Единый стиль

Цвета и отступы вынесены в `src/theme.ts` и используются во всех секциях,
чтобы компоненты из Ui-Kit смотрелись органично:

```ts
export const theme = {
  colors: { primary: '#2563eb', text: '#111827', muted: '#6b7280', border: '#e5e7eb' },
  spacing: { sm: 8, md: 16, lg: 32, xl: 64 },
}
```

## Структура проекта

```
landing/
├── src/
│   ├── App.tsx          # сборка страницы из секций и компонентов Ui-Kit
│   ├── theme.ts         # цвета и отступы
│   ├── main.tsx
│   └── index.css
├── index.html
├── vite.config.ts
└── package.json
```

## Деплой

Проект задеплоен на **Vercel**.

| Параметр | Значение |
|---|---|
| Build Command | `npm run build` |
| Output Directory | `dist` |
| Install Command | `npm install` |

**Ссылки:**

- Лендинг (деплой): https://landing-username.vercel.app
- Ui-Kit (Storybook): https://ui-kit-username.vercel.app
- Ui-Kit (репозиторий): https://github.com/username/ui-kit
- Ui-Kit (npm): https://www.npmjs.com/package/@username/ui-kit

## Лицензия

MIT
