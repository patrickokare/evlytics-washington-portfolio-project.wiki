
# ⚡ EVLytics: WA State Electric Vehicle Lakehouse Project

Welcome to **EVLytics**, a modern data platform that showcases how to build a Lakehouse for electric vehicle registration data from the Washington State Department of Licensing (DOL).  
It combines **Medallion Architecture**, **Delta Lake**, and **Dimensional Modeling (Kimball)** principles using Databricks.

Explore the navigation to dive into architecture, data modeling, enrichment logic, and transformation techniques.

---

## 🔎 Overview

This project demonstrates a complete end-to-end implementation of a **Lakehouse data platform** using:

- **Delta Lake** for ACID-compliant storage  
- **PySpark & Spark SQL** for transformations  
- **Medallion Architecture** (Bronze → Silver → Gold)  
- **Kimball-style Dimensional Modeling**

Core features include:

- Data enrichment with lookup files (e.g., electric utilities, geolocation, legislative districts)  
- Star Schema design with snapshot-based fact table  
- Support for Slowly Changing Dimensions (SCD Type 1/2)  
- Ready for BI/analytics integrations (Power BI, Dashboards)

---

## 🏗️ Architecture Design

| Layer   | Description |
|---------|-------------|
| Landing | Raw CSV data from WA DOL |
| Bronze  | Delta tables storing raw ingested data |
| Silver  | Cleaned and enriched data using lookups |
| Gold    | Dimensional modeling using star schema |
| Consumer| Notebooks, Dashboards, and Reports |

---

## 🔧 Tools & Stack

- **Platform:** Databricks (Lakehouse)  
- **Storage:** Delta Lake (cloud object storage)  
- **Modeling:** Kimball Star Schema  
- **Transformation:** PySpark + SQL  
- **Orchestration:** Notebooks / Pipelines  
- **Data Quality:** Column-level checks + filtering  
- **Docs & Tracking:** GitHub + Notion

---

## 🛠️ Ingestion & Bronze Layer

- Reads raw CSV files from WA DOL  
- Adds ingestion metadata:
  - `SourceSystem`
  - `IngestionDate`
  - `FileName`
  - `HASH_ID`
- Supports incremental ingestion using filename tracking
- Stored in Delta Lake (`EVLytics_bronze.RawVehiclePopulation`)

---

## ✨ Silver Layer (Transformation & Enrichment)

Applies transformation and enrichment logic including:

- Cleans up date fields, column types  
- Maps and replaces nulls, bad values  
- Enriches vehicle data using:
  - Electric Utility Lookup  
  - GeoPoint Lookup  
  - Legislative District Lookup  
  - FIPS/Census information  
- Assigns keys for each dimension for gold modeling  
- Joins surrogate keys from:
  - `DimLocation`, `DimElectricUtility`, `DimVehicle`, `DimGeoPoint`, etc.  
- Implements deduplication using `DOLVehicleID` and `HASH_ID`

---

## ⭐ Gold Layer: Dimensional Modeling

Uses snapshot-based **Fact Table** and **Dimensions**:

### Fact Table
- `Fact_ElectricVehicleRegistrations`  
- Snapshot granularity (`SnapshotDate`)  
- Foreign keys to dimension tables  
- Degenerate dimensions: `VIN`, `ElectricVehicleType`

### Dimension Tables
- `DimDate` – Calendar dates  
- `DimLocation` – Census tract, city, county  
- `DimVehicle` – Make, Model, Range, etc.  
- `DimElectricUtility` – Utility providers  
- `DimGeoPoint` – Longitude/Latitude coordinates  
- `DimLegislativeDistrict` – District name, number, geo details

---

## 📊 Sample Use Cases

- EV counts by make, city, and year  
- Time-trend analysis of EV adoption  
- Geo-spatial analysis by census tract  
- Legislative impact analysis by district  
- Dashboard-ready views for policy or business insights

---

## 🧠 Future Enhancements

- [ ] Add support for Slowly Changing Dimensions (Type 2)  
- [ ] Integrate charging station data  
- [ ] Create a time-series forecast model for EV adoption  
- [ ] Schedule orchestration using Databricks Jobs or Airflow  
- [ ] Deploy Power BI dashboards  
- [ ] Implement alerting/data observability with great expectations

---

## 📚 About

**Author:** Patrick Okare  
**LinkedIn:** [https://www.linkedin.com/in/patrickokare/](https://www.linkedin.com/in/patrickokare/)  
**Blog:** [Medium – Data Engineering Stories](https://medium.com/@karetech)

**⚠️ Disclaimer:** This project is for educational purposes only. Data sourced from the **Washington State Department of Licensing**.
