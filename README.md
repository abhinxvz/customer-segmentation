# Customer Segmentation Analysis

<img src="clusters.gif" width="70%"/>

> Advanced machine learning techniques for creating, visualizing, and interpreting customer segments to drive business insights and targeted marketing strategies.

## Project Overview

This project demonstrates comprehensive customer segmentation analysis using unsupervised machine learning techniques. By analyzing customer behavior and characteristics, we can identify distinct groups within the customer base, enabling businesses to:

- **Personalize marketing campaigns** for different customer segments
- **Optimize resource allocation** by focusing on high-value segments
- **Improve customer retention** through targeted engagement strategies
- **Enhance product recommendations** based on segment preferences
- **Predict customer churn** and take proactive measures

## Features

- **Multiple Clustering Algorithms**: Implementation of k-Means and DBSCAN for robust segmentation
- **Dimensionality Reduction**: t-SNE and PCA techniques for effective visualization
- **Feature Importance Analysis**: Identification of key variables that distinguish segments
- **Interactive Visualizations**: 3D animated plots and comprehensive visual analytics
- **Variance Analysis**: Statistical techniques to understand cluster characteristics
- **Complete Pipeline**: End-to-end workflow from data preprocessing to interpretation

## Technologies Used

- **Python 3.x**
- **Pandas** - Data manipulation and analysis
- **NumPy** - Numerical computing
- **Scikit-learn** - Machine learning algorithms
- **Matplotlib & Seaborn** - Static visualizations
- **Plotly** - Interactive 3D visualizations
- **Jupyter Notebook** - Interactive development environment

## Dataset

The analysis uses telecom customer data containing:
- **Demographic information**: Gender, age, partner status, dependents
- **Service usage**: Phone service, internet service, streaming services
- **Account information**: Contract type, payment method, charges, tenure
- **Target variable**: Customer churn status

## Methodology

### 1. Data Preprocessing
- Handling missing values and data type conversions
- Label encoding for binary variables
- One-hot encoding for categorical features
- Feature engineering (calculating number of services)

### 2. Exploratory Data Analysis (EDA)
- Correlation matrix analysis
- Distribution analysis of key features
- Identifying patterns and relationships

### 3. Clustering Algorithms

#### k-Means Clustering
- Standard k-Means implementation
- Normalized k-Means for improved performance
- Elbow method for optimal cluster selection
- Silhouette score evaluation

#### DBSCAN (Density-Based Spatial Clustering)
- Identification of arbitrary-shaped clusters
- Automatic outlier detection
- Parameter optimization (eps and min_samples)

### 4. Dimensionality Reduction

#### PCA (Principal Component Analysis)
- Linear dimensionality reduction
- Variance preservation analysis
- 2D and 3D visualizations

#### t-SNE (t-Distributed Stochastic Neighbor Embedding)
- Non-linear dimensionality reduction
- Superior visualization of cluster separation
- 3D animated representations

### 5. Cluster Interpretation

#### Variance Analysis
- Understanding within-cluster variance
- Identifying cluster cohesion and separation

#### Feature Importance
- Random Forest-based feature ranking
- Identifying key differentiators between segments

## Results

The analysis successfully identifies distinct customer segments with unique characteristics:

- **High-value customers**: Long tenure, multiple services, high monthly charges
- **Budget-conscious customers**: Basic services, lower charges, variable loyalty
- **At-risk customers**: Short tenure, minimal services, high churn probability
- **Growth potential**: Moderate usage with opportunities for upselling

<img src="dbscan_results.jpg" width="60%"/>

## Installation & Usage

### Prerequisites
```bash
pip install pandas numpy scikit-learn matplotlib seaborn plotly jupyter
```

### Running the Analysis
1. Clone the repository
2. Navigate to the project directory
3. Launch Jupyter Notebook:
```bash
jupyter notebook "Customer Segmentation.ipynb"
```
4. Run all cells to execute the complete analysis pipeline

## Project Structure

```
customer-segmentation/
│
├── Customer Segmentation.ipynb    # Main analysis notebook
├── data.csv                       # Customer dataset
├── README.md                      # Project documentation
├── clusters.gif                   # 3D cluster visualization
├── dbscan.gif                     # DBSCAN animation
├── dbscan_results.jpg             # DBSCAN results visualization
├── dbscan_mess.jpg                # DBSCAN parameter comparison
└── randomforest.jpg               # Feature importance plot
```

## Key Insights

1. **Optimal Clusters**: Analysis identifies 3-5 distinct customer segments
2. **Critical Features**: Tenure, monthly charges, and contract type are key differentiators
3. **Churn Patterns**: Specific segments show higher churn propensity
4. **Service Bundling**: Customers with multiple services show higher retention
5. **Visualization Superiority**: t-SNE provides clearer cluster separation than PCA

## Future Enhancements

- Implement hierarchical clustering methods
- Add time-series analysis for customer behavior trends
- Develop customer lifetime value (CLV) predictions
- Create automated segment profiling reports
- Build interactive dashboard for business stakeholders
- Integrate real-time segmentation API

## License

This project is open source and available for educational and commercial use.

## Author

**Abhinav Singh**
- Email: abhinavsingh19604@gmail.com
- GitHub: [@abhinavsingh19604](https://github.com/abhinavsingh19604)

## Contributing

Contributions, issues, and feature requests are welcome! Feel free to check the issues page or submit a pull request.

## Acknowledgments

- Dataset sourced from telecom industry customer records
- Inspired by modern marketing analytics and customer intelligence practices
- Built with industry-standard data science tools and methodologies

---

*If you find this project useful, please consider giving it a star*

