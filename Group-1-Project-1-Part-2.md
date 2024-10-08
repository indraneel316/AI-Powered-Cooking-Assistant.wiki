Project wiki doc

<br class="Apple-interchange-newline">
Project 1 Criteria :
Part 1 Static - HTML Page content, Design with CSS, JavaScript + Bootstrap
Below are screenshots of desktop view of our hosted website
<br class="Apple-interchange-newline">

<img width="1276" alt="SignIn Page" src="https://github.com/user-attachments/assets/f09bd1df-4c40-47ba-80c3-a7a8880bc969">
<img width="1280" alt="Product Page" src="https://github.com/user-attachments/assets/d2c1de93-dac9-4b8f-94df-3ffbf7e79c61">
<img width="1280" alt="Home Page " src="https://github.com/user-attachments/assets/9cdc13e2-b0db-4dbe-bfbe-c701bf02b2fe">
<img width="1280" alt="Contact Page" src="https://github.com/user-attachments/assets/eba0b24e-71cd-47ad-9e0c-2af6464956f3">
<img width="1275" alt="About Page" src="https://github.com/user-attachments/assets/e21641f8-49ed-4794-b647-5c5bf3af9a06">

<br class="Apple-interchange-newline">


Mobile view screenshots :
<br class="Apple-interchange-newline">
<img width="468" alt="HTML Page Mobile View - Part 2" src="https://github.com/user-attachments/assets/4c92fad1-e9d4-4c91-93ac-a6e0effb7ef3">


<br class="Apple-interchange-newline">

Part 2- 
<br class="Apple-interchange-newline">
Docker Commands :
<br class="Apple-interchange-newline">
FrontEnd :
<br class="Apple-interchange-newline">
Step 1: Build docker Image:  docker build -t indraneel123456/food-recognition-frontend:latest .
<br class="Apple-interchange-newline">
Step 2: Tag Docker Image : docker tag indraneel123456/food-recognition-frontend:latest indraneel123456/food-recognition-frontend:v1.0
<br class="Apple-interchange-newline">
Step 3: Create a remote dockerhub repo called indraneel123456/food-recognition-frontend
<br class="Apple-interchange-newline">
Step 4 : Push The docker image to remote repo : docker push indraneel123456/food-recognition-frontend:latest
<br class="Apple-interchange-newline">
Step 5 : In EC2 Terminal, Pull The Docker Image : docker pull indraneel123456/food-recognition-frontend:latest
<br class="Apple-interchange-newline">
Step 6: Run The Docker Container : docker run -d -p 3000:3000 --name food-recognition-frontend indraneel123456/food-recognition-frontend:latest
<br class="Apple-interchange-newline">


Backend :
<br class="Apple-interchange-newline">
Step 1: Build docker Image: docker build -t indraneel123456/food-recognition-app:latest .
<br class="Apple-interchange-newline">
Step 2: Tag Docker Image : docker tag indraneel123456/food-recognition-app:latest indraneel123456/food-recognition-app:v1.0
<br class="Apple-interchange-newline">
Step 3: Create a remote dockerhub repo called indraneel123456/food-recognition-app
<br class="Apple-interchange-newline">
Step 4 : Push The docker image to remote repo : docker push indraneel123456/food-recognition-app:latest
<br class="Apple-interchange-newline">
Step 5 : In EC2 Terminal Pull The Docker Image : docker pull indraneel123456/food-recognition-app:latest
<br class="Apple-interchange-newline">
Step 6: Run The Docker Container : docker run -d -p 5000:5000 --name food-recognition-backend indraneel123456/food-recognition-app:latest
<br class="Apple-interchange-newline">

EC2 Commands For Setting Up Docker :
<br class="Apple-interchange-newline">
Step 1: Login To your Instance in your terminal: ssh -i "project1_part_2.pem" [ec2-user@ec2-3-131-213-236.us-east-2.compute.amazonaws.com](mailto:ec2-user@ec2-3-131-213-236.us-east-2.compute.amazonaws.com)
<br class="Apple-interchange-newline">

Step 2: EC2 System Updates: sudo yum update -y
<br class="Apple-interchange-newline">
Step 3 : Install Docker On EC2: sudo amazon-linux-extras install docker
<br class="Apple-interchange-newline">
Step 4: Start the Docker Service : sudo service docker start
<br class="Apple-interchange-newline">
Step 5: Add ec2 to user to docker group : sudo usermod -aG docker ec2-user
<br class="Apple-interchange-newline">
Step 6: exit
<br class="Apple-interchange-newline">
Step 7: Log Back In (Step:1)
<br class="Apple-interchange-newline">
Step 8: Login  to your Docker Account : docker login
<br class="Apple-interchange-newline">
Step 9: Pull Both frontend and backend images ( Step 5 in Docker Commands)
<br class="Apple-interchange-newline">
Step 10: Run both frontend and backend images (Step 6 in Docker Commands)
<br class="Apple-interchange-newline">

<img width="1279" alt="Docker_File" src="https://github.com/user-attachments/assets/0b2a924d-7693-4084-959b-e707d70a6c3a">


<img width="1277" alt="Docker Hub Repositories - Part 2" src="https://github.com/user-attachments/assets/f388d36f-f367-4d2d-b601-45d36bc95845">

<img width="1279" alt="Docker Hub Tag Information Backend - Part 2" src="https://github.com/user-attachments/assets/015c0eff-5029-4e40-9f5b-8c4927b647f2">

<img width="1264" alt="Docker Hub Tag Information Frontend - Part 2" src="https://github.com/user-attachments/assets/b2bb7576-eb63-41d4-9295-3a57a018e9ef">

<img width="1280" alt="EC2 Properties Page - Part 2" src="https://github.com/user-attachments/assets/43ae0242-4333-4bc1-bb20-06511cfe26e6">

<img width="1037" alt="EC2 Security Page - Part 2" src="https://github.com/user-attachments/assets/357eff56-5179-4f6c-b9d4-de59e42440e6">

<img width="1070" alt="EC2 Terminal Backend Window - Part 2" src="https://github.com/user-attachments/assets/574e587b-1e80-412d-a758-c5c0dc6f113e">

<img width="1274" alt="EC2 Terminal FrontEnd Window - Part 2" src="https://github.com/user-attachments/assets/65c15973-d7e2-43f7-b7ab-84cf37637189">

<img width="1280" alt="HTML Page Desktop View - Part 2 " src="https://github.com/user-attachments/assets/2b9e9a80-6769-48ad-9844-260ee5e29d35">


