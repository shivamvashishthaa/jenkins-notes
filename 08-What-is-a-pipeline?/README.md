# Jenkins Pipelines – Introduction

## 1. What is a Jenkins Pipeline?

Jenkins Pipeline automated processes ka ek collection hai, jiska use application ko **Build, Test aur Deploy** karne ke liye kiya jata hai.

Pipeline ko ek recipe ki tarah samajh sakte hain.

Jaise ek dish prepare karne ke liye multiple steps hote hain:

1. Vegetables chop karna.
2. Unhe fry karna.
3. Dish serve karna.

Waise hi Jenkins Pipeline mein bhi multiple stages aur steps hote hain, jo define karte hain ki application ke saath kya-kya operations perform hone chahiye.

### Simple definition

**Jenkins Pipeline is a set of automated processes used to build, test and deploy an application.**

Pipeline CI/CD implement karne mein help karti hai.

### Pipeline ka basic flow

```text
Developer writes code
        |
        v
    Build Stage
        |
        v
     Test Stage
        |
        v
    Deploy Stage
        |
        v
 Application Deployed
```

Pipeline ko Jenkins UI mein configure kiya ja sakta hai ya code ke through define kiya ja sakta hai.

Code-based pipeline ko generally `Jenkinsfile` mein store kiya jata hai.

---

## 2. Why Use Jenkins Pipelines?

Jenkins mein Freestyle Projects available hain, lekin complex automation ke liye Pipeline zyada useful hoti hai.

Pipeline use karne ke important reasons:

### 2.1 Automation

Build, testing aur deployment jaise repetitive tasks automatically execute ho sakte hain.

Developer ko har baar manually commands execute karne ki zarurat nahi hoti.

### 2.2 Consistency and Repeatability

Pipeline mein steps predefined hote hain.

Isliye har execution mein same defined process follow hota hai.

Example:

```text
Build
  |
  v
Unit Tests
  |
  v
Integration Tests
  |
  v
Docker Build
  |
  v
Deployment
```

Agar pipeline correctly configured hai, toh har run mein ye defined sequence follow hoga.

### 2.3 Version Control

Pipeline configuration ko `Jenkinsfile` ke through Git repository mein store kar sakte hain.

Iska benefit:

- Pipeline configuration ka history maintain hota hai.
- Changes track kiye ja sakte hain.
- Previous stable version par rollback kar sakte hain.
- Team members same pipeline definition access kar sakte hain.

### 2.4 Complex Workflows

Application build aur deployment ke multiple operations ko ek hi pipeline mein define kar sakte hain.

For example:

- Git se source code checkout karna.
- Maven dependencies resolve karna.
- Application compile karna.
- Unit aur integration tests run karna.
- Docker image build karna.
- Image registry mein push karna.
- Application deploy karna.

---

## 3. Types of Jenkins Pipeline

Jenkins Pipeline ki do main classifications hain:

1. Declarative Pipeline
2. Scripted Pipeline

### 3.1 Declarative Pipeline

Declarative Pipeline ek structured aur predefined syntax follow karti hai.

Ye beginners ke liye comparatively easy hai aur most recommended approach hai.

Basic structure:

```groovy
pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                echo 'Building application'
            }
        }

        stage('Test') {
            steps {
                echo 'Testing application'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying application'
            }
        }
    }
}
```

#### Explanation

**pipeline**

Pipeline definition ka starting block hai.

**agent any**

Jenkins ko batata hai ki pipeline kisi bhi available Jenkins agent par execute ho sakti hai.

**stages**

Is block ke andar pipeline ke different stages define hote hain.

**stage('Build')**

Ek individual stage define karta hai.

**steps**

Stage ke andar execute hone wale actual operations define karta hai.

**echo**

Jenkins console mein message print karta hai.

### Execution Flow

```text
pipeline
   |
   v
 agent any
   |
   v
 stages
   |
   +---- Build
   |       |
   |       v
   |      steps
   |
   +---- Test
   |       |
   |       v
   |      steps
   |
   +---- Deploy
           |
           v
          steps
```

---

### 3.2 Scripted Pipeline

Scripted Pipeline Groovy programming language par based hoti hai.

Ye Declarative Pipeline ke comparison mein zyada flexibility provide karti hai.

Basic structure:

```groovy
node {
    stage('Build') {
        echo 'Building application'
    }

    stage('Test') {
        echo 'Testing application'
    }

    stage('Deploy') {
        echo 'Deploying application'
    }
}
```

#### Explanation

**node**

Jenkins ko batata hai ki pipeline kisi available execution node par run hogi.

**stage()**

Pipeline ke individual stages define karta hai.

**echo**

Console mein message print karta hai.

Scripted Pipeline mein Groovy programming constructs use kar sakte hain, jaise:

- Variables
- Loops
- Conditional statements
- Functions
- Exception handling

Example:

```groovy
node {
    def environment = 'production'

    stage('Build') {
        echo 'Building application'
    }

    stage('Deploy') {
        if (environment == 'production') {
            echo 'Deploying to production'
        } else {
            echo 'Deploying to development'
        }
    }
}
```

Is example mein condition ke basis par deployment message select hota hai.

---

## 4. Declarative vs Scripted Pipeline

| Feature | Declarative | Scripted |
|---|---|---|
| Syntax | Structured, predefined | Groovy-based |
| Learning curve | Easier | Comparatively difficult |
| Flexibility | Structured flexibility | More flexibility |
| Conditions and loops | Supported through defined syntax and script blocks | Native Groovy constructs |
| Readability | Generally easier | Complex workflows mein harder ho sakti hai |
| Recommended usage | Most common pipeline workflows | Advanced custom logic |

### Declarative Pipeline kab use karein?

Jab pipeline ka workflow predictable aur structured ho.

Example:

```text
Checkout
   |
   v
Build
   |
   v
Test
   |
   v
Docker Build
   |
   v
Deploy
```

### Scripted Pipeline kab use karein?

Jab complex programming logic, dynamic decisions aur custom workflow control ki zarurat ho.

Example:

- Multiple conditions.
- Dynamic loops.
- Complex error handling.
- Custom execution logic.

**Important:** Scripted Pipeline automatically better ya faster nahi hoti. Most regular CI/CD workflows ke liye Declarative Pipeline ek achha default choice hai.

### Important clarification

Declarative Pipeline mein syntax validation generally pipeline execution start hone se pehle hoti hai. Scripted Pipeline mein Groovy syntax aur runtime errors execution ke dauran bhi saamne aa sakte hain.

Dono pipelines mein syntax errors aur runtime errors possible hain. Error kab detect hoga, ye error ke type aur location par depend karta hai.

---

## 5. Understanding Pipeline Stages

Pipeline ko multiple stages mein divide kiya jata hai.

Har stage ek specific responsibility perform karta hai.

Common CI/CD stages:

### 5.1 Build Stage

Build stage mein application ko compile kiya jata hai aur required dependencies resolve ki jati hain.

Java Maven application ke example mein:

```bash
mvn clean package
```

Is command ka purpose:

- `clean`: Previous build output remove karta hai.
- `package`: Application compile aur package karke JAR/WAR generate karta hai.

### 5.2 Test Stage

Test stage mein application ke tests execute hote hain.

Example:

```bash
mvn test
```

Ismein unit tests execute hote hain.

Integration tests bhi pipeline mein configure kiye ja sakte hain.

### 5.3 Deploy Stage

Deploy stage mein application ko target environment tak pahunchaya jata hai.

Docker-based application ke example mein:

1. Docker image build karna.
2. Image ko container registry mein push karna.
3. Target environment mein image deploy karna.

Example flow:

```text
Build Application
       |
       v
Run Tests
       |
       v
Build Docker Image
       |
       v
Push Image to Registry
       |
       v
Deploy Application
```

**Important:** Docker image ko registry mein push karna aur application ko server/Kubernetes par deploy karna do different operations hain.

---

## 6. Benefits of Jenkins Pipeline

### 6.1 Pipeline as Code

Pipeline configuration ko `Jenkinsfile` mein define karke Git repository mein store kar sakte hain.

Benefits:

- Version control.
- Change history.
- Rollback.
- Code review.
- Team collaboration.

### 6.2 Reusable and Shareable

Jenkinsfile repository mein stored hoti hai.

Repository access rakhne wale team members pipeline definition ko read aur maintain kar sakte hain.

### 6.3 Integration with Other Tools

Jenkins plugins aur integrations ke through multiple tools ke saath kaam kar sakta hai.

Examples:

- Git / GitHub – Source code management.
- Maven – Java build automation.
- Docker – Container image creation.
- Kubernetes – Container orchestration.
- Email Extension – Notifications.

### 6.4 Error Handling and Notifications

Pipeline execution ke dauran koi stage fail hota hai, toh Jenkins build status ko failure mark kar sakta hai.

Notifications configure karke team ko failure ke baare mein inform kiya ja sakta hai.

Example:

```text
Build
  |
  v
Test
  |
  v
Test Failed
  |
  v
Pipeline Failed
  |
  v
Email Notification
```

---

## 7. Real-World CI/CD Flow

Ek typical CI/CD workflow kuch is tarah hota hai:

```text
Developer
    |
    v
Commit Code to GitHub
    |
    v
GitHub Webhook
    |
    v
Jenkins Pipeline Triggered
    |
    v
Checkout Source Code
    |
    v
Build Application
    |
    v
Run Test Cases
    |
    v
Build Docker Image
    |
    v
Push Image to Registry
    |
    v
Deploy to Environment
    |
    v
Application Running
```

### Step-by-step explanation

**Step 1: Developer commits code**

Developer apna code GitHub repository mein push karta hai.

**Step 2: GitHub Webhook**

GitHub webhook configured hone par repository event Jenkins ko notify kar sakta hai.

**Step 3: Jenkins Pipeline Trigger**

Jenkins notification receive karke configured pipeline trigger karta hai.

**Step 4: Build**

Jenkins source code checkout karta hai aur application build karta hai.

**Step 5: Test**

Automated test cases execute hote hain.

Agar required tests fail hote hain, toh pipeline ko failure mark kiya ja sakta hai.

**Step 6: Docker Image**

Application ki Docker image build hoti hai.

**Step 7: Push to Registry**

Docker image ko Docker Hub ya kisi doosri container registry mein push kiya jata hai.

**Step 8: Deployment**

Image ko target environment, jaise Kubernetes cluster, mein deploy kiya jata hai.

### GitHub Webhook kya hai?

Webhook ek notification mechanism hai.

Jab repository mein configured event occur hota hai, jaise code push, GitHub configured endpoint ko HTTP request bhej sakta hai.

Jenkins webhook receive karke pipeline trigger kar sakta hai.

**Webhook vs Poll SCM**

| Webhook | Poll SCM |
|---|---|
| Repository event par notification bhejta hai | Jenkins periodically repository check karta hai |
| Event-driven approach | Scheduled checking |
| Jenkins ko webhook endpoint reachable hona chahiye | Jenkins ko repository access chahiye |

Webhook automatic deployment ki guarantee nahi deta. Deployment tabhi hoga jab pipeline mein deployment stage configured ho aur required conditions pass hon.

---

## 8. Freestyle Project vs Pipeline

| Feature | Freestyle Project | Pipeline |
|---|---|---|
| Configuration | Jenkins UI | UI ya Jenkinsfile |
| Version Control | Configuration ko separately manage karna padta hai | Jenkinsfile Git mein store kar sakte hain |
| Complex Workflow | Manage karna comparatively difficult | Multiple stages define karna easier |
| Reusability | Comparatively limited | Shared libraries aur code-based definitions |
| Maintenance | UI configuration par dependent | Code review aur version history possible |
| Production CI/CD | Simple jobs ke liye useful | Complex CI/CD workflows ke liye preferred |

### Important Mentor Note

Freestyle Project useless nahi hai.

Simple jobs aur basic automation ke liye Freestyle useful hai.

Lekin production-grade CI/CD workflows mein Pipeline zyada maintainable aur scalable approach provide karti hai.

---

## 9. Interview Questions and Answers

### Q1. What is Jenkins Pipeline?

Jenkins Pipeline is a set of automated processes used to build, test, and deploy applications. It helps implement CI/CD workflows.

### Q2. What is Jenkinsfile?

Jenkinsfile is a text file that contains the definition of a Jenkins Pipeline. It is generally stored in the source code repository and supports Pipeline as Code.

### Q3. What are the two main types of Jenkins Pipeline?

1. Declarative Pipeline.
2. Scripted Pipeline.

### Q4. What is the difference between Declarative and Scripted Pipeline?

Declarative Pipeline follows a structured syntax and is easier to read and maintain. Scripted Pipeline uses Groovy and provides greater programming flexibility.

### Q5. What is a stage in Jenkins Pipeline?

A stage represents a logical phase of pipeline execution, such as Build, Test, or Deploy.

### Q6. What is the purpose of the steps block?

The `steps` block contains the actual commands or operations executed inside a Declarative Pipeline stage.

### Q7. What is the purpose of agent any?

It allows Jenkins to execute the pipeline on any available eligible agent.

### Q8. Why is Pipeline as Code useful?

It allows pipeline configuration to be stored in Git, reviewed, versioned, shared, and rolled back.

### Q9. What is a GitHub Webhook?

A GitHub Webhook sends an HTTP notification to a configured endpoint when a specified repository event occurs. Jenkins can use it to trigger a pipeline.

### Q10. Can a Jenkins Pipeline stop when a test fails?

Yes. By default, a failed command or step can fail the stage and stop subsequent normal execution, depending on the pipeline configuration and error handling.

---

## 10. Practical Checklist

- [ ] Jenkins Pipeline ka meaning understand karna.
- [ ] Pipeline aur Freestyle Project ka difference samajhna.
- [ ] Declarative Pipeline ka structure understand karna.
- [ ] Scripted Pipeline ka structure understand karna.
- [ ] Declarative vs Scripted comparison.
- [ ] `pipeline`, `agent`, `stages`, `stage`, `steps` samajhna.
- [ ] Build, Test aur Deploy stages understand karna.
- [ ] Jenkinsfile ka purpose samajhna.
- [ ] Pipeline as Code ke benefits.
- [ ] GitHub Webhook ka working.
- [ ] Real-world CI/CD flow understand karna.

---

## 11. Quick Revision Cheat Sheet

| Term | Meaning |
|---|---|
| Pipeline | Automated build, test, deploy workflow |
| Jenkinsfile | Pipeline definition file |
| Pipeline as Code | Pipeline ko code ke form mein maintain karna |
| Declarative | Structured pipeline syntax |
| Scripted | Groovy-based flexible pipeline |
| Agent | Execution environment |
| Stage | Logical phase of pipeline |
| Steps | Stage ke andar actual operations |
| Build | Application compile/package |
| Test | Automated tests execute karna |
| Deploy | Application ko target environment mein release karna |
| Webhook | Event-based notification |
| Registry | Docker images store karne ki jagah |

---

## 12. Final Mental Model

Jenkins Pipeline ko ek automated workflow ki tarah samjho.

```text
                 Jenkins Pipeline
                         |
          +--------------+--------------+
          |              |              |
          v              v              v
        Build           Test          Deploy
          |              |              |
          v              v              v
      Compile Code    Run Tests     Release App
          |              |              |
          +--------------+--------------+
                         |
                         v
                  CI/CD Automation
```

Yaad rakhna:

- Pipeline = Complete automated workflow.
- Stage = Workflow ka logical phase.
- Steps = Actual commands/operations.
- Jenkinsfile = Pipeline configuration as code.
- Declarative = Structured approach.
- Scripted = Groovy-based flexible approach.

**Next learning checkpoint:** Declarative vs Scripted Pipeline ka detailed comparison aur dono ka practical implementation. Pehle syntax aur working clear karenge, uske baad actual Jenkins Pipeline execute karenge.
