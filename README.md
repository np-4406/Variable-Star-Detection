# Variable Star Detection using Machine Learning

## Project Overview
This project focuses on detecting high-variability eclipsing binary stars using machine learning techniques applied to astronomical observational data. The dataset contains parameters describing orbital characteristics and brightness variations of binary star systems.
The objective is to analyze relationships between stellar parameters and build an automated system capable of identifying highly variable stars using data science and machine learning methods.


## Objectives
- Perform exploratory data analysis on astronomical datasets
- Engineer domain-specific features for stellar variability
- Visualize feature relationships and correlations
- Train machine learning models for classification
- Evaluate model performance using scientific metrics
- Compare multiple machine learning approaches


## Dataset
The dataset consists of eclipsing binary star configurations derived from astronomical observations and includes parameters such as:
- Orbital Period
- Eclipse Duration
- Brightness Depth
- Derived variability characteristics
These measurements describe how stellar brightness changes due to orbital interactions between binary stars.


## Project Workflow

### 1. Data Loading
Dataset imported using Pandas and inspected to understand structure and feature types.
### 2. Data Exploration
- Statistical summaries
- Data inspection and cleaning
- Verification of numeric conversions
### 3. Visual Analysis
- Brightness depth distribution
- Period vs brightness relationship
- Feature correlation heatmap
- Variability pattern visualization
### 4. Feature Engineering
- Creation of **Variability Index** using brightness depth and duration
- Log transformation of orbital period to reduce skewness
### 5. Machine Learning Model
A Random Forest Classifier was trained to identify high-variability stellar systems using engineered astronomical features.
### 6. Model Evaluation
- Accuracy Score
- Classification Report
- Performance Visualization
### 7. Confusion Matrix
Visual evaluation of prediction performance across variability classes.
### 8. Feature Importance
Analysis of which stellar parameters contribute most to variability detection.
### 9. Model Comparison
Performance comparison between Random Forest and Logistic Regression models.
### 10. Cross Validation
Model stability evaluated using 5-fold cross-validation.


## Results
- Model Used: Random Forest Classifier
- Accuracy Achieved: **~98%**
- Cross-validation demonstrated consistent generalization performance.
The results show that machine learning can effectively support automated analysis of astronomical observations and assist large-scale stellar surveys.


## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook
- VS Code

## Project Structure

variable-star-detection/
│
├── data/
│   └── raw/
│       └── binaryconfigs.csv                 
│
├── notebook/
│   └── analysis.ipynb                        
│
├── outputs/
│   ├── plots/                                
│   │   ├── brightness_drop_distribution.png
│   │   ├── confusion_matrix.png
│   │   ├── depth_frequency.png
│   │   ├── feature_correlation_heatmap.png
│   │   ├── feature_importance.png
│   │   ├── model_performance_comparison.png
│   │   └── period_vs_brightness_variation.png
│   │
│   └── models/
│       └── variable_star_model.pkl           
│
├── src/
│   └── __init__.py                           # Python module initializer
│
├── requirements.txt                          
└── README.md                                 

This structure ensures reproducibility and organized separation between data, analysis, and generated outputs.


## How to Run the Project
1. Clone the repository:
git clone <your-repository-link>
2. Install dependencies:
pip install -r requirements.txt
3. 3. Open the notebook:
Open the project folder in VS Code and navigate to:
   notebook/analysis.ipynb
(or run `jupyter notebook` in terminal and open the notebook.)
4. Run all cells.  
Click **Run All** to execute the complete analysis and generate results and visualizations.


## Key Insights
- Stellar variability can be modeled using engineered astronomical features.
- Feature engineering significantly improves classification performance.
- Ensemble learning models capture nonlinear relationships in stellar observations.
- Machine learning enables scalable analysis of large astronomical datasets.


## Future Improvements
- Time-series light curve modeling
- Deep learning approaches (LSTM/CNN)
- Integration with real telescope data pipelines
- Hyperparameter optimization


## Author
Nandini Pandey  
B.Tech Student | Aspiring Data Analyst  
Interested in Data Science, AI, and Astronomical Data Analysis


## License
This project is created for educational and research purposes.
