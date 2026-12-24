# OLTP Coffee Shop (POS)

Basis data transaksional (OLTP) sebuah usaha kedai kopi dengan 3 outlet, berisi 53.820 struk penjualan periode 2 Januari – 30 September 2025. 
## Isi paket

| File | Isi |
|---|---|
| `coffeeshop_oltp_postgresql.sql` | Skema + data untuk PostgreSQL (dibuat di schema `coffeeshop`) |
| `coffeeshop_oltp_mysql.sql` | Skema + data untuk MySQL 8 (dibuat di database `coffeeshop`) |
| `csv/` | Satu file CSV per tabel, jika ingin memuat dengan cara lain |

## Diagram relasi (ERD)

```mermaid
erDiagram
    outlet ||--o{ sales_order : "melayani"
    sales_order ||--|{ sales_order_item : "berisi"
    product ||--o{ sales_order_item : "terjual sebagai"
    product_category ||--o{ product : "mengelompokkan"
    sales_order ||--|| payment : "dibayar dengan"
    payment_method ||--o{ payment : "dipakai pada"
```
