# pytest-exercises

Учебные упражнения по Python: небольшие функции и тесты на pytest.

## Что внутри

- `src/taxes.py` — `calculate_taxes()`: начисляет налог на список цен, проверяет отрицательные цену и ставку
- `src/add.py` — сложение и деление с обработкой деления на ноль
- `src/exercise.py`, `src/exercises.py` — задачи на списки: пересечение, палиндромы, разность множеств, площадь круга
- `tests/` — тесты pytest: фикстуры, параметризация, проверка исключений
- `htmlcov/` — отчёт о покрытии тестами

## Запуск

```bash
git clone https://github.com/MarinaStepanenko/pytest-exercises.git
cd pytest-exercises
poetry install
python main.py
```

## Тесты

```bash
pytest
```
