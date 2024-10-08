# **Project 1: Food Recognition System**

## **Overview**
This project includes both frontend and backend components for a food recognition system. The frontend is developed using HTML, CSS, JavaScript, and Bootstrap, while the backend handles data processing. Docker is used to containerize both frontend and backend, and the project is hosted on an EC2 instance.

## **Table of Contents**
1. [Frontend](#frontend)
2. [Backend](#backend)
3. [Docker Commands](#docker-commands)
   - [Frontend Docker Commands](#frontend-docker-commands)
   - [Backend Docker Commands](#backend-docker-commands)
4. [EC2 Setup](#ec2-setup)
5. [Screenshots](#screenshots)
   - [Desktop Views](#desktop-views)
   - [Mobile Views](#mobile-views)
   - [Docker Screenshots](#docker-screenshots)
   - [EC2 Screenshots](#ec2-screenshots)
6. [Video Tutorial](#video-tutorial)
7. [Special Issue 1](#special-issue-1)
8. [Special Issue 2](#special-issue-2)

---

## **Frontend**

### **Part 1: Static Website**
The frontend is built using HTML, CSS, JavaScript, and Bootstrap. It includes the following key pages:
- SignIn Page
- Product Page
- Home Page
- Contact Page
- About Page

[View Screenshots](#screenshots)

---

## **Backend**

### **Part 2: Backend Application**
The backend service handles requests and data processing for the food recognition system. It includes REST APIs, managed and containerized using Docker.

[Go to Docker Commands](#docker-commands)

---

## **Docker Commands**

### **Frontend Docker Commands**
Follow these steps to set up and run the frontend:

1. Build Docker Image:
   docker build -t indraneel123456/food-recognition-frontend:latest .

2. Tag Docker Image:
   docker tag indraneel123456/food-recognition-frontend:latest indraneel123456/food-recognition-frontend:v1.0

3. Create a remote DockerHub repository:
   docker create repo indraneel123456/food-recognition-frontend

4. Push Docker Image to DockerHub:
   docker push indraneel123456/food-recognition-frontend:latest

5. Pull Docker Image on EC2:
   docker pull indraneel123456/food-recognition-frontend:latest

6. Run Docker Container:
   docker run -d -p 3000:3000 --name food-recognition-frontend indraneel123456/food-recognition-frontend:latest

### **Backend Docker Commands**
Follow these steps to set up and run the backend:

1. Build Docker Image:
   docker build -t indraneel123456/food-recognition-app:latest .

2. Tag Docker Image:
   docker tag indraneel123456/food-recognition-app:latest indraneel123456/food-recognition-app:v1.0

3. Create a remote DockerHub repository:
   docker create repo indraneel123456/food-recognition-app

4. Push Docker Image to DockerHub:
   docker push indraneel123456/food-recognition-app:latest

5. Pull Docker Image on EC2:
   docker pull indraneel123456/food-recognition-app:latest

6. Run Docker Container:
   docker run -d -p 5000:5000 --name food-recognition-backend indraneel123456/food-recognition-app:latest

---

## **EC2 Setup**

Follow these steps to set up and configure your EC2 instance for running Docker containers:

1. **Login to EC2 instance**:
   ssh -i "project1_part_2.pem" ec2-user@ec2-3-131-213-236.us-east-2.compute.amazonaws.com

2. **Update EC2 System**:
   sudo yum update -y

3. **Install Docker**:
   sudo amazon-linux-extras install docker

4. **Start Docker Service**:
   sudo service docker start

5. **Add EC2 user to Docker group**:
   sudo usermod -aG docker ec2-user

6. **Re-login to EC2 instance** and then pull both frontend and backend Docker images. After that, run them using the above Docker commands.

### **EC2 Screenshots**

- **EC2 Properties Page**  
  ![EC2 Properties](https://github.com/user-attachments/assets/43ae0242-4333-4bc1-bb20-06511cfe26e6)

- **EC2 Security Page**  
  ![EC2 Security](https://github.com/user-attachments/assets/357eff56-5179-4f6c-b9d4-de59e42440e6)

- **EC2 Terminal Backend**  
  ![EC2 Terminal Backend](https://github.com/user-attachments/assets/574e587b-1e80-412d-a758-c5c0dc6f113e)

- **EC2 Terminal Frontend**  
  ![EC2 Terminal Frontend](https://github.com/user-attachments/assets/65c15973-d7e2-43f7-b7ab-84cf37637189)

---

## **Screenshots**

### **Desktop Views**

- **SignIn Page**  
  ![SignIn Page](https://github.com/user-attachments/assets/f09bd1df-4c40-47ba-80c3-a7a8880bc969)

- **Product Page**  
  ![Product Page](https://github.com/user-attachments/assets/d2c1de93-dac9-4b8f-94df-3ffbf7e79c61)

- **Home Page**  
  ![Home Page](https://github.com/user-attachments/assets/9cdc13e2-b0db-4dbe-bfbe-c701bf02b2fe)

- **Contact Page**  
  ![Contact Page](https://github.com/user-attachments/assets/eba0b24e-71cd-47ad-9e0c-2af6464956f3)

- **About Page**  
  ![About Page](https://github.com/user-attachments/assets/e21641f8-49ed-4794-b647-5c5bf3af9a06)

### **Mobile Views**

- **Mobile View**  
  ![Mobile View](https://github.com/user-attachments/assets/4c92fad1-e9d4-4c91-93ac-a6e0effb7ef3)

### **Docker Screenshots**

- **Docker Hub Repositories**  
  ![Docker Hub Repositories](https://github.com/user-attachments/assets/f388d36f-f367-4d2d-b601-45d36bc95845)

- **Docker Hub Tag Information (Frontend)**  
  ![Frontend Docker Tag](https://github.com/user-attachments/assets/b2bb7576-eb63-41d4-9295-3a57a018e9ef)

- **Docker Hub Tag Information (Backend)**  
  ![Backend Docker Tag](https://github.com/user-attachments/assets/015c0eff-5029-4e40-9f5b-8c4927b647f2)

---

## **Video Tutorial**


[![Watch the video](https://img.youtube.com/vi/9zMAo-_ckSc/maxresdefault.jpg)](https://www.youtube.com/watch?v=9zMAo-_ckSc)

---

## **Special Issue 1**

[Special_Issue_1.pdf](https://github.com/user-attachments/files/17290008/Special_Issue_1.pdf)

---

## **Special Issue 2**

[Special_Issue_2.pdf](https://github.com/user-attachments/files/17290042/Special_Issue_2.pdf)

---



[Return to Top](#project-1-food-recognition-system)
