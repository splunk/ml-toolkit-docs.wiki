# Cluster Events

[[/images/showcase_clustering.png|width=200px]] 

The Clustering showcase groups data into like classes. The classes aren't known in advance, but are intuited because the data tend to have similar qualities. On a graph, notice that some points are clustered together in one spot while other points are clustered together in another spot. The Clustering algorithm identifies those clustered points as belonging to the same group.

###Algorithms
* K-means
* DBSCAN
* Spectral Clustering
* BIRCH

####Panels
The Clustering showcase shows the following examples against different clustering algorithms: KMeans, DBScan, Spectral Clustering, and Birch. The algorithms cluster into two groups, represented by two different colors. The data, while artificially generated, is representative of what a clustering algorithm can do.

* **Noisy Circles**: Features two concentric circles of data ("noisy" because they're not perfectly circular). An algorithm useful to this dataset will separate the circles into separate groups: DBScan and SpectralClustering succeed.
* **Noisy Moons**: Features two half circles, with the algorithm's task to separate these half circles as two different categories. As before, DBScan and SpectralClustering succeed.
* **Blobs**: Displays distinct clusters of points.
* **No Structure**: Shows clustering on randomly spaced data, which has no pattern to it at all. Clustering in this case a bound to be spurious, so no algorithm does particularly well.
