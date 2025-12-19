# End-to-End-Pipeline-Development-andDeployment-MLOps-based
# Problem Setup:
An insurance company aims to enhance its cash flow forecasting by more accurately predicting patient charges, utilising demographic and basic patient health-risk metrics at the time of hospitalisation.
<img width="1600" height="900" alt="image" src="https://github.com/user-attachments/assets/d2989081-cdb2-4222-9d83-1b3ac72f96a1" />

# Objectives:
Build and deploy a web application where the demographic and health information of a patient is entered into a web-based form, which then outputs a predicted charge amount.

1- Train and develop a machine learning pipeline for deployment

2- Build a web app using the Flask framework. It will use the trained ML pipeline to generate predictions on new data points in real-time

3- Create a Docker image and container.

4- Publish the container onto the Azure Container Registry (ACR)

5- Deploy the web app in the container by publishing it onto ACR.
# Front-end Web Application
<img width="1400" height="702" alt="image" src="https://github.com/user-attachments/assets/d22b59bb-57d9-4c9b-ab3b-5832f208f9e1" />
# Cloud Deployment
After setting up the Dockerfile correctly, we will write commands to create a Docker image from this file. However, first, we need a service to host that image.

# Azure Container Registry
steps:

1- Log in to https://portal.azure.com

2- Click on Create a Resource

3- Search for Container Registry and click on Create

4- Select Subscription, Resource group and Registry name (in our case: pycaret.azurecr.io is our registry name)
<img width="1280" height="674" alt="image" src="https://github.com/user-attachments/assets/31b95464-1890-4cf8-8e29-ac6b7d8565aa" />
<img width="1280" height="674" alt="image" src="https://github.com/user-attachments/assets/08a13245-8e98-42a5-9833-a3bc6feb3bba" />
pycaret.azurecr.io is the name of the registry that you get when you create a resource on the Azure portal

pycaret-insurance is the name of the image, and the latest is the tag; this can be anything you want
# Deployment on Azure
Authenticate Azure Credentials
The final step before uploading the container to ACR is to authenticate Azure credentials on your local machine. 
<img width="1400" height="637" alt="image" src="https://github.com/user-attachments/assets/823e4fb0-b52b-474f-bcbd-c9e8acffca15" />





