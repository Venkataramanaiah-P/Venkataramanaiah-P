<div align="center">

<!-- Header Banner -->
<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:00d4aa,100:0a0f1e&height=200&section=header&text=Venkataramanaiah%20Poliboyina&fontSize=32&fontColor=ffffff&fontAlignY=38&desc=GIS%20Engineer%20%7C%20Remote%20Sensing%20%7C%20AI%20Geospatial%20Specialist&descAlignY=58&descSize=16"/>

</div>

---

## 👋 About Me

I am a **Civil Engineer and Survey professional with 25 years of field experience**, currently serving as **Survey Manager on India's Bullet Train Project (L&T MAHSR)**. Over the past year I have built a full modern GIS stack — combining satellite remote sensing, spatial databases, and Python automation into end-to-end geospatial solutions.

> *"My field background means I understand why spatial accuracy matters — not just the software, but the real-world consequence of wrong projections and bad data."*

---

## 🛠️ Tech Stack

### Geospatial Tools
![QGIS](https://img.shields.io/badge/QGIS_3.40-589632?style=for-the-badge&logo=qgis&logoColor=white)
![Google Earth Engine](https://img.shields.io/badge/Google_Earth_Engine-4285F4?style=for-the-badge&logo=google&logoColor=white)
![PostGIS](https://img.shields.io/badge/PostGIS-336791?style=for-the-badge&logo=postgresql&logoColor=white)

### Python Stack
![Python](https://img.shields.io/badge/Python_3.12-3776AB?style=for-the-badge&logo=python&logoColor=white)
![GeoPandas](https://img.shields.io/badge/GeoPandas-139C5A?style=for-the-badge&logo=pandas&logoColor=white)
![Rasterio](https://img.shields.io/badge/Rasterio-FF6B35?style=for-the-badge&logo=python&logoColor=white)

### Database & ML
![PostgreSQL](https://img.shields.io/badge/PostgreSQL_18-316192?style=for-the-badge&logo=postgresql&logoColor=white)
![scikit-learn](https://img.shields.io/badge/Random_Forest-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)
![SHAP](https://img.shields.io/badge/SHAP_Analysis-FF4B4B?style=for-the-badge&logo=python&logoColor=white)

### Remote Sensing Data
![Sentinel-2](https://img.shields.io/badge/Sentinel--2_(10m)-1B4F72?style=for-the-badge&logo=satellite&logoColor=white)
![Landsat](https://img.shields.io/badge/Landsat_8%2F9-2E86AB?style=for-the-badge&logo=nasa&logoColor=white)

---

## 🗺️ Featured Projects

### 🏥 P4 — PyQGIS Hospital Accessibility Analysis · Maharashtra
> **Tools:** PyQGIS 3.40 · EPSG:32643 · Python · Shapefiles

Automated end-to-end spatial pipeline processing **7,604 hospitals across 36 Maharashtra districts**.

- ✅ Reprojected to metric CRS (EPSG:32643) → 5km buffer → spatial join to districts
- ✅ Calculated hospital density per 1,000 km²
- ✅ Identified **3 underserved sub-districts** with critical coverage gaps
- ✅ **Pune:** 873 hospitals | **Mumbai Suburban:** 1,621/1,000 km² | Overall coverage: **24%**

📁 [`maharashtra-hospital-accessibility`](https://github.com/Venkataramanaiah-P/maharashtra-hospital-accessibility)

---

### ⚠️ P5 — PostGIS Urban Risk Analysis · Maharashtra
> **Tools:** PostGIS · PostgreSQL 18 · Python ETL · SQLAlchemy · CTE · RANK()

Full Python ETL pipeline + advanced spatial SQL to identify high-risk infrastructure zones.

- ✅ `ST_Within` spatial joins → district-level hospital aggregation
- ✅ `CTE + RANK() + CASE` SQL → LOW / MEDIUM / HIGH RISK classification
- ✅ Materialized Views for fast repeated queries
- ✅ **Finding:** Garhchiroli district = 39 hospitals → **HIGH RISK** 🔴
- ✅ GIST spatial index + VACUUM ANALYZE on every load

📁 [`maharashtra-postgis-hospital-risk`](https://github.com/Venkataramanaiah-P/maharashtra-postgis-hospital-risk)

---

### 🌿 P1 — GEE NDVI Mapping · Pune 2023
> **Tools:** Google Earth Engine Python API · Sentinel-2 SR · 10m resolution

- ✅ Cloud-filtered Sentinel-2 composite (< 20% cloud cover)
- ✅ NDVI = (B8 − B4) / (B8 + B4), scale factor ÷ 10,000
- ✅ **Mean NDVI = 0.350 | Max NDVI = 0.902**

📁 [`gee-ndvi-pune`](https://github.com/Venkataramanaiah-P/gee-ndvi-pune)

---

### 📊 P2 — GEE NDVI Time Series · Maharashtra 2019–2023
> **Tools:** GEE Python API · Sentinel-2 · 36 districts · 60 monthly composites

- ✅ Monthly NDVI composites across all 36 Maharashtra districts
- ✅ 5-year temporal trend analysis (2019–2023)
- ✅ Seasonal vegetation pattern detection

📁 [`Time_Series_Maharastra`](https://github.com/Venkataramanaiah-P/Time_Series_Maharastra)

---

### 🗾 P3 — GEE LULC Classification · Random Forest + SHAP
> **Tools:** GEE · Random Forest · SHAP · Sentinel-2 · Pune 2023

- ✅ 5-class land use classification: Urban, Vegetation, Water, Cropland, Barren
- ✅ **Overall Accuracy: 68% | Kappa: 0.60**
- ✅ SHAP explainability analysis — spectral band feature importance
- ✅ Explainable AI applied to satellite remote sensing

📁 [`lulc-pune-classification`](https://github.com/Venkataramanaiah-P/lulc-pune-classification)

---

## 📈 GitHub Stats

<div align="center">

![Venkat's GitHub Stats](https://github-readme-stats.vercel.app/api?username=Venkataramanaiah-P&show_icons=true&theme=dark&bg_color=0a0f1e&title_color=00d4aa&icon_color=00d4aa&text_color=e8edf5&border_color=2a3a55)

![Top Languages](https://github-readme-stats.vercel.app/api/top-langs/?username=Venkataramanaiah-P&layout=compact&theme=dark&bg_color=0a0f1e&title_color=00d4aa&text_color=e8edf5&border_color=2a3a55)

</div>

---

## 💼 Professional Background

| Field | Detail |
|---|---|
| 🏗️ Current Role | Survey Manager — L&T MAHSR Bullet Train Project |
| 📅 Experience | 25 Years Civil Engineering & Survey |
| 📍 Location | Guntur, Andhra Pradesh, India |
| 🎯 Target | Remote GIS Freelance · $20–$40/hr |
| 🛰️ Specialization | Satellite Remote Sensing · Spatial Databases · PyQGIS Automation |

---

## 🔑 Core Competencies

```
Spatial Analysis     ████████████████████  Expert
PyQGIS Automation    ███████████████░░░░░  Advanced  
PostGIS / SQL        ███████████████░░░░░  Advanced
Google Earth Engine  ██████████████░░░░░░  Advanced
Remote Sensing       ████████████████████  Expert
Python (GIS Stack)   ██████████████░░░░░░  Advanced
Field Survey / GPS   ████████████████████  Expert (25 yrs)
```

---

## 📫 Connect With Me

<div align="center">

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/venkataramanaiahpoliboyina)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:ramanaiahpoliboyina@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Venkataramanaiah-P)

📞 **+91 9885569601** | 📧 **ramanaiahpoliboyina@gmail.com**

</div>

---

## 🌐 Open to Work

> 🟢 **Available for Remote Freelance Contracts**
> 
> GIS Analysis · PyQGIS Automation · PostGIS Spatial DB · Google Earth Engine · Remote Sensing · AI Geospatial Training · Civil Engineering + Python

---

<div align="center">
<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0a0f1e,100:00d4aa&height=100&section=footer"/>
</div>
