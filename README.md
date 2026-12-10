# Портфолио Алины Сергеевой

Учебная одностраничная страница-портфолио начинающего фронтенд-разработчика.
Показывает специализацию, навыки и учебные проекты. Сверстана по принципу
desktop first и адаптирована под ширины 1440, 1024, 768 и 375 px.

## Структура файлов

```
final HTML и CSS/
├── index.html          # разметка страницы
├── style.css           # общий файл стилей
├── styles/             # стили по разделам страницы
│   ├── reset.css       # сброс стандартных стилей браузера
│   ├── header.css      # шапка и навигация
│   ├── main-page.css   # первый экран
│   ├── about-me.css    # раздел «Обо мне»
│   ├── skills.css      # раздел «Навыки»
│   ├── projects.css    # раздел «Проекты»
│   ├── contacts.css    # раздел «Контакты»
│   └── footer.css      # подвал
├── images/             # изображения для страницы
│   ├── main-page-img.png
│   ├── laptop.png
│   ├── cafe.jpg
│   ├── planner.jpg
│   └── trip.jpg
└── README.md           # это описание
```

## Локальный запуск

Сборка не нужна. Откройте `index.html` в браузере двойным кликом.

Или запустите локальный сервер из папки проекта (Windows, PowerShell):

```bash
py -m http.server 8000
```

и откройте http://localhost:8000. Подойдёт и расширение Live Server
в VS Code: правый клик по `index.html` → Open with Live Server.

## Публикация

Репозиторий: https://github.com/sofyaanufriyeva/Final-HTML-CSS

Чтобы опубликовать страницу на GitHub Pages: в репозитории откройте
Settings → Pages, в разделе Branch выберите `main` и папку `/ (root)`,
нажмите Save. Адрес страницы появится на этой же вкладке через
несколько минут.

## Использованные материалы

### Шрифт
- Onest, Google Fonts, лицензия SIL Open Font License 1.1.
  Подключён через Google Fonts: https://fonts.google.com/specimen/Onest

### Изображения

| Файл | Источник | Автор | Лицензия |
|---|---|---|---|
| images/cafe.jpg | https://images.unsplash.com/photo-1542372147193-a7aca54189cd?q=80&w=687&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=NHwxMjA3fDA%3D | Rizky Subagja | [Unsplash License](https://unsplash.com/license) |
| images/planner.jpg | https://images.unsplash.com/photo-1768055105012-4c53791b2877?q=80&w=1332&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=NHwxMjA3fDA%3D | Jakub Żerdzicki | [Unsplash License](https://unsplash.com/license) |
| images/trip.jpg | https://images.unsplash.com/photo-1469854523086-cc02fe5d8800?q=80&w=1121&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=NHwxMjA3fDA%3D | Dino Reichmuth | [Unsplash License](https://unsplash.com/license) |
| images/laptop.png | Создано с помощью Claude (Anthropic), по моему запросу, 12.2026 | Я (запрос и доработка), Claude (генерация) | По условиям использования Claude |
| images/main-page-img.png | Создано с помощью Claude (Anthropic), по моему запросу, 12.2026 | Я (запрос и доработка), Claude (генерация) | По условиям использования Claude |

### Остальное
Разметка, стили и тексты написаны мной.