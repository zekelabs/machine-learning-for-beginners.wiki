We will try to understand one of the most popular unsupervised algorithm for clustering - k-means.

Lets get into planet of k-means ( Super-man goes through Tunnel )

What we have here is lot of house data. ( Show lot of white points )

And, we intend to divide house data into 3 clusters. ( Show data clustered into 3 groups - red, green & blue )

Let's run though k-means algorithm to do this. ( Re-appear lot of white points )

Firstly, choose 3 random house data, we call them 3 centroids. ( mark one point to red, others to green & blue respectively. )

Each of the house data will be associated to the nearest centroid. This step is called association. ( Connect all points close to red centroid - make everything about the cluster red & so on for other data points)

Next Step is Mean Calculation. For each cluster, mean of the cluster is calculated. This is basically, the point from which cost of the cluster is least. Cost of cluster is Square root of sum of square of distance between
![](http://www.statisticshowto.com/wp-content/uploads/2016/10/root-mean-square-error.png)  
( The previous centroid moves a bit). 

Next Step is Re-association : Each house point again find's the closest centroid & completes re-association ( Each house point is now connected to nearest centroid )

The above two processes are repeated, until there is no change in re-association.

Finally, the above process creates 3 clusters. Each cluster will have similar houses.

Lets, do this in code as well to see this working




 