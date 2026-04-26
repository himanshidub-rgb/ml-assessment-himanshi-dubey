PART B: BUSINESS CASE ANALYSIS

B1. PROBLEM FORMULATION 

(a) Problem Type and Formulation
The target variable is items_sold, which means how many products are sold in a store each month.
The input features include things like:
- type of promotion
- store size and location
- time (month, weekend, festival)
- basic customer information

This is a regression problem because we are predicting a number, not a category. The number of items sold can be low or high, so we use regression.

(b) Target Variable Selection
Using items_sold is better than revenue.
This is because revenue depends on product prices. For example, one expensive item can give the same revenue as many cheap items.
But if we use items_sold, we can clearly see how many products were actually bought. So it better shows how customers responded to the promotion.

(c) Modeling Strategy
Instead of using one model for all stores, we can divide the data based on location_type.
This is because customers behave differently in different places. For example, people in cities may shop differently compared to people in rural areas.
If we use one model, it may not learn these differences properly. So using separate models for Urban, Semi-Urban, and Rural stores can give better results.

B2. DATA AND EDA STRATEGY

(a) Data Joining and Grain
We have four tables: transactions, store details, promotion details, and calendar.
To combine them:
- Join transactions with the store table using store ID
- Join the promotion table using promotion ID
- Join the calendar table using date

After joining, we prepare the final dataset.
The grain (one row) of the dataset should be: one store per month.
This means each row shows the total activity of one store in one month.

Before modelling, we need to aggregate the data:
- total items sold (target variable)
- total transactions
- average basket size
- number of promotions used
- number of visits
This makes the data simpler and easier for the model to learn patterns.

(b) Exploratory Data Analysis (EDA)
Before building the model, I would do the following:

1. Distribution of items_sold
- Plot a histogram
- Check if values are skewed or have outliers. If the data is highly skewed, we can apply a log transformation.

2. Items sold vs promotion_type
- Use a bar chart. This helps to see which promotions perform better.

3. Sales over time (month-wise)
- Line plot of items_sold by month. This helps detect seasonal patterns like festivals or holidays.

4. Sales by location_type
- Boxplot or bar chart. This helps compare sales across different locations.

5. Correlation heatmap
- Check relationships between numerical features. This helps identify important features and remove redundant ones.

(c) Imbalance in Promotions
Since 80% of transactions have no promotion, the data is imbalanced.
This can cause the model to focus more on cases without promotion and ignore the effect of promotions.
To handle this:
- we can use sampling methods to balance the data
- we can give more importance (weight) to promotion cases
- we can also analyse promotion and non-promotion cases separately
This helps the model learn the impact of promotions more accurately.

B3. MODEL EVALUATION AND DEPLOYMENT

(a) Validation Strategy
Since the data is time-based, I would use a time split. For example, first 2 years for training and last 1 year for testing.
A random split is not correct because it mixes past and future data, which can give unrealistic results.
Metrics:
- MAE: average error, easy to understand
- RMSE: gives more importance to large errors
- R2: shows how well the model fits the data

(b) Prediction Logic
The model gives different recommendations because conditions change across months.
Using feature importance, we can see which factors influenced the decision.
For example:
- December may have festivals or high demand
- March may have normal shopping behavior
So the model adjusts recommendations based on time and context.

(c) Deployment and Monitoring
- Save the model using joblib or pickle
- Every month, prepare new data in the same format
- Load the model and make predictions
For monitoring:
- compare predicted vs actual sales
- if performance drops, retrain the model