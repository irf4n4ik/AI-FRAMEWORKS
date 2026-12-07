# Прикладные системы и фреймворки искусственного интеллекта

Репозиторий для выполнения пяти лабораторных работ по исследованию алгоритмов машинного обучения в задачах **классификации** и **регрессии**.

## Наборы данных

### Классификация

- [League of Legends Challenger Ranked Games](https://www.kaggle.com/datasets/gyejr95/league-of-legends-challenger-rank-game10min15min)
- Файл: `Challenger_Ranked_Games_10minute.csv`
- Цель: предсказать `blueWins` по статистике матча на 10-й минуте.
- `gameId` и `redWins` не используются как признаки.

### Регрессия

- [Video Games Sales Dataset](https://www.kaggle.com/datasets/sidtwr/videogames-sales-dataset)
- Файл: `Video_Games_Sales_as_at_22_Dec_2016.csv`
- Цель: предсказать `Global_Sales` в миллионах копий.
- Региональные продажи не используются как признаки.

## Лабораторные работы

| № | Алгоритм | Классификация | Регрессия |
|---|---|---|---|
| [1](lab1.ipynb) | KNN (метод ближайших соседей) | KNeighborsClassifier | KNeighborsRegressor |
| [2](lab2.ipynb) | Логистическая и линейная регрессия | LogisticRegression | LinearRegression |
| [3](lab3.ipynb) | Решающее дерево | DecisionTreeClassifier | DecisionTreeRegressor |
| [4](lab4.ipynb) | Случайный лес | RandomForestClassifier | RandomForestRegressor |
| [5](lab5.ipynb) | Градиентный бустинг | GradientBoostingClassifier | GradientBoostingRegressor |

В каждой работе создаются sklearn-бейзлайны, проверяются гипотезы улучшения, реализуется собственная версия алгоритма и сравниваются результаты. [Итоговый ноутбук](results.ipynb) читает сохранённые таблицы работ 1–5 и строит общее сравнение.
