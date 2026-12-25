# StudentPortal – AWS Two-EC2 CI/CD Pipeline

## Project Overview

This project demonstrates an end-to-end CI/CD pipeline for a Java-based StudentPortal web application using Jenkins and AWS EC2.

The project uses two separate EC2 instances:
- **Jenkins EC2:** Responsible for source code integration, building, testing, artifact archiving and deployment automation.
- **Tomcat EC2:** Hosts the deployed StudentPortal web application.

The main objective was to understand how DevOps tools work together to automate the software build, testing, deployment and rollback process.

## Architecture

```text
        Developer
            |
            v
       GitHub Repository
            |
            v
     Jenkins EC2 Instance
            |
            v
       Jenkins Pipeline
            |
     +------+------+
     |      |      |
   Build   Test  Package
   Maven  JUnit   WAR
     |      |      |
     +------+------+
            |
            v
    Archive WAR Artifact
            |
            v
     Deploy using Tomcat
       Manager API
            |
            v
      Tomcat EC2 Instance
            |
            v
     StudentPortal Web App
```

## AWS Infrastructure

| Component | Purpose |
|---|---|
| EC2 Instance 1 | Jenkins CI/CD server |
| EC2 Instance 2 | Apache Tomcat application server |
| Security Groups | Control communication between instances |
| Private IP communication | Jenkins connects to Tomcat inside the VPC |

Both EC2 instances communicate through their private network.

## Technologies Used

- **AWS EC2** – Cloud infrastructure
- **Jenkins** – CI/CD automation
- **Git & GitHub** – Source code management
- **Java** – Application development
- **Apache Maven** – Build and dependency management
- **JUnit 4** – Unit testing
- **Apache Tomcat 10** – Application server
- **Linux** – Server administration
- **Shell scripting** – Automation
- **Copy Artifact Plugin** – Artifact retrieval for rollback

## Main CI/CD Pipeline

The Jenkins pipeline is defined using a `Jenkinsfile` stored in the GitHub repository.

### Pipeline Stages

1. **Checkout:** Jenkins retrieves the project source code from GitHub.
2. **Build:** Maven compiles the Java source code.
3. **Test:** JUnit tests are executed through Maven.
4. **Package WAR:** Maven packages the application into a WAR file.
5. **Verify WAR:** Checks whether the WAR file was generated successfully.
6. **Archive Artifact:** Jenkins stores the generated WAR file and records its fingerprint.
7. **Deploy to Tomcat:** Jenkins deploys the WAR file to the separate Tomcat EC2 instance using Tomcat Manager API.

## Automated Testing

JUnit was integrated into the Maven build process.

Test execution:

```bash
mvn test
```

Jenkins publishes the JUnit test reports.

**Project test result:**
- Total tests: 4
- Passed: 4
- Failed: 0
- Skipped: 0

## Automated Deployment

The WAR file is deployed to the Tomcat EC2 instance using the Tomcat Manager Text API.

Jenkins uses stored credentials through its Credentials system rather than hardcoding the deployment password in the pipeline.

The application is accessible through:

```text
http://<TOMCAT-PUBLIC-IP>:8080/StudentPortal/
```

Replace the placeholder with the current Tomcat EC2 public IP.

## GitHub Integration – Poll SCM

Configured Jenkins Poll SCM to periodically check the GitHub repository for new commits.

Schedule used:

```text
H/5 * * * *
```

When Jenkins detects a new change, it triggers the pipeline automatically.

## Artifact Management

Jenkins archives the generated WAR file using:

```groovy
archiveArtifacts artifacts: 'target/*.war', fingerprint: true
```

This allows previous build artifacts to be retrieved for deployment and rollback.

## Rollback Pipeline

A separate Jenkins job named `StudentPortal-Rollback` was created to restore a previously archived application version.

### Rollback Workflow

1. Select the required previous build number.
2. Retrieve its archived WAR using the Copy Artifact plugin.
3. Verify the retrieved WAR file.
4. Deploy the selected WAR to Tomcat.
5. Verify that the application is accessible.

The rollback pipeline uses the specific Jenkins build number to retrieve the correct archived artifact without rebuilding the old source code.

## Security Implementation

- Used AWS Security Groups to control network access.
- Configured Tomcat Manager roles for deployment automation.
- Used Jenkins Credentials to store Tomcat authentication details.
- Used `withCredentials` to access deployment credentials securely.
- Avoided hardcoding passwords in the Jenkinsfile.

## Key Learnings

Through this project, I gained practical experience in:

- Launching and configuring AWS EC2 instances.
- Managing Linux-based servers.
- Understanding private IP communication and Security Groups.
- Configuring Jenkins Pipeline using Jenkinsfile.
- Integrating GitHub with Jenkins.
- Automating Maven builds and JUnit testing.
- Managing and archiving build artifacts.
- Deploying Java web applications to a remote Tomcat server.
- Managing credentials securely.
- Implementing application rollback using previous build artifacts.

## Project Outcome

Successfully implemented an end-to-end CI/CD workflow using two separate AWS EC2 instances.

The project demonstrates automated source code integration, compilation, testing, WAR packaging, artifact management, remote deployment and rollback.

## Author

**StudentPortal – AWS & Jenkins CI/CD Project**

Built as a hands-on Cloud and DevOps learning project.
