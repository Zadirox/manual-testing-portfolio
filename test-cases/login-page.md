# Тест-кейсы: Страница логина (saucedemo.com)

**Предусловие:** Открыта страница https://www.saucedemo.com

---

### TC-LOGIN-01: Успешная авторизация

**Шаги:**
1. Ввести в поле Username значение `standard_user`
2. Ввести в поле Password значение `secret_sauce`
3. Нажать кнопку "LOGIN"

**Ожидаемый результат:**
- URL изменяется на `.../inventory.html`
- Отображается заголовок "Products"

---

### TC-LOGIN-02: Авторизация заблокированного пользователя

**Шаги:**
1. Ввести в поле Username значение `locked_out_user`
2. Ввести в поле Password значение `secret_sauce`
3. Нажать кнопку "LOGIN"

**Ожидаемый результат:**
- Появляется красное сообщение об ошибке "Epic sadface: Sorry, this user has been locked out."