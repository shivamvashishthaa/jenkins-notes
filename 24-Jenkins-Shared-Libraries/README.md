# Jenkins Shared Libraries – Introduction, Architecture & Best Practices

## 1. Shared Libraries Ki Need Kyun Hai?

Ab tak hum Jenkins pipelines mein kaafi functionality implement kar chuke hain:

- Environment Variables
- Jenkins Credentials
- Docker Build
- Docker Hub Authentication
- Docker Image Push
- Application Deployment
- GitHub Webhook Integration

Jaise-jaise pipeline mein features add hote hain, Jenkinsfile ka size bhi increase hota hai.

Example:

```groovy
pipeline {
    agent any

    environment {
        IMAGE_NAME = 'my-app'
        IMAGE_TAG = "v${BUILD_NUMBER}"
    }

    stages {
        stage('Build') {
            steps {
                sh 'docker build -t my-app .'
            }
        }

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
                        echo "$DOCKER_PASS" |
                        docker login -u "$DOCKER_USER" --password-stdin
                    '''
                }
            }
        }

        stage('Push') {
            steps {
                sh 'docker push my-app'
            }
        }
    }
}
```

Ab imagine karo ki organization mein 30 ya 50 microservices hain.

Har microservice ke Jenkinsfile mein same Docker login, build aur push logic likha hua hai.

Agar Docker authentication logic change karna pade, toh har Jenkinsfile update karna padega.

Ye approach maintain karna difficult ho jayega.

**Solution: Jenkins Shared Libraries.**

## 2. Shared Library Kya Hoti Hai?

Jenkins Shared Library reusable Groovy code ka collection hoti hai, jise multiple Jenkins pipelines mein reuse kiya ja sakta hai.

Simple definition:

**Shared Library = Common pipeline logic ko ek reusable library mein rakhna aur different Jenkinsfiles se call karna.**

Java analogy:

Normal Java code:

```java
public class DockerService {

    public void dockerLogin() {
        System.out.println("Docker Login");
    }

    public void dockerBuild() {
        System.out.println("Docker Build");
    }
}
```

Method reuse:

```java
DockerService dockerService = new DockerService();

dockerService.dockerLogin();
dockerService.dockerBuild();
```

Jenkins Shared Library mein bhi similar concept use hota hai, lekin implementation Groovy aur Jenkins Pipeline APIs ke through hoti hai.

## 3. Shared Libraries Ka Main Purpose

### 3.1 Code Reusability

Common pipeline logic ek baar define karo aur multiple Jenkinsfiles mein reuse karo.

Example:
- Docker login
- Docker build
- Docker push
- Maven build
- SonarQube analysis
- Deployment
- Notifications

### 3.2 Reduce Code Duplication

Agar 30 microservices same Docker authentication logic use kar rahe hain, toh us logic ko 30 Jenkinsfiles mein maintain karne ki zaroorat nahi.

Ek shared function create karke sabhi pipelines se call kar sakte hain.

### 3.3 Centralized Maintenance

Common logic mein change karna ho toh shared library mein change karo.

Lekin ek important point:

**Shared library update hone ka matlab ye nahi ki saari running pipelines ya Jenkinsfiles automatically naye code par switch ho jayengi.**

Library version resolution aur Jenkins configuration decide karte hain ki pipeline kaunsa version use karegi.

### 3.4 Standardization

Different teams aur projects ke liye common pipeline standards maintain kiye ja sakte hain.

Example:
- Same Docker login process.
- Same security checks.
- Same build conventions.
- Same deployment procedure.

### 3.5 Version Control

Shared Library ko GitHub, GitLab ya Bitbucket jaise Git repositories mein store kar sakte hain.

Isse:
- Code history maintain hoti hai.
- Changes track kar sakte hain.
- Previous versions access kar sakte hain.
- Required hone par older version par rollback kar sakte hain.

## 4. Shared Library Architecture

Recommended approach: Shared Library ko separate Git repository mein maintain karna.

Example:

```text
jenkins-shared-library/
│
├── vars/
│   ├── helloWorld.groovy
│   ├── dockerLogin.groovy
│   ├── dockerBuild.groovy
│   └── dockerPush.groovy
│
├── src/
│   └── com/
│       └── company/
│           └── JenkinsUtils.groovy
│
├── resources/
│   └── config/
│       └── deployment.yaml
│
└── README.md
```

### 4.1 vars/

Ye directory simple reusable pipeline steps aur global variables define karne ke liye use hoti hai.

Example:

```groovy
// vars/helloWorld.groovy

def call() {
    echo 'Hello World from Shared Library'
}
```

Yahan:
- `helloWorld.groovy` = Shared Library step ka naam.
- `def call()` = Is step ka default invocation method.
- `echo` = Jenkins Pipeline ka logging step.

Pipeline mein ise call kar sakte hain:

```groovy
helloWorld()
```

**Important:** `vars/` ke andar Groovy file ka naam generally pipeline step ke naam ke roop mein expose hota hai.

### 4.2 src/

Advanced Groovy classes aur reusable business logic ke liye use hota hai.

Example:

```groovy
// src/com/company/JenkinsUtils.groovy

package com.company

class JenkinsUtils {

    static String getApplicationName() {
        return 'FlashPortfolio'
    }
}
```

Pipeline mein class import karke use kar sakte hain.

```groovy
import com.company.JenkinsUtils

def appName = JenkinsUtils.getApplicationName()
```

`src/` code ko simple pipeline steps ke roop mein directly expose nahi karta. Iska use classes aur supporting code ke liye hota hai.

### 4.3 resources/

Non-Groovy resource files store karne ke liye use hota hai.

Examples:
- YAML templates
- Configuration templates
- Shell scripts
- Other static resources

In resources ko library ke resource-loading mechanism se access kiya ja sakta hai.

### 4.4 README.md

Library ke functions aur unke usage ko document karne ke liye.

Example:

```markdown
# Jenkins Shared Library

## helloWorld()

Purpose:
Prints a Hello World message.

Usage:
helloWorld()

## dockerLogin()

Purpose:
Authenticates with Docker Hub.

Required credentials:
docker-hub-credentials
```

## 5. Groovy Function Ka Basic Structure

Shared Library ke `vars/` folder mein function define karne ke liye `def` keyword use kar sakte hain.

Example:

```groovy
// vars/helloWorld.groovy

def call() {
    echo 'Hello World'
}
```

Yahan:

| Keyword | Meaning |
|---|---|
| `def` | Groovy method/property declaration |
| `call()` | Default method used when invoking the library step |
| `echo` | Jenkins pipeline logging step |

Agar function ko arguments dene hain:

```groovy
// vars/greetUser.groovy

def call(String name) {
    echo "Hello ${name}"
}
```

Pipeline:

```groovy
greetUser('Shivam')
```

Output:

```text
Hello Shivam
```

## 6. Jenkinsfile Mein Shared Library Kaise Use Hoti Hai?

Jenkins Shared Library ko Jenkins mein pehle configure karna hota hai.

Conceptually process:

1. Shared Library Git repository create karo.
2. Library ke andar `vars/`, `src/` aur optional `resources/` folders rakho.
3. Jenkins mein Manage Jenkins → System configuration ke through Global Pipeline Libraries configure karo.
4. Library ka naam, SCM source aur default version specify karo.
5. Jenkinsfile mein library import karo.
6. Required function call karo.

Example:

```groovy
@Library('jenkins-shared-library') _

pipeline {
    agent any

    stages {
        stage('Greeting') {
            steps {
                helloWorld()
            }
        }
    }
}
```

Yahan:
- `@Library` shared library load karta hai.
- `'jenkins-shared-library'` Jenkins configuration mein registered library ka naam hai.
- `_` library ko pipeline script mein load karne ke liye use hota hai.

Library configuration ke according Git branch, tag ya commit specify kiya ja sakta hai.

## 7. Shared Library Se Jenkinsfile Kaise Clean Hota Hai?

Suppose multiple projects mein Docker login ka same code hai.

### Without Shared Library

Har Jenkinsfile mein:

```groovy
withCredentials([
    usernamePassword(
        credentialsId: 'docker-hub-credentials',
        usernameVariable: 'DOCKER_USER',
        passwordVariable: 'DOCKER_PASS'
    )
]) {
    sh '''
        echo "$DOCKER_PASS" |
        docker login -u "$DOCKER_USER" --password-stdin
    '''
}
```

### With Shared Library

Shared Library:

```groovy
// vars/dockerLogin.groovy

def call() {
    withCredentials([
        usernamePassword(
            credentialsId: 'docker-hub-credentials',
            usernameVariable: 'DOCKER_USER',
            passwordVariable: 'DOCKER_PASS'
        )
    ]) {
        sh '''
            echo "$DOCKER_PASS" |
            docker login -u "$DOCKER_USER" --password-stdin
        '''
    }
}
```

Jenkinsfile:

```groovy
@Library('jenkins-shared-library') _

pipeline {
    agent any

    stages {
        stage('Docker Login') {
            steps {
                dockerLogin()
            }
        }
    }
}
```

Ab Jenkinsfile mein complete credential-handling logic repeat nahi karna padega.

**Security clarification:** Shared Library mein credential ID aur credential-handling logic rakhna acceptable hai, lekin actual password/token ko library ke Git repository mein store nahi karna chahiye. Secret Jenkins Credentials Store mein hi rehna chahiye.

## 8. Shared Libraries Best Practices

### 8.1 Keep Functions Small

Har function ka ek clear responsibility hona chahiye.

Bad approach:

Ek function mein checkout, build, test, Docker push aur deployment sab kuch implement kar dena.

Better approach:

```text
checkoutCode()
buildApplication()
runTests()
dockerLogin()
dockerBuild()
dockerPush()
deployApplication()
```

Isse maintenance aur debugging easy hoti hai.

### 8.2 Add Proper Logs

Functions mein meaningful logs add karo.

```groovy
def call() {
    echo 'Starting Docker build...'

    sh 'docker build -t my-app .'

    echo 'Docker build completed.'
}
```

Logs se Jenkins Console Output mein execution trace karna easy hota hai.

### 8.3 Use src/ for Advanced Code

Simple pipeline steps ke liye `vars/` use karo.

Advanced reusable Groovy classes aur supporting logic ke liye `src/` use karo.

### 8.4 Version Your Library

Shared Library ko version control mein maintain karo.

Example:

```text
main
v1.0
v1.1
v2.0
```

Jenkins pipeline mein version pin karna possible hai:

```groovy
@Library('jenkins-shared-library@v1.0') _
```

Isse pipeline known library version use kar sakti hai.

Production pipelines mein bina testing ke library version change karna avoid karo.

### 8.5 Maintain README Documentation

Har reusable function ke liye document karo:

- Function name.
- Purpose.
- Parameters.
- Required Jenkins credentials.
- Expected behavior.
- Example usage.
- Failure conditions.

## 9. Shared Libraries Ke Important Technical Points

### Point 1: Shared Library aur Jenkinsfile alag hain

Jenkinsfile pipeline orchestration define karta hai.

Shared Library reusable functionality provide karti hai.

### Point 2: Shared Library automatically har project mein apply nahi hoti

Jenkins ko library configure karni hoti hai aur pipeline ko use/import karna hota hai.

### Point 3: Centralized update ka matlab controlled rollout

Agar library ka `main` branch update hua aur pipeline latest `main` use kar rahi hai, toh next execution mein updated logic load ho sakti hai.

Lekin pinned tag/version use karne wali pipelines tab tak change nahi hongi jab tak unka selected version update na ho.

### Point 4: Shared Library bhi code hai

Isliye:
- Code review karo.
- Automated tests likho.
- Version tags maintain karo.
- Production rollout se pehle validate karo.
- Secrets aur credentials ko protect karo.

## 10. Interview Questions & Answers

**Q1. What are Jenkins Shared Libraries?**

Jenkins Shared Libraries are reusable Groovy code repositories that allow multiple Jenkins pipelines to share common pipeline logic and reduce code duplication.

**Q2. Why do we use Shared Libraries?**

They improve code reusability, maintainability, standardization and consistency across multiple Jenkins pipelines.

**Q3. What is the purpose of the vars directory?**

The `vars` directory contains reusable global pipeline steps, typically implemented using Groovy scripts with a `call()` method.

**Q4. What is the purpose of the src directory?**

The `src` directory contains reusable Groovy classes and supporting code, organized using package structures.

**Q5. Where can we store Jenkins Shared Libraries?**

They can be stored in Git-based repositories such as GitHub, GitLab or Bitbucket and configured in Jenkins.

**Q6. What is @Library in Jenkins?**

`@Library` is an annotation used to load a configured Jenkins Shared Library into a pipeline.

**Q7. Can Shared Libraries reduce Jenkinsfile size?**

Yes. Common logic can be moved into reusable functions, allowing Jenkinsfiles to focus on pipeline orchestration.

**Q8. How do you manage different Shared Library versions?**

We can use Git branches, tags or commits and configure pipelines to use a specific library version.

## 11. Practical Readiness Checklist

- [ ] Shared Library ka purpose understood.
- [ ] Java methods aur Groovy functions ka relation understood.
- [ ] Code reusability aur duplication problem understood.
- [ ] Separate Git repository approach understood.
- [ ] `vars/` directory understood.
- [ ] `src/` directory understood.
- [ ] `resources/` directory understood.
- [ ] `def call()` understood.
- [ ] `@Library` annotation understood.
- [ ] Versioning aur README best practices understood.
- [ ] Jenkins Credentials aur Shared Library ka difference understood.

## 12. Quick Revision Cheat Sheet

| Component | Purpose |
|---|---|
| Shared Library | Reusable Jenkins pipeline logic |
| Groovy | Shared Library implementation language |
| `vars/` | Global pipeline steps |
| `src/` | Groovy classes and supporting code |
| `resources/` | Static resource files |
| `def call()` | Default method for a reusable pipeline step |
| `@Library` | Loads a configured Shared Library |
| Git | Version control |
| README.md | Function documentation |

## 13. Final Mental Model

Java mein common functionality ko method/class mein extract karke reuse karte hain.

Jenkins mein bhi same engineering principle apply hota hai:

```text
             Shared Library
                   |
          +--------+--------+
          |        |        |
          v        v        v
       Project A Project B Project C
          |        |        |
          v        v        v
       Jenkins  Jenkins  Jenkins
       Pipeline Pipeline Pipeline
```

Common pipeline logic ek jagah maintain hota hai aur multiple Jenkinsfiles use kar sakte hain.

**Final takeaway: Shared Libraries Jenkins pipeline ko reusable, modular, standardized aur maintainable banati hain.**
