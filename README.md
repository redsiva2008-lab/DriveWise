- Pandas:
       “I used Pandas to load, inspect, and clean the car dataset.”

  
- Data cleaning:
        “I checked missing values, invalid values, and duplicate rows.”

  
- Outliers:
          “I used the IQR method to cap outliers in numeric columns.”

  
- Label encoding and scaling:
          “I converted text categories into numeric codes and scaled the features.”

  
- Matplotlib and Seaborn:
          “I plotted feature distributions, the Elbow curve, and cluster counts.”

  
- KMeans:
         “I used KMeans to group the cars into five clusters.”

  
- Cluster display:
          “I displayed the number of cars and summary details in each cluster.”

  
- Silhouette score:
          “I used the Silhouette score to check the quality of the clusters.”

  
- Recommendation:
           “I used cosine similarity to recommend cars with similar features.”
-

- Saving models:
            “I saved the KMeans model and scaler as pickle files.”

  PROJECT 3: CAR CLUSTERING AND RECOMMENDATION SYSTEM

Libraries Used:
Pandas is used to load, inspect, clean, and organize the car dataset.
Matplotlib and Seaborn are used to visualize the data.
Scikit-learn is used for encoding, scaling, clustering, and cosine similarity.

Data Cleaning:
The car data is loaded from a CSV file using Pandas.
I checked the columns, data types, missing values, invalid values, and duplicate rows.
Duplicate rows are removed and the cleaned data is saved as a CSV file.

Outlier Handling:
I used the IQR method to find unusually high or low values in numeric columns.
Outlier values are capped within the calculated lower and upper limits.
The result is saved to a separate CSV file.

Feature Encoding and Scaling:
LabelEncoder converts text values in model, transmission, fuelType, and brand into numeric codes.
StandardScaler scales the selected features before clustering and similarity calculations.

Data Visualization:
Histograms show the distributions of the selected car features.
The Elbow Method plot helps choose the number of clusters.
A count plot shows the number of cars in each cluster.

Car Clustering:
KMeans groups the cars into five clusters.
Each car receives a cluster number.
I reviewed the cluster summaries and added descriptive segment names.

Recommendation System:
The recommendation function creates an average feature profile for the selected brand.
Cosine similarity compares that profile with the cars in the dataset.
The five highest-scoring cars from other brands are returned as recommendations.

Saving the Models:
The KMeans model and StandardScaler are saved as pickle files.
The recommendation function is also saved as a pickle file.

Creating the User Interface:
The Streamlit app provides two sections: Clustering and Recommendation.

Menu 1 -- Clustering:
Users enter car details and the app predicts the car's cluster.

Menu 2 -- Recommendation:
Users choose a brand and the app displays similar cars with their cosine similarity scores.
