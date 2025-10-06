# Flask Auth App

## Как запустить приложение

1. Создайте виртуальное окружение
**Windows (PowerShell):**
```
python -m venv venv
venv\Scripts\activate
```

**macOS / Linux:**
```
python3 -m venv venv
source venv/bin/activate
```

### 2. Установите зависимости
```
pip install -r requirements.txt
```

### 3. Запустите приложение
```
python app.py
```
После этого приложение будет доступно по адресу:
```
http://127.0.0.1:5000
```

### 4. Использование
- Зарегистрируйтесь на странице `/register`
- Войдите через `/login`
- После входа доступна страница `/dashboard`
- База данных создается автоматически (`users.db`)

### 5. Завершение работы
Нажмите `CTRL + C` в консоли для остановки сервера.

---

Автор: пример для пересдачи (Flask + SQLite + Login)
