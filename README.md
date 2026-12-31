# Network Security – Phishing Website Detection

A Machine Learning project designed to identify potentially malicious websites using URL and website-related features. The project implements an end-to-end machine learning pipeline covering data ingestion, validation, transformation, model training, experiment tracking, and prediction through a FastAPI application.

## Overview

Phishing attacks use deceptive websites to trick users into revealing sensitive information. This project applies supervised machine learning techniques to classify websites using a structured dataset containing 30 website-related attributes.

The system follows a modular ML pipeline that processes data, handles missing values, evaluates multiple classification algorithms, and saves trained model artifacts for prediction.

## Key Features

- **Data Ingestion:** Retrieves phishing website data from MongoDB and creates training and testing datasets.
- **Data Validation:** Validates dataset column counts against the defined schema.
- **Data Drift Detection:** Uses the Kolmogorov–Smirnov (KS) statistical test to identify distribution differences between training and testing data.
- **Data Transformation:** Handles missing values using K-Nearest Neighbors Imputation (KNNImputer).
- **Model Training:** Trains and evaluates multiple machine learning classification algorithms.
- **Hyperparameter Tuning:** Uses GridSearchCV to search for suitable model parameters.
- **Experiment Tracking:** Integrates MLflow with DagsHub for experiment and metric tracking.
- **Model Persistence:** Saves trained models and preprocessing objects using Pickle.
- **Prediction API:** Provides CSV-based prediction through FastAPI.
- **Prediction Export:** Saves prediction results as CSV and displays them in an HTML table.

## Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Data Processing | Pandas, NumPy |
| Machine Learning | Scikit-learn |
| Database | MongoDB |
| Experiment Tracking | MLflow, DagsHub |
| Backend API | FastAPI |
| ASGI Server | Uvicorn |
| Data Validation | PyYAML, SciPy |
| Model Serialization | Pickle |
| Frontend Rendering | HTML, Jinja2 |

## Machine Learning Algorithms

The project evaluates the following classification algorithms:

1. Random Forest Classifier
2. Decision Tree Classifier
3. Gradient Boosting Classifier
4. Logistic Regression
5. AdaBoost Classifier

GridSearchCV is used for hyperparameter tuning.

Model evaluation includes:

- F1 Score
- Precision
- Recall

## Project Architecture

The project follows a modular pipeline architecture.

```text
                Network Security Project
                          |
                          v
                   Data Ingestion
                          |
                          v
                   Data Validation
                          |
                          v
                 Data Drift Detection
                          |
                          v
                 Data Transformation
                          |
                          v
                    Model Training
                          |
                          v
                 Model Evaluation
                          |
                          v
                Experiment Tracking
                          |
                          v
                 Model Persistence
                          |
                          v
                  FastAPI Prediction
                          |
                          v
                  Prediction Output
```

## Project Structure

```text
networksecurity/
│
├── .github/
│   └── workflows/
│
├── data_schema/
│   └── schema.yaml
│
├── final_model/
│   ├── model.pkl
│   └── preprocessor.pkl
│
├── logs/
│
├── networksecurity/
│   ├── components/
│   │   ├── data_ingestion.py
│   │   ├── data_validation.py
│   │   ├── data_transformation.py
│   │   └── model_trainer.py
│   │
│   ├── constant/
│   │   └── training_pipeline/
│   │
│   ├── entity/
│   │   ├── artifact_entity.py
│   │   └── config_entity.py
│   │
│   ├── exception/
│   │
│   ├── logging/
│   │
│   ├── pipeline/
│   │   ├── training_pipeline.py
│   │   └── batch_prediction.py
│   │
│   └── utils/
│       ├── main_utils/
│       └── ml_utils/
│
├── Network_Data/
│   └── phisingData.csv
│
├── prediction_output/
│
├── templates/
│   └── table.html
│
├── app.py
├── main.py
├── push_data.py
├── requirements.txt
├── setup.py
└── README.md
```

## Dataset Information

The project uses a phishing website dataset containing 30 input features and one target column named `Result`.

Some of the dataset attributes include:

- `having_IP_Address`
- `URL_Length`
- `Shortining_Service`
- `having_At_Symbol`
- `double_slash_redirecting`
- `Prefix_Suffix`
- `SSLfinal_State`
- `Domain_registeration_length`
- `HTTPS_token`
- `Request_URL`
- `URL_of_Anchor`
- `web_traffic`
- `Page_Rank`
- `Google_Index`
- `Statistical_report`

The dataset schema is maintained in:

`data_schema/schema.yaml`

## Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/georgeprince3787/networksecurity.git

cd networksecurity
```

### 2. Create a virtual environment

```bash
python -m venv venv
```

Activate the environment:

**Windows:**

```bash
venv\Scripts\activate
```

**Linux / macOS:**

```bash
source venv/bin/activate
```

### 3. Install dependencies

```bash
pip install --upgrade pip

pip install -r requirements.txt

pip install scipy
```

### 4. Configure environment variables

Create a `.env` file in the project root.

```env
MONGO_DB_URL=mongodb+srv://<username>:<password>@<cluster-url>/<database>

MONGODB_URL_KEY=mongodb+srv://<username>:<password>@<cluster-url>/<database>
```

Replace the placeholders with your MongoDB connection details.

Keep `.env` private and never commit database credentials to GitHub.

### 5. Prepare MongoDB

The application uses the following database configuration:

- Database: `GEORGEAI`
- Collection: `NetworkData`

Upload the dataset records to the collection before running the ingestion pipeline.

Ensure that `push_data.py` uses the same collection name (`NetworkData`) as the ingestion component.

## Running the Project

### 1. Run the complete training workflow

```bash
python main.py
```

This executes the following stages:

1. Data ingestion
2. Data validation
3. Data transformation
4. Model training
5. Model evaluation
6. Model and preprocessing artifact generation

### 2. Start the FastAPI application

```bash
uvicorn app:app --reload
```

The application will be available at:

`http://127.0.0.1:8000`

### 3. Access API documentation

Open:

`http://127.0.0.1:8000/docs`

FastAPI provides an interactive interface for exploring the available endpoints.

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | Redirects to API documentation |
| GET | `/train` | Executes the ingestion, validation and transformation pipeline |
| GET | `/predict` | Accepts a CSV file and generates predictions |

### Prediction Workflow

1. Start the FastAPI application.
2. Open the `/docs` endpoint.
3. Select the `/predict` endpoint.
4. Upload a CSV containing the required input features.
5. Execute the request.
6. View the predicted results in the HTML response.

The generated prediction CSV is saved in:

```text
prediction_output/output.csv
```

**Note:** The prediction endpoint uses the previously saved model and preprocessing artifacts in `final_model/`.

## Experiment Tracking

The project integrates:

- **MLflow:** For recording model metrics and model artifacts.
- **DagsHub:** For experiment tracking and MLflow integration.

The implementation records classification metrics including F1 Score, Precision and Recall.

## Model Artifacts

The trained model and preprocessing objects are serialized using Pickle.

```text
final_model/
│
├── model.pkl
└── preprocessor.pkl
```

These artifacts are used by the prediction application to transform input data and generate predictions.

## Future Improvements

- Improve dataset validation with feature-level schema checks.
- Enhance model evaluation and selection using classification-specific scoring metrics.
- Add automated model retraining and deployment workflows.
- Implement improved prediction response handling and API security.
- Add comprehensive model performance visualizations.
- Introduce automated testing for pipeline components and API endpoints.

## Author

**George Prince**

B.Tech – Computer Science and Engineering

GitHub: [@georgeprince3787](https://github.com/georgeprince3787)

LinkedIn: [George Prince](https://www.linkedin.com/in/georgeprince3787/)

---

⭐ If you find this project useful, consider giving it a star!
