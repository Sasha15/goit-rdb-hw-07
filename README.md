1. SELECT id, date, YEAR(date) as year, MONTH(date) as month, DAY(date) as day FROM orders - вибір атрибутів дати і айді та окремо року, місяця і дня через спеціальні функції
2. SELECT id, date, date + INTERVAL 1 DAY as increased_date FROM orders - збільшили день на один
3. SELECT id, date, UNIX_TIMESTAMP(date) as unix_timestamp FROM orders - кількість секунд від початку відліку
4. SELECT COUNT(*) FROM orders WHERE date BETWEEN '1996-07-10 00:00:00' AND '1996-10-08 00:00:00' - рахуємо кількість замовлень в проміжку між 1996-07-10 та 1996-10-08
5. SELECT id, date, JSON_OBJECT('id', id, 'date', date) as json_object FROM orders; - виводжу json у запиті