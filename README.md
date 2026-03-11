# Netflix-Analysis
Project Overview

This project performs exploratory data analysis (EDA) on the Netflix titles dataset using Python, Pandas, Matplotlib, and Seaborn. The goal is to understand trends in Netflix content such as content type distribution, release trends, country contributions, genre popularity, ratings distribution, and movie duration patterns.

The analysis involves data cleaning, transformation, visualization, and interpretation of insights to understand how Netflix’s content library has evolved over time.

This project demonstrates data analysis, visualization, and storytelling skills, which are essential for a Data Analyst role.

.

📂 Dataset

The dataset used in this project is the Netflix Titles dataset, which contains information about movies and TV shows available on Netflix.
| Column       | Description                                |
| ------------ | ------------------------------------------ |
| show_id      | Unique identifier for each title           |
| type         | Type of content (Movie / TV Show)          |
| title        | Title of the content                       |
| director     | Director of the content                    |
| cast         | Actors appearing in the content            |
| country      | Country of production                      |
| date_added   | Date when the content was added to Netflix |
| release_year | Original release year                      |
| rating       | Age rating classification                  |
| duration     | Duration of movie or number of seasons     |
| listed_in    | Genre/category                             |
| description  | Short description of the content           |


🛠 Technologies Used

The following Python libraries were used:

*Python

*Pandas → Data cleaning and manipulation

*Matplotlib → Data visualization

*Seaborn → Advanced statistical visualization

*Jupyter Notebook

🔄 Data Processing Steps

1️⃣ Data Loading
The dataset was loaded using Pandas.

2️⃣ Data Cleaning

Several preprocessing steps were performed:

Split multiple values in columns like country, cast, and genre

Handled missing values where necessary

📊 Exploratory Data Analysis

1️⃣ Distribution of Movies vs TV Shows
Question

What proportion of Netflix content consists of Movies vs TV Shows?

Visualization:

Pie Chart

Insight

Netflix has significantly more Movies than TV Shows, indicating a strong focus on movie content.

2️⃣ Content Production Over Time
Question

How has Netflix content production changed over the years?

Visualization

Line Plot

Insight

Content production increased significantly after 2015, reflecting Netflix’s expansion into original content.

3️⃣ Top Countries Producing Netflix Content
Question

Which countries contribute the most content to Netflix?

Visualization

Bar Plot

Insight

The United States, India, and the United Kingdom contribute the largest number of titles.

4️⃣ Netflix Content Ratings
Question

Which age rating categories are most common?

Visualization

Count Plot

Insight

Most Netflix content is rated TV-MA and TV-14, indicating a large focus on mature audiences.

5️⃣ Most Popular Genres
Question

Which genres dominate Netflix's library?

Visualization

Bar Plot

Insight

Popular genres include:

*Drama
*International Movies
*Comedy
*Documentaries

6️⃣ Content Added to Netflix Over Time
Question

How many titles were added to Netflix each year?

Visualization

Area Plot

Insight

The number of titles added to Netflix increased dramatically between 2017 and 2020.

🔍 Key Insights

Some major findings from the analysis:

*Netflix contains significantly more Movies than TV Shows.

*Content production increased rapidly after 2015.

*The United States dominates Netflix content production.

*Most movies fall within the 90–120 minute duration range.

*Drama, Comedy, and International content are the most common genres.

*The majority of Netflix content targets teen and adult audiences.

*Netflix experienced a major content expansion between 2017 and 2020.

.

📈 Visualization Techniques Used

This project demonstrates multiple visualization techniques:

*Pie Chart

*Line Plot

*Histogram

*Bar Plot

*Count Plot

*Scatter Plot

*Box Plot

*Area Plot

*Heatmap

*Violin Plot

These visualizations help present patterns, distributions, relationships, and trends within the dataset.
