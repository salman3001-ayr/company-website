
# Company Landing Page

A modern, responsive company website developed using HTML5 and CSS3.

The application is containerized using Docker and deployed
automatically using Jenkins Declarative Pipeline.

## 1. Project Overview

Company Landing Page is a static business website designed
to present company information, professional services and
contact details.

### Technologies Used

- HTML5
- CSS3
- Docker
- Nginx
- Jenkins
- Docker Hub
- GitHub

No frontend frameworks, backend services, databases or
external APIs are required.

## 2. Project Structure

company-website/
|
|-- index.html
|-- style.css
|-- Dockerfile
|-- Jenkinsfile
|-- README.md

### File Descriptions

| File | Description |
|------|-------------|
| index.html | Main website structure and content |
| style.css | Website styling and responsive design |
| Dockerfile | Docker image configuration |
| Jenkinsfile | CI/CD pipeline configuration |
| README.md | Project documentation |

## 3. Website Features

The application includes:

1. Professional navigation bar
2. Hero section with call-to-action buttons
3. About Us section
4. Three professional service cards
5. Why Choose Us section
6. Contact section
7. Professional footer

### Responsive Design

The website supports:

- Desktop devices
- Tablets
- Mobile phones

CSS media queries are used to adapt the layout
to different screen sizes.

## 4. Run the Website Locally

Clone the repository:

    git clone GITHUB_REPOSITORY_URL

Navigate to the project:

    cd company-website

Open index.html in your browser.

Alternatively, start a local HTTP server:

    python3 -m http.server 8000

Open:

    http://localhost:8000

## 5. Docker Configuration

The Dockerfile uses the official Nginx Alpine image.

It copies the HTML and CSS files into:

    /usr/share/nginx/html/

The application runs on container port 80.

### Build Docker Image

    docker build -t company-website:latest .

### Run Docker Container

    docker run -d \
      --name company-website \
      -p 9090:80 \
      company-website:latest

### Verify Docker Container

    docker ps

### Access Application

    http://localhost:9090

### Stop Container

    docker stop company-website

### Remove Container

    docker rm company-website

## 6. Docker Hub Configuration

Create a repository on Docker Hub.

Example:

    username/company-website

Login to Docker Hub:

    docker login

Build the image:

    docker build -t username/company-website:latest .

Push the image:

    docker push username/company-website:latest

Pull the image:

    docker pull username/company-website:latest

Replace username with your Docker Hub username.

## 7. Jenkins CI/CD Pipeline

The project uses Jenkins Declarative Pipeline to automate
the application build and deployment process.

### Pipeline Architecture

The pipeline uses two separate Jenkins agents.

#### Build Server

Label:

    build-server

Responsibilities:

1. Fetch source code from GitHub.
2. Build the Docker image.
3. Authenticate with Docker Hub.
4. Push the image to Docker Hub.

#### Deployment Server

Label:

    deploy-server

Responsibilities:

1. Pull the latest image from Docker Hub.
2. Stop the previous application container.
3. Remove the previous container.
4. Start the new application container.
5. Verify the deployment.

The Jenkins controller only orchestrates the pipeline.
It does not build or deploy Docker images.

## 8. Jenkins Prerequisites

Install or configure:

- Jenkins
- Git
- Docker Engine
- Docker CLI
- Docker Hub account
- Two Jenkins agents

Required Jenkins labels:

    build-server
    deploy-server

Both agents need Docker daemon access.

The deployment server must allow incoming
connections to TCP port 9090.

The deployment agent also requires curl.

## 9. Jenkins Credentials

Navigate to:

    Manage Jenkins
    -> Credentials
    -> System
    -> Global credentials
    -> Add Credentials

Create:

Kind:

    Username with password

Username:

    Your Docker Hub username

Password:

    Your Docker Hub access token

Credential ID:

    dockerhub-credentials

The Jenkinsfile uses this credential ID
to authenticate with Docker Hub.

Never store passwords, tokens or private keys
directly in the Jenkinsfile.

## 10. Replace Jenkinsfile Placeholders

Update the environment variables in Jenkinsfile.

### DOCKERHUB_USERNAME

Replace:

    DOCKERHUB_USERNAME

With your actual Docker Hub username.

Example:

    mydockeraccount

### DOCKERHUB_REPOSITORY

Replace:

    DOCKERHUB_REPOSITORY

With your Docker Hub repository name.

Example:

    company-website

### DOCKERHUB_CREDENTIAL_ID

Replace:

    DOCKERHUB_CREDENTIAL_ID

With the Jenkins credential ID configured earlier.

Example:

    dockerhub-credentials

### GITHUB_REPOSITORY_URL

Replace:

    GITHUB_REPOSITORY_URL

With your GitHub repository URL.

Example:

    https://github.com/myorganization/company-website.git

The example pipeline uses the main branch.

Ensure the branch exists in your repository.

## 11. Jenkins Pipeline Execution

Create a new Jenkins Pipeline job.

Configure the job:

1. Open Jenkins Dashboard.
2. Select New Item.
3. Enter Company-Landing-Page.
4. Select Pipeline.
5. Click OK.
6. Select Pipeline script from SCM if desired.
7. Select Git as the SCM.
8. Enter your GitHub repository URL.
9. Select the main branch.
10. Set Script Path to Jenkinsfile.
11. Save the configuration.
12. Click Build Now.

The pipeline executes:

    Checkout Source Code
            |
            v
    Build Docker Image
            |
            v
    Push Image to Docker Hub
            |
            v
    Pull Docker Image
            |
            v
    Stop Previous Container
            |
            v
    Deploy Application
            |
            v
    Verify Deployment

Note: The Jenkinsfile uses separate stage workspaces.
Use stash and unstash to transfer the checked-out
source code to the Docker build stage.

## 12. Deployment Configuration

The deployment server runs the application using:

    docker run -d \
      --name company-website \
      --restart unless-stopped \
      -p 9090:80 \
      username/company-website:latest

Port mapping:

    Host Port: 9090
    Container Port: 80

Access the deployed website:

    http://DEPLOYMENT_SERVER_IP:9090

## 13. Verify Deployment

On the deployment server, execute:

    docker ps

Check application response:

    curl -I http://localhost:9090

Check container logs:

    docker logs company-website

The Jenkins pipeline also performs an HTTP
availability check before marking deployment successful.

## 14. Security Considerations

- Never hardcode Docker Hub passwords.
- Store credentials in Jenkins Credentials.
- Use Docker Hub access tokens.
- Restrict Docker daemon access to trusted users.
- Do not expose Docker daemon access publicly.
- Restrict access to the deployment server.
- Use HTTPS through an appropriate reverse proxy
  when exposing the website publicly.

## 15. Expected Result

After successful Jenkins pipeline execution:

- Docker image is available in Docker Hub.
- The previous application container is replaced.
- The latest application runs on the deployment server.
- Host port 9090 serves the website.
- Jenkins reports a successful deployment.

## Author

Company Landing Page Project

Technologies:
HTML5 | CSS3 | Docker | Nginx | Jenkins | GitHub
