# Indian Rainfall & Crop Yield Correlation Analysis

An Exploratory Data Analysis (EDA) project investigating how annual rainfall impacts crop yields across Indian states, with a deep dive into Rice and Wheat production.

## Key Findings
* **Wheat (`-0.412` correlation):** Shows a moderate negative correlation with annual rainfall. Because wheat is primarily a Rabi (winter) crop grown in heavily irrigated regions, high annual rainfall does not drive higher yields.
* **Rice (`-0.125` correlation):** Shows a very weak correlation with total annual rainfall, indicating that factors like irrigation, fertilizers, and regional soil/farming practices play a larger role than raw yearly rainfall alone.

## Visualizations

### 1. Correlation Heatmap
![Correlation Heatmap](images/correlation_heatmap.png)

### 2. Annual Rainfall vs. Yield: Rice vs. Wheat
![Rice vs Wheat](images/rice_vs_wheat_rainfall.png)

### 3. Top 10 Indian States by Average Rice Yield
![Top Rice States](images/top_rice_states.png)

## Tools & Libraries
* Python, Pandas, NumPy
* Matplotlib, Seaborn
* Jupyter Notebook