# Week 7 Homework — Road Network Analysis & Disaster Response Strategy

**Course:** Spatial Data Analysis
**Student:** [Your Name]
**Study Area:** Hualien City, Taiwan

---

# 📌 Project Overview

This project integrates road network analysis, terrain risk data, and rainfall-based congestion modeling to evaluate disaster impacts on transportation accessibility in Hualien City under a typhoon scenario.

The workflow consists of:

* **A. Road Network Extraction and Archiving**
* **B. Bottleneck and Risk Diagnosis**
* **C. Dynamic Accessibility Analysis**
* **D. AI Strategy Briefing (Bonus)**

The final goal is to translate spatial analysis results into actionable disaster-response strategies.

---

# 🗺️ A. Road Network Extraction and Archiving

### Key Steps

* Extract road network using **OSMnx (drive network)**
* Project to **EPSG:3826**
* Compute:

  ```python
  travel_time = length / (speed / 3.6)
  ```
* Default speed = **40 km/h** when missing
* Save as `.graphml` for reuse

### Output

* `hualien_city_drive.graphml`
* `hualien_city_drive_3826.graphml`

---

# 🚧 B. Bottleneck and Risk Diagnosis

### Method

* Compute **Betweenness Centrality** using:

  ```python
  weight = travel_time
  ```
* Identify **Top 5 bottleneck nodes**

### Risk Integration

* Overlay with Week 4 terrain data
* Use nearest spatial join to assign:

  ```
  terrain_risk ∈ {Low, Medium, High}
  ```

### Key Insight

All Top 5 bottlenecks fall within **High terrain risk zones**, indicating critical vulnerability.

---

# 🚑 C. Dynamic Accessibility Analysis

### Method

* Sample rainfall raster at road midpoints
* Convert rainfall → congestion factor:

  * <10 mm → 0
  * 10–40 mm → 0.3
  * 40–80 mm → 0.6
  * > 80 mm → 0.9

### Adjust travel time:

```python
travel_time_adj = travel_time / (1 - congestion_factor)
```

---

### Isochrone Analysis

For 5 key facilities:

* Pre-disaster: 5 min / 10 min
* Post-disaster: 5 min / 10 min

### Metric

```
Shrinkage = 1 − (A_after / A_before)
```

---

### Key Findings

* Accessibility shrinks **50%–90%**
* Most critical case:

  * **Hualien County Stadium**
  * Shrinkage > 84% (10 min)

---

# 🤖 D. AI Strategy Briefing (Bonus)

### Input to AI

* Top 5 bottlenecks
* Accessibility impact table
* Most affected facilities
* Road congestion summary

### Role Prompt

> Transportation Advisor at Hualien County Disaster Prevention Command Center

---

### Output Summary

AI recommended:

* Priority clearance at bottleneck nodes
* Helicopter / amphibious rescue for isolated facilities
* Tiered resource allocation strategy

---

# 🧠 AI Diagnostic Log

This section documents real technical issues encountered and how they were resolved.

---

## Issue 1: Kriging raster sampling returns nodata

### Problem

During raster sampling:

```
KeyError: 'rain_mm'
```

or invalid values due to nodata inconsistencies.

### Root Cause

Different raster files use different nodata representations:

* `-9999`
* `None`
* `False`

This caused incorrect replacement logic:

```python
.replace(nodata, np.nan)
```

---

### Solution

Implemented robust handling:

```python
if nodata is not None and not isinstance(nodata, bool):
    edges_gdf.loc[edges_gdf["rain_mm"] == nodata, "rain_mm"] = np.nan

edges_gdf.loc[~np.isfinite(edges_gdf["rain_mm"]), "rain_mm"] = np.nan
edges_gdf["rain_mm"] = edges_gdf["rain_mm"].fillna(median_rain)
```

---

### Insight

Raster preprocessing must be **data-aware**, not hardcoded.

---

## Issue 2: Missing road speed attributes

### Problem

Some OSM edges lacked `maxspeed`, causing incorrect travel time.

---

### Solution

Applied default speed:

```python
speed = parsed_maxspeed if exists else 40 km/h
```

---

### Insight

OSM data is incomplete; assumptions must be documented.

---

## Issue 3: Model dependency between notebook cells

### Problem

Later steps failed due to missing variables (e.g., `G_final`, `rain_mm`).

---

### Solution

* Reload graph from `.graphml`
* Recompute required attributes in each section

---

### Insight

Each analysis block should be **self-contained**, not dependent on execution order.

---

# 📊 Key Contributions

This project demonstrates:

* Integration of **network analysis + spatial data**
* Transition from **analysis → decision-making**
* Use of **AI for disaster strategy translation**

---

# 🚀 Conclusion

The study shows that:

* Critical road nodes are also high-risk terrain areas
* Accessibility can collapse significantly under rainfall-induced congestion
* AI can effectively transform spatial analysis into actionable disaster response strategies

---

# 📁 Outputs

* `/outputs/` → tables and AI briefing
* `/figures/` → isochrone comparison maps
* `.graphml` → road network

---

# 🔚 End of Report
