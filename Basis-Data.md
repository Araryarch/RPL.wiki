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
```