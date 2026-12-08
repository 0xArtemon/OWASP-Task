# A05:2025 Injection — SQL Injection (intro)

## 1. Загальна інформація
- **Категорія OWASP Top 10:** Injection (SQL Injection)
- **Завдання:** SQL Injection (intro)
- **Мета роботи:** Ознайомитися з принципами роботи мови SQL, зрозуміти механізм виникнення SQL-ін'єкцій та виконати практичні завдання з маніпулювання SQL-запитами (DML/DDL/DCL, рядкові та числові ін'єкції, вплив на тріаду CIA).

### Теоретична довідка
SQL-ін'єкція виникає тоді, коли користувацькі дані підставляються у SQL-запит без належної валідації чи параметризації, дозволяючи зловмиснику змінювати структуру та логіку запиту до бази даних. У межах вступного уроку розглядаються базові операції (DML, DDL, DCL), рядкові та числові ін'єкції, а також те, як подібні вразливості порушують конфіденційність, цілісність і доступність даних (тріада CIA).

## 2. Середовище та інструменти
- **ОС:** Kali Linux
- **Платформа контейнеризації:** Docker Engine
- **Цільовий стенд:** OWASP WebGoat (локальний контейнер)
- **Інструментарій:** Браузер, за потреби — Burp Suite / SQL-клієнт

---

## 3. Хід виконання роботи

### Крок 1. Отримання відділу працівника Bob Franco
У вступній частині уроку наведено приклад реляційної таблиці `employees` зі стовпцями `userid`, `first_name`, `last_name`, `department`, `salary` та `auth_tan`, а також розглядаються основні категорії SQL-команд (DML, DDL, DCL). На основі наведених даних потрібно визначити відділ, у якому працює **Bob Franco**.

<img width="523" height="207" alt="image" src="https://github.com/user-attachments/assets/d664b8a8-51ac-431f-8fe1-fb02db2475c9" />

Для отримання значення стовпця `department` для потрібного працівника виконуємо такий SQL-запит:

```sql
SELECT department FROM employees WHERE first_name='Bob' AND last_name='Franco'
```

<img width="1236" height="316" alt="image" src="https://github.com/user-attachments/assets/59fec74b-e300-48c6-ad91-70e2a4d1cda4" />

### Крок 2. Модифікація даних у таблиці `employees` (DML — `UPDATE`)
У блоці **Data Manipulation Language (DML)** розглядаються оператори для читання, додавання, оновлення та видалення записів (`SELECT`, `INSERT`, `UPDATE`, `DELETE`) і їхній вплив на конфіденційність, цілісність та доступність даних. Практичне завдання полягає в тому, щоб змінити відділ працівника **Tobi Barnett** на `'Sales'`.

Для оновлення значення в полі `department` використовуємо оператор `UPDATE` з умовою `WHERE`, щоб змінити лише потрібний рядок:

```sql
UPDATE employees SET department='Sales' WHERE first_name='Tobi' AND last_name='Barnett'
```

<img width="1233" height="295" alt="image" src="https://github.com/user-attachments/assets/406ee378-1c4b-4903-b8fe-7a8d2ac8129b" />

### Крок 3. Зміна структури таблиці `employees` (DDL — `ALTER TABLE`)
У блоці **Data Definition Language (DDL)** розглядаються оператори для створення, зміни та видалення об'єктів схеми бази даних (`CREATE`, `ALTER`, `DROP`) і їхній вплив на цілісність та доступність системи. Практичне завдання полягає в тому, щоб додати до таблиці `employees` новий стовпець `phone` типу `varchar(20)`.

Для модифікації схеми існуючої таблиці використовуємо оператор `ALTER TABLE`:

```sql
ALTER TABLE employees ADD phone varchar(20)
```

<img width="1231" height="201" alt="image" src="https://github.com/user-attachments/assets/46ddd443-e5af-4d43-af19-74da3cfc85ee" />

### Крок 4. Керування правами доступу до таблиці `grant_rights` (DCL — `GRANT`)
У блоці **Data Control Language (DCL)** розглядаються оператори для надання та відкликання прав доступу до об'єктів бази даних (`GRANT`, `REVOKE`) і те, як їхня ін'єкція може порушити конфіденційність або доступність системи. Практичне завдання полягає в тому, щоб надати права на таблицю `grant_rights` користувачу `unauthorized_user`.

Для видачі прав використовуємо оператор `GRANT`:

```sql
GRANT ALL ON grant_rights TO unauthorized_user;
```

<img width="1231" height="181" alt="image" src="https://github.com/user-attachments/assets/3af464a5-e95e-4024-9d27-1c4c27cd64ee" />

### Крок 5. Рядкова SQL-ін'єкція (String SQL injection)
У завданні **Try It! String SQL injection** запит формується через конкатенацію рядків у параметрі `last_name`, що дозволяє додати власну умову з логічним `OR` і завжди істинним виразом `'1' = '1'`.

```sql
SELECT * FROM user_data WHERE first_name = 'John' and last_name = 'Smith' or '1' = '1'
```

У результаті запит повертає повний список записів із таблиці `user_data` (`USERID`, `FIRST_NAME`, `LAST_NAME`, `CC_NUMBER`, `CC_TYPE`, `LOGIN_COUNT`), що показує порушення конфіденційності даних.

<img width="1292" height="517" alt="image" src="https://github.com/user-attachments/assets/a46fdab5-6342-400a-95df-12f9d02d9225" />

### Крок 6. Числова SQL-ін'єкція (Numeric SQL injection)
У завданні **Try It! Numeric SQL injection** запит будується через конкатенацію числових значень (`"SELECT * FROM user_data WHERE login_count = " + Login_Count + " AND userid = " + User_ID;`), без одинарних лапок навколо параметрів.

Оскільки вразливим є поле `User_Id`, передаємо туди вираз `1 OR 1=1` (а в `Login_Count` вказуємо `1`), що змушує умову завжди повертати істину для всіх рядків таблиці:

```sql
SELECT * From user_data WHERE Login_Count = 1 and userid= 1 OR 1=1
```

У результаті додаток виводить усі записи з таблиці `user_data`, підтверджуючи можливість витоку даних через числову ін'єкцію.

<img width="1288" height="550" alt="image" src="https://github.com/user-attachments/assets/0ffdd225-9fb9-42f0-a84e-94f59ee9167d" />

### Крок 7. Порушення конфіденційності через String SQL injection
У завданні **Compromising confidentiality with String SQL injection** запит формується конкатенацією рядків для полів `last_name` та `auth_tan` (`"SELECT * FROM employees WHERE last_name = '" + name + "' AND auth_tan = '" + auth_tan + "';"`). За умовою сценарію потрібно отримати дані всіх працівників таблиці `employees`, а не лише власного запису.

В **Employee Name** передаємо значення `1`, а в **Authentication TAN** — payload `1' OR '1'='1`, закриваючи рядковий літерал та додаючи умову, яка завжди повертає істину:

```sql
SELECT * FROM employees WHERE last_name = '1' AND auth_tan = '1' OR '1'='1'
```

У результаті додаток виводить дані всіх співробітників (`SALARY`, `AUTH_TAN`, `DEPARTMENT`), що демонструє порушення конфіденційності даних (Confidentiality).

<img width="1260" height="524" alt="image" src="https://github.com/user-attachments/assets/1179ba70-503f-4db1-98b4-d72d9b4166fe" />

### Крок 8. Порушення цілісності через Query chaining (SQL injection)
У завданні **Compromising Integrity with Query chaining** використовується об'єднання запитів через символ `;`, що дозволяє дописати до початкового `SELECT` додатковий оператор модифікації даних та змінити зарплату користувача John Smith (`auth_tan = '3SL99A'`) на найбільшу в таблиці.

В **Employee Name** передаємо `1`, а в **Authentication TAN** — payload `1' OR '1'='1'; UPDATE employees SET salary=99999 WHERE auth_tan='3SL99A`. Нижче наведено підсумковий SQL-запит, який формується після конкатенації вхідних даних:

```sql
SELECT * FROM employees WHERE last_name = '1' AND auth_tan = '1' OR '1'='1'; UPDATE employees SET salary=99999 WHERE auth_tan='3SL99A'
```

У результаті значення `SALARY` для запису з `AUTH_TAN = '3SL99A'` змінюється на `99999`, що демонструє порушення цілісності даних (Integrity).

<img width="1231" height="438" alt="image" src="https://github.com/user-attachments/assets/8b1d7f4c-23b1-4913-a19e-e244c2f31d3a" />

### Крок 9. Порушення доступності через DROP TABLE (Compromising Availability)
У завершальному практичному завданні **Compromising Availability** розглядається третя складова тріади CIA — доступність даних — та спосіб її порушення шляхом повного видалення таблиці `access_log`.

Для закриття рядкового літералу, об'єднання запитів через `;`, виконання `DROP TABLE access_log` та відсікання хвоста початкового запиту через `--` використовуємо payload:

```sql
'; DROP TABLE access_log; --
```

У результаті таблиця `access_log` видаляється повністю, що унеможливлює доступ до збережених у ній логів і демонструє порушення доступності даних (Availability).

<img width="1229" height="444" alt="image" src="https://github.com/user-attachments/assets/90e9d75f-9f68-40f0-be0f-666bbeee6206" />

---

## 4. Висновки та рекомендації щодо захисту
- **Причина вразливості:** користувацькі дані підставлялися безпосередньо у SQL-запити (через конкатенацію рядків або чисел без санітизації та параметризації), а СУБД дозволяла об'єднувати кілька операторів в одному запиті (`;`) та виконувати деструктивні дії (`UPDATE`, `DROP`).
- **Як захиститися:**
  - Використовувати параметризовані запити (Prepared Statements) та сувору типізацію вхідних даних замість конкатенації рядків.
  - Застосовувати принцип найменших привілеїв (Least Privilege) для облікового запису БД, з яким працює вебдодаток (обмежити права на `DROP`, `ALTER`, `GRANT` та доступ до службових/чутливих таблиць).
  - Вести валідацію вводу на стороні сервера та вимикати підтримку множинних запитів (stacked queries) там, де вона не потрібна.
