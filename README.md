Below is a clean, standard, reusable .md (Markdown) template for a DevOps Interview Questions & Answers repository — exactly like the format shown in your screenshot and commonly used on GitHub.

You can directly copy-paste this into a README.md file.

⸻


# DevOps Interview Questions & Answers

⭐ Click **Star** if you like this project.  
🤝 Pull Requests are highly appreciated.

---

## 📌 Note

This repository contains **DevOps interview questions and answers**.  
Please explore the sections below for specific topics such as **Linux, Git, Docker, Kubernetes, CI/CD, Cloud, Terraform**, etc.

---

## 📚 Table of Contents

<details>
<summary>👉 Click to expand / collapse</summary>

| No. | Topic |
|----:|-------|
| 1 | [Core DevOps Concepts](#core-devops-concepts) |
| 2 | [Linux](#linux) |
| 3 | [Git & GitHub](#git--github) |
| 4 | [CI/CD](#cicd) |
| 5 | [Docker](#docker) |
| 6 | [Kubernetes](#kubernetes) |
| 7 | [Terraform / IaC](#terraform--infrastructure-as-code) |
| 8 | [Cloud (AWS)](#cloud-aws) |
| 9 | [Monitoring & Logging](#monitoring--logging) |
| 10 | [Scenario-Based Questions](#scenario-based-questions) |

</details>

---

## Core DevOps Concepts

### 1. What is DevOps?
**Answer:**  
DevOps is a combination of **Development** and **Operations** practices that aim to automate and integrate the processes between software development and IT teams to deliver applications faster and more reliably.

---

### 2. What are the benefits of DevOps?
**Answer:**
- Faster delivery
- Improved collaboration
- Reduced failure rate
- Faster recovery time
- Better scalability and reliability

---

### 3. What is Continuous Integration (CI)?
**Answer:**  
Continuous Integration is the practice of **automatically building and testing code** every time a developer pushes changes to a shared repository.

---

### 4. What is Continuous Delivery (CD)?
**Answer:**  
Continuous Delivery ensures that the application is always in a **deployable state**, but deployment to production requires manual approval.

---

### 5. What is Continuous Deployment?
**Answer:**  
Continuous Deployment automatically deploys every successful build to production **without manual intervention**.

---

## Linux

### 1. What is the difference between `soft link` and `hard link`?
**Answer:**
- Hard link points to inode
- Soft link points to file path
- Soft link breaks if original file is deleted

---

## Git & GitHub

### 1. What is Git?
**Answer:**  
Git is a **distributed version control system** used to track changes in source code during software development.

---

### 2. What is the difference between `git fetch` and `git pull`?
**Answer:**
- `git fetch` downloads changes but does not merge
- `git pull` downloads and merges changes

---

## CI/CD

### 1. What is a CI/CD pipeline?
**Answer:**  
A CI/CD pipeline is an automated process that includes **build, test, scan, and deploy** stages to deliver software continuously.

---

## Docker

### 1. What is Docker?
**Answer:**  
Docker is a containerization platform that packages applications and their dependencies into containers.

---

### 2. What is the difference between Docker image and container?
**Answer:**
- Image → blueprint
- Container → running instance of image

---

## Kubernetes

### 1. What is Kubernetes?
**Answer:**  
Kubernetes is a container orchestration tool used to manage, scale, and deploy containerized applications.

---

### 2. What is a Pod?
**Answer:**  
A Pod is the **smallest deployable unit** in Kubernetes that can contain one or more containers.

---

## Terraform / Infrastructure as Code

### 1. What is Terraform?
**Answer:**  
Terraform is an Infrastructure as Code (IaC) tool used to **provision and manage cloud resources** using declarative configuration files.

---

## Cloud (AWS)

### 1. What is EC2?
**Answer:**  
EC2 is a virtual server in AWS used to run applications.

---

## Monitoring & Logging

### 1. What is monitoring?
**Answer:**  
Monitoring tracks system health, performance, and availability using metrics and alerts.

---

## Scenario-Based Questions

### 1. Production server is down. What will you do?
**Answer:**
1. Check monitoring alerts
2. Identify root cause
3. Rollback or scale
4. Communicate with stakeholders
5. Perform post-incident analysis

---

## 🤝 Contributing

Contributions are welcome!  
Please open an issue or submit a pull request.

---

## 📄 License

This project is licensed under the **MIT License**.
