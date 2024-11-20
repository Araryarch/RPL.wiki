```sql
-- Active: 1731403041750@@127.0.0.1@3306@pendahuluan3

-- ! nomor 1
SELECT * FROM transaksi
WHERE tanggal_transaksi BETWEEN '2023-10-15' AND '2023-10-30'

-- ! nomor 2
SELECT 
    t.id_transaksi AS ID_TRANSAKSI,
    SUM(mm.harga_minuman * tm.jumlah_minuman) AS TOTAL_HARGA
FROM transaksi t
JOIN transaksi_minuman tm ON t.id_transaksi = tm.tm_transaksi_id
JOIN menu_minuman mm ON tm.tm_menu_minuman_id = mm.id_minuman
GROUP BY t.id_transaksi;

-- ! nomor 3
SELECT 
    c.*,
    SUM(mm.harga_minuman * tm.jumlah_minuman) AS Total_Belanja
FROM customer c
JOIN transaksi t ON c.id_customer = t.customer_id_customer
JOIN transaksi_minuman tm ON t.id_transaksi = tm.tm_transaksi_id
JOIN menu_minuman mm ON tm.tm_menu_minuman_id = mm.id_minuman
WHERE t.tanggal_transaksi BETWEEN '2023-10-01' AND '2023-10-15'
GROUP BY c.id_customer
ORDER BY c.nama_customer;

-- ! nomor 4
SELECT DISTINCT 
    p.*
FROM pegawai p
JOIN transaksi t ON p.nik = t.pegawai_nik
JOIN customer c ON t.customer_id_customer = c.id_customer
WHERE c.nama_customer LIKE 'Davi%' OR c.nama_customer LIKE 'Sisil%' OR c.nama_customer LIKE 'Hendra%'

-- ! nomor 5
SELECT 
MONTH(t.tanggal_transaksi) AS BULAN,
YEAR(t.tanggal_transaksi) AS TAHUN,
SUM(tm.jumlah_minuman) AS JUMLAH_CUP
FROM transaksi t
JOIN transaksi_minuman tm ON t.id_transaksi = tm.tm_transaksi_id
GROUP BY YEAR(t.tanggal_transaksi), MONTH(t.tanggal_transaksi)
ORDER BY TAHUN DESC, BULAN ASC;

-- ! nomor 6
SELECT 
AVG(total_belanja) AS Rata_Rata_Belanja
FROM (
    SELECT 
    t.id_transaksi,
    SUM(mm.harga_minuman * tm.jumlah_minuman) AS total_belanja
    FROM transaksi t
    JOIN transaksi_minuman tm ON t.id_transaksi = tm.tm_transaksi_id
    JOIN menu_minuman mm ON tm.tm_menu_minuman_id = mm.id_minuman
    GROUP BY t.id_transaksi
) AS transaksi_total;

-- ! nomor 7
WITH AvgBelanja AS (
    SELECT 
    AVG(total_belanja) AS Rata_Rata_Belanja
    FROM (
        SELECT 
        t.customer_id_customer,
        SUM(mm.harga_minuman * tm.jumlah_minuman) AS total_belanja
        FROM transaksi t
        JOIN transaksi_minuman tm ON t.id_transaksi = tm.tm_transaksi_id
        JOIN menu_minuman mm ON tm.tm_menu_minuman_id = mm.id_minuman
        GROUP BY t.customer_id_customer
    ) AS TotalPerCustomer
)
SELECT 
    c.id_customer, 
    c.nama_customer, 
    TotalPerCustomer.total_belanja
FROM customer c
JOIN (
    SELECT 
    t.customer_id_customer,
    SUM(mm.harga_minuman * tm.jumlah_minuman) AS total_belanja
    FROM transaksi t
    JOIN transaksi_minuman tm ON t.id_transaksi = tm.tm_transaksi_id
    JOIN menu_minuman mm ON tm.tm_menu_minuman_id = mm.id_minuman
    GROUP BY t.customer_id_customer
) AS TotalPerCustomer
ON c.id_customer = TotalPerCustomer.customer_id_customer
WHERE TotalPerCustomer.total_belanja > (
    SELECT Rata_Rata_Belanja FROM AvgBelanja
);


-- ! nomor 8
SELECT 
    c.id_customer, 
    c.nama_customer
FROM customer c
LEFT JOIN membership m ON c.id_customer = m.m_id_customer
WHERE m.m_id_customer IS NULL;

-- ! nomor 9
SELECT 
    COUNT(DISTINCT t.customer_id_customer) AS Jumlah_Customer
FROM transaksi t
JOIN transaksi_minuman tm ON t.id_transaksi = tm.tm_transaksi_id
JOIN menu_minuman mm ON tm.tm_menu_minuman_id = mm.id_minuman
WHERE mm.nama_minuman = 'Mocha';

-- ! nomor 10
SELECT 
    c.nama_customer AS Nama_Customer,
    mm.nama_minuman AS Menu_Minuman,
    SUM(tm.jumlah_minuman) AS Total_Jumlah_Cup
FROM customer c
JOIN transaksi t ON c.id_customer = t.customer_id_customer
JOIN transaksi_minuman tm ON t.id_transaksi = tm.tm_transaksi_id
JOIN menu_minuman mm ON tm.tm_menu_minuman_id = mm.id_minuman
WHERE SUBSTRING(c.nama_customer, LENGTH(c.nama_customer) - 1, 1) IN ('A', 'a')
GROUP BY c.nama_customer, mm.nama_minuman
ORDER BY c.nama_customer, mm.nama_minuman;
```