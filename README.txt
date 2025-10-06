# Flask Auth App

## Как запустить приложение

### 1. Распакуйте архив
Распакуйте `flask_auth_app.zip` в удобную папку, например:
```
C:\Projects\flask_auth_app
```
или на Linux/macOS:
```
~/projects/flask_auth_app
```

### 2. Создайте виртуальное окружение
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

### 3. Установите зависимости
```
pip install -r requirements.txt
```

### 4. Запустите приложение
```
python app.py
```
После этого приложение будет доступно по адресу:
```
http://127.0.0.1:5000
```

### 5. Использование
- Зарегистрируйтесь на странице `/register`
- Войдите через `/login`
- После входа доступна страница `/dashboard`
- База данных создается автоматически (`users.db`)

### 6. Завершение работы
Нажмите `CTRL + C` в консоли для остановки сервера.

---

Автор: пример для пересдачи (Flask + SQLite + Login)
