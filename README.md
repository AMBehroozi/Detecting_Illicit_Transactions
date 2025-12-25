# 🛡️ Bitcoin Anti-Money Laundering Detection System

> **A sophisticated multi-phase machine learning pipeline for detecting illicit Bitcoin transactions using Apache Spark and the Elliptic Dataset**

[![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://www.python.org/)
[![Apache Spark](https://img.shields.io/badge/Apache%20Spark-3.0+-orange.svg)](https://spark.apache.org/)
[![Machine Learning](https://img.shields.io/badge/ML-Supervised%20%26%20Unsupervised-green.svg)](https://spark.apache.org/mllib/)
[![Dataset](https://img.shields.io/badge/Dataset-Elliptic%20Bitcoin-yellow.svg)](https://www.kaggle.com/datasets/ellipticco/elliptic-data-set)

---

## 📋 Overview

In the pseudonymous world of Bitcoin, illicit actors—money launderers, darknet market operators, and scammers—hide among millions of legitimate transactions. This project implements a **three-phase detection system** that combines supervised and unsupervised machine learning techniques to identify these "needles in a haystack."

Using the **Elliptic Bitcoin Dataset** (203,769 transactions, 234,355 edges, 49 time steps), we built a scalable big data pipeline with Apache Spark that achieves:

- **High-precision fraud detection** using ensemble methods
- **Temporal validation** to simulate real-world deployment
- **Network-level anomaly detection** for coordinated attacks
- **Scalable processing** of graph-structured blockchain data

---

## 🎯 Key Features

✅ **Multi-Phase Detection Pipeline**
- Phase 1: Weighted Random Forest for baseline AML detection
- Phase 2: Gradient Boosted Trees for advanced pattern recognition
- Phase 3: Unsupervised temporal anomaly detection

✅ **Big Data Engineering**
- Distributed processing with Apache Spark
- Efficient handling of 165 graph features per transaction
- Optimized vector assembly for high-speed training

✅ **Class Imbalance Handling**
- Weighted classification to handle 10:1 licit/illicit ratio
- Prevents model bias toward majority class
- Optimized for catching criminals without false positives

✅ **Temporal Intelligence**
- Time-series analysis across 49 discrete time steps
- Early warning system for coordinated laundering waves
- Macro-level network behavior profiling

---

## 📊 Dataset Information

### Elliptic Bitcoin Dataset

The [Elliptic Bitcoin Dataset](https://www.kaggle.com/datasets/ellipticco/elliptic-data-set) is a graph dataset of Bitcoin transactions with the following structure:

| Component | Description | Size |
|-----------|-------------|------|
| **Nodes** | Bitcoin transactions | 203,769 |
| **Edges** | Payment flows between transactions | 234,355 |
| **Time Steps** | Discrete temporal periods | 49 |
| **Features** | Graph-based transaction features | 165 per node |
| **Labels** | Illicit (1), Licit (2), Unknown | ~46K labeled |

**Dataset Files:**
- `elliptic_txs_classes.csv` - Transaction labels (txId, class)
- `elliptic_txs_features.csv` - 165 features per transaction (txId, time_step, feat_2...feat_166)
- `elliptic_txs_edgelist.csv` - Transaction graph edges (txId1, txId2)

**Class Distribution:**
- **Illicit transactions**: ~4,545 (2.2%)
- **Licit transactions**: ~42,019 (20.6%)
- **Unknown transactions**: ~157,205 (77.2%)

---

## 📁 Project Structure

```
Detecting_Illicit_Transactions/
│
├── 1_get_data.ipynb                    # Data acquisition via Kaggle API
├── 2_Financial_Gatekeeper.ipynb        # Phase 1: Random Forest classifier
├── 3_Money_Laundering_Tracker.ipynb    # Phase 2: Gradient Boosted Trees
├── 4_The_Temporal_Pulse.ipynb          # Phase 3: Temporal anomaly detection
├── elliptic_dataset/                   # Downloaded dataset directory
│   └── elliptic_bitcoin_dataset/
│       ├── elliptic_txs_classes.csv
│       ├── elliptic_txs_features.csv
│       └── elliptic_txs_edgelist.csv
├── kaggle.json                         # Kaggle API credentials
└── README.md                           # This file
```

### Notebook Descriptions

#### 1️⃣ **Data Acquisition** (`1_get_data.ipynb`)
- Downloads the Elliptic dataset from Kaggle using the Kaggle API
- Extracts and organizes the three CSV files
- Initializes Spark session and loads data into DataFrames
- Performs initial data exploration and validation

#### 2️⃣ **Financial Gatekeeper** (`2_Financial_Gatekeeper.ipynb`)
- **Objective**: Build a baseline AML detection system
- **Algorithm**: Weighted Random Forest Classifier
- **Key Features**:
  - Handles 10:1 class imbalance with weighted classification
  - Temporal train/test split (trains on past, tests on future)
  - Achieves ~92.9% AUC on test set
  - Detects 75.7% of "lone-wolf" isolated criminals
  - Predicts illicit probability for 157K+ unknown transactions

#### 3️⃣ **Money Laundering Tracker** (`3_Money_Laundering_Tracker.ipynb`)
- **Objective**: Improve detection of sophisticated laundering patterns
- **Algorithm**: Gradient Boosted Trees (GBT)
- **Key Features**:
  - Iterative learning targets hard-to-classify transactions
  - Hyperparameter tuning for optimal performance
  - Comparative benchmarking against Random Forest
  - Enhanced detection of multi-hop laundering chains

#### 4️⃣ **The Temporal Pulse** (`4_The_Temporal_Pulse.ipynb`)
- **Objective**: Detect coordinated attacks and network anomalies
- **Algorithm**: Unsupervised anomaly detection (Isolation Forest / K-Means)
- **Key Features**:
  - Aggregates 200K+ transactions into 49 temporal snapshots
  - Identifies anomalous time steps with unusual network behavior
  - Provides early warning system for coordinated laundering waves
  - Macro-level network health monitoring

---

## 🔧 Technical Approach

### Phase 1: Financial Gatekeeper (Random Forest)

**Problem**: Identify illicit transactions in a highly imbalanced dataset where criminals are outnumbered 10:1.

**Solution**:
- **Weighted Random Forest**: Assigns higher misclassification cost to illicit class
- **Feature Engineering**: Uses all 165 graph-based features from Elliptic dataset
- **Temporal Validation**: Splits data by time step to prevent data leakage
- **Vector Assembly**: Optimizes feature representation for Spark MLlib

**Results**:
- High AUC (~0.929) demonstrates strong discriminative power
- Successfully detects isolated "lone-wolf" criminals
- Provides probability scores for unknown transactions

### Phase 2: Money Laundering Tracker (GBT)

**Problem**: Catch sophisticated actors who evade the baseline Random Forest model.

**Solution**:
- **Gradient Boosting**: Iteratively builds trees that focus on misclassified examples
- **Loss Minimization**: Optimizes for specific error patterns in fraud detection
- **Hyperparameter Tuning**: Adjusts learning rate and tree depth for best performance
- **Comparative Analysis**: Benchmarks against Phase 1 to measure improvement

**Advantages**:
- Better at learning non-linear patterns
- Focuses computational resources on "hard" cases
- Reduces false negatives for complex laundering schemes

### Phase 3: The Temporal Pulse (Anomaly Detection)

**Problem**: Detect coordinated attacks that happen in synchronized bursts across the network.

**Solution**:
- **Unsupervised Learning**: No labels required—detects statistical outliers
- **Temporal Aggregation**: Compresses transactions into time-step-level metrics
- **Network Pulse Metrics**: Volume, density, connectivity, illicit ratios
- **Change-Point Detection**: Identifies when network behavior deviates from norm

**Use Cases**:
- Early warning for exchange hacks or darknet market migrations
- Triggers deep scans during anomalous periods
- Provides macro-level forensic intelligence

---

## 🚀 Installation & Setup

### Prerequisites

- **Python 3.8+**
- **Java 8 or 11** (required for Apache Spark)
- **Apache Spark 3.0+**
- **Kaggle Account** (for dataset download)

### Step 1: Install Dependencies

```bash
# Install PySpark
pip install pyspark

# Install Kaggle API
pip install kaggle

# Install additional dependencies
pip install pandas numpy matplotlib seaborn
```

### Step 2: Configure Kaggle API

1. Create a Kaggle account at [kaggle.com](https://www.kaggle.com/)
2. Go to **Account Settings** → **API** → **Create New API Token**
3. Download `kaggle.json` and place it in the project directory
4. Set permissions (Linux/Mac):
   ```bash
   chmod 600 kaggle.json
   ```

### Step 3: Set Environment Variables

```bash
# Set Kaggle credentials
export KAGGLE_CONFIG_DIR=/path/to/your/project/directory

# Verify Spark installation
spark-submit --version
```

---

## 📖 Usage Instructions

### Step 1: Download the Dataset

Run `1_get_data.ipynb` to download and extract the Elliptic dataset:

```python
# The notebook will:
# 1. Download elliptic-data-set.zip from Kaggle
# 2. Extract to elliptic_dataset/ directory
# 3. Load data into Spark DataFrames
# 4. Display basic statistics
```

**Expected Output**: `elliptic_dataset/` directory with three CSV files

### Step 2: Run Financial Gatekeeper (Phase 1)

Execute `2_Financial_Gatekeeper.ipynb`:

```python
# The notebook will:
# 1. Load and preprocess the data
# 2. Split into temporal train/test sets
# 3. Train Weighted Random Forest classifier
# 4. Evaluate performance (AUC, precision, recall)
# 5. Predict on unknown transactions
```

**Expected Output**: 
- Model performance metrics
- Predictions for unknown transactions
- Feature importance analysis

### Step 3: Run Money Laundering Tracker (Phase 2)

Execute `3_Money_Laundering_Tracker.ipynb`:

```python
# The notebook will:
# 1. Load preprocessed data
# 2. Train Gradient Boosted Trees classifier
# 3. Perform hyperparameter tuning
# 4. Compare with Random Forest results
# 5. Identify hard-to-detect fraud patterns
```

**Expected Output**:
- GBT model performance
- Comparative analysis with Phase 1
- Enhanced predictions for sophisticated cases

### Step 4: Run Temporal Pulse (Phase 3)

Execute `4_The_Temporal_Pulse.ipynb`:

```python
# The notebook will:
# 1. Aggregate transactions by time step
# 2. Engineer temporal network metrics
# 3. Train unsupervised anomaly detector
# 4. Identify anomalous time periods
# 5. Correlate with known illicit activity spikes
```

**Expected Output**:
- Anomalous time step identification
- Network behavior visualizations
- Early warning signals for coordinated attacks

---

## 🛠️ Technologies Used

| Technology | Purpose |
|------------|---------|
| **Apache Spark (PySpark)** | Distributed big data processing |
| **Spark MLlib** | Scalable machine learning algorithms |
| **Python** | Primary programming language |
| **Pandas** | Data manipulation and analysis |
| **NumPy** | Numerical computing |
| **Matplotlib/Seaborn** | Data visualization |
| **Kaggle API** | Dataset acquisition |
| **Jupyter Notebooks** | Interactive development environment |

---

## 📈 Results & Impact

### Key Achievements

🎯 **High Detection Accuracy**
- AUC of ~0.929 on temporal test set
- Successfully identifies illicit transactions in highly imbalanced data

🔍 **Lone-Wolf Detection**
- 75.7% detection rate for isolated criminals
- Proves model doesn't rely solely on network clustering

🌐 **Unknown Transaction Analysis**
- Processed 157,000+ unlabeled transactions
- Provided actionable intelligence for blockchain forensics

⏰ **Temporal Anomaly Detection**
- Identified coordinated attack periods
- Early warning system for regulatory bodies

### Real-World Applications

- **Cryptocurrency Exchanges**: Real-time transaction monitoring
- **Regulatory Compliance**: AML/KYC enforcement for blockchain
- **Law Enforcement**: Forensic investigation of darknet markets
- **Risk Management**: Institutional crypto investment protection

---

## 🔮 Future Enhancements

- [ ] **Graph Neural Networks (GNNs)**: Leverage graph structure more explicitly
- [ ] **Real-time Streaming**: Adapt pipeline for live transaction monitoring
- [ ] **Multi-blockchain Support**: Extend to Ethereum, Monero, etc.
- [ ] **Explainability**: Add SHAP/LIME for model interpretability
- [ ] **Active Learning**: Incorporate analyst feedback to improve labels
- [ ] **Deep Learning**: Experiment with LSTM for temporal patterns
- [ ] **API Development**: Create REST API for production deployment

---

## 📄 License & Acknowledgments

### Dataset Attribution

This project uses the **Elliptic Bitcoin Dataset** provided by Elliptic and available on Kaggle:
- **Source**: [Elliptic Data Set on Kaggle](https://www.kaggle.com/datasets/ellipticco/elliptic-data-set)
- **Citation**: Weber, M., et al. (2019). "Anti-Money Laundering in Bitcoin: Experimenting with Graph Convolutional Networks for Financial Forensics"

### Acknowledgments

- **Elliptic** for providing the labeled Bitcoin transaction dataset
- **Apache Spark** community for the powerful distributed computing framework
- **Kaggle** for hosting the dataset and providing API access

---

## 📞 Contact & Contributing

For questions, suggestions, or collaboration opportunities, please feel free to open an issue or submit a pull request.

**Note**: This project is for educational and research purposes. Always comply with local regulations when working with blockchain data.

---

**Built with ❤️ using Apache Spark and Machine Learning**
