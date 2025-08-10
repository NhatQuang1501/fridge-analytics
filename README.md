# Refrigerator Price Prediction and Clustering Analysis

## Overview

This project implements a comprehensive machine learning pipeline for analyzing refrigerator market data in Vietnam. The study focuses on two primary objectives:

1. **Price Prediction**: Developing regression models to predict refrigerator prices based on technical specifications
2. **Product Clustering**: Implementing unsupervised learning algorithms to identify natural groupings in the refrigerator market

The dataset comprises product information collected from major Vietnamese e-commerce platforms, including technical specifications, pricing, and manufacturer details.


## Methodology

### Data Collection
Web scraping implementation using Selenium WebDriver to extract product information from multiple e-commerce platforms. The crawling modules are designed to handle dynamic content and ensure robust data extraction across different website structures.

### Data Preprocessing Pipeline
- **Data Cleaning**: Standardization of categorical variables, handling missing values, and outlier detection
- **Feature Engineering**: Creation of derived features, encoding categorical variables, and feature scaling
- **Data Integration**: Merging datasets from multiple sources with conflict resolution strategies

### Machine Learning Models

#### Regression Analysis
Implementation of multiple regression algorithms for price prediction:
- **Linear Regression**: Baseline model for linear relationships
- **Regularized Models**: Lasso and Ridge regression for feature selection and overfitting prevention
- **Ensemble Methods**: Gradient Boosting and XGBoost for capturing non-linear patterns

**Evaluation Metrics**:
- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- R-squared Score
- Cross-validation with K-Fold strategy

#### Clustering Analysis
Unsupervised learning approaches for market segmentation:
- **DBSCAN**: Density-based clustering for identifying clusters of varying shapes
- **Hierarchical Clustering**: Agglomerative approach for understanding cluster relationships
- **K-Means**: Partitional clustering for balanced cluster sizes

**Evaluation Metrics**:
- Silhouette Score
- Davies-Bouldin Index
- Calinski-Harabasz Index

## Feature Space

The analysis incorporates the following feature categories:

- **Physical Specifications**: Dimensions (height, width, depth), total capacity, compartment volumes
- **Technical Features**: Door configuration, cooling technology, inverter capability
- **Brand Information**: Manufacturer, country of origin, warranty terms
- **Market Attributes**: Price positioning, target segment

## Implementation

### Dependencies
```python
pandas
numpy
scikit-learn
matplotlib
seaborn
selenium
xgboost
plotly
```

### Execution Pipeline

1. **Data Acquisition**
   ```bash
   # Execute web scraping modules
   python -m crawl.eco_crawl
   python -m crawl.media_crawl
   python -m crawl.meta_crawl
   ```

2. **Data Preprocessing**
   ```bash
   # Run preprocessing pipeline
   python -m clean_featureEngineering.data_merge_clean
   python -m clean_featureEngineering.feature_engineering
   ```

3. **Model Training and Evaluation**
   ```bash
   # Regression models
   python -m model.model_regression
   
   # Clustering analysis
   python -m model.dbscan_cluster
   python -m model.hierarchical_clustering
   ```

## Results and Performance

### Regression Performance
The ensemble models demonstrated superior performance in capturing price variations, with cross-validation ensuring model generalizability. Feature importance analysis revealed that capacity, brand, and technical specifications are primary price determinants.

### Clustering Insights
The clustering analysis identified distinct market segments based on product positioning, revealing natural groupings that align with consumer segments and manufacturer strategies. Visualization through dimensionality reduction techniques (t-SNE) provided interpretable cluster representations.

## Technical Contributions

- **Robust Web Scraping**: Implemented fault-tolerant crawling with dynamic content handling
- **Feature Engineering Pipeline**: Systematic approach to feature creation and selection
- **Model Comparison Framework**: Comprehensive evaluation across multiple algorithms
- **Clustering Validation**: Multi-metric evaluation for optimal cluster identification

## Applications

This research framework can be extended to:
- Dynamic pricing strategies for e-commerce platforms
- Market segmentation analysis for manufacturers
- Competitive intelligence in consumer electronics
- Recommendation system development

## Limitations and Future Work

- **Temporal Analysis**: Incorporating time-series data for price trend analysis
- **Deep Learning**: Exploring neural network architectures for complex pattern recognition
- **External Factors**: Integration of economic indicators and seasonal effects
- **Real-time Implementation**: Development of streaming data processing capabilities

## Execution Instructions

1. Run all files in the `crawl` directory sequentially
2. Execute the `data_crawl` file to collect and organize the data
3. Run `data_merge_clean` to preprocess and integrate datasets
4. Finally, execute the model files to generate predictions and clustering results
