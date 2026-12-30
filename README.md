This portfolio project analyzes survey data about driving scenarios and asks which factors are associated with accepting a mobile coupon. It uses exploratory data analysis,, statistical summaries, Matplotlib and Seaborn to distinguish between between customers who accepted a driving coupon versus those that did not.
 
The code used for this project is at - https://nb.anaconda.com/jupyterhub/user/e107407b-f950-4170-a1e0-a3d59c3dcfc8/lab/tree/PracticalProblem_5.1_v1.ipynb?

SUMMARY
I started by reading in the coupons.csv file and investigating the dataset for missing or problematic data
There are very many missing values in the 'car' column (only 108 entries out of 12684 are available).  Dropped the 'car' column since its missing for more than 99% of records, The 'toCoupon_GEQ5min' column is all "1" values.
 The 'Bar', 'CoffeeHouse', 'CarryAway', 'RestaurantLessThan20', and 'Restaurant20To50' columns also have missing values, but all of them are < 2% , not so many to exclude them from the analysis. These are  affect fewer than 5% of rows collectively, so these columns are retained. The rows having null values (fewer than 5%) are deleted so every remaining row has a complete set of information—no blanks or missing entries in any column. 
However, duplicate-looking rows/responses are retained because different survey participants and may legitimately have identical demographic and trip attributes.
A new data frame called Clean_data was created ( deleting 'car' column and null rows ) and from this point onwards, this was the data set used for all analysis.

Through the initial look at the data, I observed the overall about 56.93% of the coupons were accepted. 
I then created a bar graph to look at the Frequency of Each Coupon Type. Coffee House coupons were the most prevalent. Attached is the image of the horizontal bar chart.

I then created a histogram for the temperature column. Interestingly, there were only 3 options for temperature, 30, 55, and 80. 80 degrees was by far the most frequent temperature reported. Attached is the image of this histogram.

Next, I was guided through analysis of segmenting the data to only look at bar coupons. I began by creating a new DataFrame(bar_coupons_df) that contains just the bar coupons. I observed that 41.19% of the bar coupons were accepted. This suggests a lower acceptance rate compared to the 56.93% overall coupon acceptance rate.

I then compared the acceptance rate between those who went to a bar 3 or fewer times a month to those who went more. Frequent Bar Visitors (those who visit a bar 4 to 8 times or more than 8 times a month) have a high acceptance rate of approximately 76.16%. Infrequent Bar Visitors (those who visit a bar 3 times or fewer a month) have a much lower acceptance rate of approximately 37.26%.

Next, I compared the acceptance rate between drivers who go to a bar more than once a month and are over the age of 25 to the all others to see if there was a difference. there is a difference in the acceptance rates between the two groups: Target Group (drivers who go to a bar more than once a month and are over the age of 25) have an acceptance rate of approximately 68.98%. All Others have a much lower acceptance rate of approximately 33.77%.

I then used the same process to compare the acceptance rate between drivers who go to bars more than once a month and had passengers that were not a kid and had occupations other than farming, fishing, or forestry. The comparison of acceptance rates between the two groups shows a huge difference: Filtered Group (drivers who go to bars more than once a month, had passengers that were not kids, and had occupations other than farming, fishing, or forestry) have an acceptance rate of approximately 70.94%. All Others have a much lower acceptance rate of approximately 29.79%.

I compared the acceptance rates between those drivers who:

go to bars more than once a month, had passengers that were not a kid, and were not widowed OR
go to bars more than once a month and are under the age of 30 OR
go to cheap restaurants more than 4 times a month and income is less than 50K.
Drivers who go to bars more than once a month, had passengers that were not kids, and were not widowed: Acceptance rate is approximately 70.94%. Drivers who go to bars more than once a month and are under the age of 30: Acceptance rate is comparable but a little higher - approximately 71.95%. Drivers who go to cheap restaurants more than 4 times a month and have an income less than $50K: Acceptance rate is far lower than the other 2 conditions - approximately 45.64%. The overall acceptance rate for any of these conditions combined is about 58.71%.

Based on these observations, Drivers more likely to accept bar coupons are typically younger, less likely to be widowed, often do not have kids as passengers, and are regular bar goers. This would be a good target market for offering bar coupons.

