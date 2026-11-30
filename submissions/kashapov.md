# Командный проект и интервью — kashapov

## Команда

- **Кандидат (автор этой сдачи):** [kashapov](https://github.com/kashapov)
- **Напарник:** [KsArt-IT](https://github.com/KsArt-IT)

## Ссылки

|                                 |                                              |
| ------------------------------- | -------------------------------------------- |
| Приложение                      | https://kashapov.github.io/rss-team-store/   |
| Репозиторий                     | https://github.com/kashapov/rss-team-store   |
| Доска задач                     | https://github.com/users/kashapov/projects/3 |
| **Интервью, кандидат kashapov** | -                                            |

## Что делает приложение

Учебный онлайн-магазин настольных игр (вариант «простой магазин» из задания).

- Стартовая страница «О нас»: что делает магазин и вклад каждого участника.
- Каталог игр трёх категорий (стратегия, вечеринка, семейные): поиск по названию, фильтр по категории и цене, сортировка, кнопка «В корзину».
- Корзина: цена за штуку, количество (+ / −, не ниже 1), удаление, сумма строки и общий итог; промокод `SALE10` — скидка 10 %.
- Счётчик товаров у пункта «Корзина» в навигации; корзина сохраняется в `localStorage` и восстанавливается после перезагрузки.

Стек: TypeScript, Vite (без фреймворка), Vitest, Prettier, GitHub Actions (CI и деплой на GitHub Pages).

## Мои задачи

| Задача                                                                   | PR                                                        | Что сделано                                                                |
| ------------------------------------------------------------------------ | --------------------------------------------------------- | -------------------------------------------------------------------------- |
| [#2](https://github.com/kashapov/rss-team-store/issues/2) README         | [#24](https://github.com/kashapov/rss-team-store/pull/24) | стек, запуск, правила Git (ветки, PR, merge)                               |
| [#4](https://github.com/kashapov/rss-team-store/issues/4) Данные товаров | [#26](https://github.com/kashapov/rss-team-store/pull/26) | список игр, категории, иконки категорий                                    |
| [#5](https://github.com/kashapov/rss-team-store/issues/5) Каталог        | [#30](https://github.com/kashapov/rss-team-store/pull/30) | карточки товаров, «В корзину», `formatPrice`                               |
| [#7](https://github.com/kashapov/rss-team-store/issues/7) Деплой         | [#32](https://github.com/kashapov/rss-team-store/pull/32) | GitHub Pages через Actions при push в `main`                               |
| [#8](https://github.com/kashapov/rss-team-store/issues/8) Фильтры        | [#37](https://github.com/kashapov/rss-team-store/pull/37) | поиск, категория, цена, сортировка; чистая `filterAndSortProducts` + тесты |
| [#17](https://github.com/kashapov/rss-team-store/issues/17) «О нас»      | [#41](https://github.com/kashapov/rss-team-store/pull/41) | описание магазина и вклад команды (общий PR; структура и свой блок)        |

Также ревьюил PR напарника: корзина, промокод, счётчик, localStorage.

Логика фильтров вынесена в чистые функции в `src/core` и покрыта unit-тестами (`*.test.ts` рядом с кодом).

## Как работали

- Задачи на доске GitHub Projects: Todo → In Progress → In Review → Done; распределение — в [#13](https://github.com/kashapov/rss-team-store/issues/13), правила Git — в [#14](https://github.com/kashapov/rss-team-store/issues/14).
- Делили вертикально: у каждого фича целиком (логика, интерфейс, тесты).
- Ветки `feat/…`, `fix/…`, `chore/…`, `docs/…`, conventional commits, PR с `Closes #N`.
- `main` защищён: мерж только через PR после approve и зелёного CI, merge commit без squash.

## Live coding на интервью

Функция `filterAndSortProducts` (`src/core/filterProducts.ts`): список товаров и опции фильтров → отфильтрованный и отсортированный список.
