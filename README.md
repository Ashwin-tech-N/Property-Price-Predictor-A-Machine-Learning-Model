# 🏡 Property Price Predictor: A Machine Learning Model

<img width="1919" height="997" alt="Screenshot 2025-12-05 071249" src="https://github.com/user-attachments/assets/1ba7a0b9-2ea6-42dd-897a-dacf8dd0be32" />
<img width="1919" height="993" alt="Screenshot 2025-12-05 071230" src="https://github.com/user-attachments/assets/68e141f1-81ae-432b-be0c-20838a501bf1" />
<img width="1919" height="991" alt="Screenshot 2025-12-05 071216" src="https://github.com/user-attachments/assets/0d76433f-4d3a-4d69-a453-7774a3db0a3b" />

---

## ✨ Project Goal

The primary objective of this project is to build a robust predictive model capable of estimating the sale price of residential properties. We leverage key housing attributes to uncover the drivers of property value in the dataset.

## 🚀 Key Results

| Metric | Value | Status |
| :--- | :--- | :--- |
| **Algorithm** | Simple Linear Regression | ✅ Implemented |
| **Train/Test Split** | 80% / 20% | 🔄 Standard |
| **Evaluation Score ($R^2$)** | **64.95%** | 🎯 Achieved |

> "The model accounts for approximately **65%** of the variance in the house price data."

---

## 🛠️ Data & Features

The model is trained on the `Housing.csv` dataset, which contains 13 features describing various aspects of a property.

### 🔑 Essential Features
| Category | Feature Name | Description |
| :--- | :--- | :--- |
| **Structural** | `area` | Total area of the house (sq. ft.) |
| | `bedrooms`, `bathrooms`, `stories` | Count of rooms/levels |
| **Amenities** | `parking`, `guestroom`, `basement` | Availability of key facilities |
| | `airconditioning`, `hotwaterheating` | Installed utilities |
| **Location** | `mainroad`, `prefarea` | Proximity to main road and preferred area |
| **Condition** | `furnishingstatus` | Categorical status (furnished, semi, unfurnished) |

## ⚙️ Preprocessing Pipeline

Data cleaning and transformation were crucial for model performance:

1.  **🏷️ Binary Encoding:** Boolean features (e.g., `mainroad`, `ac`) were converted from 'yes'/'no' to `1`/`0`.
2.  **🔢 Ordinal Mapping:** The `furnishingstatus` was converted into a numerical sequence:
    * `furnished` (0) → `semi-furnished` (1) → `unfurnished` (2)
3.  **⚖️ Feature Scaling:** The `price` and `area` columns were normalized using **StandardScaler** to ensure equal contribution from all features during training.

---

## 💻 How to Explore

You can run and examine the entire analysis pipeline by opening the Jupyter Notebook.

### Prerequisites

You need Python installed, along with the following libraries:

```bash
pip install pandas scikit-learn matplotlib seaborn
