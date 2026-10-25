# Функциональные требования StudyCards

StudyCards — консольный Python-скрипт: читает Markdown-конспект, делает карточки «вопрос → ответ», экспортирует их в CSV для Anki и позволяет тренироваться в терминале.

## Формат конспекта (соглашение)
Каждый заголовок второго уровня `## ...` — вопрос. Текст под ним до следующего заголовка — ответ.

## Ключевые функции
| № | Функция | Страница | Релиз |
|---|---------|----------|-------|
| F1 | Разбор Markdown-конспекта | [[F1-Markdown-parsing]] | MVP v0.1 |
| F2 | Генерация карточек | [[F2-Card-generation]] | MVP v0.1 |
| F3 | Экспорт в CSV для Anki | [[F3-CSV-export]] | MVP v0.1 |
| F4 | Режим тренировки в терминале | [[F4-Training-mode]] | v0.2 |
| F5 | Статистика ответов | [[F5-Statistics]] | v0.3 |

## Список сценариев (use cases)
UC-1…UC-3 — [[F1-Markdown-parsing]]; UC-4…UC-5 — [[F2-Card-generation]]; UC-6…UC-7 — [[F3-CSV-export]]; UC-8…UC-9 — [[F4-Training-mode]]; UC-10…UC-11 — [[F5-Statistics]].

Всего: 11 сценариев.

См. также: [[Non-functional-requirements]], [[Architecture]], [[WBS]], [[Backlog]]