# Jenkins Environment Variables

## 1. Introduction

Environment Variables special variables hoti hain jinka use Jenkins Pipeline mein values ko store aur reuse karne ke liye kiya jata hai.

Examples:

- Project name
- Build number
- Workspace path
- Job name
- Docker image tag
- Deployment environment
- Credentials ke references

Maan lo hum ek Jenkins Pipeline bana rahe hain jo Docker image build aur deploy karti hai.

Agar project name, image tag aur environment ko har stage mein hardcode karenge, toh future mein changes karna difficult ho jayega.

Environment Variables use karne par values ko ek jagah define karke multiple stages mein reuse kar sakte hain.

---

## 2. What Is a Variable?

Variable ek named storage location hoti hai jisme hum koi value store karte hain.

Example:

```java
String projectName = "MiniShop";
int buildNumber = 10;
```

Yahan:

- `projectName` variable hai.
- `"MiniShop"` uski value hai.
- `buildNumber` variable hai.
- `10` uski value hai.

Agar project ka naam change karna hai, toh variable ki value change kar sakte hain.

**Important:** Variable ka matlab hamesha ye nahi hota ki uski value continuously change hoti rahegi. Variable ek named reference hai jise value assign ki ja sakti hai.

---

## 3. What Are Environment Variables in Jenkins?

Environment Variables Jenkins execution environment mein available key-value pairs hote hain.

Example:

```text
PROJECT_NAME = MiniShop
ENVIRONMENT  = development
DOCKER_TAG   = 1.0
```

Pipeline in values ko different stages mein access kar sakti hai.

### Basic Working

```text
        Jenkins Pipeline
               |
               v
       Environment Variables
               |
       -------------------
       |        |        |
       v        v        v
    Project   Build    Docker
     Name     Number    Tag
       |        |        |
       -------------------
               |
               v
       Multiple Pipeline Stages
```

### Example

```groovy
pipeline {
    agent any

    environment {
        PROJECT_NAME = 'MiniShop'
        ENVIRONMENT = 'development'
    }

    stages {
        stage('Build') {
            steps {
                echo "Project: ${env.PROJECT_NAME}"
            }
        }

        stage('Deploy') {
            steps {
                echo "Environment: ${env.ENVIRONMENT}"
            }
        }
    }
}
```

Yahan `PROJECT_NAME` aur `ENVIRONMENT` ko ek baar define kiya gaya hai aur dono stages mein reuse kiya gaya hai.

---

## 4. Why Do We Need Environment Variables?

### 4.1 Avoid Hardcoding

Without Environment Variables:

```groovy
stage('Build') {
    steps {
        echo 'Building MiniShop'
    }
}

stage('Test') {
    steps {
        echo 'Testing MiniShop'
    }
}

stage('Deploy') {
    steps {
        echo 'Deploying MiniShop'
    }
}
```

Agar project name change hota hai, toh multiple places par changes karne padenge.

With Environment Variables:

```groovy
environment {
    PROJECT_NAME = 'MiniShop'
}
```

Aur stages mein:

```groovy
echo "Building ${env.PROJECT_NAME}"
```

Ab project name ek jagah se manage ho sakta hai.

### 4.2 Reusability

Same Pipeline ko different environments mein reuse kar sakte hain.

Example:

```text
Development
     |
     v
Staging
     |
     v
Production
```

Environment variable ki value change karke deployment environment select kiya ja sakta hai.

### 4.3 Easy Maintenance

Agar Docker image ka tag change karna hai, toh ek variable update karna sufficient ho sakta hai.

```groovy
environment {
    IMAGE_NAME = 'minishop'
    IMAGE_TAG = '1.0'
}
```

### 4.4 Multiple Pipeline Stages

Environment Variables ko Pipeline ke multiple stages mein access kiya ja sakta hai, subject to their scope.

---

## 5. Built-in Jenkins Environment Variables

Jenkins kuch predefined environment variables provide karta hai.

Important built-in variables:

| Variable | Purpose |
|---|---|
| `BUILD_ID` | Current build ka identifier |
| `BUILD_NUMBER` | Current build ka build number |
| `JOB_NAME` | Jenkins job ka full name |
| `WORKSPACE` | Current job ka workspace directory |
| `BUILD_URL` | Current build ka URL |
| `JENKINS_URL` | Jenkins root URL, if configured |
| `NODE_NAME` | Current execution node ka name |
| `EXECUTOR_NUMBER` | Current node par executor number |
| `GIT_COMMIT` | Checked-out Git commit, if provided by SCM integration |

### 5.1 BUILD_ID

Current build ka unique identifier.

Example:

```groovy
echo "Build ID: ${env.BUILD_ID}"
```

### 5.2 BUILD_NUMBER

Current job ka build number.

Example:

```groovy
echo "Build Number: ${env.BUILD_NUMBER}"
```

Example output:

```text
Build Number: 15
```

Agar same Jenkins job dobara execute hoti hai, toh generally build number increment hota hai.

Note: `BUILD_ID` aur `BUILD_NUMBER` related hain, lekin unhe interchangeable assume nahi karna chahiye. `BUILD_NUMBER` specifically job ka incrementing build number hai.

### 5.3 JOB_NAME

Current Jenkins job ka naam.

Example:

```groovy
echo "Job Name: ${env.JOB_NAME}"
```

Possible output:

```text
Job Name: MiniShop-Pipeline
```

Folder ke andar job ho toh name mein folder path bhi include ho sakta hai.

### 5.4 WORKSPACE

Workspace wo directory hoti hai jahan Jenkins job apna source code checkout karke build-related operations perform karti hai.

Example:

```groovy
echo "Workspace: ${env.WORKSPACE}"
```

Possible output:

```text
/home/jenkins/workspace/MiniShop-Pipeline
```

Workspace path controller ya agent ke according different ho sakta hai.

**Important:** Agar Pipeline agent par execute ho rahi hai, toh workspace generally usi agent machine par hota hai.

### 5.5 BUILD_URL

Current build ka URL.

Example:

```groovy
echo "Build URL: ${env.BUILD_URL}"
```

Possible output:

```text
http://jenkins.example.com/job/MiniShop-Pipeline/15/
```

Is URL ko use karke specific build ka Jenkins page open kiya ja sakta hai.

---

## 6. How to Access Environment Variables?

Declarative Pipeline mein environment variables access karne ke liye `env` object use kar sakte hain.

Example:

```groovy
pipeline {
    agent any

    stages {
        stage('Environment Details') {
            steps {
                echo "Job Name: ${env.JOB_NAME}"
                echo "Build Number: ${env.BUILD_NUMBER}"
                echo "Workspace: ${env.WORKSPACE}"
                echo "Build URL: ${env.BUILD_URL}"
            }
        }
    }
}
```

Shell commands ke andar environment variables ko `$VARIABLE_NAME` syntax se access kar sakte hain.

Example:

```groovy
sh 'echo "Build Number: $BUILD_NUMBER"'
```

Groovy aur shell syntax ko confuse nahi karna hai:

| Context | Syntax |
|---|---|
| Groovy Pipeline | `${env.BUILD_NUMBER}` |
| Shell command | `$BUILD_NUMBER` |
| Shell command with braces | `${BUILD_NUMBER}` |

---

## 7. Custom Environment Variables

Jenkins Pipeline mein hum apne custom variables define kar sakte hain.

Declarative Pipeline mein `environment` block ka use hota hai.

Example:

```groovy
pipeline {
    agent any

    environment {
        PROJECT_NAME = 'MiniShop'
        ENVIRONMENT = 'development'
        DOCKER_IMAGE = 'minishop'
        IMAGE_TAG = '1.0'
    }

    stages {
        stage('Build') {
            steps {
                echo "Project: ${env.PROJECT_NAME}"
                echo "Environment: ${env.ENVIRONMENT}"
            }
        }

        stage('Docker Build') {
            steps {
                sh '''
                    docker build \
                        -t "$DOCKER_IMAGE:$IMAGE_TAG" .
                '''
            }
        }
    }
}
```

### Explanation

- `PROJECT_NAME`: Project identify karta hai.
- `ENVIRONMENT`: Deployment environment batata hai.
- `DOCKER_IMAGE`: Docker image ka naam.
- `IMAGE_TAG`: Docker image version.

---

## 8. Global vs Stage-Level Environment Variables

Jenkins Declarative Pipeline mein environment variables ko different scopes mein define kar sakte hain.

### 8.1 Pipeline-Level Environment Variables

Ye poori Pipeline ke stages mein available hote hain.

```groovy
pipeline {
    agent any

    environment {
        PROJECT_NAME = 'MiniShop'
    }

    stages {
        stage('Build') {
            steps {
                echo "${env.PROJECT_NAME}"
            }
        }

        stage('Test') {
            steps {
                echo "${env.PROJECT_NAME}"
            }
        }
    }
}
```

### 8.2 Stage-Level Environment Variables

Ye sirf particular stage ke andar available hote hain.

```groovy
pipeline {
    agent any

    stages {
        stage('Development') {
            environment {
                ENVIRONMENT = 'development'
            }

            steps {
                echo "Environment: ${env.ENVIRONMENT}"
            }
        }

        stage('Production') {
            environment {
                ENVIRONMENT = 'production'
            }

            steps {
                echo "Environment: ${env.ENVIRONMENT}"
            }
        }
    }
}
```

### Difference

| Pipeline-Level | Stage-Level |
|---|---|
| Entire Pipeline ke liye | Particular stage ke liye |
| Common values | Stage-specific values |
| Reusable configuration | Local configuration |

---

## 9. Environment Variables and Credentials

Environment Variables aur Jenkins Credential Manager ko combine karna production pipelines mein useful hai.

Lekin dono ka purpose different hai.

| Environment Variables | Credentials |
|---|---|
| Values ko store/reuse karne ka mechanism | Secrets ko securely store karne ka mechanism |
| Project name, paths, tags | Passwords, API keys, tokens |
| `environment` block | Credential Manager |
| `env.VARIABLE_NAME` | `credentials()` / `withCredentials` |

### Example: Credentials + Environment Variables

Maan lo hume Docker Hub par image push karni hai.

Credential Manager mein:

```text
Kind: Username with Password
ID: dockerhub-credentials
```

Pipeline:

```groovy
pipeline {
    agent any

    environment {
        DOCKER_IMAGE = 'minishop'
        IMAGE_TAG = '1.0'
    }

    stages {
        stage('Docker Build') {
            steps {
                sh '''
                    docker build \
                        -t "$DOCKER_IMAGE:$IMAGE_TAG" .
                '''
            }
        }

        stage('Docker Login') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-credentials',
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_PASSWORD'
                    )
                ]) {
                    sh '''
                        echo "$DOCKER_PASSWORD" | docker login \
                            --username "$DOCKER_USER" \
                            --password-stdin
                    '''
                }
            }
        }
    }
}
```

Is example mein:

- `DOCKER_IMAGE` aur `IMAGE_TAG` normal configuration values hain.
- `DOCKER_USER` aur `DOCKER_PASSWORD` Jenkins Credential Manager se aate hain.
- Password ko Jenkinsfile mein hardcode nahi kiya gaya.

Note: Ye example login tak limited hai. Actual image push karne ke liye `docker tag` aur `docker push` steps bhi add karne honge.

---

## 10. Important Technical Clarifications

### 10.1 Environment Variables Are Not Automatically Secure

Har environment variable secret nahi hota.

Example:

```text
PROJECT_NAME=MiniShop
BUILD_NUMBER=15
```

Ye normal configuration values hain.

Sensitive values ko Credential Manager mein store karna chahiye.

### 10.2 WORKSPACE Is Agent-Specific

Agar job alag-alag agents par execute hoti hai, toh workspace path bhi different ho sakta hai.

Isliye kisi fixed path ko assume nahi karna chahiye.

### 10.3 Environment Variable Scope Matters

Pipeline-level aur stage-level variables ka scope alag hota hai.

Stage-level variable ko doosre stage mein automatically available assume mat karo.

### 10.4 Jenkins Variables Are Not All Available Everywhere

Kuch variables Jenkins core provide karta hai, jabki kuch plugins ya SCM integrations provide karte hain.

Agar koi variable unavailable ho, toh uska empty value mil sakta hai.

### 10.5 Environment Variables Can Be Overridden

Jenkins Pipeline mein environment variables ko different scopes aur Pipeline steps ke through override kiya ja sakta hai.

Isliye same variable name ko multiple places par define karne se confusion ho sakta hai. Clear naming aur limited scope prefer karo.

---

## 11. Practical Demonstration Checklist

- [ ] Jenkins Declarative Pipeline mein `environment` block define karna.
- [ ] Custom `PROJECT_NAME` variable banana.
- [ ] `BUILD_NUMBER` access karna.
- [ ] `JOB_NAME` access karna.
- [ ] `WORKSPACE` access karna.
- [ ] `BUILD_URL` access karna.
- [ ] Shell command mein `$VARIABLE_NAME` use karna.
- [ ] Pipeline-level variables test karna.
- [ ] Stage-level variables test karna.
- [ ] Credential Manager ke saath environment variables combine karna.

---

## 12. Interview Questions and Answers

**Q1. What are environment variables in Jenkins?**

Environment variables are key-value pairs available during Jenkins job execution. They store reusable configuration values such as project names, build numbers, workspace paths, and deployment environments.

**Q2. What is the difference between BUILD_ID and BUILD_NUMBER?**

`BUILD_NUMBER` represents the incrementing build number of a Jenkins job. `BUILD_ID` represents the current build identifier. Their exact format can depend on the Jenkins version.

**Q3. What is JOB_NAME?**

`JOB_NAME` is a built-in environment variable that identifies the current Jenkins job, including its folder path when applicable.

**Q4. What is WORKSPACE?**

`WORKSPACE` identifies the directory where Jenkins checks out source code and performs build-related operations for the current job.

**Q5. What is BUILD_URL?**

`BUILD_URL` contains the URL of the current Jenkins build, provided Jenkins has a configured root URL.

**Q6. What is the purpose of the environment block?**

The Declarative Pipeline `environment` block defines environment variables at Pipeline or stage level.

**Q7. Are environment variables secure enough for storing passwords?**

Not by themselves. Sensitive information should be stored in Jenkins Credential Manager and exposed to Pipeline steps only when required.

---

## 13. Quick Revision Cheat Sheet

| Variable | Meaning |
|---|---|
| `BUILD_ID` | Current build identifier |
| `BUILD_NUMBER` | Build number |
| `JOB_NAME` | Job name |
| `WORKSPACE` | Workspace directory |
| `BUILD_URL` | Current build URL |
| `NODE_NAME` | Current execution node |
| `JENKINS_URL` | Jenkins root URL |
| `env.VARIABLE` | Groovy access |
| `$VARIABLE` | Shell access |
| `environment {}` | Define custom variables |

---

## 14. Final Mental Model

```text
          Jenkins Pipeline
                 |
                 v
       Environment Variables
                 |
       ---------------------
       |         |         |
       v         v         v
   Project    Build     Docker
    Name      Number     Tag
       |         |         |
       ---------------------
                 |
                 v
          Pipeline Stages
                 |
                 v
          Build / Test /
             Deploy
```

**Remember:**

Environment Variables Pipeline ko configurable aur reusable banati hain.

Credential Manager sensitive information ko securely manage karta hai.

Dono ko combine karne se secure aur maintainable Jenkins Pipelines banane mein help milti hai.
