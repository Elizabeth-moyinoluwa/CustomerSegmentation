#Customer Segmentation using K-Means Clustering 
#Objective
To identify distinct groups of customers based on purchasing behaviour using K-Means Clustering
#Methodology
-Loaded and explored the 'mall_customers.csv' dataset using pandas library in python.
-Cleaned and checked if there are any missing values in our dataset.
-Selected the features/columns for clustering(Annual income and Spending Score).
-Used the Elbow Method to determine the number of clusters.
-Applied K-Means clustering to segment customers. 
-Trained the K-Means Cluster Model.
-Used scatter plots from Seaborn and matplotlib to visualized all clusters analyzed their characteristics. 

##Visualizations
#Elbow Method Visualization
![Elbow Plot](images/elbow_plot.png)

#Cluster Scatter Plot
![Cluster Visualization](images/clusters_scatter.png)


#Key Insights and Recommendation
CLUSTER 1: High income customers but low spending. This group of customers are wealthy but are more reserved when it comes to spending. Businesses should design target marketing campaigns to encourage them to make more purchases.
CLUSTER 2: Average income customer and average spending. They are regular customers who spend according to their earnings. Businesses should consistently engage with this group to retain them.
CLUSTER 3:High income customer and high spending.This group are the target customers because they are wealthy and are big spenders.  Businesses needs to prioritize premium offers, loyalty programs and personalized experiences to maintain their satisfaction and win their heart over.
CLUSTER 4: Low income customer and high spending. This group are impulsive buyers because despite their limited income, they spend heavily. They are likely young students or customers that are driven by trends. Businesses  should target them with promotional offers and discounts as they responsive to deals. 
CLUSTER 5: Low income customers and low spending. This group of customers are limited by their financial capacity and would only purchase low cost products. Business can attract them by offering  discounts on high demand product to increase perceived value.

#Conclusions
This project demonstrated how KMeans clustering can uncover meaningful customer segments from mall data.This segmentation can  help marketing teams personalize campaigns and target high value customers more effectively. 