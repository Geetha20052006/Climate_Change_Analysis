# 🌍 Climate Change Analysis using ERA5 & Deep Learning

## 📌 Project Overview

This project performs large-scale climate data extraction and time-series modeling using:

- **Google Earth Engine (GEE)**
- **ERA5 Daily Climate Dataset**
- **TensorFlow / Keras (1D CNN model)**

The project retrieves historical 2-meter air temperature data (1979–2024) for multiple continents and applies deep learning techniques to analyze and model long-term temperature trends.

---

## 🌎 Regions Analyzed

Temperature data is extracted for the following regions:

- Europe  
- Asia  
- Africa  
- South America  

Each region is defined using geographic polygon boundaries in Google Earth Engine.

---

## 📊 Dataset Used

**Source:** ECMWF ERA5 Daily Dataset (via Google Earth Engine)

**Variable Selected:**
- `mean_2m_air_temperature`

**Time Period:**
- 1979-01-01 to 2024-12-31

**Resolution:**
- 30,000 meters (30 km scale)

Temperature values are:
- Extracted in Kelvin
- Converted to Celsius
- Aggregated as daily regional means

---

## 🛠️ Technologies & Libraries

- Python
- Google Earth Engine (ee)
- GDAL
- NumPy
- Pandas
- Matplotlib
- Scikit-learn (MinMaxScaler)
- TensorFlow / Keras
- Conv1D Neural Networks

---

## ⚙️ Project Workflow

### 1️⃣ Google Earth Engine Authentication
- Authenticate and initialize GEE project
- Access ERA5 daily dataset
- Retrieve temperature images

---

### 2️⃣ Satellite Image Download & Processing
- Download temperature rasters as TIFF files
- Extract raster band data using GDAL
- Convert to NumPy arrays
- Visualize regional temperature maps

---

### 3️⃣ Historical Time-Series Extraction
- Reduce daily images to mean regional temperature
- Process data year-by-year (to avoid API overload)
- Convert Kelvin → Celsius
- Store as Pandas DataFrame
- Sort chronologically

---

### 4️⃣ Data Preprocessing
- Normalize temperature values using MinMaxScaler
- Prepare supervised time-series sequences
- Train-test split

---

### 5️⃣ Deep Learning Model

A **1D Convolutional Neural Network (Conv1D)** model is implemented using Keras.

#### Model Components:
- Input Layer
- Conv1D Layers
- Batch Normalization
- Activation Functions
- Spatial Dropout
- Dense Layers
- Global Pooling
- EarlyStopping callback

The model learns temporal patterns in temperature sequences to model climate trends.

---

## 📈 Model Training

- Optimizer: Adam (default)
- Loss Function: Mean Squared Error (MSE)
- Callback: EarlyStopping (to prevent overfitting)
- Trained on historical normalized temperature sequences

---

## 📊 Outputs & Visualizations

- Temperature raster visualizations per continent
- Historical temperature trend plots
- Model training curves
- Predicted vs actual temperature comparisons

---

## 🔍 Key Features of This Project

✔ Automated climate data extraction from GEE  
✔ Multi-continent temperature analysis  
✔ Long-term historical data processing (1979–2024)  
✔ Deep learning-based time-series modeling  
✔ Climate visualization using raster data  
✔ End-to-end pipeline: Data → Processing → Modeling → Prediction  

---

## 📌 Potential Improvements

- Include additional ERA5 variables (humidity, precipitation, wind)
- Compare multiple deep learning architectures (LSTM, GRU)
- Perform multi-region comparative forecasting
- Deploy as climate prediction dashboard

---
