
``` sql
-- Таблицы для примера
CREATE TABLE IF NOT EXISTS tabl1(
id INT,
name VARCHAR)

CREATE TABLE IF NOT EXISTS tabl2(
id INT,
name VARCHAR)

INSERT INTO tabl1 (id, name) VALUES
(1, '1'),
(1, '1'),
(2, '2'),
(3, '3');

INSERT INTO tabl2 (id, name) VALUES
(1, '1'),
(1, '1'),
(2, '2'),
(4, '4');
 
SELECT * FROM tabl1;
SELECT * FROM tabl2;
```


## Введение 
 
- Join нужны чтобы соединять 2 таблицы, при этом они не обязательно должны быть связаны друг с другом по Foregin Key


## Inner Join

- Является вариантом соединения по умолчанию 
- Объединяет данные у которых одинаковый ключ в 1 и 2 таблицах.

``` sql
SELECT *
FROM tabl1 t1
JOIN tabl2 t2 ON t1.id = t2.id
```

![[Pasted image 20250912234058.png]]




## Outer Left/Right Join





