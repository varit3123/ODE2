# Второй вариант

Простая Django-версия проекта с двумя отдельными модулями.

## Структура

- `materials` - исходные материалы задания.
- `module-1` - первый модуль: регистрация, вход, заявка, кабинет, админка.
- `module-2` - второй модуль: тот же проект, дополненный фильтрами, сортировкой и пагинацией в админке.

## Запуск module-1

```powershell
cd "C:\Users\zhail\Desktop\Второй\module-1"
py manage.py migrate
py manage.py seed_demo
py manage.py runserver 127.0.0.1:8001
```

Открыть: http://127.0.0.1:8001/module-1/

## Запуск module-2

```powershell
cd "C:\Users\zhail\Desktop\Второй\module-2"
py manage.py migrate
py manage.py seed_demo
py manage.py runserver 127.0.0.1:8002
```

Открыть: http://127.0.0.1:8002/module-2/

## Данные для проверки

Пользователь: `demo26` / `Demo2026`

Администратор: `Admin26` / `Demo20`