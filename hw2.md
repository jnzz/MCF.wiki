# Домашка 2

* [Event Storming](https://raw.githubusercontent.com/jnzz/MCF/main/2_ES.pdf)
* [Data Model](https://raw.githubusercontent.com/jnzz/MCF/main/2_DM.pdf)

## Домены
* Обработка заказов
* Подбор исполнителей
* Хранение расходников
* Отбор кандидатов
* Ставки

| Поддомен | Предполагаемый вид поддомена | Выделенный боундед-контекст|
|---|---|---|
|Обработка заказов|core|Заказы|
|Подбор исполнителей|core|Заказы|
|Хранение расходников|generic|Склад|
|Отбор кандидатов|generic|Найм|
|Ставки|supporting|Ставки|

## Bounded context
![](https://raw.githubusercontent.com/jnzz/MCF/main/2_Bounded_context.svg)

## Важные характеристики для проекта
Конечно выбираем микросервисную архитектуру, потому что это модно.
Каждый сервис — отдельный поддомен.

## Итоговая модель
![](https://raw.githubusercontent.com/jnzz/MCF/main/2_Model.svg)
