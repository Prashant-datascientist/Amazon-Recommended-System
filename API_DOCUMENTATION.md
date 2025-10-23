# Amazon Saree Recommendation System - API Documentation

## Overview

This project implements a content-based recommendation system for Amazon sarees using cosine similarity. The system consists of two Streamlit applications and a Jupyter notebook containing the recommendation engine implementation.

## Table of Contents

1. [Streamlit Applications](#streamlit-applications)
2. [Core Functions](#core-functions)
3. [Data Processing Pipeline](#data-processing-pipeline)
4. [Recommendation Engine](#recommendation-engine)
5. [Usage Examples](#usage-examples)
6. [File Structure](#file-structure)

---

## Streamlit Applications

### 1. app.py - Basic Recommendation Interface

**File**: `Deployment/app.py`

A Streamlit web application that provides a simple interface for saree recommendations.

#### Features
- Product selection dropdown
- Product display with image, brand, name, and pricing
- Recommendation generation based on selected product

#### Key Components

##### Page Configuration
```python
st.set_page_config('Amazon Recommendation System')
```
- Sets the page title for the Streamlit app

##### Data Loading
```python
org_list = pd.read_csv('Saree_removed_duplicate.csv')
similarity = pd.read_csv('recomended_saree.csv')
```
- Loads the main product dataset
- Loads pre-computed similarity matrix

##### Core Function: `recommend(index)`
```python
def recommend(index):
    df = org_list.iloc[similarity.iloc[index].tolist()[1:]]
    return df
```

**Parameters:**
- `index` (int): Index of the selected product

**Returns:**
- `DataFrame`: Recommended products based on similarity

**Usage:**
```python
recommendations = recommend(selected_index)
```

#### UI Components

1. **Product Selector**
   ```python
   option = st.selectbox(
       "Type or select a saree number from the dropdown",
       org_list['index'].values
   )
   ```

2. **Product Display**
   - Product image
   - Brand name
   - Product name
   - Price (discounted and original)

3. **Recommendation Button**
   ```python
   if st.button('Recommended'):
       # Generate and display recommendations
   ```

4. **Recommendation Grid**
   - 3-column layout
   - Up to 10 recommended products
   - Each product shows image, brand, name, and pricing

---

### 2. app1.py - Enhanced Recommendation Interface

**File**: `Deployment/app1.py`

An improved version of the recommendation interface with better UI layout and product selection.

#### Key Differences from app.py
- Better product selection using product names instead of indices
- Two-column layout for selected product display
- Improved HTML styling
- More intuitive user interface

#### Core Function: `get_recommendation(index)`
```python
def get_recommendation(index):
    rec_df = odf.iloc[sdf.iloc[index][1:]]
    return rec_df
```

**Parameters:**
- `index` (int): Index of the selected product

**Returns:**
- `DataFrame`: Recommended products based on similarity

#### UI Components

1. **Enhanced Product Selector**
   ```python
   selected_product = st.selectbox(
       "Type or select a product from the dropdown",
       range(len(product_list)),
       format_func=lambda x: product_list[x]
   )
   ```

2. **Two-Column Layout**
   - Left column: Product image
   - Right column: Product details (brand, name, pricing)

3. **Recommendation Section**
   - Clear section header
   - Grid layout for recommendations

---

## Core Functions

### Data Processing Functions

#### 1. Data Cleaning
```python
# Remove commas from price columns
df['disc_price'] = df['disc_price'].str.replace(',','')
df['act_price'] = df['act_price'].str.replace(',','')
```

#### 2. Missing Value Imputation
```python
from sklearn.impute import SimpleImputer
si = SimpleImputer(missing_values=np.nan, strategy='most_frequent')
df['disc_price'] = si.fit_transform(df[['disc_price']])
df['act_price'] = si.fit_transform(df[['act_price']])
```

#### 3. Text Vectorization
```python
from sklearn.feature_extraction.text import TfidfVectorizer
tfidf = TfidfVectorizer(max_features=5000, stop_words='english')
tfidf_matrix = tfidf.fit_transform(df['name'])
```

### Recommendation Engine Functions

#### 1. Cosine Similarity Calculation
```python
from sklearn.metrics.pairwise import cosine_similarity
from scipy import sparse

# Convert to sparse matrix for efficiency
sp = sparse.csc_matrix(vector_convertd_df)
cs = cosine_similarity(sp)
```

#### 2. Similarity Matrix Processing
```python
# Get top 10 similar products for each item
df_sim = pd.DataFrame()
for i in range(len(cs)):
    similar_indices = np.argsort(cs[i])[-11:][::-1][1:]
    df_sim[f'similar_{i}'] = similar_indices
```

---

## Data Processing Pipeline

### 1. Data Loading
- **Input**: `Amazon_saree.csv`
- **Columns**: brand, name, disc_price, act_price, imag_url
- **Shape**: 15,723 products

### 2. Data Cleaning
1. Remove commas from price columns
2. Handle missing values using most frequent strategy
3. Convert price columns to numeric

### 3. Feature Engineering
1. **Text Features**: TF-IDF vectorization of product names
2. **Numeric Features**: Standardized price features
3. **Combined Features**: Concatenate text and numeric features

### 4. Similarity Calculation
1. Convert features to sparse matrix
2. Calculate cosine similarity matrix
3. Generate top 10 recommendations for each product

### 5. Output Generation
- **Similarity Matrix**: `recomended_saree.csv`
- **Cleaned Data**: `Saree_removed_duplicate.csv`

---

## Recommendation Engine

### Algorithm: Content-Based Filtering

The recommendation system uses content-based filtering with the following approach:

1. **Feature Extraction**:
   - Text features from product names using TF-IDF
   - Numeric features from prices (standardized)

2. **Similarity Calculation**:
   - Cosine similarity between product feature vectors
   - Sparse matrix representation for efficiency

3. **Recommendation Generation**:
   - For each product, find top 10 most similar products
   - Exclude the product itself from recommendations

### Mathematical Foundation

**Cosine Similarity Formula**:
```
similarity(A, B) = (A · B) / (||A|| × ||B||)
```

Where:
- A, B are feature vectors
- · denotes dot product
- ||A||, ||B|| are vector magnitudes

---

## Usage Examples

### Running the Streamlit Applications

#### app.py
```bash
cd Deployment
streamlit run app.py
```

#### app1.py
```bash
cd Deployment
streamlit run app1.py
```

### Using the Recommendation Functions

#### Basic Usage
```python
import pandas as pd

# Load data
org_list = pd.read_csv('Saree_removed_duplicate.csv')
similarity = pd.read_csv('recomended_saree.csv')

# Get recommendations for product at index 0
recommendations = recommend(0)
print(recommendations[['brand', 'name', 'disc_price']])
```

#### Advanced Usage
```python
# Get recommendations for multiple products
product_indices = [0, 5, 10]
all_recommendations = {}

for idx in product_indices:
    recommendations = recommend(idx)
    all_recommendations[idx] = recommendations
```

### Data Processing Example
```python
import pandas as pd
from sklearn.feature_extraction.text import TfidfVectorizer
from sklearn.metrics.pairwise import cosine_similarity

# Load and clean data
df = pd.read_csv('Amazon_saree.csv')
df['disc_price'] = df['disc_price'].str.replace(',','')
df['act_price'] = df['act_price'].str.replace(',','')

# Vectorize text
tfidf = TfidfVectorizer(max_features=5000, stop_words='english')
tfidf_matrix = tfidf.fit_transform(df['name'])

# Calculate similarity
similarity_matrix = cosine_similarity(tfidf_matrix)
```

---

## File Structure

```
/workspace/
├── Deployment/
│   ├── app.py                    # Basic Streamlit app
│   ├── app1.py                   # Enhanced Streamlit app
│   ├── recomended_saree.csv      # Pre-computed similarity matrix
│   └── Saree_removed_duplicate.csv  # Cleaned product data
├── Recomended Engine.ipynb       # Jupyter notebook with ML pipeline
└── README.md                     # Project overview
```

### Data Files

#### Saree_removed_duplicate.csv
- **Purpose**: Main product dataset
- **Columns**: 
  - `brand`: Product brand name
  - `name`: Product name/description
  - `disc_price`: Discounted price
  - `act_price`: Original price
  - `imag_url`: Product image URL
  - `index`: Product index

#### recomended_saree.csv
- **Purpose**: Pre-computed similarity matrix
- **Structure**: Each row contains indices of top 10 similar products
- **Columns**: `similar_0`, `similar_1`, ..., `similar_10`

---

## Dependencies

### Required Python Packages
```python
streamlit>=1.0.0
pandas>=1.3.0
numpy>=1.21.0
scikit-learn>=1.0.0
scipy>=1.7.0
matplotlib>=3.4.0
seaborn>=0.11.0
```

### Installation
```bash
pip install streamlit pandas numpy scikit-learn scipy matplotlib seaborn
```

---

## Performance Considerations

### Memory Usage
- **Similarity Matrix**: 15,723 × 15,723 float64 array (~1.8GB)
- **Sparse Matrix**: Compressed representation reduces memory usage
- **Recommendation Lookup**: O(1) time complexity

### Optimization Strategies
1. **Sparse Matrix**: Use scipy.sparse for memory efficiency
2. **Pre-computation**: Similarity matrix calculated offline
3. **Batch Processing**: Process recommendations in batches

---

## Error Handling

### Common Issues and Solutions

1. **File Not Found Error**
   ```python
   try:
       df = pd.read_csv('Saree_removed_duplicate.csv')
   except FileNotFoundError:
       print("Data file not found. Please ensure CSV files are in the correct directory.")
   ```

2. **Index Out of Range**
   ```python
   if index < len(org_list):
       recommendations = recommend(index)
   else:
       print("Invalid product index selected.")
   ```

3. **Missing Data**
   ```python
   if df.isnull().any().any():
       print("Warning: Missing data detected. Consider data cleaning.")
   ```

---

## Future Enhancements

### Potential Improvements
1. **Real-time Recommendations**: Dynamic similarity calculation
2. **User Preferences**: Incorporate user behavior data
3. **Hybrid Filtering**: Combine content-based and collaborative filtering
4. **API Endpoints**: RESTful API for recommendation service
5. **Caching**: Redis caching for improved performance
6. **A/B Testing**: Framework for testing different algorithms

### Scalability Considerations
1. **Database Integration**: Replace CSV files with database
2. **Microservices**: Split into separate recommendation service
3. **Load Balancing**: Handle multiple concurrent users
4. **Monitoring**: Add logging and performance metrics

---

## Contact and Support

For questions or issues related to this recommendation system, please refer to the project documentation or create an issue in the project repository.

---

*Last updated: [Current Date]*
*Version: 1.0.0*