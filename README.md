# Bike Sales Dashboard

An interactive dashboard that lets a store manager explore 100,000 bike sales without writing a query. Pick a store, a year and a customer group, and every number and chart updates.

**Stack:** Python · Streamlit · Pandas · Plotly

![Dashboard being filtered by store, year, gender and age](demo.gif)

[Full-quality video](Demo.mp4) · [Still image](demo.png)

## What it answers

- How much did this store sell, and what was the average sale?
- Which bike models bring in the most revenue, and which sell the most units? These are not always the same.
- Which months are strongest?
- Who is the top salesperson for this selection?

You can filter by one store or several, and by year, customer gender and age range. The filtered records appear in a table at the bottom.

## The data

The records come from the public [Bike Sales dataset](https://www.kaggle.com/datasets/jayavarman/bike-sales-data-of-100k).

| | |
| --- | --- |
| Sales records | 100,000 |
| Period | January 2020 to September 2024 |
| Stores | 7 US cities |
| Bike models | 7 |
| Total sales value | $778.4 million |

2024 is a partial year, so compare its total with earlier years carefully. Sales are spread almost evenly across stores and models, which suggests that the data was generated for practice.

## How it is built

- **One module per part of the page.** Data loading, filters, headline numbers and each chart group have their own file, so a chart can change without touching the rest.
- **The data loads once.** Streamlit caches the joined sales and salesperson files, so changing a filter does not read the CSVs again.
- **Empty selections are handled.** If no sales match the filters, the page says so and suggests what to change.
- **One filtered dataset feeds everything.** The headline numbers, charts and table always agree with each other.

## Run it

```bash
git clone https://github.com/Liao993/Bike_Sales_Dashboard_Streamlit.git
cd Bike_Sales_Dashboard_Streamlit
pip install -r requirements.txt
streamlit run main.py
```

## Next improvement

- Compare a year with the one before it.

---

Built by **Henry Liao**, data and analytics engineer. More projects on my [GitHub profile](https://github.com/Liao993), and I write about data and AI engineering on [Medium](https://medium.com/@lhungen).
