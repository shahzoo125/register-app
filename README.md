# Register App — CI/CD & GitOps on Amazon EKS

An end-to-end DevOps project demonstrating automated build, testing, code-quality analysis, container image security scanning, and GitOps-based deployment of a Java web application to Amazon EKS.

## Project Repositories

- **Application source code:** [register-app](https://github.com/shahzoo125/register-app)
- **Kubernetes / GitOps manifests:** [gitops-register-app](https://github.com/shahzoo125/gitops-register-app)
- **Docker Hub image:** [register-app-pipeline](https://hub.docker.com/r/shahzaib125/register-app-pipeline)
- **Detailed project documentation:** [PROJECT-DOCUMENTATION.md](docs/PROJECT-DOCUMENTATION.md)

## Technology Stack

| Area | Tools |
|---|---|
| Source Control | Git, GitHub |
| CI/CD | Jenkins |
| Build & Testing | Java, Maven |
| Code Quality | SonarQube, Quality Gate |
| Containerization | Docker |
| Image Security | Trivy |
| Container Registry | Docker Hub |
| Orchestration | Kubernetes, Amazon EKS |
| GitOps / CD | Argo CD |
| Application Runtime | Apache Tomcat |
| Cloud | AWS |

## Architecture & Workflow

1. Developer pushes application changes to this GitHub repository.
2. Jenkins checks out the source code on a configured Jenkins Agent.
3. Maven builds and tests the application.
4. SonarQube performs static code analysis and Jenkins checks the Quality Gate.
5. Jenkins builds the Docker image and pushes versioned and `latest` tags to Docker Hub.
6. Trivy scans the image for HIGH and CRITICAL vulnerabilities.
7. Jenkins triggers the separate CD job and passes the generated image tag.
8. The CD pipeline updates the image reference in the GitOps repository.
9. Argo CD detects the Git change and synchronizes Kubernetes resources to Amazon EKS.
10. The application is exposed using a Kubernetes LoadBalancer service.

## CI Pipeline

The pipeline definition is available in the [Jenkinsfile](Jenkinsfile).

Main stages:

- Workspace cleanup
- Source checkout
- Maven build and tests
- SonarQube analysis and Quality Gate
- Docker image build and push
- Trivy vulnerability scan
- Local image cleanup
- Trigger GitOps CD pipeline

The image name used by the pipeline is:

```text
shahzaib125/register-app-pipeline
```

Build tags follow the format `1.0.<BUILD_NUMBER>`; the pipeline also publishes the `latest` tag.

## Application Container

The application is packaged as a WAR and deployed on Apache Tomcat. The [Dockerfile](Dockerfile) copies the generated WAR into Tomcat's webapps directory.

## GitOps Deployment

Application source and Kubernetes deployment configuration are maintained in separate repositories. Jenkins updates the image version in the GitOps repository, while Argo CD continuously monitors that repository and reconciles the desired state on the EKS cluster.

- [GitOps repository](https://github.com/shahzoo125/gitops-register-app)

## Application Access

The application is deployed behind a Kubernetes LoadBalancer. After deployment, access it using the service's DNS name and the application context path:

```text
http://<LOADBALANCER_DNS>:8080/webapp/
```

Replace the placeholder with the LoadBalancer address created for your environment.

## Project Documentation

For infrastructure setup, Jenkins configuration, EKS creation, Argo CD setup, pipeline details, and project screenshots, see:

[**Detailed Project Documentation**](docs/PROJECT-DOCUMENTATION.md)

---

This project was built as a hands-on DevOps learning and portfolio project to practice CI/CD automation, containerization, Kubernetes deployment, and GitOps workflows.
