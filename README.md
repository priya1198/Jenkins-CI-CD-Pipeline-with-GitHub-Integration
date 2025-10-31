# Jenkins-CI-CD-Pipeline-with-GitHub-Integration
Jenkins CI/CD Pipeline with GitHub Integration
Overview

This project demonstrates how to set up a Continuous Integration and Continuous Deployment (CI/CD) pipeline using Jenkins, integrated with GitHub through webhooks.
The pipeline automates the following stages:

Clone – Pulls the latest code from GitHub

Test – Runs automated tests

Build – Builds the project artifacts

Prerequisites

Before starting, ensure you have:

A Linux-based server (Ubuntu or CentOS)

Root/sudo access

GitHub repository with your application code

Java (JDK 11 or higher)

Jenkins installed and running


Step 1: Server Setup and Java Installation


Deploy – Deploys the application

This setup ensures that every code change pushed to GitHub automatically triggers a complete build and deployment process
<img width="1253" height="340" alt="Image" src="https://github.com/user-attachments/assets/551dabf2-8637-4de7-b69a-fbe56a6b8662" />
<img width="1164" height="763" alt="Image" src="https://github.com/user-attachments/assets/e8bf6908-ebcc-4139-9396-815f884825f1" />

Update packages

sudo apt update && sudo apt upgrade -y

<img width="764" height="72" alt="Image" src="https://github.com/user-attachments/assets/52cc520d-99e4-40a2-996d-175fda2c6f7f" />

Install Java (JDK 11 or JDK 17)

sudo apt install openjdk-11-jdk -y


Verify Java installation

java -version


<img width="876" height="73" alt="Image" src="https://github.com/user-attachments/assets/79de9b6d-c27a-4a05-b361-ed83dca6aa64" />


Step 2: Install and Configure Jenkins

Add Jenkins repository and key

<img width="1754" height="537" alt="Image" src="https://github.com/user-attachments/assets/3109c596-6eb8-4f39-8d6d-5d43bc809c79" />

wget -q -O - https://pkg.jenkins.io/debian-stable/jenkins.io.key | sudo apt-key add -
sudo sh -c 'echo deb http://pkg.jenkins.io/debian-stable binary/ > /etc/apt/sources.list.d/jenkins.list'


<img width="1004" height="224" alt="Image" src="https://github.com/user-attachments/assets/7ab76bbc-ffc8-4755-88bc-3cc22242bb21" />


Install Jenkins

sudo apt update
sudo apt install jenkins -y


Start and enable Jenkins

sudo systemctl start jenkins
sudo systemctl enable jenkins


Access Jenkins

Open your browser:

http://<your-server-ip>:8080

<img width="1468" height="953" alt="Image" src="https://github.com/user-attachments/assets/536092e1-1199-4c66-973f-0442413b406e" />

Retrieve the initial admin password:

sudo cat /var/lib/jenkins/secrets/initialAdminPassword


<img width="1001" height="71" alt="Image" src="https://github.com/user-attachments/assets/35632b3d-cebb-434b-84c3-0ec227efb376" />
<img width="999" height="58" alt="Image" src="https://github.com/user-attachments/assets/1df6161b-4bf2-4bf4-a6b8-53bf0f23d9ef" />


Complete setup by installing suggested plugins and creating an admin user.


<img width="740" height="506" alt="Image" src="https://github.com/user-attachments/assets/e3725785-dfbf-4164-826b-52b190c1bd65" />
<img width="1317" height="917" alt="Image" src="https://github.com/user-attachments/assets/5adb673c-a35b-4d71-b334-515e4951f905" />
<img width="1312" height="939" alt="Image" src="https://github.com/user-attachments/assets/b6ecdd7a-9cf5-4e10-a6f3-39f298742a14" />


Step 3: Create Jenkins Jobs
Job 1: Clone

<img width="1623" height="915" alt="Image" src="https://github.com/user-attachments/assets/6a54f26e-c33b-4303-9226-25bd8989b623" />

Type: Freestyle Project

<img width="1437" height="971" alt="Image" src="https://github.com/user-attachments/assets/b7c0ef9c-0dd9-4537-a0e7-1e4402f6035e" />

Configure Source Code Management:

Select Git → Paste your repository URL

<img width="1716" height="600" alt="Image" src="https://github.com/user-attachments/assets/d342fa5c-f97a-49cb-8f2a-19185925b458" />

Add Git credentials if needed

Under Build Triggers, check:

“GitHub hook trigger for GITScm polling”

<img width="708" height="840" alt="Image" src="https://github.com/user-attachments/assets/2ebb7f6d-0bef-47b2-9b0e-2144a8841d72" />


Job 2: Test

Create another Freestyle Project named Test

<img width="1493" height="966" alt="Image" src="https://github.com/user-attachments/assets/fcdeef13-8fdd-4b55-a032-5a1d46b6f4f9" />

Under Build Triggers, set:

“Build after other projects are built”

Enter Clone as the Upstream Project


<img width="1558" height="761" alt="Image" src="https://github.com/user-attachments/assets/f224f0be-d061-4008-82cd-d747e5266962" />
<img width="1270" height="385" alt="Image" src="https://github.com/user-attachments/assets/6278c5a1-9034-4706-a0fc-5538358ff098" />
<img width="1822" height="958" alt="Image" src="https://github.com/user-attachments/assets/d71be7cb-17be-4551-9700-8b548ccb9d2e" />


<img width="660" height="788" alt="Image" src="https://github.com/user-attachments/assets/e5d63d47-8b89-44db-8245-2a08735e798e" />

Job 3: Build

Create a job named Build

Set Upstream Project as Test


<img width="1469" height="967" alt="Image" src="https://github.com/user-attachments/assets/379722b9-40a3-4eca-ae56-5c5d86b464a0" />

<img width="720" height="822" alt="Image" src="https://github.com/user-attachments/assets/299082c1-d73e-4bd1-addf-0e630a9a44dc" />
<img width="1653" height="645" alt="Image" src="https://github.com/user-attachments/assets/94417479-5eb3-4c41-81ef-3644a3e78f74" />
<img width="1686" height="539" alt="Image" src="https://github.com/user-attachments/assets/0f3f077b-b5fb-423c-a482-429b85ccdfbb" />
<img width="1774" height="558" alt="Image" src="https://github.com/user-attachments/assets/9bde6adf-8b31-4ff2-8f54-1dd3fbcede10" />


Job 4: Deploy

Create a job named Deploy

Set Upstream Project as Build


<img width="1506" height="965" alt="Image" src="https://github.com/user-attachments/assets/04cd9565-88e9-4d30-aaa3-da5b4134755c" />

<img width="745" height="769" alt="Image" src="https://github.com/user-attachments/assets/6b11a505-58e5-471a-87be-90e400567b72" />
<img width="1675" height="613" alt="Image" src="https://github.com/user-attachments/assets/5d2870cd-e688-4d65-a0bd-d0cc94774428" />
<img width="1740" height="577" alt="Image" src="https://github.com/user-attachments/assets/9de7d80c-5066-492e-af93-2dcecd691d49" />
<img width="1727" height="541" alt="Image" src="https://github.com/user-attachments/assets/78972646-2f21-46a6-a4ac-6910e1a233e0" />



the for jobs

<img width="1919" height="754" alt="Image" src="https://github.com/user-attachments/assets/a38092aa-152e-4b14-8068-ce9c2ee23732" />

Step 6: Create a Jenkins Pipeline (Declarative)

You can also automate all stages using a Jenkinsfile.

Install the following plugins:

Pipeline Plugin


Example Jenkinsfile

<img width="1919" height="711" alt="Image" src="https://github.com/user-attachments/assets/07466a0f-9fb4-4027-9cf1-9cfa961917ae" />

<img width="1787" height="972" alt="Image" src="https://github.com/user-attachments/assets/69ca6027-4e5a-4aae-bc61-ef8443d2a0e7" />

Step 7: Integrate Jenkins with GitHub

In your GitHub repository, go to:

Settings → Webhooks → Add Webhook


Enter the Jenkins webhook URL:

http://<your-server-ip>:8080/github-webhook/

Choose:

Content type: application/json

Trigger: “Just the push event”

Active: ✅ checked

Save the webhook.

Now, any push to the GitHub repo will automatically trigger Jenkins builds.


<img width="1655" height="900" alt="Image" src="https://github.com/user-attachments/assets/a7d3f3bc-cc7f-464a-93eb-f0942b314d6a" />

finally you can see the build pipeline

<img width="1878" height="958" alt="Image" src="https://github.com/user-attachments/assets/a21bcfc9-f18a-4bc7-ac4b-92684aa755fe" />


Outcome

By the end of this project:

Jenkins is fully installed and configured.

GitHub integration with webhooks is working.

Four dependent jobs (Clone, Test, Build, Deploy) are linked using upstream/downstream.

Automated pipeline executes on every GitHub push.

Application deployment happens without manual intervention.





