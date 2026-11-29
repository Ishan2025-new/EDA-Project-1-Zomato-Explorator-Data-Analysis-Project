# Zomato Exploratory Data Analysis (EDA) Project

## Project Overview

Exploratory data analysis of a Zomato restaurant dataset using Python. The project examines restaurant categories, customer votes, ratings, online-ordering and table-booking availability, and approximate cost for two people.

## Objectives

-   Inspect the dataset structure and summary statistics.
-   Prepare rating values and column names for analysis.
-   Check for missing values and duplicate records.
-   Compare restaurant types by votes, record count, average rating, and
    estimated cost.
-   Explore the relationship between ratings, votes, and online-ordering
    availability.

## Tools and Libraries

-   Python
-   Jupyter Notebook
-   Pandas
-   NumPy
-   Matplotlib
-   Seaborn

## Dataset

The supplied CSV contains **148 restaurant records and 7 columns**:

  Field                           Description
  ------------------------------- ----------------------------
  `Restaurant Name`               Restaurant name
  `Online_Order`                  Online-order availability
  `Book_Table`                    Table-booking availability
  `Rate`                          Rating in `x/5` format
  `Votes`                         Number of customer votes
  `Approx_Cost(For Two People)`   Approximate cost for two
  `Listed_In(Type)`               Restaurant category

The notebook analyzes the data at restaurant-record level.

## Data Cleaning

-   Converted ratings from text such as `4.1/5` to numeric values by
    retaining the value before `/`.
-   Converted column names to lowercase.
-   Renamed `approx_cost(for two people)` to `approx_cost`.
-   Checked missing values and duplicate rows. The report records **no
    missing values and no fully duplicated rows**.

## Exploratory Data Analysis

The project investigates these questions:

1.  How many customer votes has each restaurant type received?
2.  How many restaurants offer table booking?
3.  Which five restaurants have the highest number of votes?
4.  Is there a relationship between restaurant ratings and customer
    votes?
5.  What is the average rating for each restaurant type?
6.  Which restaurant type is most common in the dataset?
7.  What ratings do restaurants most commonly receive?
8.  Which restaurant type has the highest average cost for two people?
9.  Do restaurants offering online ordering have higher ratings?
10. Which restaurant types have more records without online ordering?

Grouped summaries and visualizations---including bar charts, a pie chart, a scatter plot, a histogram, a box plot, and a heatmap are used to explore the data.

## Key Findings

-   **Dining** is the largest category, accounting for 110 of 148
    records (74.3%), and has the highest total votes (20,363).
-   Table booking is available in 8 records (5.4%); 140 records (94.6%)
    do not offer it.
-   **Empire Restaurant** has the highest vote count (4,884), followed
    by **Meghana Foods** (4,401).
-   Ratings and votes have a moderate positive correlation
    (approximately 0.49).
-   The **other** category has the highest average rating (3.91 out of
    5).
-   The overall mean rating is 3.63; the median is 3.7 and the mode is
    3.8. Observed ratings range from 2.6 to 4.6.
-   **Buffet** has the highest average approximate cost for two
    (671.43).
-   Records with online ordering have a higher average rating (3.86)
    than records without online ordering (3.49).
-   Dining has the most records without online ordering (77).

## Conclusion

In this sample, Dining is the largest category and receives the most votes, while Buffet has the highest average approximate cost for two. The other category has the highest mean rating, though it includes few records. Table booking is uncommon, and online-ordering availability is associated with higher ratings in this dataset. These findings describe only the 148 supplied records and should not be generalized to all Zomato restaurants.

# Author
Rudrashis Chowdhury