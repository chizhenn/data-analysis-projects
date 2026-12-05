# Data Analysis Projects

Five data analysis projects that turn raw data into insights: cryptocurrency market signals, an eye-tracking study, a career survey with LLM-assisted cleaning, data wrangling and algorithm efficiency analysis.

**Tech stack:** Python, pandas, NumPy, Matplotlib, Seaborn, Plotly, statsmodels, Google Gemini API

## Projects
| Notebook | What it does |
|---|---|
| `crypto_trading_analysis_um_datathon.ipynb` | **UM Datathon 2024:** time-series EDA of 41,000+ hourly crypto records, with trend decomposition, volatility, Bollinger Bands, RSI and MACD signals, and the factors that drive close price in high vs low volatility periods |
| `eye_tracking_ai_vs_real_images.ipynb` | **Cognitive science study (group project):** analyses eye-tracking data (fixations, gaze entropy, pupil dilation, decision time) of the users who best told AI-generated images from real ones |
| `student_career_aspiration_survey.ipynb` | Analyses 80 university students' career aspirations, influencing factors and support needs, using Gemini to standardise free-text degree majors |
| `ufo_sightings_data_wrangling.ipynb` | Full data-wrangling workflow (cleaning, transformation, aggregation, visualisation) on [UFO sightings data](https://www.kaggle.com/datasets/willianoliveiragibin/ufo-sightings) |
| `item_ranking_algorithm_design.ipynb` | Ranks market items under constraints and compares filter-and-sort (O(n log n)) with a heap-based top-k method (O(n log k)) |

## Run
Datasets are not included: the competition, study and survey data are private. Place your own data next to a notebook using the file name it loads. For the survey notebook, set a `GEMINI_API_KEY` environment variable.
