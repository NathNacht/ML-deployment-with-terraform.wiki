Welcome to the ML-deployment-with-terraform wiki!

# Sources
- https://campus.datacamp.com/courses/introduction-to-mlflow
- https://medium.com/@erkansirin/ml-model-deployment-with-fastapi-docker-and-terraform-f7e63e0a4960
- https://github.com/veribilimiokulu/blog-erkan/tree/master/erkan/fastapi-docker-terraform

# Steps to follow

1. **Containerize Your ML Model with MLflow**: Dockerizing your ML model with MLflow allows you to easily package your model along with its dependencies. You can create a Dockerfile to build a container image containing your ML model code, MLflow server, and any other necessary dependencies. MLflow provides utilities to package your model and load it within your Docker container.

2. **Deploy MLflow Server**: Deploy MLflow server within your infrastructure using Terraform. You can provision a virtual machine or containerized environment (like Kubernetes) where MLflow server will run. Terraform allows you to define the infrastructure as code, making it reproducible and manageable.

3. **Store Models in Artifact Store**: Configure MLflow to store your trained models in an artifact store. MLflow supports various backend stores such as Amazon S3, Azure Blob Storage, Google Cloud Storage, or a shared filesystem. You can use Terraform to provision the necessary resources for your chosen artifact store.

4. **Continuous Integration/Continuous Deployment (CI/CD)**: Implement CI/CD pipelines to automate the deployment of your ML models. You can use tools like Jenkins, GitLab CI/CD, or GitHub Actions to trigger builds, run tests, and deploy your ML models whenever there's a new version. Terraform can be used to provision CI/CD infrastructure if needed.

5. **Expose MLflow Server with FastAPI and Terraform**: Similar to how you set up FastAPI, you can configure a reverse proxy (like Nginx) in front of MLflow server for authentication, SSL termination, and load balancing. Then use Terraform to define the networking infrastructure required to expose MLflow server to the outside world.

6. **Monitoring and Logging**: Implement monitoring and logging for your ML models and infrastructure. You can use tools like Prometheus, Grafana, ELK stack (Elasticsearch, Logstash, Kibana), or CloudWatch for monitoring and logging. Terraform can provision resources for these monitoring and logging tools.

7. **Version Control and Collaboration**: Keep your Terraform configurations, ML model code, and Dockerfiles in version control (e.g., Git) for collaboration and reproducibility. Use Git branching strategies to manage different environments (e.g., development, staging, production).



