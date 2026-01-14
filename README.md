CREATE TABLE sales (product_id INT, amount DECIMAL, sale_date DATE);
INSERT INTO sales VALUES
(1, 5000, '2025-01-10'), (2, 3000, '2025-01-10'),
(1, 4000, '2025-01-11'), (3, 8000, '2025-01-11');

-- Создаем таблицу для отчётов, если ещё не создана
CREATE TABLE IF NOT EXISTS reports (
    sale_date DATE,
    product_id INT,
    total DECIMAL,
    rank INT
);

-- Создаем процедуру
CREATE OR REPLACE PROCEDURE daily_sales_report()
LANGUAGE plpgsql
AS $$
DECLARE
    inserted_count INT;
BEGIN
    -- Очищаем старые данные
    DELETE FROM reports;
    -- Вставляем новые данные с оконными функциями
    INSERT INTO reports (sale_date, product_id, total, rank)
    SELECT
        sale_date,
        product_id,
        SUM(amount) OVER (ORDER BY sale_date) AS total,  -- нарастающий итог
        RANK() OVER (PARTITION BY sale_date ORDER BY amount DESC) AS rank -- ранжирование по дню
    FROM sales;
    -- Получаем количество вставленных записей
    GET DIAGNOSTICS inserted_count = ROW_COUNT;
    -- Возвращаем количество записей
    RAISE NOTICE 'Inserted % records into reports', inserted_count;
END;
$$;

Очистка старых данных
DELETE FROM reports;

Нарастающий итог по дням
SUM(amount) OVER (ORDER BY sale_date) AS total

Ранжирование товаров по продажам за день
RANK() OVER (PARTITION BY sale_date ORDER BY amount DESC) AS rank

Возврат количества записей
GET DIAGNOSTICS inserted_count = ROW_COUNT;
RAISE NOTICE 'Inserted % records into reports', inserted_count;

Запуск процедуры
CALL daily_sales_report();

После выполнения можно проверить содержимое таблицы:
SELECT * FROM reports ORDER BY sale_date, rank;
