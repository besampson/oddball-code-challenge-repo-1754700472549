# oddball-code-challenge-repo-1754700472549

# DevOps Pipeline Challenge
## Problem Description
Your task is to create a CI/CD pipeline using Github Actions that can be used to build, test and deploy a simple application on AWS ECS. 

## Requirements
1. Create a simple web application (node.js or python). The functionality of the application is not important, it could simply return a "Hello, World!" message.
2. Write a Dockerfile to containerize this application.
3. Create a CI/CD pipeline using Github Actions which performs the following steps:
   - Build the Docker image
   - Push the Docker image to AWS ECR
   - Deploy the Docker image to AWS ECS
4. Make sure the pipeline only triggers on push events to the master branch.

## Technical Specifications
- The application should be written in either Node.js or Python.
- The pipeline should be defined using Github Actions.
- The application should be deployed on AWS ECS.

## Evaluation Criteria
- Correctness of the CI/CD pipeline configuration.
- Successful build and deployment of the application.
- Proper use of Docker and AWS services (ECR and ECS).
- Coding style and organization.

## Submission Instructions
Please submit your solution in a private Github repository. Include all of the code for the application, the Dockerfile, and the Github Actions workflow file. In the README, include instructions on how to run the application locally and how to deploy it on AWS ECS. 

Once you have completed the challenge, please send the link to the private Github repository to your contact at Oddball. 

Good luck!