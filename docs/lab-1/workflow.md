# Ход работы, публикация и отладка

## Выполненные шаги

1. Для T1 сравнили четыре генератора по представлению научного контента, вёрстке и эксплуатации. Задали веса критериев и проверили, при каких условиях меняется рекомендация. [Сравнение генераторов](../research/comparison.md)
2. Для P2 подготовили общий набор данных и собрали одну страницу в MkDocs Material, Sphinx + MyST и Pelican. Замерили чистую и повторную сборки, размер страницы и её ресурсов, запросы и Lighthouse. Проверили настольную и мобильную версии. [Замеры и скриншоты](../research/measurements.md)
3. Вывели результаты на сайт MkDocs Material и подготовили два пайплайна. GitHub Actions собирает артефакт для Pages. Отдельный workflow собирает и запускает контейнер сайта на собственном раннере. [Протокол воспроизведения](../research/reproduction.md)

## Репозиторий и публикация

Исходники сайта, исследовательские сборки, сценарии замеров и конфигурации доставки находятся в одном репозитории. [experiment-site](https://github.com/tsyplakov-tech/experiment-site)

| Цель | Адрес | Время развёртывания | Подтверждение запусков |
|---|---|---|---|
| GitHub Pages | [Адрес из конфигурации сайта](https://tsyplakov-tech.github.io/experiment-site/) | Нет замера | Из переписки известна ошибка `Get Pages site failed`. Ссылка или скриншот успешного прогона и скриншот ошибки пока отсутствуют. |
| Собственный сервер с Docker | Адрес и провайдер хостинга пока не указаны | Нет замера | Снимки и ссылки на прогоны пока отсутствуют. |

## Пайплайны

### GitHub Pages

Пайплайн проверяет строгую сборку на pull request. В основной ветке он также передаёт каталог `site/` в job публикации. [Исходный workflow](https://github.com/tsyplakov-tech/experiment-site/blob/master/.github/workflows/pages.yml)

```yaml
name: GitHub Pages

on:
  push:
    branches: [master, main]
  pull_request:
  workflow_dispatch:

permissions:
  contents: read

concurrency:
  group: pages-${{ github.ref }}
  cancel-in-progress: true

jobs:
  # Устанавливается закреплённое окружение, затем выполняется строгая сборка.
  build:
    runs-on: ubuntu-latest
    timeout-minutes: 10
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: '3.12'
      - name: Install uv
        run: python -m pip install uv==0.9.10
      - name: Install locked dependencies
        run: uv sync --frozen --no-dev --no-install-project
      - name: Build documentation
        run: uv run --no-sync mkdocs build --strict
      - name: Upload GitHub Pages artifact
        if: github.event_name != 'pull_request' && github.ref_name == github.event.repository.default_branch
        uses: actions/upload-pages-artifact@v3
        with:
          path: site

  # Публикация запускается после успешной сборки в основной ветке.
  deploy:
    if: github.event_name != 'pull_request' && github.ref_name == github.event.repository.default_branch
    needs: build
    runs-on: ubuntu-latest
    timeout-minutes: 10
    permissions:
      pages: write
      id-token: write
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    steps:
      - name: Configure GitHub Pages
        uses: actions/configure-pages@v5
      - name: Deploy GitHub Pages
        id: deployment
        uses: actions/deploy-pages@v4
```

### Сервер с Docker

Раннер работает на целевом сервере. Сначала Docker Compose собирает образ, затем обновляет контейнер и ждёт готовности. Статус и последние записи журнала выводятся даже после ошибки. [Исходный workflow](https://github.com/tsyplakov-tech/experiment-site/blob/master/.github/workflows/deploy.yml)

```yaml

name: Deploy

on:
  push:
    branches: [master]
  workflow_dispatch:

permissions:
  contents: read

concurrency:
  group: deploy-production
  cancel-in-progress: false

jobs:
  deploy:
    if: github.ref_name == github.event.repository.default_branch
    # Docker-команды выполняются на целевом сервере.
    runs-on: [self-hosted, linux, x64]
    timeout-minutes: 20
    env:
      APP_PORT: ${{ vars.APP_PORT || '8080' }}
    steps:
      - uses: actions/checkout@v4
      - name: Check Docker Compose
        run: docker compose version
      # Сборка образа предшествует обновлению контейнера.
      - name: Build site
        run: docker compose -p experiment-site build --pull
      - name: Deploy site
        run: docker compose -p experiment-site up -d --wait --wait-timeout 90 --remove-orphans
      # Статус и последние записи журнала доступны и при ошибке.
      - name: Show deployment status
        if: always()
        run: |
          docker compose -p experiment-site ps
          docker compose -p experiment-site logs --tail=100
```

## Отладка

| Этап | Текст ошибки | Гипотеза | Проверка | Решение и результат |
|---|---|---|---|---|
| Аудит страницы Sphinx | `page.waitForFunction: Timeout 30000ms exceeded.` | MathJax не загружается из-за повторяющегося сегмента `_static` в пути. | Тег `script` в HTML указывал на `_static/_static/mathjax/tex-mml-chtml.js`. | В конфигурации Sphinx исправили путь и убрали повторное подключение Plotly. После пересборки путь стал `_static/mathjax/…`, а браузерный аудит сохранил метрики и скриншоты. |
| Проверка окружения MkDocs | `AttributeError: module 'pygments' has no attribute '__version__'` | В рабочем окружении Python неполная или повреждённая копия Pygments. | Сравнили импорт в окружении сайта с установкой в исследовательском окружении, где проверка зависимостей прошла. | Восстановили Pygments из рабочего окружения. Повторный импорт показал Pygments 2.21.0 и MkDocs 1.6.1. |
| Проверка локальной копии сайта под префиксом Pages | `404 https://api.github.com/repos/tsyplakov-tech/experiment-site/releases/latest` | Браузерный аудит принял внешний запрос темы к API за ошибку локальной страницы. | Сопоставили URL ответа с адресом локального сервера. Формула и Plotly к этому моменту уже отрисовались. | Для проверки сборки ограничили учёт HTTP-ошибок локальным сервером. Повторный прогон всех страниц завершился с `Errors: []`. |

При настройке GitHub Pages отдельно наблюдалась ошибка `Get Pages site failed ... HttpError: Not Found`. Рабочая гипотеза — источник публикации Pages не был настроен на GitHub Actions. Подтверждение настройки и результат повторного прогона пока отсутствуют.
