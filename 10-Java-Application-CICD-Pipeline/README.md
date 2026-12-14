# Jenkins Practical Project – Java Application CI/CD Pipeline

## 1. Project Overview

Is project ka objective Jenkins ki help se ek basic Java application ka CI/CD workflow automate karna hai.

Hum do types ki applications par kaam karenge:

1. Java-based application
2. Python-based application

Is practical mein Java application use ki jayegi.

Application intentionally simple rakhi gayi hai, taaki focus application ki complexity ke bajaye Jenkins pipeline aur CI/CD workflow par rahe.

### Technology Stack

| Technology | Purpose |
|---|---|
| Java 17+ | Application development |
| Maven | Build, dependency management aur testing |
| GitHub | Source code repository |
| Jenkins | CI/CD automation |
| Groovy | Jenkins Pipeline scripting |
| Docker | Application containerization |
| Docker Hub | Docker image registry |
| Docker Compose | Container orchestration support in project |

### Overall CI/CD Workflow

```text
        Developer Code
              |
              v
          GitHub Repo
              |
              v
       Jenkins Pipeline
              |
              v
       Clone Repository
              |
              v
        Maven Build
              |
              v
        Unit Testing
              |
              v
          Compile
              |
              v
       Docker Image Build
              |
              v
        Docker Run Test
              |
              v
         Docker Tag
              |
              v
         Docker Login
              |
              v
         Docker Push
              |
              v
          Docker Hub
              |
              v
       Clean Workspace
```

**Important:** Is workflow mein Docker Hub ko image registry ke roop mein use kiya gaya hai. Ye application ka source-code repository nahi hai.

---

## 2. Repository Structure

Project GitHub repository ke andar `3 Java Jenkins Docker app` folder mein available hai.

Application ke important files:

```text
java-jenkins-docker-app/
│
├── src/
│   ├── main/
│   │   └── java/
│   │       └── App.java
│   │
│   └── test/
│       └── java/
│           └── AppTest.java
│
├── pom.xml
├── Dockerfile
├── Jenkinsfile
└── README.md
```

### Important Files

**1. Main Java Application**

`src/main/java/` ke andar application ka source code hota hai.

**2. Unit Test File**

`src/test/java/` ke andar application ke unit test cases hote hain.

**3. pom.xml**

Maven configuration file hai.

Ismein generally ye details hoti hain:

- Project information
- Dependencies
- Plugins
- Build configuration
- Java version
- Packaging configuration

**4. Dockerfile**

Docker image create karne ke instructions define karta hai.

**5. Jenkinsfile**

Jenkins pipeline ko code ke form mein define karne ke liye use hota hai.

Is practical mein pipeline script Jenkins UI ke andar manually likhi jayegi, isliye repository ke Jenkinsfile ko directly use nahi kiya jayega.

---

## 3. Maven Commands

Project README mein diye gaye Maven commands ko samajhna important hai.

### 3.1 Maven Clean

```bash
mvn clean
```

Previous build artifacts ko remove karta hai.

Usually `target/` directory clean hoti hai.

### 3.2 Maven Package

```bash
mvn package
```

Application compile karta hai, tests execute karta hai (default lifecycle mein), aur configured packaging ke according JAR file create karta hai.

### 3.3 Maven Clean Package

```bash
mvn clean package
```

Ye dono operations execute karta hai:

1. Previous build artifacts remove karta hai.
2. Application build aur package karta hai.

Expected output:

```text
target/
└── java-jenkins-docker-1.0-SNAPSHOT.jar
```

### 3.4 Maven Test

```bash
mvn test
```

`src/test/java/` ke andar configured test cases execute karta hai.

Test fail hone par Maven command unsuccessful exit status return karti hai.

### 3.5 Maven Compile

```bash
mvn compile
```

Main application source code compile karta hai.

Compiled `.class` files generally `target/classes/` mein generate hoti hain.

### Important Technical Clarification

`mvn clean package` normally Maven lifecycle ke through `compile`, `test` aur `package` phases execute karta hai.

Isliye agar hum pipeline mein separately `mvn test` aur `mvn compile` bhi run karte hain, to kuch work repeat hota hai.

Yahan commands ko separate stages mein rakhne ka purpose pipeline ke individual steps ko samajhna hai, na ki ye prove karna ki production pipeline mein hamesha teenon commands separately chalani chahiye.

---

## 4. Prerequisites

Project ko locally execute karne ke liye:

- Java 17 or higher
- Maven
- Docker
- Git

Jenkins server par bhi pipeline ke required tools available hone chahiye.

Verify commands:

```bash
java -version
mvn -version
docker --version
git --version
```

Har command installed software ka version check karti hai.

---

## 5. Jenkins Pipeline Architecture

Pipeline ko Groovy-based Declarative Pipeline syntax mein define kiya jayega.

Basic structure:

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

### 5.1 pipeline

```groovy
pipeline {
}
```

Declarative Pipeline ka root block hai. Iske andar pipeline ki configuration define hoti hai.

### 5.2 agent

```groovy
agent any
```

Agent batata hai ki pipeline kis Jenkins execution node par run hogi.

`any` ka meaning hai Jenkins ke available eligible agent par job execute ho sakti hai.

**Clarification:** `agent any` ka matlab automatically Jenkins controller par execute hona nahi hai. Actual execution available executor/agent configuration par depend karta hai.

### 5.3 stages

```groovy
stages {
}
```

Pipeline ko logical stages mein divide karta hai.

Example:

- Clone Repository
- Build
- Test
- Compile
- Docker Image Build
- Docker Run
- Docker Tag
- Docker Login
- Docker Push

### 5.4 stage

```groovy
stage('Build') {
}
```

Ek logical phase ko represent karta hai.

### 5.5 steps

```groovy
steps {
    sh 'mvn clean package'
}
```

Stage ke andar actual commands execute karne ke liye `steps` use hota hai.

`sh` Linux shell command execute karta hai.

---

## 6. Jenkins Location Configuration

Jenkins server ko public IP address ke through access karne ke liye Jenkins Location configuration verify ki gayi.

Configuration file:

```bash
sudo vi /var/lib/jenkins/jenkins.model.JenkinsLocationConfiguration.xml
```

Ismein Jenkins URL ko correct public URL ke according configure kiya gaya.

Configuration update hone ke baad:

```bash
sudo systemctl restart jenkins
```

Service status:

```bash
sudo systemctl status jenkins
```

**Purpose:** Jenkins ko correct external URL ke baare mein information dena, taaki generated links aur notifications mein incorrect URL use na ho.

Note: File ka exact path Jenkins installation/package ke according differ kar sakta hai. Configuration edit karne se pehle backup aur correct XML structure verify karna chahiye.

---

## 7. Local Development and Verification

Jenkins automation se pehle application ko manually execute karke verify kiya gaya.

### 7.1 Repository Clone

```bash
git clone <GITHUB_REPOSITORY_URL>
```

Repository clone karne ke liye.

Uske baad:

```bash
cd Jenkins-tutorial
cd "3 Java Jenkins Docker app"
```

Folder ka actual naam repository structure ke according use karein.

### 7.2 Maven Install

Agar Maven installed nahi hai, Ubuntu par:

```bash
sudo apt update
sudo apt install maven -y
```

Verify:

```bash
mvn -version
```

Maven `pom.xml` read karke required dependencies resolve karta hai aur project build lifecycle execute karta hai.

### 7.3 Build Application

```bash
mvn clean package
```

Build success hone ke baad JAR file `target/` directory mein generate hogi.

### 7.4 Run Unit Tests

```bash
mvn test
```

Expected result:

```text
BUILD SUCCESS
```

### 7.5 Compile Application

```bash
mvn compile
```

Ye main Java source code compile karta hai.

### 7.6 Run Java Application

```bash
java -jar target/java-jenkins-docker-1.0-SNAPSHOT.jar
```

Expected output:

```text
Hello from Java application
This is for Jenkins CI/CD
```

Exact output application ke source code par depend karega.

**Learning:** Jenkins mein automate karne se pehle manually verify karna useful hai. Isse pata chalta hai ki issue application/build mein hai ya Jenkins configuration mein.

---

## 8. Docker Containerization

Application locally successfully run hone ke baad Docker image create ki gayi.

### 8.1 Dockerfile

Dockerfile application ko containerize karne ke instructions define karti hai.

Conceptual example:

```dockerfile
FROM openjdk:17-jdk-slim

WORKDIR /app

COPY target/java-jenkins-docker-1.0-SNAPSHOT.jar app.jar

CMD ["java", "-jar", "app.jar"]
```

Is example mein:

- `FROM`: Base image select karta hai.
- `WORKDIR`: Working directory set karta hai.
- `COPY`: JAR file image ke andar copy karta hai.
- `CMD`: Container start hone par Java application execute karta hai.

Note: Actual Dockerfile mein base image aur file path repository ke according verify karna hoga. `openjdk` ke old image tags ki availability assume nahi karni chahiye; production mein maintained JRE/JDK image use karein.

### 8.2 Docker Image Build

```bash
docker build -t java-jenkins-docker:latest .
```

Command explanation:

| Part | Meaning |
|---|---|
| `docker build` | Image build karta hai |
| `-t` | Image ko name/tag deta hai |
| `java-jenkins-docker` | Image name |
| `latest` | Image tag |
| `.` | Current directory build context |

### 8.3 Verify Image

```bash
docker images
```

Created image list mein visible honi chahiye.

### 8.4 Run Container

```bash
docker run --rm java-jenkins-docker:latest
```

- `docker run`: Container create aur start karta hai.
- `--rm`: Container exit hone ke baad automatically remove karta hai.
- `java-jenkins-docker:latest`: Run karne wali image.

Expected application output Java execution jaisa hi hona chahiye.

**Mental Model:** JAR application ka packaged artifact hai; Docker image us application aur required runtime environment ko package karti hai.

---

## 9. Jenkins Pipeline Job Creation

Jenkins dashboard mein:

1. New Item select karo.
2. Job name: `Java Application Automation`
3. Item type: `Pipeline`
4. OK par click karo.
5. Pipeline section open karo.
6. Definition mein `Pipeline script` select karo.

### Pipeline Script vs Pipeline Script from SCM

| Option | Meaning |
|---|---|
| Pipeline script | Script directly Jenkins UI mein likhte hain |
| Pipeline script from SCM | Jenkins repository se Jenkinsfile retrieve karta hai |

Is practical mein `Pipeline script` use kiya gaya.

### Initial Hello World Pipeline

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

Save karke `Build Now` execute karo.

Console Output mein `Hello World` verify karo.

Ye initial test confirm karta hai ki Jenkins pipeline execute ho rahi hai.

---

## 10. Jenkins Pipeline Syntax Generator

Jenkins mein Pipeline Syntax / Snippet Generator available hota hai.

Iska purpose pipeline steps ke liye valid syntax generate karne mein help karna hai.

Example: Git checkout configuration generate karne ke liye:

1. Pipeline Syntax open karo.
2. `git` step select karo.
3. Repository URL provide karo.
4. Branch specify karo.
5. Required options configure karo.
6. Generate Pipeline Script par click karo.

Generated snippet ko pipeline ke appropriate `steps` block mein use kiya ja sakta hai.

**Important:** Snippet Generator syntax banane mein help karta hai; generated code ko samajhna aur verify karna developer ki responsibility hai.

---

## 11. Automating GitHub Checkout

Sabse pehle Jenkins workspace mein source code lana zaroori hai.

Example:

```groovy
pipeline {
    agent any

    stages {
        stage('Clone GitHub Repository') {
            steps {
                git branch: 'main',
                    url: '<GITHUB_REPOSITORY_URL>'
            }
        }
    }
}
```

Yahan:

- `git`: Jenkins Git checkout step.
- `branch`: Checkout karne wali branch.
- `url`: Git repository URL.

Public repository ke liye credentials ki zaroorat nahi hoti.

Private repository ke liye credentials configure karne padenge.

### Workspace kya hai?

Jenkins workspace ek directory hoti hai jahan particular job ka source code aur build-related files rakhe jaate hain.

Typical path:

```text
/var/lib/jenkins/workspace/Java Application Automation/
```

Actual path Jenkins configuration aur job name ke according change ho sakta hai.

---

## 12. Directory Issue – pom.xml Not Found

Repository clone hone ke baad initial Maven build fail hua.

Reason: `pom.xml` repository ke root directory mein nahi tha. Java application ek subdirectory ke andar thi.

Maven ko correct directory se execute karna zaroori tha.

### Solution: dir()

```groovy
stage('Build') {
    steps {
        dir('3 Java Jenkins Docker app') {
            sh 'mvn clean package'
        }
    }
}
```

`dir()` Jenkins Pipeline step hai jo specified directory ko current working directory banata hai.

Iske andar execute hone wali commands us directory se run hoti hain.

### Correct Execution Flow

```text
Jenkins Workspace
       |
       v
Git Clone
       |
       v
Repository Root
       |
       v
Java Application Subdirectory
       |
       v
pom.xml Found
       |
       v
Maven Build
```

### Common Error

```text
The goal you specified requires a project to execute
but there is no POM in this directory
```

Possible cause:

- Wrong working directory
- `pom.xml` missing
- Repository checkout incomplete

Troubleshooting:

```bash
pwd
ls -la
find . -name pom.xml
```

Ye commands current directory aur Maven project file ka location identify karne mein help karti hain.

---

## 13. Automating Build, Test and Compile

### 13.1 Build Stage

```groovy
stage('Build') {
    steps {
        dir('3 Java Jenkins Docker app') {
            sh 'mvn clean package'
        }
    }
}
```

Purpose:

- Previous artifacts clean karna.
- Application compile karna.
- Tests execute karna.
- JAR package generate karna.

### 13.2 Test Stage

```groovy
stage('Test') {
    steps {
        dir('3 Java Jenkins Docker app') {
            sh 'mvn test'
        }
    }
}
```

Purpose:

- Unit test cases execute karna.
- Test failures detect karna.

### 13.3 Compile Stage

```groovy
stage('Compile') {
    steps {
        dir('3 Java Jenkins Docker app') {
            sh 'mvn compile'
        }
    }
}
```

Purpose:

- Main Java source code compile karna.
- `.class` files generate karna.

### Pipeline ka ab tak ka flow

```text
Clone Repository
       |
       v
Build Application
       |
       v
Run Unit Tests
       |
       v
Compile Application
```

Har stage ko add karne ke baad Jenkins build execute karke Console Output verify kiya gaya.

**Learning:** Jenkins pipeline stages sequentially execute hoti hain by default. Agar kisi stage ka step fail ho jata hai, to normal execution mein subsequent stages skip ho jaati hain.

---

## 14. Docker Image Build Through Jenkins

Ab application build ho chuki hai. Next step Jenkins se Docker image build karna hai.

```groovy
stage('Docker Image Build') {
    steps {
        dir('3 Java Jenkins Docker app') {
            sh 'docker build -t java-jenkins-docker:latest .'
        }
    }
}
```

Docker image build ke liye Jenkins executor ko Docker CLI aur Docker daemon tak required access chahiye.

### Docker Run Stage

```groovy
stage('Docker Run') {
    steps {
        dir('3 Java Jenkins Docker app') {
            sh 'docker run --rm java-jenkins-docker:latest'
        }
    }
}
```

Purpose:

- Newly created image se container start karna.
- Application execution verify karna.
- Expected output check karna.

---

## 15. Docker Permission Issue in Jenkins

Docker commands Jenkins pipeline mein execute karte waqt error mila:

```text
permission denied while trying to connect to the Docker daemon socket
```

### Reason

Jenkins service generally `jenkins` Linux user ke under run hoti hai.

Docker daemon socket ko access karne ke liye required permissions nahi hone par Jenkins Docker commands execute nahi kar paata.

### Basic Permission Model

Linux mein Docker group ke members ko Docker daemon socket access mil sakta hai.

Example diagnostic commands:

```bash
sudo systemctl status docker
ls -l /var/run/docker.sock
groups jenkins
```

### Group Membership Solution

```bash
sudo usermod -aG docker jenkins
```

Explanation:

- `usermod`: Existing user account modify karta hai.
- `-a`: Existing supplementary groups ko preserve karke add karta hai.
- `-G docker`: Docker group mein add karta hai.
- `jenkins`: Jenkins service user.

Uske baad:

```bash
sudo systemctl restart jenkins
```

Jenkins service restart karne se process nayi group membership ke saath start ho sakti hai.

Verify:

```bash
id jenkins
```

### Critical Security Clarification

Docker group access ko ordinary permission change samajhkar ignore nahi karna chahiye.

Docker daemon par control milna practically root-level privileges tak pahunch de sakta hai.

Production environment mein safer approaches consider karein:

- Dedicated Jenkins build agent
- Isolated Docker build environment
- Rootless Docker where appropriate
- BuildKit-based isolated build infrastructure
- Restricted credentials and executor permissions

Sirf permission error solve karne ke liye Jenkins ko unrestricted Docker access dena production security ke perspective se risky ho sakta hai.

### Legacy Builder Warning

Docker output mein legacy builder deprecation warning bhi aayi thi.

Modern Docker image builds ke liye BuildKit/Buildx recommended hai.

Verify:

```bash
docker buildx version
```

Buildx available hone par:

```bash
docker buildx build -t java-jenkins-docker:latest .
```

Buildx ka behavior aur image loading options build driver ke according differ kar sakte hain.

---

## 16. Docker Hub – Image Registry

Docker Hub ek container image registry hai.

Basic comparison:

| Platform | Purpose |
|---|---|
| GitHub | Source code repository |
| Docker Hub | Container image registry |

GitHub mein source code store hota hai.

Docker Hub mein built Docker images store aur distribute ki jaati hain.

Typical image naming format:

```text
<DOCKERHUB_USERNAME>/<IMAGE_NAME>:<TAG>
```

Example:

```text
myusername/java-app:v1
```

---

## 17. Docker Image Tagging

Docker Hub par image push karne se pehle image ko correct repository name aur tag dena hota hai.

Command:

```bash
docker tag \
  java-jenkins-docker:latest \
  myusername/java-app:v1
```

Explanation:

- First argument: Existing local image.
- Second argument: New repository name aur tag.

Jenkins stage:

```groovy
stage('Docker Image Tag') {
    steps {
        sh '''
            docker tag \
              java-jenkins-docker:latest \
              myusername/java-app:v1
        '''
    }
}
```

Verify:

```bash
docker images
```

Ab local machine par same image ke multiple tags visible ho sakte hain.

**Important:** Docker tag command image ko dobara build nahi karta. Ye existing image ko ek additional reference/name deta hai.

---

## 18. Docker Login

Docker Hub par image push karne se pehle authentication required hai.

Basic command ka conceptual form:

```bash
docker login -u <DOCKERHUB_USERNAME>
```

Interactive login password/token prompt kar sakta hai.

### Insecure Approach – Avoid in Production

```bash
docker login -u username -p password
```

Password command-line arguments mein expose ho sakta hai. Jenkins console logs, process information aur command history ke through secret leak hone ka risk hai.

### Recommended Jenkins Approach

Jenkins Credentials Store mein Docker Hub username aur access token/password securely configure karein.

Pipeline mein credentials binding ka example:

```groovy
stage('Docker Login') {
    steps {
        withCredentials([
            usernamePassword(
                credentialsId: 'dockerhub-credentials',
                usernameVariable: 'DOCKER_USER',
                passwordVariable: 'DOCKER_TOKEN'
            )
        ]) {
            sh '''
                echo "$DOCKER_TOKEN" |
                docker login -u "$DOCKER_USER" --password-stdin
            '''
        }
    }
}
```

Yahan:

- `credentialsId`: Jenkins mein configured credential identifier.
- `usernameVariable`: Username environment variable.
- `passwordVariable`: Token environment variable.
- `--password-stdin`: Password ko command-line argument ke bajaye standard input se pass karta hai.

Credentials ID ko apne Jenkins configuration ke according set karein.

**Security Rule:** Secrets ko Jenkinsfile mein hardcode nahi karna chahiye.

---

## 19. Docker Image Push

Image tag aur authentication complete hone ke baad image Docker Hub par push hoti hai.

Command:

```bash
docker push myusername/java-app:v1
```

Jenkins stage:

```groovy
stage('Docker Push') {
    steps {
        sh 'docker push myusername/java-app:v1'
    }
}
```

Expected result:

- Image registry par upload hogi.
- Docker Hub repository mein image visible hogi.
- `v1` tag available hoga.

### Verification

Docker Hub par:

1. Login karo.
2. Apni repository open karo.
3. Tags section check karo.
4. `v1` tag verify karo.

Local verification:

```bash
docker images
```

Remote image pull test:

```bash
docker pull myusername/java-app:v1
```

Isse confirm kar sakte hain ki image registry se retrieve ho rahi hai.

---

## 20. Jenkins Workspace Cleanup

Build complete hone ke baad workspace cleanup kiya ja sakta hai.

Jenkins ka `cleanWs()` step workspace files clean karta hai.

Example:

```groovy
post {
    always {
        cleanWs()
    }
}
```

### post block

`post` block pipeline ke completion par actions execute karne ke liye use hota hai.

### always

`always` ka meaning hai ki cleanup action pipeline success ya failure dono situations mein execute karne ki koshish karega.

### cleanWs()

Workspace cleanup step hai. Iske liye Jenkins Workspace Cleanup plugin required ho sakta hai.

**Important:** Cleanup ko normal build stage ke andar rakhne ke bajaye `post { always { ... } }` mein rakhna zyada suitable hai. Isse failure hone par bhi cleanup attempt hota hai.

---

## 21. Combined Declarative Pipeline – Conceptual Example

Neeche saare major steps ko ek pipeline mein combine kiya gaya hai.

Repository URL, directory, image name aur Jenkins credentials ID apne environment ke according replace karein.

```groovy
pipeline {
    agent any

    environment {
        APP_DIR = '3 Java Jenkins Docker app'
        LOCAL_IMAGE = 'java-jenkins-docker:latest'
        DOCKER_IMAGE = 'myusername/java-app:v1'
    }

    stages {

        stage('Clone Repository') {
            steps {
                git branch: 'main',
                    url: '<GITHUB_REPOSITORY_URL>'
            }
        }

        stage('Build') {
            steps {
                dir("${APP_DIR}") {
                    sh 'mvn clean package'
                }
            }
        }

        stage('Test') {
            steps {
                dir("${APP_DIR}") {
                    sh 'mvn test'
                }
            }
        }

        stage('Compile') {
            steps {
                dir("${APP_DIR}") {
                    sh 'mvn compile'
                }
            }
        }

        stage('Docker Image Build') {
            steps {
                dir("${APP_DIR}") {
                    sh "docker build -t ${LOCAL_IMAGE} ."
                }
            }
        }

        stage('Docker Run') {
            steps {
                sh "docker run --rm ${LOCAL_IMAGE}"
            }
        }

        stage('Docker Image Tag') {
            steps {
                sh "docker tag ${LOCAL_IMAGE} ${DOCKER_IMAGE}"
            }
        }

        stage('Docker Login') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-credentials',
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_TOKEN'
                    )
                ]) {
                    sh '''
                        echo "$DOCKER_TOKEN" |
                        docker login -u "$DOCKER_USER" --password-stdin
                    '''
                }
            }
        }

        stage('Docker Push') {
            steps {
                sh "docker push ${DOCKER_IMAGE}"
            }
        }
    }

    post {
        always {
            cleanWs()
        }
    }
}
```

### Important Implementation Notes

1. `APP_DIR` actual repository folder ke naam se match hona chahiye.
2. Jenkins executor par Java, Maven, Git aur Docker available hone chahiye.
3. Docker daemon access correctly configured hona chahiye.
4. Docker Hub credentials Jenkins Credentials Store mein configured hone chahiye.
5. `cleanWs()` ke liye required plugin available hona chahiye.
6. `mvn clean package` already compile aur test lifecycle execute karta hai. Separate stages learning demonstration ke liye hain.
7. Pipeline mein Docker image build aur push tabhi successful honge jab Dockerfile correct ho aur build context mein required JAR available ho.

---

## 22. Troubleshooting Guide

| Error | Possible Reason | Solution |
|---|---|---|
| `mvn: command not found` | Maven installed nahi hai | Maven install aur PATH verify karo |
| `No POM found` | Wrong directory | `dir()` se correct directory select karo |
| Git checkout failure | Incorrect URL/branch/credentials | Repository configuration verify karo |
| Docker command not found | Docker CLI missing | Jenkins executor par Docker install karo |
| Docker permission denied | Docker socket access missing | Service user aur Docker access investigate karo |
| Docker build fails | Dockerfile/build context issue | Dockerfile aur required files verify karo |
| Docker login fails | Incorrect credentials/token | Jenkins credentials verify karo |
| Docker push denied | Wrong repository/tag or insufficient access | Docker Hub repository permissions verify karo |
| Unit tests fail | Test assertion/application issue | Maven test output inspect karo |
| Workspace cleanup fails | Plugin/permission issue | Workspace Cleanup plugin aur permissions verify karo |

### Useful Debugging Commands

```bash
pwd
ls -la
find . -name pom.xml
java -version
mvn -version
docker --version
docker images
id jenkins
ls -l /var/run/docker.sock
sudo systemctl status jenkins
sudo systemctl status docker
```

---

## 23. Practical Checklist

### Local Setup

- [ ] Git repository clone ki
- [ ] Correct project directory open ki
- [ ] Java version verify ki
- [ ] Maven install aur verify kiya
- [ ] `mvn clean package` execute kiya
- [ ] `mvn test` execute kiya
- [ ] `mvn compile` execute kiya
- [ ] JAR file verify ki
- [ ] Java application locally run ki

### Docker

- [ ] Docker install aur verify kiya
- [ ] Dockerfile inspect ki
- [ ] Docker image build ki
- [ ] Docker image list mein verify ki
- [ ] Container run kiya
- [ ] Application output verify ki

### Jenkins

- [ ] Jenkins dashboard access kiya
- [ ] Pipeline job create ki
- [ ] Hello World pipeline execute ki
- [ ] GitHub checkout configure kiya
- [ ] Correct project directory select ki
- [ ] Maven build stage add ki
- [ ] Test stage add ki
- [ ] Compile stage add ki
- [ ] Docker build stage add ki
- [ ] Docker run stage add ki
- [ ] Docker permission issue investigate kiya

### Docker Hub

- [ ] Docker image tag ki
- [ ] Jenkins credentials configure kiye
- [ ] Docker login successful verify kiya
- [ ] Docker image push ki
- [ ] Docker Hub repository mein tag verify kiya

### Cleanup

- [ ] Workspace cleanup configure kiya
- [ ] `post { always { cleanWs() } }` verify kiya

---

## 24. Interview Questions and Answers

**Q1. What is the purpose of Jenkins Pipeline?**

Jenkins Pipeline defines an automated sequence of stages and steps used to build, test, package, and deploy applications.

**Q2. What is the difference between Pipeline Script and Pipeline Script from SCM?**

Pipeline Script is written directly in Jenkins UI, whereas Pipeline Script from SCM retrieves the pipeline definition from a source-code repository, usually through a Jenkinsfile.

**Q3. What is the purpose of `agent any`?**

It allows Jenkins to execute the pipeline on any eligible available agent.

**Q4. What is the purpose of `dir()` in Jenkins Pipeline?**

It changes the current working directory for the nested pipeline steps.

**Q5. Why did Maven fail after Git checkout?**

Because the `pom.xml` file was inside a subdirectory rather than the Jenkins workspace root.

**Q6. What is the difference between GitHub and Docker Hub?**

GitHub stores source code, whereas Docker Hub stores and distributes container images.

**Q7. What does `docker tag` do?**

It creates another reference for an existing Docker image with a specified repository name and tag.

**Q8. Why is Docker login required before Docker push?**

The registry needs to authenticate the user and verify permission to push the image.

**Q9. Why should passwords not be hardcoded in Jenkinsfile?**

Hardcoded secrets can leak through source code, logs, or configuration. Jenkins Credentials Store provides a safer way to manage secrets.

**Q10. What is `cleanWs()`?**

It is a Jenkins Pipeline step used to clean the current job workspace.

**Q11. What is the purpose of `post { always { ... } }`?**

It executes the configured post-build action regardless of whether the pipeline succeeds or fails.

**Q12. Why should Docker access for Jenkins be handled carefully?**

Docker daemon access can provide root-equivalent capabilities. Unrestricted access creates a security risk.

---

## 25. Quick Revision Cheat Sheet

| Command / Step | Purpose |
|---|---|
| `git clone` | Repository clone |
| `mvn clean` | Previous build artifacts remove |
| `mvn package` | Build and package |
| `mvn test` | Unit tests execute |
| `mvn compile` | Java source compile |
| `java -jar` | JAR application run |
| `docker build` | Docker image build |
| `docker images` | Local images list |
| `docker run --rm` | Container run and remove after exit |
| `docker tag` | Image tag/reference create |
| `docker login` | Registry authentication |
| `docker push` | Image registry par upload |
| `dir()` | Jenkins working directory change |
| `cleanWs()` | Jenkins workspace clean |

---

## 26. Final Mental Model

Is practical ka core concept ye hai:

- Developer source code GitHub mein maintain karta hai.
- Jenkins repository checkout karta hai.
- Maven application build aur test karta hai.
- Docker application ki image create karta hai.
- Jenkins image ko execute karke basic verification karta hai.
- Docker tag image ko registry-compatible name deta hai.
- Docker login registry authentication karta hai.
- Docker push image ko Docker Hub par publish karta hai.
- Workspace cleanup unnecessary build files remove karta hai.

**One-line summary:**

Jenkins Pipeline automates the complete process of checking out source code, building and testing a Java application, creating a Docker image, and publishing that image to a container registry.

---

## 27. Next Learning Checkpoint

Java-based Jenkins pipeline ke baad next practical milestone Python-based application ka CI/CD workflow hai.

Usse pehle ensure karo ki tum independently ye explain kar sako:

1. Jenkins workspace kya hota hai?
2. `agent any` ka actual meaning kya hai?
3. `dir()` ki zaroorat kyon padi?
4. Maven build aur test stages ka role kya hai?
5. Jenkins ko Docker daemon access kyon chahiye?
6. Docker image tag aur push mein kya difference hai?
7. Jenkins Credentials Store kyon important hai?
8. `post { always { cleanWs() } }` ka purpose kya hai?

**Mentor Checkpoint:** Sirf pipeline successful run karna sufficient nahi hai. Tumhe har stage ka input, output, failure reason aur responsibility samajhni chahiye. Tabhi tum apne real Java/Spring Boot project ke liye CI/CD pipeline independently design kar paoge.
