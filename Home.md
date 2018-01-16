Welcome to the sysAdmin wiki!
Поиск дубликатов
SELECT mac, COUNT(*) FROM addresses GROUP BY mac HAVING COUNT(*) > 1