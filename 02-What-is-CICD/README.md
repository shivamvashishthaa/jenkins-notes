# Understanding CI/CD (Continuous Integration, Delivery & Deployment)

## 1. Introduction to CI/CD

CI/CD ka full form hai:

- **CI:** Continuous Integration
- **CD:** Continuous Delivery / Continuous Deployment

Jenkins ek automation server hai jo primarily CI/CD workflows implement karne ke liye use hota hai.

Jenkins start karne se pehle CI/CD samajhna important hai, kyunki Jenkins ka major purpose software development aur deployment process ko automate karna hai.

### CI/CD ka main purpose

- Developers ke code changes ko frequently integrate karna.
- Automated builds aur tests execute karna.
- Software ko release-ready state mein maintain karna.
- Software deployment process automate karna.

---

## 2. What is Continuous Integration (CI)?

**Continuous Integration ek software engineering practice hai jisme multiple developers apne code changes ko frequently ek shared repository ya integration branch mein merge karte hain.**

Iske baad automated build aur test processes execute hote hain.

### 2.1 Example: Multiple Developers Working on GitHub

Suppose ek project mein multiple developers kaam kar rahe hain:

```text
                 GitHub Repository
                        |
          +-------------+-------------+
          |             |             |
       Branch A      Branch B      Branch C
       Developer 1   Developer 2   Developer 3
          |             |             |
          +-------------+-------------+
                        |
                 Integration Branch
                    (develop)
                        |
                 Automated Tests
                        |
                  Test Results
```

Workflow:

1. Multiple developers apni respective feature branches par kaam karte hain.
2. Developers apne code changes Git repository mein push karte hain.
3. Developer apne changes ko integration branch mein merge karta hai.
4. Merge hone ke baad Jenkins automatically trigger ho sakta hai.
5. Jenkins automated build aur test suites execute karta hai.
6. Build aur test results developers ko milte hain.

### 2.2 CI mein Jenkins ki Responsibility

Yahan ek important distinction samajhna zaroori hai.

**Jenkins kya karta hai?**

- Code changes ke baad pipeline trigger karta hai.
- Application build karta hai.
- Automated test cases execute karta hai.
- Build aur test results report karta hai.

**Jenkins kya nahi karta (is explained workflow mein)?**

- Developers ke liye automatically merge conflicts resolve nahi karta.
- Developers ki jagah code merge decisions nahi leta.
- Code conflicts manually resolve nahi karta.

Merge aur merge-conflict resolution developers ki responsibility hai.

Developers Git commands ya merge tools ka use karke conflicts resolve karte hain.

### 2.3 CI ka Main Objective

Har code integration ke baad automatically verify karna ki:

- Code compile ho raha hai ya nahi.
- Unit tests pass ho rahe hain ya nahi.
- Integration-related issues to nahi hain.
- Existing functionality break to nahi hui.

**Mental Model:**

CI = Frequently integrate code + Automated build + Automated testing.

---

## 3. Continuous Delivery vs Continuous Deployment

CD ke do important approaches hain:

1. Continuous Delivery
2. Continuous Deployment

Dono ka objective software ko deployment-ready banana hai, lekin deployment execute karne ke process mein difference hai.

### 3.1 Continuous Delivery

**Continuous Delivery ek approach hai jisme software ko har successful build aur testing ke baad release-ready state mein maintain kiya jata hai.**

Is process mein production deployment ke liye human approval ya manual trigger required hota hai.

Workflow:

```text
Code Push
    |
    v
Automated Build
    |
    v
Automated Tests
    |
    v
Build Artifact
    |
    v
Artifact Repository
    |
    v
Manual Approval / Trigger
    |
    v
Production Deployment
```

Example:

- Developer code push karta hai.
- Jenkins build aur tests execute karta hai.
- Docker image create hoti hai.
- Image registry mein push hoti hai.
- Pipeline production deployment ke liye wait karti hai.
- Authorized person manually deployment approve karta hai.

**Important:** Continuous Delivery mein application automatically release-ready hoti hai, lekin production deployment ke liye manual intervention hota hai.

### 3.2 Continuous Deployment

**Continuous Deployment ek approach hai jisme successful build aur testing ke baad code automatically target environment, jaise production, mein deploy ho jata hai.**

Ismein production deployment ke liye manual approval required nahi hota.

Workflow:

```text
Code Push
    |
    v
Automated Build
    |
    v
Automated Tests
    |
    v
Build Artifact
    |
    v
Artifact Repository
    |
    v
Automatic Deployment
    |
    v
Production Environment
```

Example:

- Developer code push karta hai.
- Jenkins build aur tests execute karta hai.
- Docker image create hoti hai.
- Image registry mein push hoti hai.
- Pipeline automatically deployment execute karti hai.

### 3.3 Continuous Delivery vs Continuous Deployment

| Feature | Continuous Delivery | Continuous Deployment |
|---|---|---|
| Automated Build | Yes | Yes |
| Automated Testing | Yes | Yes |
| Release-ready Artifact | Yes | Yes |
| Production Deployment | Manual approval/trigger | Automatic |
| Human Intervention | Deployment approval ke liye | Normal deployment flow mein nahi |

**Remember:**

- Continuous Delivery = Ready to deploy.
- Continuous Deployment = Automatically deployed.

---

## 4. Where Does CI/CD Fit in SDLC?

SDLC ka full form hai **Software Development Life Cycle**.

CI/CD software development lifecycle ke development, testing, build aur deployment phases ko automate karne mein help karta hai.

### 4.1 Overall SDLC Pipeline

```text
       Developer Writes Code
                |
                v
       Push Code to Git
                |
                v
        Code Integration
                |
                v
          Code Compilation
                |
                v
          Unit Testing
                |
                v
        Integration Testing
                |
                v
          Regression Testing
                |
                v
          Build Package
                |
                v
         Create Docker Image
                |
                v
       Push to Image Registry
                |
                v
       Delivery / Deployment
                |
                v
          Target Environment
```

### 4.2 Different Testing Stages

CI/CD pipeline mein different types ke automated tests execute ho sakte hain.

#### A. Unit Testing

Unit testing mein individual methods, classes ya modules ko independently test kiya jata hai.

Example:

```java
@Test
void shouldCalculateTotalPrice() {
    int price = 100;
    int quantity = 2;

    int total = price * quantity;

    assertEquals(200, total);
}
```

Purpose:

- Individual functionality verify karna.
- Method-level bugs identify karna.
- Code changes ke baad functionality verify karna.

#### B. Integration Testing

Integration testing mein multiple components ko combine karke test kiya jata hai.

Example:

```text
Order Service
      |
      v
Payment Service
      |
      v
Database
```

Check kiya jata hai ki different components ek saath correctly work kar rahe hain ya nahi.

#### C. Regression Testing

Regression testing verify karti hai ki naye code changes ki wajah se existing functionality break to nahi hui.

Example:

Suppose humne Order Service mein discount functionality add ki.

Regression testing verify karegi ki:

- Existing order creation work kar raha hai.
- Payment functionality work kar rahi hai.
- Existing order calculation break nahi hui.

#### D. User Acceptance Testing (UAT)

UAT mein verify kiya jata hai ki application business requirements aur user expectations ko satisfy karti hai ya nahi.

Usually business users ya authorized stakeholders is testing ko perform karte hain.

**Note:** Har CI pipeline mein ye saare test types mandatory nahi hote. Testing strategy project ki requirements par depend karti hai.

---

## 5. Build Package and Docker Image

Jab required build aur tests successfully complete ho jate hain, tab application ka deployable package create kiya jata hai.

Example:

```text
Source Code
     |
     v
Maven Build
     |
     v
Application JAR
     |
     v
Docker Build
     |
     v
Docker Image
```

Example Maven command:

```bash
mvn clean package
```

Is command se Maven project clean karke application package create karta hai.

Example Docker command:

```bash
docker build -t my-app:1.0 .
```

Ye Dockerfile ke basis par Docker image create karta hai.

---

## 6. Artifact Repository / Docker Registry

Docker image create hone ke baad usse kisi image registry ya artifact repository mein push kiya ja sakta hai.

Examples:

- Docker Hub
- Google Artifact Registry
- Local Docker Registry

Example workflow:

```text
       Docker Image
             |
             v
       Docker Registry
             |
      +------+------+
      |             |
      v             v
   Delivery     Deployment
      |             |
 Manual Approval    |
      |             |
      v             v
 Production      Production
```

Registry ka purpose build artifacts ko store karna aur deployment environments ko available karana hai.

---

## 7. Continuous Delivery vs Deployment in Jenkins

Jenkins pipeline mein dono approaches implement ki ja sakti hain.

### Continuous Delivery Example

```text
Git Push
   |
   v
Jenkins Pipeline
   |
   v
Build + Test
   |
   v
Docker Image
   |
   v
Push to Registry
   |
   v
Manual Approval
   |
   v
Deploy to Kubernetes
```

Yahan Jenkins deployment se pehle manual approval ka wait karega.

### Continuous Deployment Example

```text
Git Push
   |
   v
Jenkins Pipeline
   |
   v
Build + Test
   |
   v
Docker Image
   |
   v
Push to Registry
   |
   v
Automatic Deployment
   |
   v
Kubernetes
```

Yahan successful pipeline ke baad deployment automatically execute hoga.

---

## 8. Jenkins, Docker and Kubernetes: Different Responsibilities

In teeno technologies ki responsibility alag hai.

| Technology | Main Responsibility |
|---|---|
| Jenkins | CI/CD automation |
| Docker | Application containerization |
| Kubernetes | Container orchestration and management |

Example:

```text
Developer
    |
    v
Git Repository
    |
    v
Jenkins
    |
    +---- Build Application
    |
    +---- Run Tests
    |
    +---- Create Docker Image
    |
    +---- Push Image to Registry
    |
    v
Kubernetes
    |
    v
Application Deployment
```

Jenkins pipeline ko automate karta hai, Docker application ko container image mein package karta hai aur Kubernetes containers ko manage karta hai.

---

## 9. Important Interview Questions

### Q1. What is Continuous Integration?

Continuous Integration is a software development practice where developers frequently integrate their code changes into a shared repository, followed by automated builds and tests to detect integration issues early.

### Q2. What is Continuous Delivery?

Continuous Delivery is a software development practice in which every successful code change is automatically built, tested, and prepared for release. Production deployment generally requires manual approval.

### Q3. What is Continuous Deployment?

Continuous Deployment is a practice in which every code change that passes the required automated checks is automatically deployed to the target environment, including production.

### Q4. What is the difference between Continuous Delivery and Continuous Deployment?

In Continuous Delivery, the application is always kept ready for deployment, but production deployment requires manual approval.

In Continuous Deployment, successful changes are automatically deployed to production without manual deployment approval.

### Q5. Does Jenkins resolve Git merge conflicts?

No. Developers are responsible for resolving merge conflicts. Jenkins can trigger builds and tests after code changes are integrated.

### Q6. What is the role of Jenkins in CI/CD?

Jenkins automates tasks such as:

- Source code checkout.
- Application compilation and build.
- Automated testing.
- Docker image creation.
- Artifact publishing.
- Application deployment.

### Q7. What is the purpose of an Artifact Repository?

An artifact repository stores build outputs such as JAR files and Docker images so that they can be versioned, retrieved and deployed across environments.

### Q8. What is the difference between Unit Testing and Integration Testing?

Unit testing verifies individual components independently, whereas integration testing verifies whether multiple components work correctly together.

### Q9. What is Regression Testing?

Regression testing verifies that new code changes have not broken existing application functionality.

### Q10. Where does CI/CD fit in SDLC?

CI/CD primarily automates the integration, build, testing, packaging, release and deployment stages of the software development lifecycle.

---

## 10. Practical Checklist

- [ ] Understand Continuous Integration.
- [ ] Understand Continuous Delivery.
- [ ] Understand Continuous Deployment.
- [ ] Understand the difference between Delivery and Deployment.
- [ ] Understand Jenkins' responsibility in CI.
- [ ] Understand why Jenkins does not resolve merge conflicts.
- [ ] Understand Unit Testing.
- [ ] Understand Integration Testing.
- [ ] Understand Regression Testing.
- [ ] Understand Docker image creation.
- [ ] Understand Artifact Repository.
- [ ] Understand how CI/CD fits into SDLC.

---

## 11. Quick Revision Cheat Sheet

| Concept | Meaning |
|---|---|
| CI | Continuous Integration |
| CD | Continuous Delivery / Deployment |
| CI | Frequent code integration + automated build and tests |
| Continuous Delivery | Application release-ready; deployment requires approval |
| Continuous Deployment | Successful changes automatically deployed |
| Unit Testing | Individual components testing |
| Integration Testing | Multiple components testing |
| Regression Testing | Existing functionality verification |
| UAT | Business/user acceptance verification |
| Artifact Repository | Stores build artifacts |
| Jenkins | CI/CD automation |
| Docker | Containerization |
| Kubernetes | Container orchestration |

---

## 12. Final Mental Model

```text
CI:
Developer Code
      |
      v
Git Integration
      |
      v
Automated Build + Tests

CD:
Successful Build
      |
      v
Package / Docker Image
      |
      v
Artifact Registry
      |
      v
Continuous Delivery OR Continuous Deployment
      |
      v
Target Environment
```

**One-line summary:**

CI ensures that code changes are frequently integrated and automatically verified, while CD ensures that verified software is prepared for release or automatically deployed.

---

## 13. Next Topic

**Next: Jenkins Installation**

Ab hum CI/CD ka basic concept samajh chuke hain. Next step mein Jenkins install karenge aur uske baad gradually jobs, pipelines aur practical CI/CD workflow samjhenge.
