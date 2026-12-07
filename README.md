# IBM Data Science Course

My completed work for the **IBM Data Science Professional Certificate** (Coursera).

## Applied Data Science Capstone: SpaceX Falcon 9 first-stage landing prediction

SpaceX advertises Falcon 9 launches at about 62 million dollars, against 165 million dollars or more from other providers, mainly because the first stage can be reused. If we can predict whether the first stage will land, we can estimate the cost of a launch. This project collects SpaceX launch data, explores it, and trains classification models to predict a successful landing.

All notebooks are in [`applied-data-science-capstone/`](applied-data-science-capstone). Each notebook has an **Open in Colab** button at the top.

| # | Lab | File |
|---|-----|------|
| 1 | Data collection with the SpaceX API | [01-jupyter-labs-spacex-data-collection-api.ipynb](applied-data-science-capstone/01-jupyter-labs-spacex-data-collection-api.ipynb) |
| 2 | Data collection by web scraping (Wikipedia) | [02-jupyter-labs-webscraping.ipynb](applied-data-science-capstone/02-jupyter-labs-webscraping.ipynb) |
| 3 | Data wrangling and training labels | [03-labs-jupyter-spacex-data-wrangling.ipynb](applied-data-science-capstone/03-labs-jupyter-spacex-data-wrangling.ipynb) |
| 4 | Exploratory data analysis with SQL | [04-jupyter-labs-eda-sql-coursera_sqllite.ipynb](applied-data-science-capstone/04-jupyter-labs-eda-sql-coursera_sqllite.ipynb) |
| 5 | Exploratory data analysis with visualisation | [05-jupyter-labs-eda-dataviz.ipynb](applied-data-science-capstone/05-jupyter-labs-eda-dataviz.ipynb) |
| 6 | Interactive visual analytics with Folium | [06-lab-jupyter-launch-site-location.ipynb](applied-data-science-capstone/06-lab-jupyter-launch-site-location.ipynb) |
| 6b | Interactive dashboard with Plotly Dash | [06b-spacex-dash-app.ipynb](applied-data-science-capstone/06b-spacex-dash-app.ipynb) (notebook with tasks, screenshots and insights) and [06b-spacex_dash_app.py](applied-data-science-capstone/06b-spacex_dash_app.py) (the app) |
| 7 | Machine learning prediction | [07-SpaceX-Machine-Learning-Prediction-Part-5.ipynb](applied-data-science-capstone/07-SpaceX-Machine-Learning-Prediction-Part-5.ipynb) |

### Final presentation
The capstone report presents the methods, results, insights and conclusions in the IBM template.
- [Data Science Capstone Project Report.pdf](presentation/Data%20Science%20Capstone%20Project%20Report.pdf)
- [Data Science Capstone Project Report.pptx](presentation/Data%20Science%20Capstone%20Project%20Report.pptx)

### Notes
- GitHub cannot display the interactive Folium maps. Open notebook 6 in Colab and run all cells to see them.
- To run the dashboard: open notebook 6b in Colab and run all cells, or `pip install pandas dash plotly`, then `python 06b-spacex_dash_app.py` and open http://127.0.0.1:8050.
- Screenshots of the running dashboard are in [`dashboard-screenshots/`](applied-data-science-capstone/dashboard-screenshots).

### Tools
Python, pandas, NumPy, requests, BeautifulSoup, SQLite (SQL magic), Matplotlib, Seaborn, Folium, Plotly Dash, scikit-learn.
