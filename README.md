Car Rental Data Analysis Using Web Scraping
Project Overview

This project focuses on collecting and analyzing car rental data using web scraping techniques. Data was extracted from the LongDriveCars website to understand pricing trends, vehicle availability, and factors affecting car rental prices.

The project demonstrates the complete data pipeline, including:

Web scraping

Data cleaning

Exploratory Data Analysis (EDA)

Data visualization

Statistical insights

The goal is to identify patterns in rental pricing based on factors such as seating capacity, fuel type, transmission type, and location.

Dataset Information

The dataset contains 1700+ car rental listings collected from multiple cities:

Hyderabad

Vijayawada

Warangal

Vizag

Each record includes the following features:

Car Name

Price Per Day

Seating Capacity

Fuel Type

Transmission Type

Location

Technologies and Libraries Used

The following Python libraries were used in the project:

Selenium – Automating browser interaction for web scraping

Beautiful Soup – Parsing HTML content and extracting data

Pandas – Data cleaning and manipulation

NumPy – Numerical operations

Matplotlib – Creating visualizations

Seaborn – Advanced statistical visualizations

Project Workflow
1. Web Scraping

Automated browser interaction using Selenium

Extracted car rental information using BeautifulSoup

Collected data from multiple city pages

2. Data Storage

Extracted data stored in Python lists

Converted into a Pandas DataFrame

Saved as a CSV file for further analysis

3. Data Cleaning

Removed duplicate records

Handled missing values

Converted data types

Cleaned text using regular expressions

4. Feature Engineering

New features were created to enhance analysis:

Price per Seat

Rental Category (Budget / Mid-Range / Premium)

Data Analysis

Exploratory Data Analysis (EDA) was performed to understand patterns in the dataset.

Univariate Analysis

Analysis of individual variables using:

Histogram (Price Distribution)

Bar Chart (Fuel Type)

Pie Chart (Rental Category)

Bivariate Analysis

Relationship between two variables:

Seating Capacity vs Price

Transmission Type vs Price

Fuel Type vs Price

Multivariate Analysis

Multiple variable relationships were analyzed using:

Correlation Heatmap

Location vs Seating Capacity vs Price

Key Insights

Most rental cars are 5-seaters.

The majority of listings fall under the mid-range price category.

Automatic and IMT vehicles tend to have higher rental prices.

Diesel vehicles often have higher rental costs compared to petrol cars.

Hyderabad shows the highest rental prices among the analyzed cities.

Rental price generally increases with seating capacity and advanced transmission types.

Visualizations Used

The following visualizations were created during analysis:

Histogram – Price Distribution

Bar Chart – Fuel Type Distribution

Pie Chart – Rental Category Distribution

Box Plot – Seating Capacity vs Price

Heatmap – Correlation between numerical variables

Conclusion

This project successfully demonstrates how web scraping and data analysis techniques can be used to extract meaningful insights from real-world online data.

By analyzing car rental listings, the project identifies important pricing trends and factors influencing rental costs, which can help customers make informed decisions and provide useful insights for rental companies.

Future Improvements

Collect data from multiple rental platforms

Build a price prediction model using machine learning

Create an interactive dashboard using Power BI or Tableau

Author
Mahesh Bollu
