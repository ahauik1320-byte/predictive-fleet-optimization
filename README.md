# Predictive Fleet Optimization: SQL Telemetry Audit (Diesel & Tires)

**Author:** Baruni Cervantes | [LinkedIn](https://www.linkedin.com/in/baruni-david-c-2b78a157/) | [Tableau Public Dashboard](https://public.tableau.com/app/profile/baruni.david.cervantes.su.rez/viz/Predictive_Fleet_Optimization_2026/ExecutiveDashboard) | [Medium Case Study](https://medium.com/@ahauik1320/from-the-freight-yard-to-bigquery-a-250-000-trip-sql-fleet-audit-7019a26c78d5)
---

## 1. Executive Summary (Ask)
Commercial freight fleets lose significant margin to two preventable operational leaks: excessive fuel consumption and unplanned roadside maintenance. Drawing on my prior operational experience as a Diesel & Tire Inspector dispatching freight routes, I audited **250,000 fleet trip records** in **Google Cloud BigQuery** to identify the root causes of fuel waste and maintenance cost spikes.

**Core Finding:** Route type and vehicle class did not explain fuel inefficiency. Instead, **low tire pressure (`<32 PSI`)**—present in **28.75%** of all trips—acted as a leading indicator of neglected preventative maintenance, driving **+39.35% higher fuel burn**, **3.11x higher maintenance costs**, and **3.44x higher downtime**.

---

## 2. Data Source & Transparency (Prepare)
* **Source:** Kaggle — *Logistics Vehicle Maintenance History Dataset* (`logistics_predictive_maintenanceV2.csv`, 96 MB, 250,000 rows).
* **Warehouse:** Ingested as a native table into Google Cloud BigQuery (`tum_fleet_optimization.maintenance_history`).
* **Data Ethics & Limitations:** This is an open-source, simulated telemetry dataset (tire pressure ranges from `16.88` to `44.28 PSI`, consistent with light-duty vehicles rather than Class 8 heavy trucks that typically operate at `90–110+ PSI`). It is used here strictly to demonstrate an end-to-end cloud SQL auditing and operational modeling workflow.

---

## 3. Data Quality Audit (Process)
Before conducting business analysis, I ran a full validation check across all `250,000` rows to verify completeness and boundary integrity:

```sql
SELECT
  COUNT(*) AS total_rows,
  COUNTIF(Vehicle_ID IS NULL) AS null_vehicle_id,
  COUNTIF(Tire_Pressure IS NULL) AS null_tire_pressure,
  COUNTIF(Fuel_Consumption IS NULL) AS null_fuel,
  COUNTIF(Maintenance_Cost IS NULL) AS null_cost,
  MIN(Tire_Pressure) AS min_psi,
  MAX(Tire_Pressure) AS max_psi,
  MIN(Fuel_Consumption) AS min_fuel,
  MAX(Fuel_Consumption) AS max_fuel,
  MIN(Maintenance_Cost) AS min_cost,
  MAX(Maintenance_Cost) AS max_cost
FROM
  `cad2026project.tum_fleet_optimization.maintenance_history`;
