# Баг-репорт #001: Некорректное сообщение об ошибке

**ID:** BUG-001
**Заголовок:** Система выдает сообщение "Username is required" при вводе пароля без логина
**Серьёзность:** Minor
**Приоритет:** Low

**Окружение:**
- Браузер: Google Chrome 143.0
- ОС: Windows 10
- Сайт: saucedemo.com

**Шаги для воспроизведения:**
1. Открыть страницу https://www.saucedemo.com
2. Оставить поле "Username" пустым
3. Ввести в поле "Password" любой текст
4. Нажать кнопку "LOGIN"

**Фактический результат (Actual Result):**
Под полем Username появляется ошибка: "Epic sadface: Username is required"

**Ожидаемый результат (Expected Result):**
Система должна выдать сообщение "Epic sadface: Username and password are required" (или подсветить оба поля), так как оба поля обязательны.

**Дополнительно (Attachments):**
[Скриншот ошибки](link)
