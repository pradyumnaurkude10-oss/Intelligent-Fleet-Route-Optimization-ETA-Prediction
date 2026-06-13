# GPS-Based Fleet Route Optimization & ETA Prediction using OSRM

## Overview

This project demonstrates how GPS trajectory data can be used to optimize vehicle routes and predict Estimated Time of Arrival (ETA) using **Open Source Routing Machine (OSRM)**, **Python**, and **Machine Learning**. The system processes raw GPS location records, extracts meaningful travel features, computes optimal routes using OSRM, and builds predictive models for travel time estimation.

The project also includes data visualization through **Power BI** to monitor fleet performance and route efficiency.

---

# Problem Statement

Fleet operators often rely on historical travel patterns and manual analysis to estimate travel times and optimize routes. However, inaccurate ETA predictions can lead to increased fuel consumption, delivery delays, and inefficient fleet utilization.

This project aims to:

* Analyze GPS trajectory data.
* Optimize routes using OSRM.
* Predict travel time using machine learning.
* Visualize fleet insights through dashboards.

---

# Objectives

* Process and clean raw GPS trajectory data.
* Compute route distances and travel durations.
* Integrate OSRM routing services.
* Build an ETA prediction model.
* Create interactive dashboards for operational insights.
* Demonstrate GPS analytics for intelligent transportation systems.

---

# Tech Stack

| Category             | Technology                         |
| -------------------- | ---------------------------------- |
| Programming          | Python                             |
| Data Processing      | Pandas, NumPy                      |
| Machine Learning     | Scikit-learn                       |
| Routing Engine       | Open Source Routing Machine (OSRM) |
| Visualization        | Power BI                           |
| Notebook Environment | Jupyter Notebook / Databricks      |
| API                  | Requests                           |
| Distance Calculation | Geopy                              |

---

# Dataset

## Source

Microsoft GeoLife GPS Trajectory Dataset

The dataset contains:

* 182 users
* 17,621 GPS trajectories
* More than 24 million GPS points
* Latitude and longitude coordinates
* Altitude information
* Date and timestamp

After preprocessing, approximately **50,000 GPS records** were sampled for analysis.

---

# Project Workflow

## Step 1: Data Collection

* Download GeoLife GPS Trajectories.
* Extract ZIP archive.
* Read `.plt` files.
* Merge into a single dataset.

Output:

```
latitude
longitude
altitude
timestamp
user_id
trajectory_id
```

---

## Step 2: Data Preprocessing

Performed:

* Missing value removal
* Timestamp conversion
* Duplicate removal
* Sorting GPS points
* Feature normalization

Generated:

* Previous latitude
* Previous longitude
* Previous timestamp

---

## Step 3: Feature Engineering

Calculated:

* Distance between GPS points
* Average speed
* Trip duration
* Total route distance
* Number of GPS observations

Example features:

```
distance_km
speed_kmph
trip_duration
gps_points
```

---

## Step 4: Route Optimization using OSRM

Integrated OSRM API to compute:

* Shortest driving route
* Travel distance
* Estimated travel duration

Example request:

```
http://router.project-osrm.org/route/v1/driving/
```

Generated outputs:

* OSRM Distance
* OSRM Duration
* Optimized Route

---

## Step 5: Machine Learning Model

Built an ETA prediction model using:

* Random Forest Regressor

Input variables:

* Total distance
* Average speed
* GPS points
* OSRM distance
* OSRM duration

Target:

```
Trip Duration
```

Evaluation metrics:

* Mean Absolute Error (MAE)
* R² Score

---

## Step 6: Data Visualization

Created Power BI dashboards showing:

* Fleet movement
* Route efficiency
* Average travel time
* Distance traveled
* ETA predictions
* Operational KPIs

Dashboard components:

* KPI Cards
* Route performance charts
* Travel time trends
* Distance analysis
* Speed distribution

---

# Results

* Processed **50,000+ GPS records** from vehicle trajectories.
* Integrated OSRM to compute optimized routes and travel durations.
* Built an ETA prediction model using engineered GPS features.
* Automated fleet analytics and reporting workflows.
* Developed an interactive dashboard for monitoring fleet performance.

---

# Skills Demonstrated

* Python Programming
* GPS Data Analytics
* Route Optimization
* Open Source Routing Machine (OSRM)
* Machine Learning
* ETA Prediction
* Feature Engineering
* Data Cleaning
* Data Visualization
* Power BI
* Pandas
* Scikit-learn
* Fleet Analytics

---

# Resume Highlights

* Developed a GPS-based route optimization system using **OSRM and Python**, processing **50K+ location records** to improve ETA prediction and route efficiency.
* Built an automated analytics pipeline and **Power BI dashboard**, enabling data-driven fleet insights and reducing manual reporting effort.

---

# Author

**Pradyumna Gurudeo Urkude**

MBA (Data Science) | Python | SQL | Machine Learning | Data Analytics | Power BI
