# Jenkins Practical – Environment Variables + Docker Hub Credentials Integration

## 1. Practical Overview

Is practical mein hum Jenkins ke do important concepts combine karenge:

1. **Environment Variables:** Pipeline mein reusable configuration values store karna.
2. **Credential Manager:** Docker Hub username aur password/token securely store karna.

Hum ek Jenkins Pipeline banayenge jo Docker Hub ke saath interact karegi.

### Expected Workflow

```text
          Jenkins Pipeline
                 |
                 v
       Docker Hub Credentials
                 |
                 v
          Docker Login
                 |
                 v
        Pull Private Image
                 |
                 v
          Tag Docker Image
                 |
                 v
         Push Docker Image
                 |
                 v
          Docker Hub Registry
```

### Practical Objectives

- Jenkins mein Docker Hub credentials configure karna.
- Credential ID generate karna.
- Pipeline Syntax Generator use karna.
- `withCredentials` use karna.
- Built-in environment variables access karna.
- Custom environment variables define karna.
- Docker image pull, tag aur push karna.
- Pipeline errors troubleshoot karna.

---

## 2. Prerequisites

Practical start karne se pehle ye requirements check karni hain:

| Requirement | Purpose |
|---|---|
| Jenkins | CI/CD Pipeline execution |
| Docker Hub Account | Docker image registry |
| Docker CLI | Docker commands execute karna |
| Docker-enabled Jenkins Agent | Docker daemon access |
| Jenkins Credentials | Docker authentication |
| Pipeline Plugin | Declarative Pipeline support |
| Credentials Binding Plugin | `withCredentials` support |

**Important:** Jenkins jis machine ya agent par Pipeline execute karega, Docker CLI aur Docker daemon access usi execution environment mein available hone chahiye.

Agar hum `agent any` use kar rahe hain, toh ensure karo ki selected agent Docker commands execute kar sakta ho.

---

## 3. Step 1 – Docker Hub Credentials Configure Karna

Sabse pehle Jenkins Dashboard open karo.

Typical navigation:

```text
Jenkins Dashboard
       |
       v
Manage Jenkins
       |
       v
Credentials
       |
       v
System
       |
       v
Global Credentials
       |
       v
Add Credentials
```

Jenkins version aur installed plugins ke according UI navigation slightly different ho sakti hai.

### 3.1 Select Credential Kind

Credentials add karte waqt multiple options milte hain.

Examples:

- Username with Password
- SSH Username with Private Key
- Secret Text
- Secret File
- Certificate

Is practical mein Docker Hub ke liye hum select karenge:

**Username with Password**

### 3.2 Why Username with Password?

Authentication mechanism samajhna important hai.

Docker Hub login ke liye username aur password/token use hota hai.

```text
Docker Hub Authentication
          |
     -------------
     |           |
     v           v
  Username   Password/Token
```

Isliye Jenkins mein Username with Password credential type suitable hai.

**Production recommendation:** Docker Hub account password ke bajaye Docker Hub Personal Access Token use karo, jisme required permissions hi enabled hon.

### 3.3 Credential Details

Example configuration:

| Field | Value |
|---|---|
| Kind | Username with password |
| Scope | Global |
| Username | Your Docker Hub username |
| Password | Docker Hub Access Token |
| ID | `docker-hub-credentials` |
| Description | Docker Hub authentication |

Credential ID meaningful aur descriptive hona chahiye.

Example:

```text
docker-hub-credentials
```

Is ID ko Jenkins Pipeline mein reference ki tarah use karenge.

### Important

Credential ID aur actual password alag cheezein hain.

```text
Credential ID:
docker-hub-credentials

Actual Secret:
Stored securely in Jenkins
```

Pipeline mein Credential ID use hoga, actual password hardcode nahi hoga.

---

## 4. Step 2 – Create a New Jenkins Pipeline

Jenkins Dashboard par jao.

```text
Dashboard
    |
    v
New Item
    |
    v
Item Name: env-variable-demo
    |
    v
Select: Pipeline
    |
    v
OK
```

Ab Pipeline configuration section open karo.

Pipeline Definition:

```text
Pipeline
```

Pipeline Script section mein hum apna Declarative Pipeline code likhenge.

### Basic Pipeline Structure

```groovy
pipeline {
    agent any

    stages {
        stage('Hello') {
            steps {
                echo 'Hello World'
            }
        }
    }
}
```

Is structure ko samajhna zaroori hai:

| Keyword | Purpose |
|---|---|
| `pipeline` | Complete Pipeline definition |
| `agent any` | Available eligible agent select karna |
| `stages` | Pipeline ke stages define karna |
| `stage` | Individual stage define karna |
| `steps` | Stage ke andar execute hone wale steps |
| `echo` | Jenkins console mein message print karna |

---

## 5. Step 3 – Using withCredentials

Ab hum Jenkins Credential Manager mein stored credentials ko Pipeline mein access karenge.

Iske liye `withCredentials` step use hota hai.

### Basic Syntax

```groovy
withCredentials([
    usernamePassword(
        credentialsId: 'docker-hub-credentials',
        usernameVariable: 'DOCKER_USER',
        passwordVariable: 'DOCKER_PASS'
    )
]) {
    // Commands that need credentials
}
```

### Explanation

| Property | Purpose |
|---|---|
| `withCredentials` | Credentials ko temporarily bind karta hai |
| `usernamePassword` | Username-password binding select karta hai |
| `credentialsId` | Stored Jenkins credential identify karta hai |
| `usernameVariable` | Username ke liye variable |
| `passwordVariable` | Password/token ke liye variable |

Yahan:

```text
DOCKER_USER
DOCKER_PASS
```

Actual values nahi hain. Ye runtime par Jenkins ke through populated environment variables hain.

### First Working Pipeline

```groovy
pipeline {
    agent any

    stages {
        stage('Docker Login') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'docker-hub-credentials',
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_PASS'
                    )
                ]) {
                    sh '''
                        printf '%s' "$DOCKER_PASS" |
                        docker login \
                            --username "$DOCKER_USER" \
                            --password-stdin
                    '''
                }
            }
        }
    }
}
```

Expected successful output:

```text
Login Succeeded
```

Is example mein:

1. Jenkins stored credential retrieve karta hai.
2. Username `DOCKER_USER` mein bind hota hai.
3. Password/token `DOCKER_PASS` mein bind hota hai.
4. Docker CLI authentication perform karta hai.

**Security clarification:** `--password-stdin` use karna `docker login -u username -p password` se better hai, kyunki password command-line argument mein directly pass nahi hota.

---

## 6. Step 4 – Pipeline Syntax Generator

Har baar `withCredentials` ka syntax manually likhna zaroori nahi hai.

Jenkins Pipeline Syntax Generator automatically code snippet generate kar sakta hai.

Typical navigation:

```text
Jenkins Pipeline Configuration
          |
          v
Pipeline Syntax
          |
          v
Snippet Generator
          |
          v
withCredentials
```

### Generator Configuration

1. Sample Step select karo: `withCredentials`.
2. Binding select karo: Username and password (separated).
3. Username Variable enter karo: `DOCKER_USER`.
4. Password Variable enter karo: `DOCKER_PASS`.
5. Credentials dropdown se `docker-hub-credentials` select karo.
6. Generate Pipeline Script click karo.

Generator ek snippet provide karega.

Example:

```groovy
withCredentials([
    usernamePassword(
        credentialsId: 'docker-hub-credentials',
        usernameVariable: 'DOCKER_USER',
        passwordVariable: 'DOCKER_PASS'
    )
]) {
    // Your commands here
}
```

Is snippet ko Jenkinsfile mein use kar sakte hain.

### Pipeline Syntax Generator ka Benefit

- Correct Pipeline syntax generate hota hai.
- Available credentials dropdown se select kar sakte hain.
- Binding type manually guess nahi karna padta.
- Beginners ke liye learning easy hoti hai.

**Important:** Generator syntax banane mein help karta hai. Ye Pipeline execute ya credentials automatically create nahi karta.

---

## 7. Step 5 – Environment Variables Use Karna

Ab hum custom environment variables define karenge.

Declarative Pipeline mein `environment` block use hota hai.

Example:

```groovy
pipeline {
    agent any

    environment {
        PROJECT_NAME = 'MiniShop'
        IMAGE_TAG = '1.0'
    }

    stages {
        stage('Build') {
            steps {
                echo "Project: ${env.PROJECT_NAME}"
                echo "Tag: ${env.IMAGE_TAG}"
            }
        }
    }
}
```

### Environment Variables Explanation

| Variable | Purpose |
|---|---|
| `PROJECT_NAME` | Project identify karta hai |
| `IMAGE_TAG` | Docker image version |
| `SOURCE_IMAGE` | Pull ki jane wali image |
| `TARGET_IMAGE` | Push ki jane wali image |

Environment variables ka main benefit hai ki configuration ek jagah define hoti hai aur multiple Pipeline steps mein reuse ki ja sakti hai.

### Groovy vs Shell Syntax

Ye difference bahut important hai.

Groovy Pipeline:

```groovy
echo "Build Number: ${env.BUILD_NUMBER}"
```

Shell command:

```groovy
sh 'echo "Build Number: $BUILD_NUMBER"'
```

Shell script ke andar:

```bash
echo "$BUILD_NUMBER"
```

**Remember:**

- Groovy mein Jenkins environment variables access karne ke liye `env.VARIABLE_NAME` use kar sakte hain.
- Shell mein `$VARIABLE_NAME` use hota hai.
- `withCredentials` ke andar bound variables ko shell se access kar sakte hain.

Secret values ko Groovy string interpolation se directly insert karne se avoid karo. Shell ke single-quoted Groovy script block ke andar shell environment variables use karna better hai.

---

## 8. Step 6 – Built-in Environment Variables

Ab Jenkins ke predefined environment variables access karte hain.

```groovy
pipeline {
    agent any

    stages {
        stage('Environment Details') {
            steps {
                echo "Build Number: ${env.BUILD_NUMBER}"
                echo "Build ID: ${env.BUILD_ID}"
                echo "Job Name: ${env.JOB_NAME}"
                echo "Workspace: ${env.WORKSPACE}"
                echo "Build URL: ${env.BUILD_URL}"
            }
        }
    }
}
```

Example output:

```text
Build Number: 5
Build ID: 5
Job Name: env-variable-demo
Workspace: /home/jenkins/workspace/env-variable-demo
Build URL: http://jenkins.example.com/job/env-variable-demo/5/
```

Actual values Jenkins configuration aur execution agent ke according different honge.

### Build Number Experiment

Agar hum same Jenkins job ko multiple times execute karte hain:

```text
First Build  -> BUILD_NUMBER = 1
Second Build -> BUILD_NUMBER = 2
Third Build  -> BUILD_NUMBER = 3
Fourth Build -> BUILD_NUMBER = 4
```

Build number ko hardcode nahi kiya gaya.

Jenkins automatically current build ka number provide karta hai.

---

## 9. Step 7 – Docker Image Workflow

Ab hum main practical project implement karenge.

### Workflow

```text
Docker Hub
    |
    | Pull Private Image
    v
Jenkins Agent
    |
    | Docker Tag
    v
New Image Version
    |
    | Docker Push
    v
Docker Hub Repository
```

Maan lo Docker Hub par ek source image available hai:

```text
dockerhub-username/python-a:v1
```

Hum is image ko pull karke apne target repository mein naye name aur version ke saath push karenge.

### Docker Image Naming

Docker image ka common format:

```text
registry/namespace/repository:tag
```

Example:

```text
docker.io/myaccount/python-web-app:1.0
```

Yahan:

- `docker.io`: Docker Hub registry.
- `myaccount`: Docker Hub username/namespace.
- `python-web-app`: Repository name.
- `1.0`: Image tag.

### Required Environment Variables

```groovy
environment {
    SOURCE_IMAGE = 'dockerhub-username/python-a:v1'
    TARGET_IMAGE = 'dockerhub-username/python-web-app'
    IMAGE_TAG = '1.0'
}
```

Apne actual Docker Hub username aur available source image ke according values replace karni hain.

**Important:** Target repository par tumhare Docker Hub account ko push permission honi chahiye.

---

## 10. Step 8 – Complete Jenkins Pipeline

Ab hum complete Pipeline banayenge.

Is Pipeline mein:

1. Docker Hub authentication.
2. Source image pull.
3. Image tagging.
4. Target repository mein image push.

### Complete Jenkinsfile

```groovy
pipeline {
    agent any

    environment {
        SOURCE_IMAGE = 'dockerhub-username/python-a:v1'
        TARGET_IMAGE = 'dockerhub-username/python-web-app'
        IMAGE_TAG = '1.0'
    }

    stages {

        stage('Docker Login and Publish') {
            steps {

                withCredentials([
                    usernamePassword(
                        credentialsId: 'docker-hub-credentials',
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_PASS'
                    )
                ]) {

                    sh '''
                        set -eu

                        # Use temporary Docker configuration
                        # so authentication data is not left
                        # in the agent's default Docker config.
                        export DOCKER_CONFIG="$(mktemp -d)"

                        cleanup() {
                            docker logout >/dev/null 2>&1 || true
                            rm -rf "$DOCKER_CONFIG"
                        }

                        trap cleanup EXIT

                        echo "Step 1: Docker Hub Login"

                        printf '%s' "$DOCKER_PASS" |
                        docker login \
                            --username "$DOCKER_USER" \
                            --password-stdin

                        echo "Step 2: Pulling Source Image"

                        docker pull "$SOURCE_IMAGE"

                        echo "Step 3: Tagging Docker Image"

                        docker tag \
                            "$SOURCE_IMAGE" \
                            "$TARGET_IMAGE:$IMAGE_TAG"

                        echo "Step 4: Pushing Docker Image"

                        docker push "$TARGET_IMAGE:$IMAGE_TAG"

                        echo "Docker image publishing completed"
                    '''
                }
            }
        }
    }
}
```

### Important Configuration

Replace these values:

```text
dockerhub-username
python-a
python-web-app
```

with actual Docker Hub repository names.

Jenkins credential ID bhi wahi hona chahiye jo Credential Manager mein create kiya tha:

```text
docker-hub-credentials
```

### Pipeline Explanation

| Command | Purpose |
|---|---|
| `docker login` | Docker Hub authentication |
| `docker pull` | Source image download |
| `docker tag` | Image ko new name/version dena |
| `docker push` | New image registry mein upload karna |
| `docker logout` | Docker authentication session close karna |

`DOCKER_CONFIG` temporary directory Docker credentials ko agent ke default Docker configuration se separate rakhti hai.

`trap cleanup EXIT` shell script complete hone ya fail hone par cleanup function execute karta hai.

---

## 11. Docker Tagging – Important Concept

Docker image tagging ka purpose existing image ko ek additional name/version dena hai.

Example:

```bash
docker pull nginx:latest
```

Ab image ko new name aur tag dete hain:

```bash
docker tag nginx:latest myaccount/my-nginx:1.0
```

Ab local machine par dono references same image content ko identify kar sakte hain.

```text
nginx:latest
      |
      v
myaccount/my-nginx:1.0
```

Push:

```bash
docker push myaccount/my-nginx:1.0
```

Ab Docker Hub par new repository/tag available ho sakta hai, provided target repository aur permissions valid hain.

**Important:** `docker tag` image ko rebuild nahi karta. Ye existing image ke liye ek naya reference create karta hai.

---

## 12. Step 9 – Updating Image Version Using Environment Variables

Ab environment variables ka actual benefit samajhte hain.

Maan lo current configuration hai:

```groovy
environment {
    IMAGE_TAG = '1.0'
}
```

Pipeline execute hui aur image push ho gayi:

```text
myaccount/python-web-app:1.0
```

Ab next release ke liye version update karna hai.

Sirf ye value change karo:

```groovy
environment {
    IMAGE_TAG = '1.1'
}
```

Next Pipeline execution:

```text
myaccount/python-web-app:1.1
```

### Without Environment Variables

```groovy
docker tag source-image myaccount/app:1.0
docker push myaccount/app:1.0
```

Dono commands mein version separately update karna padega.

### With Environment Variables

```groovy
environment {
    IMAGE_TAG = '1.1'
}
```

Commands:

```bash
docker tag "$SOURCE_IMAGE" "$TARGET_IMAGE:$IMAGE_TAG"

docker push "$TARGET_IMAGE:$IMAGE_TAG"
```

Ab version ek jagah se manage ho raha hai.

**Yahi environment variables ka main advantage hai: Maintainability, Reusability aur Configuration Management.**

---

## 13. Troubleshooting

Practical implementation mein kuch common errors aa sakte hain.

### 13.1 Invalid Pipeline Syntax

Possible error:

```text
WorkflowScript: expecting '}', found ...
```

Reason:

- Missing closing curly brace.
- Extra curly brace.
- Incorrect indentation ki wajah se nested blocks identify karne mein problem.

Solution:

Pipeline structure check karo:

```groovy
pipeline {
    agent any

    stages {
        stage('Example') {
            steps {
                echo 'Hello'
            }
        }
    }
}
```

### 13.2 Unknown Stage Section

Possible error:

```text
Unknown stage section "stage"
```

Reason:

Ek stage ko galti se doosre stage ke andar ya `steps` ke wrong location par place kar diya gaya.

Correct hierarchy:

```text
pipeline
   |
   +-- agent
   |
   +-- environment
   |
   +-- stages
          |
          +-- stage
                 |
                 +-- steps
                        |
                        +-- commands
```

`stage` blocks `stages` ke direct children hote hain.

### 13.3 Credentials Not Found

Possible error:

```text
Could not find credentials entry
```

Possible reasons:

- Credential ID incorrect.
- Credential create nahi hui.
- Credential wrong scope/folder mein hai.
- Pipeline ko credential access nahi hai.

Solution:

Credential Manager mein jaakar exact Credential ID verify karo.

### 13.4 Docker Login Failed

Possible error:

```text
unauthorized: authentication required
```

Possible reasons:

- Wrong username.
- Invalid password/token.
- Expired token.
- Insufficient token permissions.

Solution:

Docker Hub token aur credential configuration verify karo.

### 13.5 Docker Command Not Found

Possible error:

```text
docker: command not found
```

Reason:

Jenkins agent par Docker CLI installed nahi hai ya PATH mein available nahi hai.

Solution:

Pipeline execute hone wali machine par Docker installation verify karo:

```bash
docker --version
```

### 13.6 Docker Permission Denied

Possible error:

```text
permission denied while trying to connect to the Docker daemon socket
```

Reason:

Jenkins execution user ko Docker daemon access nahi hai.

Check:

```bash
whoami
groups
docker ps
```

Docker group membership ya suitable isolated Docker execution environment configure karo.

**Security warning:** Docker group membership highly privileged hoti hai aur effectively root-level access de sakti hai. Production mein build agents ko isolate karna zaroori hai.

### 13.7 Docker Push Denied

Possible error:

```text
denied: requested access to the resource is denied
```

Possible reasons:

- Wrong target namespace.
- Target repository par push permission nahi.
- Token ke paas write permission nahi.
- Incorrect image name.

Solution:

Target image reference aur Docker Hub permissions verify karo.

---

## 14. Important Technical Clarifications

### 14.1 Login and Push Are Different Operations

Successful Docker login ka matlab ye nahi ki image successfully push ho gayi.

```text
Login  -> Authentication
Pull   -> Image download
Tag    -> New image reference
Push   -> Image upload
```

Har operation ka result independently verify karna chahiye.

### 14.2 Credentials Binding Is Temporary

`withCredentials` block ke andar bound environment variables available hote hain.

Block ke bahar un variables ko available assume nahi karna chahiye.

### 14.3 Credentials Masking Is Not Complete Security

Jenkins console logs mein secret values ko mask karne ki koshish karta hai.

Lekin masking ko complete protection mat samjho.

Never:

```groovy
echo "${DOCKER_PASS}"
```

Never intentionally print passwords or tokens.

### 14.4 Do Not Use Docker Login with `-p`

Avoid:

```bash
docker login -u username -p password
```

Prefer:

```bash
printf '%s' "$DOCKER_PASS" |
docker login --username "$DOCKER_USER" --password-stdin
```

### 14.5 Agent Selection Matters

`agent any` kisi available eligible agent par Pipeline execute kar sakta hai.

Production mein Docker-enabled agent ke liye specific label use karna better ho sakta hai:

```groovy
agent {
    label 'docker-agent'
}
```

Ye tabhi kaam karega jab Jenkins mein `docker-agent` label wala online agent configured ho.

---

## 15. Practical Completion Checklist

### Credentials Configuration

- [ ] Docker Hub account ready.
- [ ] Docker Hub Personal Access Token generated.
- [ ] Jenkins Credentials section open kiya.
- [ ] Username with Password credential create ki.
- [ ] Credential ID `docker-hub-credentials` set ki.
- [ ] Credential successfully save hui.

### Pipeline Basics

- [ ] New Pipeline job create ki.
- [ ] Basic Declarative Pipeline execute ki.
- [ ] `withCredentials` use kiya.
- [ ] Pipeline Syntax Generator explore kiya.
- [ ] Docker Hub login successful hua.

### Environment Variables

- [ ] Custom `SOURCE_IMAGE` define kiya.
- [ ] Custom `TARGET_IMAGE` define kiya.
- [ ] Custom `IMAGE_TAG` define kiya.
- [ ] `BUILD_NUMBER` print kiya.
- [ ] `WORKSPACE` print kiya.
- [ ] Shell mein `$VARIABLE_NAME` use kiya.

### Docker Workflow

- [ ] Docker login successful.
- [ ] Private source image pull successful.
- [ ] Docker image tag successful.
- [ ] Docker Hub push successful.
- [ ] Docker Hub repository mein new tag verify kiya.
- [ ] Image version update karke next build execute ki.

---

## 16. Interview Questions

**Q1. What is the purpose of `withCredentials` in Jenkins?**

`withCredentials` securely binds stored Jenkins credentials to environment variables within a specific Pipeline block, allowing Pipeline steps to use sensitive information without hardcoding it.

**Q2. What is the difference between Environment Variables and Jenkins Credentials?**

Environment variables store reusable configuration values, whereas Jenkins Credentials provide secure storage and controlled access to sensitive information such as passwords, tokens, and SSH keys.

**Q3. Why do we use Docker `--password-stdin`?**

It allows Docker to read the password from standard input instead of passing it directly as a command-line argument, reducing the risk of exposing credentials in process arguments.

**Q4. What is the purpose of `docker tag`?**

`docker tag` creates an additional image reference with a specified repository name and tag. It is commonly used to prepare an image for publishing to a registry.

**Q5. Why do we use environment variables for Docker image tags?**

They allow image versions to be managed centrally, making Pipeline configuration reusable and easier to maintain.

**Q6. What is the difference between `BUILD_NUMBER` and a custom variable such as `IMAGE_TAG`?**

`BUILD_NUMBER` is a Jenkins-provided built-in variable representing the job's current build number. `IMAGE_TAG` is a custom variable defined by the Pipeline to control Docker image versioning.

**Q7. Does successful Docker login guarantee a successful Docker push?**

No. Login confirms authentication, whereas push additionally requires a valid image reference and sufficient write permissions on the target repository.

---

## 17. Quick Revision Cheat Sheet

| Command / Keyword | Purpose |
|---|---|
| `environment {}` | Custom environment variables define karna |
| `env.BUILD_NUMBER` | Build number access karna |
| `env.WORKSPACE` | Workspace path access karna |
| `withCredentials` | Credentials bind karna |
| `usernamePassword()` | Username-password binding |
| `credentialsId` | Stored credential identify karna |
| `docker login` | Registry authentication |
| `docker pull` | Image download |
| `docker tag` | Image reference create karna |
| `docker push` | Image upload |
| `docker logout` | Registry logout |

---

## 18. Final Mental Model

```text
         Jenkins Credential Manager
                    |
                    v
          Docker Username + Token
                    |
                    v
              withCredentials
                    |
                    v
              Docker Login
                    |
                    v
          Environment Variables
                    |
          -----------------------
          |          |          |
          v          v          v
      Source      Target      Image
      Image       Image       Tag
          |          |          |
          -----------------------
                    |
                    v
                Docker Pull
                    |
                    v
                Docker Tag
                    |
                    v
                Docker Push
                    |
                    v
              Docker Hub
```

**Final takeaway:**

- Credential Manager secrets ko securely store karta hai.
- `withCredentials` Pipeline ko required credentials provide karta hai.
- Environment Variables reusable configuration manage karti hain.
- Docker commands actual image operations perform karti hain.
- Jenkins in sab operations ko automated Pipeline mein execute karta hai.

**Ye practical ek reusable foundation hai jise future mein larger CI/CD Pipelines mein extend kiya ja sakta hai.**
