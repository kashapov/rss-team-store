# Командный проект и интервью — KsArT-IT

## Команда

- **Кандидат (автор этой сдачи):** [KsArT-IT](https://github.com/KsArT-IT)
- **Напарник:** [kashapov](https://github.com/kashapov)

## Ссылки

|                                 |                                                                                        |
| ------------------------------- | -------------------------------------------------------------------------------------- |
| Приложение                      | https://kashapov.github.io/rss-team-store/                                             |
| Репозиторий                     | https://github.com/kashapov/rss-team-store                                             |
| Доска задач                     | https://github.com/users/kashapov/projects/3                                           |
| **Интервью, кандидат KsArT-IT** | [Youtube](https://youtu.be/dAVdmpz2rXg)                                                |
|                                 | [Google drive](https://drive.google.com/file/d/1sT9ZR2gFiRUBoEnc_KxVXlwNwFCVqI5v/view) |

## Что делает приложение

Учебный онлайн-магазин настольных игр (вариант «простой магазин» из задания).

- Стартовая страница «О нас»: что делает магазин и вклад каждого участника.
- Каталог игр трёх категорий (стратегия, вечеринка, семейные): поиск по названию, фильтр по категории и цене, сортировка, кнопка «В корзину».
- Корзина: цена за штуку, количество (+ / −, не ниже 1), удаление, сумма строки и общий итог; промокод `SALE10` — скидка 10 %.
- Счётчик товаров у пункта «Корзина» в навигации; корзина сохраняется в `localStorage` и восстанавливается после перезагрузки.

Стек: TypeScript, Vite (без фреймворка), Vitest, Prettier, GitHub Actions (CI и деплой на GitHub Pages).

## Мои задачи

| Задача                                                                          | PR                                                                                                                   | Что сделано                                                                                                         |
| ------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| [#1](https://github.com/kashapov/rss-team-store/issues/1) Каркас проекта        | [#23](https://github.com/kashapov/rss-team-store/pull/23)                                                            | Vite vanilla-ts, Vitest, Prettier, `.editorconfig`, `.gitattributes`                                                |
| [#10](https://github.com/kashapov/rss-team-store/issues/10) CI                  | [#25](https://github.com/kashapov/rss-team-store/pull/25)                                                            | workflow на каждый PR: `npm ci`, проверка форматирования, сборка, тесты                                             |
| [#3](https://github.com/kashapov/rss-team-store/issues/3) Навигация и «О нас»   | [#27](https://github.com/kashapov/rss-team-store/pull/27)                                                            | роутинг на хэшах (`#/about`, `#/catalog`, `#/cart`), контракт экранов, структура `core / state / ui / data / types` |
| [#6](https://github.com/kashapov/rss-team-store/issues/6) Корзина               | [#28](https://github.com/kashapov/rss-team-store/pull/28), [#31](https://github.com/kashapov/rss-team-store/pull/31) | добавление (повтор увеличивает количество), + / −, удаление, `calculateCartTotals` → сумма, скидка, итог            |
| [#34](https://github.com/kashapov/rss-team-store/issues/34) Цена за штуку       | [#35](https://github.com/kashapov/rss-team-store/pull/35)                                                            | цена за единицу в строке корзины                                                                                    |
| [#9](https://github.com/kashapov/rss-team-store/issues/9) Промокод              | [#36](https://github.com/kashapov/rss-team-store/pull/36)                                                            | `SALE10`, нормализация кода, скидка с округлением; повторный ввод скидку не накапливает                             |
| [#38](https://github.com/kashapov/rss-team-store/issues/38) UX промокода        | [#39](https://github.com/kashapov/rss-team-store/pull/39)                                                            | процент скидки, отмена кода, сообщение «уже применён»                                                               |
| [#33](https://github.com/kashapov/rss-team-store/issues/33) Счётчик в навигации | [#40](https://github.com/kashapov/rss-team-store/pull/40)                                                            | подписка на изменения корзины                                                                                       |
| [#29](https://github.com/kashapov/rss-team-store/issues/29) Сохранение корзины  | [#42](https://github.com/kashapov/rss-team-store/pull/42)                                                            | `localStorage`, разбор и проверка сохранённых данных, очистка неизвестных товаров                                   |

Логика вынесена в чистые функции в `src/core` и покрыта unit-тестами (`*.test.ts` рядом с кодом).

## Как работали

- Задачи на доске GitHub Projects: Todo → In Progress → In Review → Done; распределение — в [#13](https://github.com/kashapov/rss-team-store/issues/13), правила Git — в [#14](https://github.com/kashapov/rss-team-store/issues/14).
- Делили вертикально: у каждого фича целиком (логика, интерфейс, тесты).
- Ветки `feat/…`, `fix/…`, `chore/…`, `docs/…`, conventional commits, PR с `Closes #N`.
- `main` защищён: мерж только через PR после approve и зелёного CI, merge commit без squash.

## Live coding на интервью

Функция `calculateCartTotals` (`src/core/cartTotals.ts`): строки корзины и промокод → сумма до скидки, скидка, итог.
