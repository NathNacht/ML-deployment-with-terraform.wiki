# When to use log_model/save_model

Both mlflow.sklearn.log_model() and mlflow.sklearn.save_model() are used for logging and saving trained scikit-learn models, but they differ in how they handle the model artifacts and metadata.

1. ## mlflow.sklearn.log_model(estimator, "random_forest_model"):

This function logs the trained scikit-learn model (estimator) to the MLflow run's artifact directory under the specified name (random_forest_model).
It automatically tracks the model's metadata (such as the scikit-learn version, Python version, and model parameters) and saves it along with the model.
It is commonly used within the context of an MLflow run to log the trained model as part of the run's artifacts.

2. ## mlflow.sklearn.save_model(estimator, "my_model"):

This function saves the trained scikit-learn model (estimator) as a serialized file on the local filesystem.
It does not log any metadata or track the model in MLflow's tracking server.
It is useful for saving the trained model independently of an MLflow run, such as for deployment or future use.


## In summary
mlflow.sklearn.log_model() is primarily used within the context of an MLflow run to log the trained model as an artifact and track its metadata, while mlflow.sklearn.save_model() is used to save the trained model independently of an MLflow run.