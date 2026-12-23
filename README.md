# Jenkins Shared Library

Reusable Jenkins Shared Library (Groovy) providing pipeline steps for cloning, containerizing, and deploying applications.

## Available Steps (`vars/`)

| Step | Description |
| --- | --- |
| `clone(GitUrl, GitBranch)` | Clones the repository and checks out the given branch |
| `docker_build(dir, tag, user)` | Builds the Docker image `user/dir:tag` from `./dir` |
| `docker_compose()` | Runs `docker-compose down && docker-compose up -d` |
| `docker_push(Project, ImageTag, dockerHubUser)` | Logs in to Docker Hub using the `dockerHubCred` credential and pushes the image |

## Usage

1. Register the library in Jenkins under **Manage Jenkins → System → Global Pipeline Libraries** and point it to this repository.
2. Call the steps from a `Jenkinsfile`:

```groovy
@Library('shared-lib') _

pipeline {
    agent any
    stages {
        stage('Clone') {
            steps { clone('https://github.com/user/repo.git', 'main') }
        }
        stage('Build') {
            steps { docker_build('app', 'latest', 'dockerhub-user') }
        }
        stage('Push') {
            steps { docker_push('app', 'latest', 'dockerhub-user') }
        }
        stage('Deploy') {
            steps { docker_compose() }
        }
    }
}
```

## Requirements

- Jenkins with the Pipeline plugin
- Docker and Docker Compose available on the agent
- Jenkins credentials of type **Username with password** with ID `dockerHubCred`
