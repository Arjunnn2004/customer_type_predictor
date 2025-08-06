# Customer Type Predictor 🛍️

A machine learning-powered web application that predicts customer types based on their shopping behavior using K-Means clustering. Built with Streamlit and scikit-learn.

![Python](https://img.shields.io/badge/python-v3.12+-blue.svg)
![Streamlit](https://img.shields.io/badge/streamlit-1.48.0-red.svg)
![License](https://img.shields.io/badge/license-MIT-green.svg)

## 🎯 Overview

This application analyzes customer behavior patterns and categorizes customers into three distinct types:
- **Daily Customers**: Frequent shoppers who visit regularly
- **Weekly Customers**: Moderate shoppers with weekly patterns
- **Promotional Customers**: Customers primarily motivated by promotions and deals

## 🚀 Features

- **Interactive Web Interface**: User-friendly Streamlit dashboard
- **Real-time Predictions**: Instant customer type classification
- **Machine Learning Powered**: Uses K-Means clustering algorithm
- **Responsive Design**: Clean, organized layout with column-based inputs
- **Input Validation**: Built-in range validation for all parameters

## 📊 Input Parameters

The model analyzes four key customer attributes:

| Parameter | Description | Range |
|-----------|-------------|-------|
| **Age** | Customer's age | 18-100 years |
| **Average Spend** | Average amount spent per visit | $0-$1000 |
| **Visits per Week** | Number of store visits per week | 0-20 visits |
| **Promotion Interest** | Interest level in promotions (1-10 scale) | 0-10 |

## 🛠️ Installation

### Prerequisites

- Python 3.12 or higher
- pip package manager

### Setup Instructions

1. **Clone the repository**
   ```bash
   git clone https://github.com/Arjunnn2004/customer_type_predictor.git
   cd customer_type_predictor
   ```

2. **Create a virtual environment** (recommended)
   ```bash
   python -m venv venv
   
   # On Windows
   venv\Scripts\activate
   
   # On macOS/Linux
   source venv/bin/activate
   ```

3. **Install dependencies**
   ```bash
   pip install streamlit numpy scikit-learn pickle-mixin
   ```

4. **Run the application**
   ```bash
   streamlit run app.py
   ```

5. **Open your browser** and navigate to `http://localhost:8501`

## 🎮 How to Use

1. **Launch the App**: Run the Streamlit application using the command above
2. **Enter Customer Details**:
   - Input the customer's age (18-100)
   - Enter average spend per visit ($0-$1000)
   - Specify visits per week (0-20)
   - Rate promotion interest (0-10 scale)
3. **Get Prediction**: Click the "Predict Cluster" button
4. **View Results**: The app will display which customer type the person belongs to

## 🧠 Machine Learning Model

### Algorithm: K-Means Clustering
- **Clusters**: 3 (Daily, Weekly, Promotional)
- **Features**: 4 customer behavior attributes
- **Model File**: `kmeans.pkl` (pre-trained model)

### Customer Types Explained

🔥 **Daily Customers (Cluster 0)**
- High visit frequency
- Consistent spending patterns
- Lower promotion dependency

📅 **Weekly Customers (Cluster 1)**
- Moderate visit frequency
- Regular shopping patterns
- Balanced promotion interest

🏷️ **Promotional Customers (Cluster 2)**
- Visit frequency driven by promotions
- Higher promotion interest scores
- Purchase behavior tied to deals

## 📁 Project Structure

```
customer_type_predictor/
│
├── app.py                 # Main Streamlit application
├── kmeans.pkl            # Pre-trained K-Means model
├── test1.ipynb           # Jupyter notebook for model development
├── README.md             # Project documentation
└── requirements.txt      # Python dependencies (if present)
```

## 🔧 Technical Details

### Dependencies
- **Streamlit**: Web application framework
- **NumPy**: Numerical computations
- **Scikit-learn**: Machine learning library (for model loading)
- **Pickle**: Model serialization

### Model Performance
The K-Means clustering model has been trained on customer behavior data and provides accurate segmentation based on the four key features.

## 🌟 Future Enhancements

- [ ] Add data visualization (charts/graphs)
- [ ] Include confidence scores for predictions
- [ ] Implement batch prediction for multiple customers
- [ ] Add model retraining functionality
- [ ] Export prediction results to CSV
- [ ] Add customer behavior insights and recommendations

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request. For major changes, please open an issue first to discuss what you would like to change.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 👤 Author

**Arjun**
- GitHub: [@Arjunnn2004](https://github.com/Arjunnn2004)

## 🙏 Acknowledgments

- Built with [Streamlit](https://streamlit.io/)
- Machine Learning powered by [Scikit-learn](https://scikit-learn.org/)
- Clustering algorithm: K-Means

---

⭐ **If you found this project helpful, please give it a star!** ⭐

## 📞 Support

If you encounter any issues or have questions, please [open an issue](https://github.com/Arjunnn2004/customer_type_predictor/issues) on GitHub.
