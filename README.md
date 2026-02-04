🚀 Project Overview
This is a web application built with Flask that allows users to upload customer data and perform market segmentation using machine learning. The app automatically groups customers based on their characteristics, helping businesses target their marketing efforts more effectively.

🛠️ Tech Stack
Backend: Python (Flask)

Machine Learning: K-Means Clustering, PCA (Principal Component Analysis), and StandardScaler for data preprocessing

Visualization: Matplotlib and Seaborn for generating 2D/3D plots and cluster distributions

Frontend: HTML5

📊 Key Features
Automated Clustering: Uses the Elbow Method and Silhouette Score to determine optimal groupings

Data Visualization: Generates PCA-3D plots to visualize customer clusters clearly

Web Interface: Simple CSV upload system to process real-world data instantly

📂 Project Structure
app.py: Main Flask application logic and ML processing

templates/: Contains index.html (upload page) and result.html (analysis results)

static/uploads/: Directory where generated analysis plots are saved

requirements.txt: List of necessary Python libraries