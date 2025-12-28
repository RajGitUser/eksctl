# 📦 eksctl

This repository contains automation, configuration files, scripts, and examples for provisioning and managing Amazon EKS (Elastic Kubernetes Service) clusters using eksctl, the official command-line tool for EKS.
With eksctl, you can create, update, and delete EKS clusters in AWS in a simple, repeatable, and infrastructure-as-code style. 
GitHub

# 📌 About

eksctl is a lightweight CLI tool written in Go that simplifies the process of creating and managing Kubernetes clusters on Amazon EKS. It automates many AWS resource creation steps (such as VPCs, node groups, and IAM roles) by leveraging CloudFormation and sensible defaults, allowing you to launch a working Kubernetes cluster with a single command. 
GitHub

This repository includes sample configurations, scripts, and possibly templates you can use to bootstrap EKS clusters, customize node groups, manage add-ons, and integrate with tools like kubectl and AWS CLI.

# 🚀 Key Features

EKS cluster creation with minimal commands

Node group provisioning and management

YAML-based configuration for clusters

AWS IAM authentication integration

Automation scripts for cluster lifecycle

# 🛠️ Prerequisites

Before using the resources in this repo, ensure you have:

✔ AWS CLI installed and configured with valid credentials
✔ eksctl installed locally (download from official releases) 
GitHub

✔ kubectl installed to interact with Kubernetes clusters
✔ A basic knowledge of AWS EKS and Kubernetes

# 📦 Quick Start
### 1. Install eksctl

Download the latest release and place it in your PATH:

curl --silent --location "https://github.com/weaveworks/eksctl/releases/latest/download/eksctl_$(uname -s)_amd64.tar.gz" \
| tar xz -C /tmp

sudo mv /tmp/eksctl /usr/local/bin


Verify installation:

eksctl version

### 2. Create an EKS Cluster

Using CLI:

eksctl create cluster \
    --name my-cluster \
    --region us-west-2 \
    --nodes 3


Or with a config file:

eksctl create cluster -f configs/cluster.yaml


This creates an EKS cluster and node group based on your configuration file.

### 3. Verify Cluster

Once the cluster is provisioned:

aws eks update-kubeconfig --name my-cluster --region us-west-2
kubectl get nodes

### 4. Delete Cluster

To clean up resources:

eksctl delete cluster --name my-cluster

# 🧠 Usage Examples

Sample configuration files are located in the configs/ directory. Customize them with your cluster name, region, node group settings, and IAM roles to fit your environment.

# 📌 Best Practices

✔ Use versioned config files for reproducible deployments
✔ Store cluster definitions in source control
✔ Combine with CI/CD automation (GitHub Actions, GitLab CI)
✔ Use AWS IAM and OIDC for secure access to resources

# 🤝 Contributing

Contributions are welcome! You can help by:

Adding additional cluster config templates

Providing examples for advanced use cases

Improving automation scripts

Documenting troubleshooting scenarios

Fork the repository

Create a feature branch

Submit a Pull Request
