# Data Lake Architecture
When it comes to data wrangling, there are many layers but most of the time at least in small projects we need only a few. The layers I have in the project are the following:

1. **Raw Layer**: Unprocessed data, fresh from extraction as fast as possible to-be transformed.
2. **Standardized Layer**: Minor processing applied here (data cleaning and formatting) for ease of transformation later.
3. **Enriched layer**: Addition of derived metrics, removal of unneeded ones, grouping of data, etc. Also the most diverse layer as from here we can have multiple variants of enriched layer data depending on transformations applied.

The layers I have follow the definitions provided in the article below and have strictly ensured that each layer does not mix its transformations with another.

[Data Lake Architecture by lingarogroup](https://lingarogroup.com/blog/data-lake-architecture)

***
# Pandas API
The bread-and-butter API for data analysis and engineering, in this project I used the following functions for its corresponding operation type:

* **Metadata Manipulation**: `columns.drop(columns), Index[str].apply(pd.to_numeric), add_suffix(str)`
* **Data cleansing**: `df.drop(column), df.dropna(axis, how), df.round(decimal_points)`
* **Metric Calculation**: `Multi-indexed groupby().mean(numeric_only=True)`

## Data Visualisation with matplotlib
Pandas has an in-built set of functions to visualise the dataframes. Apparently the default library used here is matplotlib and if I need to expand on in-built functionalities I can always import the whole library and play from there.

***
# PostgreSQL + PGAdmin4
A relational DB that is widely loved by many. This is more on database administration and database querying so nothing remarkable here yet. I just learnt how to manage roles and all.