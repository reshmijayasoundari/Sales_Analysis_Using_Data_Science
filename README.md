# Sales Analysis of Australia Apparel Limited (AAL)

An exploratory data analysis of AAL's fourth-quarter 2020 sales, written in Python with pandas, scikit-learn, Matplotlib and Seaborn.

The goal is to show the Sales & Marketing team which states, customer groups and periods bring in the most sales, and to recommend where to focus next.

## Key findings

- **Two states bring in over half of sales.** Victoria (31%) and New South Wales (22%) lead. Western Australia, the Northern Territory and Tasmania contribute under 7% each.
- **December is the strongest month.** Its sales are about 49% higher than November's, the weakest month.
- **Customer groups are almost equal.** Men, women, kids and seniors each account for about 25% of sales.
- **Time of day makes little difference.** Morning, afternoon and evening each account for about 33% of sales.

## Dataset

This project was completed as part of the **Professional Certificate Program in Generative AI, Machine Learning, and Intelligent Automation** by Technology Innovation Hub of IIT Delhi, powered by Simplilearn. The dataset was used for the coursework and is not included in this repository.

The file, `AusApparalSales4thQrt2020.csv`, has 7,560 rows and 6 columns, covering 1 October to 30 December 2020:

| Column | Description | Values |
|---|---|---|
| `Date` | Date of the sales | 90 dates, such as `1-Oct-2020` |
| `Time` | Time of day | Morning, Afternoon, Evening |
| `State` | Australian state or territory | VIC, NSW, SA, QLD, TAS, NT, WA |
| `Group` | Customer group | Kids, Men, Women, Seniors |
| `Unit` | Units sold | 2 to 65 |
| `Sales` | Sales value | 5,000 to 162,500 |

There are no missing values, duplicate rows or negative numbers. There are no records for 31 October, so that day appears as zero in the daily chart.

## What the notebook does

1. **Explores the data:** shape, data types and summary statistics.
2. **Checks and prepares it:** looks for missing, duplicate and invalid values, converts the dates, and scales `Unit` and `Sales` to a 0 to 1 range with `MinMaxScaler`.
3. **Analyzes sales** by state, customer group and time of day using `groupby()`.
4. **Reports sales over time:** daily, weekly, monthly and quarterly totals using `resample()`.
5. **Visualizes the results** with bar charts and line charts.
6. **Summarizes** the business insights and recommendations.

## Results

The notebook reports totals of the scaled values. The tables below convert them back to the original sales values.

**Sales by state**

| State | Sales | Share |
|---|---|---|
| Victoria (VIC) | 105,565,000 | 31.0% |
| New South Wales (NSW) | 74,970,000 | 22.0% |
| South Australia (SA) | 58,857,500 | 17.3% |
| Queensland (QLD) | 33,417,500 | 9.8% |
| Tasmania (TAS) | 22,760,000 | 6.7% |
| Northern Territory (NT) | 22,580,000 | 6.6% |
| Western Australia (WA) | 22,152,500 | 6.5% |
| **Total** | **340,302,500** | |

**Sales by month**

| Month | Sales | Share |
|---|---|---|
| October | 114,290,000 | 33.6% |
| November | 90,682,500 | 26.6% |
| December | 135,330,000 | 39.8% |

## Recommendations

- **Keep investing in Victoria and New South Wales**, which lead in every customer group.
- **Research the low-selling states** (WA, NT and TAS) before choosing local campaigns or changing the product range.
- **Run promotions in November** to lift the weakest month.
- **Plan stock, staffing and marketing early for December**, the peak month.
- **Keep marketing to all customer groups**, since each contributes about the same.

## How to run it

You can read the notebook with its results and charts on GitHub without running it. To run it, you need your own copy of the dataset.

1. Open the `.ipynb` file in Google Colab or Jupyter.
2. If you use Jupyter, install the libraries. The notebook needs pandas 2.2 or later:

   ```bash
   pip install "pandas>=2.2" matplotlib seaborn scikit-learn
   ```

3. The notebook reads the CSV from a Google Drive folder. Change the path in the "Load the Dataset" section to where your copy is:

   ```python
   df = pd.read_csv("AusApparalSales4thQrt2020.csv")
   ```

4. Run all the cells from top to bottom.

## Tools used

- **pandas:** cleaning, grouping and time-based reports
- **scikit-learn:** `MinMaxScaler` for normalization
- **Matplotlib and Seaborn:** charts
