# LMS — интерактивные прототипы

Рабочий репозиторий для проектирования корпоративной LMS.

## Начальная версия

Прототип настроек материалов курса перенесён из [SabyLMS-MaterialSettings](https://github.com/dymuravjev/SabyLMS-MaterialSettings) с сохранением исходной разметки, стилей и логики.

- **Демо:** https://lwdgpt-oss.github.io/lms/
- **UI Kit:** https://mariesmi.github.io/ui-kit/catalog/#all
- **Исходный UI Kit:** https://github.com/MarieSmi/ui-kit

## Структура

- `index.html` — работающий интерактивный прототип.
- `.github/workflows/pages.yml` — публикация на GitHub Pages из ветки `main`.

## Развитие

Сохраняем оригинальное поведение как основу; новые сценарии, экраны и компоненты LMS добавляем в последующих изменениях. Компоненты UI Kit пока не встроены: текущий прототип использует собственные CSS-стили.

Если Pages не публикуется автоматически, откройте **Settings → Pages → Build and deployment → Source: GitHub Actions**.
