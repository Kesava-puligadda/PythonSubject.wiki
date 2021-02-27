# ############### QUESTION 1 ###################

1.Apply K means clustering in thedata set provided below:https://umkc.box.com/s/a9lzu9qoqfkbhjwk5nz9m6dyybhl1wqy
(You can find data description in this link https://umkc.box.com/s/okcxw829g3m5efkljbtwpoft23bmvvnw)

•Remove any null values by the mean.
•Use the elbow method to find a good number of clusters with the KMeans algorithm
•Calculate the silhouette score for the above clustering

Answer :- 

** 1. First we will import the required libraries.**
** 2. reading the data and loading it.**

Credit_Card_Data = pd.read_csv('CC.csv')

**3.finding null values and replacing them with mean values.**

**4. elbow method to know no. of clusters in given datasets**

**5. getting silhouette score**

Silhouette score after scaling when k = 4 is : 0.1976074492720698

######## QUESTION 2 ###########

1. Import the libraries initially as we did for program 1
2. find the null values in selected column.
3. replace the null values with mean values of same column.
4. use elbow method and find out silhouette score.
5.use feature scaling and again elbow method.


########## Question 3 ##############

1. Repeat same steps as above till replacing the null values of selected column.
2.Find cluster values and use elbow method.
3.Then use PCA method.
4.after using PCA method apply for both Train data and test data.
5. Again repeat same by using elbow method and finding silhouette score.


# Learnings
    
1. Kmeans algorithm , Elbow method, PCA method using learned in this class.
2. deriving the cluster data for every set and applying different methods.

# Challenges

1. importing all the required libraries.
2. consumption of high memory in pycharm. so i have tried in google colab.

