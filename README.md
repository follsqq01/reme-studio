# ReMe Studio v16

Статический веб-редактор ReMe. Версия исходника: `a3faac5087fc3ef5b91fa0204aec2702e48a9d4b`.

## Запуск на GitHub Pages

Распакуйте архив в корень репозитория. В настройках Pages выберите Deploy from a branch → main → /(root). Файл `.nojekyll` отключает Jekyll; отдельная сборка не нужна. Приложение использует относительные пути и hash-навигацию, поэтому работает и по адресу `https://<owner>.github.io/<repository>/`.

## Перенос проекта

1. В прежнем редакторе откройте «Ещё → Скачать резервную копию».
2. Сохраните JSON на своём устройстве: в нём могут быть рабочие материалы, статистика, загруженные файлы и заметки. НЕ включайте JSON в публичный GitHub-репозиторий.
3. Откройте новый сайт → «Ещё → Восстановить проект», выберите JSON. Восстановление заменяет текущий локальный проект нового сайта.

Данные хранятся локально в IndexedDB (резервный механизм localStorage); между браузерами и доменами не синхронизируются. Несколько экземпляров на одном origin `owner.github.io` потенциально разделяют базу `reme-studio`. Для независимых экземпляров используйте разные origin или браузерные профили.

Поиск публикаций обращается к общедоступному Europe PMC REST API. Внешний ChatGPT используется вручную через копирование промпта и импорт JSON. Telegram-публикация и внесение метрик выполняются вручную; API-ключей или серверной стороны в этой версии нет. Сетевой поиск зависит от доступности Europe PMC.

## Сторонние материалы

См. [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md). CrazyV1, © Liam Butler 2023, распространяется в оригинальном виде по [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/). Фотография шаблона: Kaboompics / [Pexels](https://www.pexels.com/photo/two-women-sitting-while-talking-on-a-sofa-6135180/), [Pexels License](https://www.pexels.com/license/).

GitHub Pages: https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site
