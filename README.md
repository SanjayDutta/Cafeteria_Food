# Mensa-Vis: Cost & Health Analysis of "AKTION" Meals

An interactive information visualization dashboard exploring the financial and health value of Special Promotion (**AKTION**) meals served at the Mensa (Stuttgart-Vaihingen) relative to standard main course (**Hauptgericht**) options.

---

## Project Overview

The project visualizes and refutes the common assumption that Mensa promotion meals are the best value-for-money options. It addresses this through three central questions:

1. **Are *AKTION* meals the lowest cost meals at the Mensa?**  
   *Answer:* No. Visualized using a custom **I-chart (dumbbell plot)** comparing promotion prices against the cheapest available daily main course options.
2. **Are *AKTION* meals healthy?**  
   *Answer:* No. Visualized using a **jittered scatter plot** mapping Salt, Sugar, and Saturated Fat levels against recommended health thresholds (divided into red/green safe zones).
3. **What are the healthier and cheaper alternatives?**  
   *Answer:* Standard main courses that are more affordable and lower in harmful nutrients, visualized in a **comparative bar chart**.

---

## Project Structure & Architecture

- `index.html`: The main dashboard page laying out the visual narrative and embedding the visualizations via `iframe` elements.
- `style.css`: The stylesheet maintaining layout, typography, and responsive grid configurations.
- `vis1.html`: The first visualization comparing promotion meal student prices against daily cheapest alternative main courses.
- `vis2.html`: The second visualization plotting the distribution of Salt, Sugar, and Saturated Fat across promotion meals.
- `vis3.html`: The third visualization presenting healthy standard main course alternatives.
- `d3.v7.min.js`: The D3 library used to build all interactive charts.
- `datasets/`: Directory containing clean, aggregated CSV files loaded by D3.
- `research_code/`: Contains Jupyter Notebooks used for data cleansing, analysis, and generation of final datasets.

---

## Data Cleanse & Transformation Pipeline

The raw dataset *([data_vaihingen.csv](file:///Users/sanjaydutta/Documents/UniStuttgart/Summer_Sem_2026/info-vis/demo/template_1/data_vaihingen.csv))* contains over 8,000 raw meal entries. The data transformation pipeline was built using **PySpark** inside the notebooks in the [research_code/](file:///Users/sanjaydutta/Documents/UniStuttgart/Summer_Sem_2026/info-vis/demo/template_1/research_code) directory (such as [assg2.ipynb](file:///Users/sanjaydutta/Documents/UniStuttgart/Summer_Sem_2026/info-vis/demo/template_1/research_code/assg2.ipynb) and [Data_cleanse.ipynb](file:///Users/sanjaydutta/Documents/UniStuttgart/Summer_Sem_2026/info-vis/demo/template_1/research_code/Data_cleanse.ipynb)). 

Below is the transformation logic applied to generate the clean CSV files located in the `datasets/` folder:

### 1. Visualization 1 Dataset (`datasets/vis1.csv`)
*Goal: Compare promotion prices with the cheapest available daily main course alternatives.*
- **Step 1 (Base Filtering):** Filter the dataset to extract all `AKTION` meals sold as a discrete item (where `category = 'AKTION'` and `price_per_100_g = 'false'`).
- **Step 2 (Price Cleansing):** Cast student prices from strings to floats, replacing commas with periods and filtering out malformed strings.
- **Step 3 (Date-wise Matching):** For each date an `AKTION` meal was served:
  - Find all standard main courses (`category = 'HAUPTGERICHT'` and `price_per_100_g = 'false'`) served on that exact same date.
  - Sort the candidates to identify the single cheapest `HAUPTGERICHT` meal for that day.
- **Step 4 (Aggregation):** Group the joined data by `AKTION` meal title:
  - Calculate `price_student` (average price of the promotion meal).
  - Calculate `average_price_cheapest_item` (average price of the daily cheapest main courses over all days the promotion meal was active).
  - Compute the price difference (`price_student_minus_avg_cheapest`).
  - Extract the list of alternative daily cheapest meal names (`cheaper_items_list`).

### 2. Visualization 2 Dataset (`datasets/vis2.csv`)
*Goal: Analyze the salt, sugar, and saturated fat contents of promotion meals.*
- **Step 1 (Nutritional Parsing):** Clean the string columns representing nutrient values per 100g (`salt_100g`, `sugar_100g`, and `sfat_100g`). Comma decimals are parsed into float values, and missing or malformed values are handled.
- **Step 2 (Aggregation):** Group by the unique `AKTION` meal titles to compute the average amount (in grams) of Salt, Sugar, and Saturated Fat per 100g of the meal.
- **Step 3 (Output):** Write the clean records containing `title`, `sfat`, `sugar`, and `salt`.

### 3. Visualization 3 Dataset (`datasets/vis3.csv`)
*Goal: Highlight healthy, cost-effective alternatives.*
- **Step 1 (Nutrient Filtering):** Clean the nutrition values of all standard main courses (`category = 'HAUPTGERICHT'`).
- **Step 2 (Threshold Check):** Filter out meals exceeding healthy limits per 100g:
  - Salt: **< 1.5g**
  - Sugar: **< 22g**
  - Saturated Fat: **< 5g**
- **Step 3 (Lowest Nutrient Extraction):** For each identified healthy main course, determine which of the three components is at its lowest level and compute the corresponding metric.
- **Step 4 (Output):** Output a structured list containing the meal `title`, its `type_of_nutrient_lowest_in`, and the corresponding gram value.

---

## Setup and Start

1. **Clone the Repository:** Clone this directory locally.
2. **Open the Project:** Open the template folder in Visual Studio Code (VSCode).
3. **Start Live Server:**
   - Install the extension [Live Server](https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer) in VSCode.
   - Click the **Go Live** button in the bottom right corner of VSCode.
   - The application will open automatically at `http://localhost:5500`.
4. **Developer Tools:** Press `F12` or `Ctrl+Shift+I` (`Cmd+Option+I` on macOS) to check the browser console for logs or debugging outputs.
