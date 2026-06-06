# 🗄️ Oracle & SQL Server — Data Solutions

> **Enterprise database solutions: PL/SQL scripts, data modeling, ETL processes, high availability and data management.**

[![Oracle](https://img.shields.io/badge/Oracle_21c-F80000?style=for-the-badge&logo=oracle&logoColor=white)]()
[![PL/SQL](https://img.shields.io/badge/PL%2FSQL-F80000?style=for-the-badge&logo=oracle&logoColor=white)]()
[![SQL Server](https://img.shields.io/badge/SQL_Server-CC2927?style=for-the-badge&logo=microsoft-sql-server&logoColor=white)]()
[![Linux](https://img.shields.io/badge/Oracle_Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)]()

---

## 🎯 Overview

This repository contains enterprise-grade **database scripts, models, and configurations** developed for production environments in health, BPO, and financial services sectors.

Includes Oracle Database 21c administration, PL/SQL development, SQL Server T-SQL, ETL processes, and high availability configurations using **Corosync + Pacemaker** on Oracle Linux.

---

## 🗂️ Repository Structure

```
oracle-sql-data-solutions/
│
├── 📁 oracle/
│   ├── plsql-scripts/      # PL/SQL procedures, functions and packages
│   ├── data-modeling/      # Entity-relationship diagrams and DDL scripts
│   ├── etl-processes/      # Extract, Transform, Load scripts
│   ├── query-optimization/ # Performance tuning queries and indexes
│   └── high-availability/  # Corosync + Pacemaker configuration scripts
│
├── 📁 sql-server/
│   ├── tsql-scripts/       # T-SQL stored procedures and functions
│   ├── ssrs-queries/       # Queries for SQL Server Reporting Services
│   └── maintenance/        # Database maintenance scripts
│
├── 📁 data-warehouse/
│   ├── star-schema/        # Star schema designs
│   ├── dimension-tables/   # Dimension table scripts
│   └── fact-tables/        # Fact table scripts
│
└── 📁 docs/               # Technical documentation
```

---

## 🛠️ Technologies Used

| Technology | Version | Purpose |
|-----------|---------|---------|
| **Oracle Database** | 21c | Primary RDBMS |
| **PL/SQL** | Oracle 21c | Stored procedures, packages, triggers |
| **SQL Server** | 2019 | Secondary RDBMS |
| **T-SQL** | SQL Server 2019 | Reporting and analytics queries |
| **Oracle Linux** | 8/9 | Server OS |
| **Corosync** | 3.x | Cluster messaging layer |
| **Pacemaker** | 2.x | Cluster resource manager |
| **Python** | 3.x | ETL automation scripts |

---

## 📊 Key Solutions

### 1. 🔄 ETL Pipeline — Multi-Source Integration
Integrates data from Oracle, SQL Server, and flat files into a unified data warehouse layer for BI reporting.

```sql
-- Oracle: Procedure for daily sales data integration
CREATE OR REPLACE PROCEDURE load_daily_sales (
    p_load_date IN DATE DEFAULT SYSDATE
) AS
    v_records_loaded NUMBER := 0;
BEGIN
    INSERT INTO dw_sales_fact (
        date_key, product_key, channel_key, 
        quantity_sold, net_revenue, gross_margin
    )
    SELECT 
        TO_NUMBER(TO_CHAR(s.sale_date, 'YYYYMMDD')),
        p.product_key,
        c.channel_key,
        s.quantity,
        s.net_amount,
        s.net_amount - s.cost_amount
    FROM staging_sales s
    JOIN dim_products p ON p.product_code = s.product_code
    JOIN dim_channels c ON c.channel_code = s.channel_code
    WHERE s.sale_date = TRUNC(p_load_date)
    AND s.processed_flag = 'N';
    
    v_records_loaded := SQL%ROWCOUNT;
    COMMIT;
    
    DBMS_OUTPUT.PUT_LINE('Records loaded: ' || v_records_loaded);
    
    UPDATE staging_sales 
    SET processed_flag = 'Y' 
    WHERE sale_date = TRUNC(p_load_date);
    COMMIT;
END;
/
```

### 2. 📈 Query Optimization — Analytics Queries

```sql
-- Optimized sales analytics query with analytical functions
SELECT 
    p.product_name,
    c.channel_name,
    r.region_name,
    SUM(f.net_revenue)                                          AS total_revenue,
    SUM(f.net_revenue) OVER (PARTITION BY c.channel_name)      AS channel_total,
    ROUND(SUM(f.net_revenue) / 
          SUM(f.net_revenue) OVER () * 100, 2)                 AS pct_total,
    RANK() OVER (ORDER BY SUM(f.net_revenue) DESC)             AS revenue_rank
FROM dw_sales_fact f
JOIN dim_products p  ON p.product_key  = f.product_key
JOIN dim_channels c  ON c.channel_key  = f.channel_key
JOIN dim_regions r   ON r.region_key   = f.region_key
JOIN dim_dates d     ON d.date_key     = f.date_key
WHERE d.year = EXTRACT(YEAR FROM SYSDATE)
GROUP BY p.product_name, c.channel_name, r.region_name
ORDER BY total_revenue DESC;
```

### 3. ⚙️ High Availability — Corosync + Pacemaker

Configuration for Oracle Database active/passive cluster on Oracle Linux with automatic failover:

```bash
# Cluster status check
pcs status

# Oracle resource configuration
pcs resource create oracle-db ocf:heartbeat:oracle \
    sid=ORCL \
    op start timeout=120s \
    op stop timeout=120s \
    op monitor timeout=60s interval=30s

# Failover constraints
pcs constraint order start vip then start oracle-db
```

---

## 📋 Requirements

- Oracle Database 21c or compatible version
- SQL Server 2016+ for T-SQL scripts
- Oracle Linux 8/9 for HA configurations
- Python 3.8+ for automation scripts

---

## 👤 Author

**Americo Enrique Cano Sibrian**  
Business Intelligence & Analytics Specialist | Guatemala

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/americo-cano-bi/)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:aecano407@gmail.com)

---

*Enterprise data solutions — from transactional systems to strategic analytics.*
