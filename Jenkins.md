# Jenkins

Jenkins is an open-source automation server written in Java. It helps developers automate the process of building, testing, and deploying software. Jenkins is the most popular tool for Continuous Integration (CI) and Continuous Delivery/Deployment (CD).

```
CI means automatically integrating code changes from multiple developers into a shared project.
Developers push code to Git (GitHub, GitLab, etc.)
Jenkins (or other CI tools) automatically:
    Pulls the code
    Builds the application
    Runs tests (unit, integration)
```

```
CD means automatically preparing and testing code for release, but with manual approval for deployment.
After CI, the tested code is:
    Packaged (e.g., into a Docker image or ZIP)
    Sent to a staging or testing server
The deployment to production is optional and manual
```

```
Continuous Deployment (CD) is the next step after Continuous Delivery — the code is automatically deployed to production if all tests pass.
No human intervention needed
Fastest way to deliver updates to users
Used by companies like Amazon, Netflix, Facebook
```

## Pipeline

gitlab-root-access, git-access-token, docker-access-token are the credentials stored in Credentials under Manage Jenkins.

Pipeline to pull or clone git repository

```
pipeline {
    agent any

    environment {
        GIT_CREDENTIALS_ID = 'gitlab-root-access'
        GIT_REPO_URL = 'http://test-deployment-server-1.xyz.com/root/notes-app.git'
        GIT_BRANCH = 'prod'
    }

    stages {
        stage('Clone from GitLab') {
            steps {
                git credentialsId: "${GIT_CREDENTIALS_ID}", url: "${GIT_REPO_URL}", branch: "${GIT_BRANCH}"
            }
        }

        stage('Verify Pull') {
            steps {
                sh 'ls -la'
                sh 'git log -1'
            }
        }
    }
}
```

## Credentials

Credentials in Jenkins are secure, encrypted pieces of sensitive data (like passwords, SSH keys, tokens, or secret files) used in pipelines or job configurations to:
- Log in to Git repositories
- Access Docker registries
- Connect to servers or APIs
- Authenticate with cloud services (e.g., AWS, GCP)

Common Types of Credentials

1. Username and Password         --> Git, Docker Hub, etc --> Stored as a key pair

2. Secret Text                   --> API Tokens, PATs     --> Just a single secret string

3. SSH Username with Private Key --> SSH to servers	For deploying or Git over SSH

4. Secret File                   --> Upload .pem, .json   --> Used for cloud keys or certificates

5. Certificate                   --> PKCS#12 certs        --> SSL/TLS or service auth

```
git credentialsId: 'git-access-token', url: 'https://github.com/user/repo.git'
```

```
withCredentials([usernamePassword(
    credentialsId: 'docker-creds',
    usernameVariable: 'DOCKER_USER',
    passwordVariable: 'DOCKER_PASS'
)]) {
    sh 'echo "$DOCKER_PASS" | docker login -u "$DOCKER_USER" --password-stdin'
}
```

```
withCredentials([string(credentialsId: 'my-api-token', variable: 'API_TOKEN')]) {
    sh "curl -H 'Authorization: Bearer $API_TOKEN' https://api.example.com"
}
```

```
withCredentials([sshUserPrivateKey(
    credentialsId: 'deploy-key',
    keyFileVariable: 'SSH_KEY',
    usernameVariable: 'SSH_USER'
)]) {
    sh 'ssh -i $SSH_KEY $SSH_USER@host uptime'
}
```

## Library

A Shared Library is a Git-based repository (or part of your existing Git repo) containing reusable pipeline code like:
- Custom functions (buildDockerImage(), deployApp())
- Stages/steps (like cloning a repo, running tests)
- Pipeline templates
- Common environment setups

It helps you avoid copy-pasting code across multiple Jenkinsfiles.

To setup, we first need to create a git repository and under that we need to create a vars dir in which we keep our groovy code. 
The fucntions can be called using the filename of the code. To define fucntion the function will be defined with the name call()

![alt text](image.png)

To add this repository as our shared library in jenkins, we need to go to `Manage Jenkins`, then in `System Settings` setup `Global Trusted Pipeline Libraries` 

![alt text](image-1.png)


```
pipeline {
    agent any

    environment {
        GIT_CRED_ID = 'git-access-token'
        GIT_REPO = 'https://github.com/gkundu091000/notes-app.git'
        GIT_BRANCH = 'main'
        DOCKER_CRED_ID = 'docker-access-token'
        IMAGE_NAME = 'gkundu091000/notes-app:latest'
    }

    stages {
        stage('Cloning Git Project') {
            steps {
                git credentialsId: "${GIT_CRED_ID}", url: "${GIT_REPO}", branch: "${GIT_BRANCH}"
            }
        }

        stage('Temp') {
            steps {
                sh "whoami"
            }
        }

        stage('Building Docker Image') {
            steps {
                sh "docker build -t notes-app:latest ."
            }
        }

        stage('Docker Login') {
            steps {
                withCredentials([usernamePassword(credentialsId: "${DOCKER_CRED_ID}", usernameVariable: 'DOCKER_USER', passwordVariable: 'DOCKER_PASS')]) {
                    sh 'echo "$DOCKER_PASS" | docker login -u "$DOCKER_USER" --password-stdin'
                }
            }
        }

        stage('Pushing Image') {
            steps {
                sh "docker tag notes-app:latest $IMAGE_NAME"
                sh "docker push $IMAGE_NAME"
            }
        }
    }
}
```

## User Management

Install `Role-based Authorization Strategy` plugin to introduce Role Based Access Control (RBAC) based user management.

To enable it, go to `Manage Jenkins` then `Security` and enable `Role-Based Strategy`.

![alt text](image-2.png)

Now we can create users with custom assigned roled like read-only users.

There will be a new setting available in Manage Jenkins Tab with name `Manage and Assign Roles`

First add a role with required permissions only then assign the role to the user. 

![alt text](image-3.png)

Add the user with User ID / username and then assign the role.

![alt text](image-4.png)

Give overall read permission

![alt text](image-5.png)

![alt text](image-6.png)

## Github Webhook

A GitHub Webhook is used to automatically trigger Jenkins jobs when an event (like a git push, pull request, etc.) happens on your GitHub repository.
Instead of manually clicking "Build Now" in Jenkins, the webhook notifies Jenkins to start the job as soon as you push code.

To setup:

In Jenkins project Check `GitHub hook trigger for GITScm polling` Under `Build Triggers`

In Github set webhook and project url should be `http://jenkins-server-ip:8080/github-webhook`

The jenkins server should accept traffic coming from Github.

## Jenkinsfile

We can take the pipeline code from GitHub as well. Add the pipeline code to the repository with name Jenkinsfile.
In the pipeline select `Pipeline script from SCM`
Give the branch name that you want to build `*/main`

![alt text](image-7.png)

![alt text](image-8.png)

![alt text](image-9.png)

## Nodes

In Jenkins, a node is any machine (physical or virtual) where Jenkins can run jobs.

There are two main types of nodes:

1. Master/Controller (now called "Built-in node"): This is the main Jenkins server. It runs The web UI, Scheduling, Job orchestration

2. Agent/Slave (now just called "Agent"): These are additional machines connected to the Jenkins controller.
Used to run builds or pipelines. Useful for Running jobs in parallel, Distributing workload

To Add a New Node (Agent) in Jenkins

Go to `Manage Jenkins` > `Nodes and Clouds` > `New Node`

Choose: Name, Type: Permanent Agent

Remote directory (like /home/ubuntu/jenkins)

Choose Launch method: SSH (for remote Linux machines)

Install agent on that machine and connect it.

```
SSH KEY STORING

In the built in node, create a ssh key key-pair (private and public key). Store the public key in authorized keys on agent server.

Store the private key in jenkins under Credentials and select it while configuring agent.

Install Java on the agent server without java jenkins wouldn't work. We just need java to be installed and no other dependency.

```

Now, when we create jobs we can restrict jobs to run on an agent only and not on other agents or built-in node.

