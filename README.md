# Duke vs. UNC: Geospatial Fanbase Prediction

### Project Overview

In the rivalry between Duke University and the University of North Carolina at Chapel Hill, fanbase allegiance is often determined by geography. This project uses Machine Learning (k-Nearest Neighbors) to predict a resident's university preference based solely on their geographic coordinates (Latitude and Longitude).

By analyzing the spatial distribution of fans, we can visualize the "battle lines" of this historic rivalry and build a classifier to predict new residents' likely allegiance.

### Key Results

Model Accuracy: ~72% on unseen test data.

Insight: The model identified a clear longitudinal decision boundary at approximately -79.0 Longitude, effectively splitting the state into "Duke Territory" (East) and "Carolina Territory" (West) within the observed region.

### Technologies Used

Python 3.x

Scikit-Learn: For model training (k-NN), data splitting, and evaluation metrics.

Pandas: For data ingestion and manipulation.

Seaborn & Matplotlib: For geospatial plotting and decision boundary visualization.

Jupyter Notebook: Interactive development environment.

### Methodology

1. Exploratory Data Analysis (EDA)

I visualized the raw coordinates to understand the spatial density of the two groups.

Observation: The data showed clear clustering, suggesting that a distance-based algorithm would perform well.

2. Machine Learning Pipeline

Algorithm Selection: I chose k-Nearest Neighbors (k-NN) with k=7.

Why? k-NN is an instance-based learning algorithm that assumes similar things exist in close proximity. It is ideal for geospatial classification where a person is likely to support the same team as their neighbors.

Data Splitting: The dataset was split into Training (80%) and Testing (20%) sets to prevent overfitting and ensure the model could generalize to new data.

3. Evaluation

I evaluated the model using Accuracy, a Confusion Matrix, and a visual Decision Boundary Plot.