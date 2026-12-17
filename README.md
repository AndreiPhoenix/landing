# Ui-Kit

Библиотека переиспользуемых UI-компонентов на React + TypeScript.
Опубликована в npm и используется в проекте [Landing](https://github.com/username/landing).

## Состав библиотеки

| Компонент | Тип | Описание |
|---|---|---|
| `Button` | Простой | Кнопка с вариантами `primary` / `secondary` / `ghost`, размерами `sm` / `md` / `lg`, состоянием загрузки |
| `Input` | Простой | Поле ввода с `label`, `placeholder`, состоянием ошибки и размерами |
| `Accordion` | Сложный | Аккордеон с управлением открытым элементом, принимает массив `items` |
| `Modal` | Сложный | Модальное окно с заголовком, закрытием по клику на фон и кнопке `×` |
| `Card` | Составной | Карточка товара: изображение, заголовок, цена, кнопка действия |

## Установка

```bash
npm install @username/ui-kit
```

Требования: `react >= 18`, `react-dom >= 18` (указаны в `peerDependencies`).

## Использование

```tsx
import { Button, Input, Accordion, Card, Modal } from '@username/ui-kit'

export function Example() {
  return (
    <>
      <Button variant="primary" size="lg" onClick={() => alert('Клик')}>
        Нажми меня
      </Button>

      <Input
        label="Email"
        placeholder="you@example.com"
        error="Некорректный адрес"
      />

      <Accordion
        items={[
          { title: 'Вопрос 1', content: 'Ответ 1' },
          { title: 'Вопрос 2', content: 'Ответ 2' },
        ]}
      />

      <Card
        image="https://picsum.photos/300/200"
        title="Товар"
        price="¥68"
        onAction={() => console.log('В корзину')}
      />

      <Modal open={true} title="Заголовок" onClose={() => {}}>
        Содержимое модального окна
      </Modal>
    </>
  )
}
```

## API компонентов

### Button

| Prop | Тип | По умолчанию | Описание |
|---|---|---|---|
| `variant` | `'primary' \| 'secondary' \| 'ghost'` | `'primary'` | Визуальный стиль |
| `size` | `'sm' \| 'md' \| 'lg'` | `'md'` | Размер |
| `isLoading` | `boolean` | `false` | Блокирует кнопку и показывает «加载中...» |
| `onClick` | `() => void` | — | Обработчик клика |
| `children` | `React.ReactNode` | — | Содержимое кнопки |

### Input

| Prop | Тип | По умолчанию | Описание |
|---|---|---|---|
| `label` | `string` | — | Подпись над полем |
| `placeholder` | `string` | — | Плейсхолдер |
| `error` | `string` | — | Текст ошибки (красная рамка + подпись) |
| `size` | `'sm' \| 'md' \| 'lg'` | `'md'` | Размер |
| `value` | `string` | — | Значение |
| `onChange` | `(e) => void` | — | Обработчик изменения |

### Accordion

| Prop | Тип | По умолчанию | Описание |
|---|---|---|---|
| `items` | `{ title: string; content: React.ReactNode }[]` | — | Элементы аккордеона |
| `defaultOpenIndex` | `number` | `-1` | Индекс открытого по умолчанию элемента |

### Modal

| Prop | Тип | По умолчанию | Описание |
|---|---|---|---|
| `open` | `boolean` | — | Открыто ли окно |
| `title` | `string` | — | Заголовок |
| `onClose` | `() => void` | — | Закрытие (клик по фону или `×`) |
| `children` | `React.ReactNode` | — | Содержимое |

### Card

| Prop | Тип | По умолчанию | Описание |
|---|---|---|---|
| `image` | `string` | — | URL изображения |
| `title` | `string` | — | Заголовок |
| `price` | `string` | — | Цена |
| `onAction` | `() => void` | — | Клик по кнопке «加入购物车» |

## Storybook (документация компонентов)

Каждый компонент описан в Storybook с демонстрацией всех вариантов и состояний.

```bash
npm install
npm run storybook
```

Откроется на `http://localhost:6006`.

**Живая документация:** https://ui-kit-username.vercel.app

## Разработка

```bash
# Установка зависимостей
npm install

# Запуск Storybook
npm run storybook

# Сборка библиотеки (dist/)
npm run build

# Сборка статического Storybook (storybook-static/)
npm run build-storybook
```

### Структура проекта

```
ui-kit/
├── .storybook/             # конфигурация Storybook
├── src/
│   ├── components/
│   │   ├── Button/         # Button.tsx + Button.stories.tsx + index.ts
│   │   ├── Input/
│   │   ├── Accordion/
│   │   ├── Modal/
│   │   └── Card/
│   ├── index.ts            # экспорт всех компонентов и типов
│   └── index.css
├── vite.config.ts          # library-mode сборка (ESM + CJS)
└── package.json
```

### Публикация новой версии

```bash
# 1. Поднять версию (patch/minor/major)
npm version patch

# 2. Собрать
npm run build

# 3. Опубликовать
npm publish --access public
```

## Деплой

| Что | Где | Build Command | Output Directory |
|---|---|---|---|
| Storybook | Vercel | `npm run build-storybook` | `storybook-static` |
| Пакет | npm | `npm publish --access public` | — |

**Ссылки:**

- Storybook (деплой): https://ui-kit-username.vercel.app
- Пакет в npm: https://www.npmjs.com/package/@username/ui-kit
- Лендинг (использует библиотеку): https://landing-username.vercel.app

## Лицензия

MIT
