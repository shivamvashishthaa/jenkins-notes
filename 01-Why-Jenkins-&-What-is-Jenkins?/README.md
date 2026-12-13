# Introduction to Jenkins

## 1. Introduction

1. Jenkins kya hai?
2. Jenkins ko kyun use karna chahiye?
3. Jenkins CI/CD mein kaise help karta hai?
4. Jenkins Plugins kya hote hain?
5. Jenkins ke main benefits kya hain?

Direct Jenkins installation ya jobs aur pipelines create karne se pehle uski foundation clear karna zaroori hai.

Isliye initial videos mein hum pehle Jenkins ke concepts aur terminologies samjhenge. Uske baad actual hands-on implementation start karenge.

---

## 2. What is Jenkins?

**Jenkins ek open-source automation server hai jo Java mein written hai.**

Simple words mein:

Jenkins ek tool hai jo Software Delivery Lifecycle (SDLC) mein perform hone wale repetitive tasks ko automate karne mein help karta hai.

Jenkins ka primary use CI/CD (Continuous Integration and Continuous Delivery) ke liye hota hai.

### Jenkins ka main purpose

Normally software development mein developer ko multiple tasks manually perform karne padte hain:

- Latest code pull karna.
- Application build karna.
- Test cases execute karna.
- Docker image build karna.
- Application deploy karna.

Jenkins in repetitive tasks ko automatically execute kar sakta hai.

### Example

Suppose tum ek Java Spring Boot application par kaam kar rahe ho.

Developer ne code mein changes kiye aur Git repository ke specific branch par push kar diye.

Ab manually kisi person ko:

1. Latest code pull karna padega.
2. Maven build execute karna padega.
3. Test cases run karne padenge.
4. Docker image build karni padegi.
5. Application deploy karni padegi.

Jenkins is complete workflow ko automate kar sakta hai.

<text weight="semibold">Basic Jenkins Workflow</text>

```text
Developer
    |
    | Push Code
    v
Git Repository
    |
    | Trigger Event
    v
Jenkins
    |
    | Detect New Code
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
Deploy Application
    |
    v
Kubernetes Cluster
```

**Important:** Jenkins automatically workflow execute karta hai, lekin iske liye hume pehle build, testing aur deployment ke steps configure karne padte hain.

---

## 3. What is CI/CD?

CI/CD ka full form hai:

- CI = Continuous Integration
- CD = Continuous Delivery / Continuous Deployment

CI/CD software development aur delivery process ko automate karne ka approach hai.

### 3.1 Continuous Integration (CI)

Continuous Integration ka matlab hai developers ke code changes ko frequently shared repository mein integrate karna aur automatically build aur test karna.

Example:

1. Developer code changes karta hai.
2. Git repository mein code push karta hai.
3. Jenkins trigger hota hai.
4. Jenkins latest code checkout karta hai.
5. Application build hoti hai.
6. Automated test cases execute hote hain.

Isse code integration ke issues jaldi identify ho jate hain.

### 3.2 Continuous Delivery (CD)

Continuous Delivery ka matlab hai application ko automatically build, test aur deployment ke liye ready rakhna.

Application production environment mein deploy karne se pehle manual approval bhi required ho sakta hai.

### 3.3 Continuous Deployment

Continuous Deployment mein successful build aur tests ke baad application automatically production environment mein deploy ho jati hai.

Is process mein har successful change ke liye manual deployment approval required nahi hota.

### Continuous Delivery vs Continuous Deployment

| Continuous Delivery | Continuous Deployment |
|---|---|
| Application deployment ke liye ready hoti hai. | Application automatically production mein deploy hoti hai. |
| Production deployment se pehle manual approval ho sakta hai. | Successful pipeline ke baad automatic deployment hota hai. |
| Final production release manual ho sakti hai. | Production release automated hoti hai. |

---

## 4. How Jenkins Works in CI/CD?

Jenkins ek central automation server ki tarah kaam karta hai jo different development aur deployment tools ko connect karta hai.

Suppose hum ek Spring Boot microservice develop kar rahe hain.

Jab developer Git repository mein code push karta hai, toh Jenkins configured trigger ke according pipeline execute karta hai.

### Step-by-step workflow

**Step 1: Code Push**

Developer apne code changes Git repository mein push karta hai.

Example:

```bash
git add .
git commit -m "Added product API"
git push origin main
```

**Step 2: Jenkins Trigger**

Git repository mein code push hone par Jenkins pipeline trigger hoti hai.

**Step 3: Code Checkout**

Jenkins Git repository se latest source code checkout karta hai.

**Step 4: Build Application**

Jenkins Maven ya Gradle ka use karke application build karta hai.

Example:

```bash
mvn clean package
```

**Step 5: Run Tests**

Application ke automated test cases execute hote hain.

Example:

```bash
mvn test
```

**Step 6: Build Docker Image**

Agar build aur tests successful hain, toh Jenkins Docker image build kar sakta hai.

Example:

```bash
docker build -t my-spring-app:latest .
```

**Step 7: Deploy Application**

Jenkins application ko deployment environment mein deploy kar sakta hai.

Example: Kubernetes cluster par application deploy karna.

```bash
kubectl apply -f deployment.yaml
```

### Complete Workflow

```text
Git Push
   |
   v
Jenkins Trigger
   |
   v
Checkout Source Code
   |
   v
Maven Build
   |
   v
Run Unit Tests
   |
   v
Build Docker Image
   |
   v
Push Image to Registry
   |
   v
Deploy to Kubernetes
   |
   v
Application Running
```

Agar build ya test fail ho jata hai, toh pipeline ko configured rules ke according stop kiya ja sakta hai.

---

## 5. What are Jenkins Plugins?

Jenkins ki sabse important strengths mein se ek hai iska Plugin Ecosystem.

### Plugin kya hota hai?

Plugin ek additional component hota hai jo kisi existing software ya tool mein extra functionality add karta hai.

Video mein Chrome browser ka example diya gaya hai.

Suppose tum Chrome browser mein text highlight karne ke liye koi extension install karte ho.

Ab browser mein additional functionality aa jati hai jo pehle available nahi thi.

Jenkins plugins bhi isi tarah kaam karte hain.

Plugins Jenkins ko different tools aur technologies ke saath integrate karne mein help karte hain.

### Jenkins Plugins ke Examples

| Plugin / Integration | Purpose |
|---|---|
| Git Plugin | Git repository se source code checkout karna |
| Docker-related Plugins | Docker workflows mein integration |
| Kubernetes Plugin | Kubernetes cluster ke saath integration |
| Maven Integration | Maven build process mein support |

Plugins ki help se Jenkins ko apne CI/CD workflow ke according extend kar sakte hain.

### Plugins ka benefit

- Different tools ke saath integration.
- Additional functionality.
- Manual activities ko automate karna.
- CI/CD workflow ko simplify karna.

---

## 6. Why Should We Use Jenkins?

Ab question hai ki Jenkins ko hi kyun consider karein?

Video mein Jenkins ke kuch important benefits explain kiye gaye hain.

### 6.1 CI/CD Automation

Jenkins developers ko application build, testing aur deployment process automate karne mein help karta hai.

Isse repetitive manual tasks reduce hote hain.

### 6.2 Saves Time

Manual build, testing aur deployment mein kaafi time lag sakta hai.

Jenkins in tasks ko automatically execute karta hai, jisse development aur delivery process fast ho sakta hai.

### 6.3 Helps Meet Delivery Deadlines

Automation ki wajah se software delivery process more consistent aur efficient ban sakta hai.

Isse teams ko client ke committed delivery timelines meet karne mein help milti hai.

### 6.4 Open Source

Jenkins open-source software hai.

Iska source code publicly available hai aur community iske development mein contribute karti hai.

### 6.5 Free to Use

Jenkins khud free aur open source hai.

Lekin Jenkins run karne ke liye infrastructure, servers, plugins ya third-party services ka cost ho sakta hai.

### 6.6 Strong Community Support

Jenkins ki ek strong community hai.

Thousands of developers aur contributors Jenkins ko improve karne mein help karte hain.

Community contribute karti hai:

- New plugins.
- New features.
- Improvements.
- Bug fixes.
- Existing features ke enhancements.

### 6.7 Flexible

Plugins aur integrations ki help se Jenkins ko different technologies ke saath use kar sakte hain.

Example:

- Git
- Docker
- Kubernetes
- Maven

Isliye Jenkins ko different CI/CD requirements ke according configure kiya ja sakta hai.

### 6.8 Actively Maintained

Jenkins community continuously is tool ko improve karti hai.

New versions aur updates ke through improvements aur changes available hote rehte hain.

---

## 7. Advantages of Jenkins

Video ke according Jenkins ke major advantages:

1. **Popular:** Jenkins widely used automation tools mein se ek hai.
2. **Free:** Jenkins open-source aur free to use hai.
3. **Flexible:** Plugins ke through different tools integrate kar sakte hain.
4. **Automation:** Build, testing aur deployment automate kar sakte hain.
5. **Community Support:** Strong community support available hai.
6. **Integration:** Git, Docker aur Kubernetes jaise tools ke saath integrate kar sakte hain.
7. **Time Saving:** Repetitive manual tasks reduce hote hain.

---

## 8. Jenkins in Our DevOps Workflow

Humare Java + Spring Boot + Docker + Kubernetes environment mein Jenkins ka use kuch is tarah hoga:

```text
Developer
    |
    v
Git Repository
    |
    v
Jenkins CI/CD
    |
    v
Maven Build
    |
    v
Automated Testing
    |
    v
Docker Image Build
    |
    v
Docker Image Registry
    |
    v
Kubernetes Deployment
    |
    v
Running Application
```

Is workflow mein Jenkins automation server hoga jo different tools ko coordinate karega.

---

## 9. Important Interview Questions and Answers

### Q1. What is Jenkins?

Jenkins is an open-source automation server written in Java. It is primarily used to automate repetitive tasks in the software delivery lifecycle, especially continuous integration and continuous delivery.

### Q2. Why is Jenkins used?

Jenkins is used to automate application building, testing, and deployment processes. It reduces manual effort, saves time, and helps maintain a consistent software delivery workflow.

### Q3. What is CI/CD?

CI/CD stands for Continuous Integration and Continuous Delivery or Continuous Deployment.

It is a software development practice that automates code integration, application building, testing, and deployment.

### Q4. What is the difference between Continuous Delivery and Continuous Deployment?

In Continuous Delivery, the application is automatically built, tested, and prepared for release, but production deployment may require manual approval.

In Continuous Deployment, every successful change is automatically deployed to production without manual approval.

### Q5. What is a Jenkins Plugin?

A Jenkins Plugin is an extension that adds additional functionality to Jenkins and allows it to integrate with external tools and technologies such as Git, Docker, and Kubernetes.

### Q6. Is Jenkins open source?

Yes. Jenkins is an open-source automation server and is free to use. However, the infrastructure and external services required to run it may have associated costs.

### Q7. Can Jenkins integrate with Docker and Kubernetes?

Yes. Jenkins supports integration with Docker and Kubernetes through plugins, command-line tools, and other integration mechanisms.

### Q8. What happens when a developer pushes code to Git?

If Jenkins is configured with an appropriate trigger, the pipeline can start automatically. It can checkout the latest code, build the application, execute tests, build an image, and deploy the application.

---

## 10. Practical Checklist

Is video ke baad tumhe ye concepts clear hone chahiye:

- [ ] Jenkins kya hai?
- [ ] Jenkins Java mein written hai.
- [ ] Jenkins open-source automation server hai.
- [ ] Jenkins ka primary use CI/CD hai.
- [ ] Continuous Integration kya hai?
- [ ] Continuous Delivery kya hai?
- [ ] Continuous Deployment kya hai?
- [ ] Jenkins build process kaise automate karta hai?
- [ ] Jenkins testing process kaise automate karta hai?
- [ ] Jenkins deployment kaise automate karta hai?
- [ ] Jenkins Plugins kya hote hain?
- [ ] Jenkins ko Git, Docker aur Kubernetes ke saath integrate kaise kiya ja sakta hai?
- [ ] Jenkins ke advantages kya hain?

---

## 11. Quick Revision Cheat Sheet

| Term | Meaning |
|---|---|
| Jenkins | Open-source automation server |
| Language | Java |
| CI | Continuous Integration |
| CD | Continuous Delivery / Continuous Deployment |
| Plugin | Additional functionality provide karne wala extension |
| Build | Source code se application/package create karna |
| Test | Application ki correctness verify karna |
| Deployment | Application ko target environment mein release karna |
| Git | Source code version control |
| Docker | Container image build aur container run karna |
| Kubernetes | Containerized applications ko orchestrate karna |

---

## 12. Final Mental Model

Jenkins ko ek automation manager ki tarah samjho.

Developer code push karta hai aur Jenkins configured pipeline ke according required tasks execute karta hai.

```text
Developer
    |
    v
Git
    |
    v
Jenkins
    |
    +---- Build
    |
    +---- Test
    |
    +---- Docker Image
    |
    +---- Deployment
    |
    v
Running Application
```

**Yaad rakho:**

Jenkins khud application develop nahi karta. Ye tumhare configured tools aur commands ko automate karke software delivery process ko manage karta hai.

---

## 13. Next Topic

Next video mein hum Jenkins ke CI/CD process ko aur deeply samjhenge.

Abhi focus theoretical understanding par hai. Jenkins installation, jobs aur pipelines ka practical implementation aage cover karenge.
