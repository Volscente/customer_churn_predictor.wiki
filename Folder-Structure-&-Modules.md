# Configuration
- `config.yaml` - Configurations for the Customer Churn predictor pipelines

# Data
## Raw
- `telco_customer_churn_data.csv` - Customer Churn dataset

# Notebooks
- `telco_customer_churn_eda.ipynb` - Explore the dataset of Telco Customer Churn in order to uncover patterns in the data and correlation between features/label
- `telco_customer_churn_model_training.ipynb` - Prepare the dataset Telco Customer Churn in order to research and training the best model for predicting customer churn

# src
## data_preparation
### data_preparation
- `CustomerChurnDataPreparation` - he class implements a Training Data Preparation pipeline, which involves standard data preparation techniques like imputation, normalisation and standardisation.

### data_preparation_utils
- `build_numerical_data_pipeline_steps` - Build numerical data transformations steps based on the configuration in 'numerical_data_transformations'
- `build_categorical_data_pipeline_steps` - Build categorical data transformations steps based on the configuration in 'categorical_data_transformations'

## general_utils
### general_utils.py
- `read_configuration` - Read and return the specified configuration file from the 'configuration' folder

## logging_module
### logging_module.py
- `get_logger` - Retrieve a Logger object for logging purposes
- `log_configuration.yaml` - Configurations for the function `src/logging_module/logging_module.get_logger`

## model_deployment
### churn_predictor_rest_api.py
- `load_resources` - Load required resources
- `predict` - Given a customer_id, predict whether the customer is churn or not.


## model_training
### model_training.py
- `ModelTrainer` - The class implements a Model Training pipeline, which involves standard model training pipeline bundle, estimator fit and evaluation.

### model_training_utils.py
- `compute_classification_metrics` - Compute classification metrics

# tests
## conftest.py
- `fixture_numerical_data_transformations` - Fixture for a Dictionary Numerical Data Transformations
- `fixture_categorical_data_transformations` - Fixture for a Dictionary Categorical Data Transformations
- `fixture_classification_metrics` - Fixture for classification metrics list

## test_data_preparation.py
- `test_build_numerical_data_pipeline_steps` - Test `src.data_preparation.data_preparation_utils.build_numerical_data_pipeline_steps` by checking the correct instance of data pipelines step objects
- `test_build_categorical_data_pipeline_steps` - Test `src.data_preparation.data_preparation_utils.build_categorical_data_pipeline_steps` by checking the correct instance of data pipelines step objects

## test_general_utils.py
- `test_read_configuration` - Test the function `src.general_utils.general_utils.read_configuration` by reading test configuration entries
- `test_read_configuration_exception` - Test the exceptions to the function `src.general_utils.general_utils.read_configuration`

## test_logging_module.py
- `test_get_logger` - Test the function `src.logging_module.logging_module.get_logger`
- `test_read_configuration_exception` - Test the exceptions to the function `src.general_utils.general_utils.read_configuration`

## test_model_training.py
- `test_compute_classification_metrics` - This function tests the function `src.model_training.model_training_utils.compute_classification_metrics` whether the classification metrics are calculated correctly.