# Spring Boot Login App with CI/CD to AWS EC2

[![Java CI/CD](https://img.shields.io/badge/CI%2FCD-GitHub%20Actions-2088FF?logo=github-actions&logoColor=white)](.github/workflows/java-ci-cd.yml)
[![AWS EC2](https://img.shields.io/badge/Deploy-AWS%20EC2-FF9900?logo=amazon-ec2&logoColor=white)](https://aws.amazon.com/ec2/)
[![Java](https://img.shields.io/badge/Java-17-ED8B00?logo=openjdk&logoColor=white)](https://adoptium.net/)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.3.5-6DB33F?logo=springboot&logoColor=white)](https://spring.io/projects/spring-boot)

## About

A Spring Boot login application with form-based authentication, a protected dashboard, and a GitHub Actions workflow that builds a Docker image, pushes it to Docker Hub, and deploys it to AWS EC2.

**Topics:** `devops` `github-actions` `docker` `aws-ec2` `spring-boot`

## Tech Stack & Deployment Flow

```text
[ Push to main ]
       |
       v
[ GitHub Actions: JDK 17 + Maven tests ]
       |
       v
[ Build with Docker's JDK 21 stage; push image to Docker Hub ]
       |
       v
[ SSH to AWS EC2: pull image and replace java-app container ]
       |
       v
[ Application on port 8080 ]
```

- **Backend:** Java 17, Spring Boot 3.3.5, Spring Security
- **Frontend:** Thymeleaf templates
- **Build and tests:** Maven, JUnit 5, Spring Boot Test, MockMvc
- **Container:** Docker, built from `dockerfile` with a JDK 21 builder stage and a Java 17 runtime
- **Image registry:** Docker Hub
- **Deployment:** GitHub Actions and `appleboy/ssh-action` to AWS EC2

The Maven project targets Java 17. The Docker builder uses JDK 21, and the resulting application runs on Java 17.

## Project Structure

```text
java-login-app/
├── .github/workflows/java-ci-cd.yml
├── src/
│   ├── main/
│   │   ├── java/com/devmart/loginapp/
│   │   └── resources/
│   └── test/
├── dockerfile
├── pom.xml
└── README.md
```

## Deploy to AWS EC2

The workflow file is `.github/workflows/java-ci-cd.yml`. It runs as a single `test-and-deploy` job on pushes to `main`.

### 1. Create an EC2 instance

Create an Ubuntu EC2 instance and configure its security group:

- Allow TCP port `8080` for web access.
- Allow TCP port `22` for SSH. `0.0.0.0/0` may be used for this demo because GitHub-hosted runner IPs can change; for production, restrict SSH access to trusted IP ranges or use another controlled access method.

Keep the EC2 SSH private key available for the GitHub Actions secret.

### 2. Install Docker on EC2

Connect to the instance as the Ubuntu user, then install and start Docker:

```bash
sudo apt update
sudo apt install -y docker.io
sudo systemctl enable --now docker
sudo docker --version
```

### 3. Add GitHub Actions secrets

In the repository, open **Settings → Secrets and variables → Actions** and add these repository secrets:

| Secret | Value |
| :--- | :--- |
| `DOCKER_USERNAME` | Your Docker Hub username |
| `DOCKER_PASSWORD` | Your Docker Hub password or access token |
| `EC2_HOST` | Public IP address or hostname of the EC2 instance |
| `EC2_USER` | SSH username for the instance, for example `ubuntu` |
| `EC2_SSH_KEY` | Full contents of the EC2 SSH private key |
| `PORT` | SSH port on the EC2 instance, usually `22` |

### 4. Run the workflow

Push a change to the `main` branch. The workflow at `.github/workflows/java-ci-cd.yml`:

1. Sets up JDK 17 and runs `mvn test`.
2. Logs in to Docker Hub and builds and pushes the image tagged `<DOCKER_USERNAME>/java:latest`.
3. Connects to EC2 over SSH, pulls the image, and replaces the `java-app` container.

The deployment stops and replaces the running container, so a short interruption in service may occur.

### 5. Verify the application

Open the application at `http://<EC2_PUBLIC_IP>:8080`. The health endpoint is `http://<EC2_PUBLIC_IP>:8080/health` and returns:

```json
{
  "status": "UP",
  "service": "java-login-app"
}
```

## Demo User Credentials

These in-memory accounts are for demo purposes only; do not use these credentials for a real deployment.

| Role | Username | Password |
| :--- | :--- | :--- |
| Administrator | `admin` | `admin123` |
| Standard user | `engineer` | `devops2026` |

## Application Endpoints

| Method | Route | Access | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/login` | Public | Login form |
| `POST` | `/login` | Public | Processes login credentials |
| `GET` | `/dashboard` | Authenticated | Protected dashboard |
| `POST` | `/logout` | Authenticated | Ends the session |
| `GET` | `/health` | Public | Health status |

## Run Tests

Run the test suite locally with:

```bash
mvn test
```

## Troubleshooting

| Issue | Check |
| :--- | :--- |
| Browser cannot connect | Confirm the EC2 security group allows inbound TCP port `8080`. |
| GitHub Actions SSH error | Check `EC2_HOST`, `EC2_USER`, `EC2_SSH_KEY`, and `PORT`. |
| Container is not running | On EC2, check `sudo docker ps -a` and inspect `sudo docker logs java-app`. |
| Application logs are needed | Run `sudo docker logs --tail 100 java-app` on EC2. |

## Author

**Arbaz Khan**: DevOps fresher  
GitHub: [arbazkhan0668](https://github.com/arbazkhan0668)
