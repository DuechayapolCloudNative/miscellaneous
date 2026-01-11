# Welcome to miscellaneous repository
This repository contains all other configurations and commands that are used in the project. These include:
* Jenkins jobs (`jenkins_jobs`) - contains `.txt` files of each job. Each job is a freestyle project and are separated into blocks indicated.
* ArgoCD manifests files (`argocd_manifests`) - contains manifests files for each application that was created in the ArgoCD platform.
A copy of the report is also included in the repository.

## Pre-requisites
Additional setups are required:
* Jenkins instance - this also includes setting up of credentials to connect to GitHub and AWS itself, as well as additional setups including JDK 21 setup, linking to the GitHub instance installed and managing self-nodes.
* ArgoCD instance - this is deployed in a cluster group in AWS Elastic Kubernetes Service. Number of nodes that are deployed are 8, with all of them being an instance type of `t3.micro`.

## Setting up
### Jenkins
For the Jenkins instance, each block represents each step in the freestyle project. (New Item -> Freestyle Project) with the step type indicated and the commands below the block itself.

As an example, this is an example of a step in Jenkins of "Execute shell" for building the application:
![Jenkins build step example](images/jenkins_step.png)

The `catalog-service tagged build` job also requires parameterisation, where the "This project is parameterised" option is selected:
![Jenkins parameterisation](images/jenkins_parameters.png)

Across all the jobs, these options are also selected:
* JDK - jdk21 (this should be setup via Tools section of Jenkins settings)
* Source Code Management - Git
  * Repository URL - https://github.com/DuechayapolCloudNative/catalog-service (credentials required)
  * Branch specifier - `*/main`
* Triggers
  * GitHub hook trigger for GITScm polling
* Environment
  * Delete workspace before build starts
  * Use secret text(s) or file(s) - with AWS Access Key (AWS_ACCESS_KEY_ID) and GitHub Public Access Token (GITHUB_PAT)

### ArgoCD
For the ArgoCD instance, these manifests can be used in the manifest section of the application creation, in the GUI console of the platform. Additional setups maybe required, such as naming of the application itself.