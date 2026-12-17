# Java CI/CD with Jenkins and AWS EC2

This project contains a small Java 17 application that is built with Maven, tested by Jenkins, and deployed to an AWS EC2 instance.

## Project structure

- `src/main/java/Main.java` - Java application source code
- `pom.xml` - Maven configuration and executable JAR setup
- `Jenkinsfile` - Jenkins CI/CD pipeline
- `README.md` - Project instructions

## Prerequisites

- Java Development Kit (JDK) 17
- Maven 3
- Jenkins with Pipeline, Git, and SSH Agent plugins
- AWS EC2 instance running Amazon Linux (or another compatible Linux distribution) with Java 17 installed

## Run locally

Build the executable JAR:

```bash
mvn clean package
```

Run it:

```bash
java -jar target/java-jenkins-aws.jar
```

## Jenkins configuration

Configure the following tool names in **Manage Jenkins → Tools**:

- JDK installation: `JDK17`
- Maven installation: `Maven3`

Add these credentials in **Manage Jenkins → Credentials**:

1. `EC2_HOST` - Secret text containing the EC2 public DNS name or IP address.
2. `ec2-ssh-key` - SSH Username with private key; use the EC2 login username (the pipeline example uses `ec2-user`).

Create a Pipeline job configured to load the `Jenkinsfile` from this GitHub repository. The deployment stage runs only on the `main` branch.

Ensure the EC2 instance has Java 17 installed, the SSH key is authorized, and its security group allows SSH only from the Jenkins server's trusted IP address.

## Security note

Do not commit AWS access keys, passwords, or private SSH keys to this repository. Store secrets in Jenkins Credentials. This example starts a simple console process with `nohup`; for production workloads, use a managed service such as systemd and add health checks, log rotation, and rollback handling.
