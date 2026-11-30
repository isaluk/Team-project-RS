# Сдача: team-project-interview

## Команда

- Кандидат: Irina S. — [@isaluk](https://github.com/isaluk)
- Напарник и интервьюер: Arseniy M. — [@Maslovars](https://github.com/Maslovars)

## Интервью

**Запись, где я кандидат:** [смотреть видео](https://youtu.be/9Vhhis7VTew)

## Ссылки

- Деплой: https://isaluk.github.io/Team-project-RS/
- Репозиторий: https://github.com/isaluk/Team-project-RS
- Доска задач «The Potion Shop»: https://github.com/users/isaluk/projects/1

## Что делает приложение

«Лавка зелий» — интернет-магазин волшебных зелий на TypeScript и Vite без фреймворков:

- каталог с поиском, фильтрами по категории, редкости и цене и сортировкой;
- котёл-корзина: изменение количества, удаление, промокоды, итоги со скидкой, оформление заказа;
- корзина сохраняется в `localStorage` и остаётся после перезагрузки;
- страница «О нас» с избранными зельями и информацией о команде;
- переход между страницами через hash-адреса: `#/about`, `#/catalog`, `#/cart`.

Логика отделена от интерфейса и покрыта unit-тестами на Vitest. Каждое изменение прошло через pull request, ревью напарника и проверку CI.

## Мои задачи

| Задача                                                     | Что сделано                                             |
| ---------------------------------------------------------- | ------------------------------------------------------- |
| [#2](https://github.com/isaluk/Team-project-RS/issues/2)   | Разметка страницы и точка входа                         |
| [#4](https://github.com/isaluk/Team-project-RS/issues/4)   | Проверки в pull request (CI: lint, format, test, build) |
| [#6](https://github.com/isaluk/Team-project-RS/issues/6)   | Деплой на GitHub Pages                                  |
| [#10](https://github.com/isaluk/Team-project-RS/issues/10) | Типы и данные товаров                                   |
| [#12](https://github.com/isaluk/Team-project-RS/issues/12) | Промокод и подсчёт итогов                               |
| [#16](https://github.com/isaluk/Team-project-RS/issues/16) | Формат цены, склонение и адреса                         |
| [#19](https://github.com/isaluk/Team-project-RS/issues/19) | Набор для интерфейса (ui-kit)                           |
| [#23](https://github.com/isaluk/Team-project-RS/issues/23) | Страница «О нас»                                        |
| [#28](https://github.com/isaluk/Team-project-RS/issues/28) | Страница корзины                                        |
| [#32](https://github.com/isaluk/Team-project-RS/issues/32) | Данные команды                                          |

## Live coding

На записи я пишу unit-тесты для функции `calculateTotals` (`src/logic/totals.ts`), запускаю их и разбираю результат.
