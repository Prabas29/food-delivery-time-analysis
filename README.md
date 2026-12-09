# What Slows Down Food Delivery?

**Finding the factors behind late food deliveries**

A data analysis project on 1,000 food delivery orders. The goal is to find which conditions make deliveries slow, measure how much each factor adds in minutes, and turn that into practical recommendations for the operations team.

**Tools:** Python (pandas, NumPy, Matplotlib, Seaborn, SciPy, scikit-learn), Google Colab, Power BI

---

## Business Problem

In food delivery, speed is one of the things customers feel most directly. Late food is cold, customers get disappointed, and they are less likely to order again. Slow deliveries also mean couriers finish fewer orders per hour.

The company does not know for sure **which factors make deliveries slow**, so it is hard to decide where to focus: couriers, restaurants, or distance and time estimates.

**Analysis questions**
1. What does delivery time look like overall, and how many orders are late (more than 60 minutes)?
2. Which factors have the biggest effect on delivery time?
3. Which conditions, or combinations of conditions, most often lead to late deliveries?
4. Which factors turn out **not** to matter much, so they should not be a priority?

> **Assumption:** an order is **late** if it takes **more than 60 minutes**. One hour is easy for customers to understand and close to the median (55.5 minutes).

## Dataset

1,000 delivery orders with distance, weather, traffic level, time of day, vehicle type, restaurant preparation time and courier experience. Target variable: `Delivery_Time_min`.

## Workflow

1. **Problem framing:** background, problem statement, analysis questions, goals
2. **Data preprocessing:** missing values, duplicates, data types, logic validation, outliers
3. **Feature engineering:** distance groups, preparation time groups, courier experience levels, late flag
4. **Exploratory data analysis:** distributions, correlations, comparisons by category and group, factor combinations, trends by distance and time of day
5. **Statistical testing** to check which differences are significant
6. **Impact sizing:** how many minutes each factor adds
7. **Insights, recommendations and a Power BI dashboard**

## Key Findings

| # | Insight | Supporting data |
|---|---|---|
| 1 | **Almost half of all orders are late** | 415 of 1,000 orders (41.5%) take more than 60 minutes |
| 2 | **Distance is the strongest factor** | Correlation 0.78. Average time goes from 34 min (0 to 5 km) to 79 min (15 to 20 km). 90.6% of late orders are over 10 km |
| 3 | **High traffic adds about 12 minutes** | High traffic averages 64.8 min (54% late) vs 52.9 min for Low (36% late) |
| 4 | **Bad weather slows deliveries, especially snow** | Snowy averages 67.1 min (60% late) vs 53.2 min for Clear |
| 5 | **Restaurant preparation takes about a third of total time** | Slow prep: 64.2 min (52% late) vs fast prep: 47.3 min (26% late) |
| 6 | **Combined factors make the risk jump** | Bad weather + high traffic: 68.5% late (Clear + high traffic: 37%). Over 15 km + prep over 20 min: 99% late |
| 7 | **Time of day and vehicle type do not matter** | Differences of only 1 to 2 minutes, not statistically significant |
| 8 | **Courier experience has a small effect** | Correlation of only -0.09. Senior couriers are about 3.5 min faster than juniors |

![Key factors vs delivery time](images/06_key_factors_scatter.png)

![Weather x traffic](images/10_weather_x_traffic.png)

**Main takeaway:** late deliveries are driven more by **order conditions** (distance, traffic, weather, restaurant prep time) than by the courier. Distance and prep time can be controlled by the company; weather and traffic cannot, but they can be anticipated.

## Power BI Dashboard

![Dashboard overview](images/dashboard_overview.png)

![Dashboard key insights](images/dashboard_key_insights.png)

## Recommendations

| # | Recommendation | Based on |
|---|---|---|
| 1 | **Set a service radius and pricing for long-distance orders.** Keep the standard radius at 10 km. Orders above 10 km can still be served with an extra fee and a longer ETA, or routed to a closer branch. | 90.6% of late orders are over 10 km |
| 2 | **Use a dynamic ETA** based on distance, traffic and weather instead of a fixed number, for example +12 min in high traffic and +5 to +9 min in bad weather. | High traffic +11.9 min, Snowy +9.3, Foggy +7.4, Rainy +4.8. The model explains 78% of the variation |
| 3 | **Work with restaurants to speed up preparation.** Monitor restaurants that average more than 20 min, set prep targets, and dispatch couriers close to when food is ready. | Prep is 33% of total time; slow prep 52% late vs 26% |
| 4 | **Bad weather and peak traffic protocol.** Add active couriers (for example with bonus incentives) during rain, snow or fog, and prioritize long-distance orders in those conditions. | Bad weather + high traffic: 71.1 min average, 68.5% late |
| 5 | **Do not prioritize vehicle investment or time-based shifts.** Put the budget into recommendations 1 to 4. | Vehicle type and time of day are not significant |

## Limitations

- No date column, so trends over days or months cannot be analyzed.
- The data is simulated and only has 1,000 orders, so some category combinations have few rows.
- The 60-minute late threshold is an assumption. If the company has its own SLA, the late percentages should be recalculated.

## Repository Structure

```
food-delivery-time-analysis/
├── data/
│   ├── Food_Delivery_Times.csv       # raw dataset
│   └── Food_Delivery_Clean.csv       # cleaned dataset used by Power BI
├── notebooks/
│   └── food_delivery_time_analysis.ipynb
├── dashboard/
│   └── Food_Delivery_Dashboard.pbix
├── presentation/
│   └── What_Slows_Down_Food_Delivery.pdf
├── images/                           # charts used in this README
└── requirements.txt
```

## How to Run

```bash
git clone https://github.com/Prabas29/food-delivery-time-analysis.git
cd food-delivery-time-analysis
pip install -r requirements.txt
jupyter notebook notebooks/food_delivery_time_analysis.ipynb
```

Open `dashboard/Food_Delivery_Dashboard.pbix` with Power BI Desktop to explore the dashboard.

> The notebook commentary is written in Bahasa Indonesia.

## Author

**Prabaswara Trirespati**
Computer Science student at BINUS University. Built as part of the Data Analyst and Business Intelligence Bootcamp at Dibimbing.id (DABI 23).
