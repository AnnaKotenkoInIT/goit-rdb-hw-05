# Paragraph 1

USE hw3;

SELECT od.\*, (SELECT o.customer_id FROM orders AS o where od.order_id = o.id)
FROM order_details AS od;

# Paragraph 2

USE hw3;

SELECT od.\*
FROM order_details AS od
where order_id IN (SELECT o.id FROM orders AS o where o.shipper_id=3);

# Paragraph 3

USE hw3;

SELECT temp.order_id, AVG(temp.quantity) AS Average
FROM (SELECT \* FROM order_details AS od where od.quantity>10) AS temp
GROUP BY temp.order_id;

# Paragraph 4

USE hw3;

WITH temp AS (SELECT \* FROM order_details AS od where od.quantity>10)
SELECT temp.order_id, AVG(temp.quantity) AS Average
FROM temp
GROUP BY temp.order_id;

# Paragraph 5

USE hw3;

DROP FUNCTION IF EXISTS first_function;

DELIMITER //

CREATE FUNCTION hw3.first_function (
first_param FLOAT,
second_param FLOAT
)
RETURNS FLOAT
DETERMINISTIC
BEGIN
DECLARE result FLOAT;
SET result = first_param / second_param;
RETURN result;
END
//
DELIMITER ;

=========

SELECT
quantity,
first_function(quantity, 3) AS divided_quantity
FROM order_details;
