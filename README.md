# AWS Kubernetes Infrastructure Setup
**Project by: Suresh Ganta**

This project demonstrates how to set up a production-ready Kubernetes cluster on AWS EC2 using KOPS.

## 1. Prerequisites
*   AWS Account with IAM User permissions
*   Ubuntu 24.04 Instance
*   Tools: Python3, AWS CLI, kubectl, and KOPS

## 2. Infrastructure Setup
(మీరు పైన పంపిన కమాండ్స్ అన్నీ ఇక్కడ అలాగే ఉంచండి...)

## 3. Cluster Installation Commands
Change the bucket name to your unique name:
`aws s3api create-bucket --bucket kops-suresh-storage --region us-east-1`

Update the cluster state:
`kops update cluster sureshk8s.cluster.local --yes --state=s3://kops-suresh-storage`
