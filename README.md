# Factory Defect Analysis: Machine 107

## 1. Business Problem
Line C melebihi target defect 2.50%. Management nak tau mesin mana punca utama.

## 2. Data
- 1,844 inspection records, 12 machines, 4 lines (Feb - Jun 2026)
- 64 downtime records
- Tools: Excel, Power BI

## 3. Data Cleaning
- Removed 104 records: 20 duplicates, 74 missing counts, 10 defects > units
- Corrected: 266 shift names, 176 dates
- Kept 69 records with no valid temperature - documented, not deleted

## 4. Key Findings
- Machine 107: Defect 2.55% (Feb) -> 7.72% (Jun), Temp 61.7°C -> 75.4°C
- Line C: 3.19% vs target 2.50% - only line above target
- Downtime: Machine 107 = 1,645 mins, 85% from overheating
- Night shift: 2.43% vs Day shift 2.05%

## 5. Recommendation
1. Inspect Machine 107 cooling system, sensor & mould immediately
2. Monitor 4 weeks post-repair, target < 2.50%
3. Investigate night shift conditions

## 6. Limitation
Correlation between temperature and defect does not prove causation.

## 7. Files
- Report_Project_1.pdf - full report
- factory_practice.csv - raw data
- dashboard.png - Power BI dashboard
