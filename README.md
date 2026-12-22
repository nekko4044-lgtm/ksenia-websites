# New Era Exclusive & PARAMETRIKA

Два независимых сайта в одном репозитории. Архив **Code → Download ZIP** содержит исходный код обоих проектов, страницы, переводы, каталоги, статьи, изображения и видео, используемые на сайтах.

## Сайты

| Папка | Домен | Исходная версия |
| --- | --- | --- |
| [`neweraexclusive/`](neweraexclusive/) | [neweraexclusive.ae](https://neweraexclusive.ae) | `3903416be06afe80618c25c3acadd180d7245137` |
| [`parametrika/`](parametrika/) | [parametrika.ae](https://parametrika.ae) | `7485b11cd9d368494fe1ec053a3b8ff6807ee63c` |

Обе версии взяты из веток `main` исходных репозиториев. Проекты используют Next.js 14, React 18, TypeScript, Tailwind CSS и next-intl. Языки: английский, русский и арабский (`/en/`, `/ru/`, `/ar/`).

## Локальный запуск

Установите Node.js (рекомендуется 22 LTS) и npm. Откройте скачанный архив, затем в терминале перейдите в папку нужного сайта:

```bash
cd neweraexclusive
npm ci
npm run dev
```

Откройте `http://localhost:3000/en/`. Для второго сайта используйте папку `parametrika`; при одновременном запуске задайте другой порт (`npm run dev -- --port 3001`).

## Сборка и хостинг

Выполните для **каждого сайта** отдельно из его папки:

```bash
npm ci
npm run build
```

Результат сборки находится в `out/`. Это статические HTML, CSS, JS и медиа, которые можно разместить на любом статическом хостинге. Для просмотра готовой сборки локально можно использовать `python3 -m http.server 8080 --directory out` и открыть `http://localhost:8080/en/`.

На Cloudflare Pages или другом хостинге с интеграцией Git создайте два отдельных проекта, связав каждый с этим репозиторием. Настройки сборки:

| Параметр | New Era | PARAMETRIKA |
| --- | --- | --- |
| Root directory | `neweraexclusive` | `parametrika` |
| Install command | `npm ci` | `npm ci` |
| Build command | `npm run build` | `npm run build` |
| Output directory | `out` | `out` |

Можно также собирать локально и загружать содержимое каждой папки `out/` на собственный сервер. Сервер должен раздавать `index.html` из каталогов и перенаправлять корневой URL `/` на `/en/`. Для Cloudflare Pages соответствующие правила уже находятся в `public/_redirects` каждого сайта (New Era дополнительно учитывает язык). После подключения доменов проверьте `/en/`, `/ru/`, `/ar/`, каталог и медиа.

Для сборки самих сайтов не требуются база данных или ключи API. Google Fonts, ссылки на соцсети и контактные действия используют внешние сервисы. Домены, аккаунты хостинга и их настройки управляются отдельно у соответствующих провайдеров. При смене домена обновите URL в метаданных, sitemap и robots.txt, а при смене контактов — ссылки и контактные данные в компонентах и переводах.

## Структура и дальнейшая поддержка

Внутри каждого проекта:

- `app/` — страницы, маршруты и метаданные;
- `components/` — компоненты интерфейса;
- `messages/` — локализации;
- `lib/` — данные каталогов, статей и вспомогательный код;
- `public/` — изображения, видео и другие ресурсы для публикации;
- `package.json` и `package-lock.json` — зависимости и команды;
- `.github/workflows/` — исходные примеры автоматической пересборки. В объединённом репозитории они находятся в подпапках; при необходимости их можно адаптировать к новому хостингу и разместить в корневой `.github/workflows/`.

Статьи с запланированными датами появляются после очередной сборки в соответствующую дату. Для продолжения автоматических публикаций настройте периодическую сборку каждого сайта на новом хостинге. Файлы текущих конфигураций хостинга сохранены как справочные; используйте параметры статической сборки `out/`, указанные выше.

## English quick start

Download the repository ZIP or clone it, then run `npm ci` and `npm run build` in each of the two project folders. Each site exports independently to its own `out/` directory. Host the exported files on any static host, configure directory index serving and a root redirect to `/en/`, and connect the appropriate domain. No database or API credentials are required to build the sites. The existing nested workflows are reference material for setting up scheduled article rebuilds on the new host.
