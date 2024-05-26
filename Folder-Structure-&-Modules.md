# Configuration
- `config.yaml` - Configurations for the Customer Churn predictor pipelines

# Data
## Raw
- `telco_customer_churn_data.csv` - Customer Churn dataset

# Notebooks
- `telco_customer_churn_eda.ipynb` - Explore the dataset of Telco Customer Churn in order to uncover patterns in the data and correlation between features/label

# src
## general_utils
### general_utils.py
- `read_configuration` - Read and return the specified configuration file from the 'configuration' folder

## logging_module
### logging_module.py
- `get_logger` - Retrieve a Logger object for logging purposes
- `log_configuration.yaml` - Configurations for the function `src/logging_module/logging_module.get_logger`

# tests
## test_general_utils.py
- `test_read_configuration` - Test the function `src.general_utils.general_utils.read_configuration` by reading test configuration entries
- `test_read_configuration_exception` - Test the exceptions to the function `src.general_utils.general_utils.read_configuration`

## test_logging_module.py
- `test_get_logger` - Test the function `src.logging_module.logging_module.get_logger`
- `test_read_configuration_exception` - Test the exceptions to the function `src.general_utils.general_utils.read_configuration`