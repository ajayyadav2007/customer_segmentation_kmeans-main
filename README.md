Customer Segmentation with K‑Means
Overview
Customer segmentation divides a company’s customer base into clearly defined groups that share similar traits—for example, age, gender, interests, or spending patterns. In this project we begin with a concise exploratory data analysis (EDA): importing the necessary Python libraries, loading the dataset, and visualizing key distributions to build intuition before modeling.

K‑Means Clustering
K‑Means is an iterative, unsupervised algorithm that partitions the dataset into K non‑overlapping clusters. It works as follows:

Initialize K centroids (often chosen at random).

Assign each data point to its nearest centroid using Euclidean distance.

Update each centroid to the mean of the points assigned to it.

Repeat steps 2–3 until the centroids stabilize or a maximum number of iterations is reached.

The algorithm minimizes the within‑cluster sum of squared distances (WCSS), producing clusters that are internally cohesive yet distinct from one another.

In this project we apply K‑Means to customers’ Age and Annual Income, revealing natural groupings in spending behavior. These clusters—visualized in two‑dimensional space—offer actionable insights, such as identifying high‑income early adopters versus budget‑conscious mature buyers, enabling precise, data‑driven marketing strategies.






