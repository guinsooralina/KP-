# ЛР-1. Сайт-портфолио на Hugo

Простой учебный сайт с двумя страницами: главная и [«Проекты»](https://guinsooralina.github.io/KP-/projects/). Оформление — тема [PaperMod](https://github.com/adityatelange/hugo-PaperMod), подключённая как Git submodule. Исходники находятся в этом репозитории, опубликованный сайт — на [GitHub Pages](https://guinsooralina.github.io/KP-/).

## Локальная сборка

Требуется Hugo 0.158 или новее. Проверить установку и собрать сайт:

```sh
git submodule update --init --recursive
hugo version
hugo --minify
```

Готовые файлы появятся в `public/`. Для просмотра во время разработки:

```sh
hugo server
```

## Публикация

Первую сборку из `public/` загрузили вручную в ветку `gh-pages`. Исходные файлы находятся в `main`. После ручной публикации настроен workflow [`.github/workflows/hugo.yml`](.github/workflows/hugo.yml): при отправке изменений в `main` он устанавливает Hugo, собирает сайт, загружает каталог `public/` как артефакт и публикует его через GitHub Pages. Workflow можно запустить и вручную из вкладки Actions.

Страницы редактируются в `content/`, тема находится в `themes/PaperMod/`, а адрес сайта, язык и меню заданы в `hugo.toml`. Сгенерированный каталог `public/` исключён из основной ветки через `.gitignore`.
