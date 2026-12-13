# Jenkins Dashboard Navigation & Job Types

## 1. Introduction to Jenkins Dashboard


Is mein hum Jenkins ke dashboard ko explore karenge aur samjhenge ki Jenkins ke andar kaun-kaun se important components available hote hain.

Installation complete hone ke baad Jenkins instance start karke browser mein Jenkins URL open karte hain.

Example:

```text
http://localhost:8080
```

> Note: Video mein port 880 mention kiya gaya hai. Actual port installation ke time configured Jenkins port par depend karega.

Login karne ke liye wahi username aur password use karenge jo initial Jenkins setup ke time create kiya tha.

---

## 2. Understanding Jenkins Dashboard

Jenkins mein successfully login karne ke baad dashboard open hota hai.

<escape>Dashboard</escape> Jenkins ka main interface hai jahan se hum jobs create, execute aur monitor kar sakte hain.

Fresh installation ke baad dashboard par welcome message dikh sakta hai.

Iska meaning hai ki abhi Jenkins mein koi job create nahi ki gayi hai.

### Dashboard ke Important Components

1. Build Queue
2. Build Executor Status
3. Create a Job
4. Manage Jenkins
5. User Configuration
6. Build History

---

## 3. What is a Jenkins Job?

**Jenkins Job ek task ya automation process hai jo Jenkins ko execute karne ke liye assign kiya jata hai.**

Jenkins ka main purpose automation hai. Isliye Jenkins mein hum jo bhi automation task configure karte hain, use job ke through execute karte hain.

### Example: Java Application Build

Suppose humein ek Java application automate karni hai.

Manual process:

```text
Clone GitHub Repository
          |
          v
Compile Application
          |
          v
Run Test Cases
          |
          v
Build Application
          |
          v
Create Docker Image
          |
          v
Push Image to Registry
```

Jenkins mein hum in tasks ko configure karke automate kar sakte hain.

Is complete automation process ko Jenkins job ke through execute kiya ja sakta hai.

**Important:** Jenkins job ka purpose sirf application build karna nahi hai. Iske through testing, deployment aur doosre automation tasks bhi execute kiye ja sakte hain.

---

## 4. Build Queue

Build Queue Jenkins dashboard ka ek important component hai.

**Build Queue batati hai ki kitne jobs execution ke liye wait kar rahe hain.**

### Example

Suppose humne ek saath 5 Jenkins jobs trigger ki.

Lekin available executors sirf 2 jobs execute kar sakte hain.

```text
          Jenkins Jobs
                |
       +--------+--------+
       |        |        |
       v        v        v
     Job 1    Job 2    Job 3
       |        |        |
       v        v        |
   Executing Executing   |
                         |
                      Waiting
                         |
                         v
                      Job 4
                      Job 5
```

Job 1 aur Job 2 execute honge, jabki remaining jobs queue mein wait karengi.

Jab executor available hoga, queued job execute ho sakti hai.

---

## 5. Build Executor Status

Build Executor Status section batata hai ki Jenkins ke executors kis tarah use ho rahe hain.

**Executor ek execution slot hota hai jiske through Jenkins build ya job run karta hai.**

Example:

Suppose Jenkins ke paas 2 available executors hain.

```text
Executor 1 -> Job 1 Running
Executor 2 -> Job 2 Running
```

Agar teesri job trigger hoti hai, toh woh available executor ka wait karegi.

### Build Queue vs Build Executor Status

| Component | Purpose |
|---|---|
| Build Queue | Waiting jobs show karta hai |
| Build Executor Status | Execution slots aur unki current activity show karta hai |

---

## 6. Understanding Jenkins Agent

Jenkins dashboard par distributed build aur agent setup se related options available hote hain.

### 6.1 What is an Agent?

**Jenkins Agent ek machine ya execution environment hota hai jo Jenkins ke behalf par assigned jobs execute karta hai.**

Jenkins controller jobs ko manage aur schedule karta hai, jabki agents actual build tasks execute kar sakte hain.

Video mein agent ko manager ke helper ke example se explain kiya gaya hai.

### Real-Life Example

Suppose ek IT company mein:

- Manager tasks assign karta hai.
- Employee assigned task complete karta hai.
- Employee manager ko completion status report karta hai.

Jenkins mein bhi similar concept hai:

```text
       Jenkins Controller
             |
             |
        Assigns Job
             |
             v
        Jenkins Agent
             |
             |
        Executes Job
             |
             v
      Reports Build Result
             |
             v
       Jenkins Controller
```

### 6.2 Controller vs Agent

| Jenkins Controller | Jenkins Agent |
|---|---|
| Jobs manage karta hai | Assigned jobs execute karta hai |
| Jobs schedule karta hai | Build tasks perform karta hai |
| Build configuration manage karta hai | Build environment provide karta hai |
| Build results receive karta hai | Build results report karta hai |

**Important terminology:**

Modern Jenkins documentation mein `Controller` term use hota hai. Older tutorials mein ise `Master` kaha ja sakta hai.

### 6.3 Why Do We Need Agents?

Agents ka use distributed builds ke liye kiya ja sakta hai.

Example:

```text
              Jenkins Controller
                      |
          +-----------+-----------+
          |           |           |
          v           v           v
       Agent 1     Agent 2     Agent 3
          |           |           |
        Java        Node.js      Docker
        Build       Build        Build
```

Different agents par different workloads execute karaye ja sakte hain.

Isse build workload multiple machines par distribute kiya ja sakta hai.

---

## 7. Creating a Jenkins Job

Dashboard par `Create a Job` option available hota hai.

Is option par click karne ke baad Jenkins new job creation screen open karta hai.

Yahan do important cheezein configure karni hoti hain:

1. Item Name
2. Item Type

### 7.1 Item Name

Item Name mein hum Jenkins job ka naam provide karte hain.

Example:

```text
MiniShop-Build
ShopSphere-CI
Java-Application-Test
Docker-Image-Build
```

Job ka naam meaningful rakhna chahiye, taaki dashboard par multiple jobs hone par unhe easily identify kar sakein.

### 7.2 Item Type

Jenkins mein job create karte waqt multiple types available hote hain.

Video mein ye six types explain kiye gaye hain:

1. Freestyle Project
2. Pipeline
3. Multi-configuration Project
4. Folder
5. Multibranch Pipeline
6. Organization Folder

---

## 8. Freestyle Project

**Freestyle Project Jenkins ka classic general-purpose job type hai.**

Ye Jenkins mein beginners ke liye ek simple starting point hai.

Ismein hum GUI ke through build configuration define kar sakte hain.

### Freestyle Project Workflow

```text
Source Code Management
          |
          v
     Git Checkout
          |
          v
      Build Steps
          |
          v
     Post-build Steps
          |
          v
      Build Result
```

### Main Features

- Source Code Management se code checkout karna.
- Build steps serially execute karna.
- Build ke baad additional actions execute karna.
- Artifacts archive karna.
- Email notifications send karna.

### Example

Suppose humein Java application build karni hai.

Freestyle Project mein hum:

1. Git repository configure karenge.
2. Maven build command configure karenge.
3. Test cases execute karenge.
4. Build output archive kar sakte hain.

Example Maven command:

```bash
mvn clean package
```

### Freestyle Project kab use karein?

- Basic automation samajhne ke liye.
- Simple build jobs ke liye.
- Jenkins GUI configuration learn karne ke liye.

---

## 9. Pipeline

**Jenkins Pipeline ek job type hai jisme hum complete build process ko code ke form mein define karte hain.**

Pipeline configuration generally `Jenkinsfile` mein likhi jaati hai.

### 9.1 Jenkinsfile

Jenkinsfile ek text file hoti hai jo pipeline ka structure aur execution steps define karti hai.

Example:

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
                echo 'Running test cases'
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

### 9.2 What are Stages?

Pipeline ke andar complete workflow ko multiple logical parts mein divide kiya jata hai.

Har logical part ko **Stage** kehte hain.

Example:

```text
          Jenkins Pipeline
                 |
       +---------+---------+
       |         |         |
       v         v         v
     Build      Test     Deploy
     Stage      Stage     Stage
```

Har stage ke andar multiple steps ho sakte hain.

Example:

```text
Build Stage
    |
    +---- Checkout Code
    |
    +---- Compile Code
    |
    +---- Package Application
```

### 9.3 Pipeline ki Important Features

- Pipeline as Code.
- Complete workflow ko Jenkinsfile mein define karna.
- Multiple stages execute karna.
- Multiple agents par tasks execute karna.
- Long-running workflows orchestrate karna.

### Freestyle vs Pipeline

| Freestyle Project | Pipeline |
|---|---|
| GUI-based configuration | Code-based configuration |
| Simple jobs ke liye useful | Complex workflows ke liye useful |
| Build steps configure karte hain | Stages aur steps define karte hain |
| Configuration GUI mein hoti hai | Jenkinsfile mein hoti hai |

---

## 10. Multi-configuration Project

Multi-configuration Project ko Matrix Project bhi kaha jata hai.

**Iska use same project ko multiple configurations ya environments mein test karne ke liye hota hai.**

### Example

Suppose ek Java application ko different JDK versions par test karna hai.

```text
          Multi-configuration Job
                    |
          +---------+---------+
          |         |         |
          v         v         v
        JDK 17    JDK 21    JDK 25
          |         |         |
          v         v         v
        Build     Build     Build
          |         |         |
          v         v         v
        Result    Result    Result
```

Is tarah same project ke multiple configurations execute kiye ja sakte hain.

**Use Case:**

- Different JDK versions par testing.
- Different operating systems par testing.
- Different configuration combinations validate karna.

---

## 11. Folder

Folder Jenkins mein jobs ko organize karne ke liye use hota hai.

Suppose ek company ke multiple projects hain.

```text
Jenkins
   |
   +---- ShopSphere
   |        |
   |        +---- Build
   |        +---- Test
   |        +---- Deploy
   |
   +---- MiniShop
   |        |
   |        +---- Build
   |        +---- Test
   |        +---- Deploy
   |
   +---- MiniOrder
            |
            +---- Build
            +---- Test
```

### Folder ka Purpose

- Jobs ko logically organize karna.
- Projects ko separate rakhna.
- Job names ke conflicts avoid karna.
- Large Jenkins dashboard ko manageable banana.

---

## 12. Multibranch Pipeline

**Multibranch Pipeline repository ki different branches ke liye automatically separate pipeline jobs discover aur create kar sakta hai.**

Suppose Git repository mein multiple branches hain:

```text
             Git Repository
                    |
          +---------+---------+
          |         |         |
          v         v         v
         main      dev     pre-release
          |         |         |
          v         v         v
       Pipeline  Pipeline  Pipeline
          |         |         |
          v         v         v
        Build     Build     Build
```

### Example

Suppose humare project mein:

- main
- develop
- pre-release

Branches hain.

Multibranch Pipeline in branches ko discover karke unke Jenkinsfile ke basis par separate pipeline runs manage kar sakta hai.

### Use Case

- Multiple branches par CI execute karna.
- Feature branches validate karna.
- Development aur release branches ke workflows manage karna.

---

## 13. Organization Folder

Organization Folder ka use organization ke repositories ko discover aur organize karne ke liye hota hai.

Video ke according, ye automatically subfolders aur Multibranch Pipelines create kar sakta hai.

### Example

```text
          GitHub Organization
                  |
          +-------+-------+
          |       |       |
          v       v       v
       Repo A   Repo B  Repo C
          |       |       |
          v       v       v
       Folder   Folder  Folder
          |       |       |
          v       v       v
      Multibranch Pipelines
```

### Purpose

- Multiple repositories discover karna.
- Repositories ko organize karna.
- Har repository ke branches ke liye pipelines manage karna.

---

## 14. Understanding Build History

Build History Jenkins dashboard ka important component hai.

**Build History mein previously executed builds ki information store aur display hoti hai.**

Suppose hum ek hi Jenkins job multiple times execute karte hain.

Har execution ka record Build History mein available hota hai.

### Example

```text
         Build History
               |
       +-------+-------+
       |       |       |
       v       v       v
    Build #3 Build #2 Build #1
       |       |       |
       v       v       v
    SUCCESS  FAILURE  SUCCESS
```

### Build History mein kya dikhta hai?

1. Build number.
2. Build execution time.
3. Build status.
4. Previous build records.

### Build Status

Common Jenkins build status indicators:

| Status | Meaning |
|---|---|
| Success | Build successfully complete hua |
| Failure | Build fail hua |
| Unstable | Build complete hua, lekin kuch tests ya checks fail hue |
| Aborted | Build manually ya kisi process ke through stop hua |

### Build History kyon important hai?

Suppose:

- Build #1 successfully execute hua.
- Build #2 fail ho gaya.
- Build #3 phir successfully execute hua.

Build History se hum identify kar sakte hain ki kaunsa build fail hua tha aur uske logs inspect kar sakte hain.

Ye debugging aur troubleshooting mein useful hai.

---

## 15. User Preferences and Configuration

Jenkins dashboard ke right side par user configuration aur preferences available ho sakti hain.

### 15.1 User Profile

User profile mein logged-in Jenkins user ki information available hoti hai.

Example:

- Jenkins User ID.
- User Description.
- User-related configuration.

Description mein user ka role mention kiya ja sakta hai.

Example:

```text
User: shivam
Description: DevOps / Development Team
```

### 15.2 Theme Configuration

User apni preference ke according Jenkins dashboard ka theme change kar sakta hai.

Common options:

- Light Theme
- Dark Theme

Theme change karne ke baad refresh karne ki requirement ho sakti hai.

### 15.3 My Views

My Views ka use Jenkins dashboard par relevant jobs aur information ko organize karke dekhne ke liye hota hai.

User permissions ke according visible information different ho sakti hai.

Admin user ke paas generally broader access hota hai, jabki normal users ke paas restricted permissions ho sakti hain.

---

## 16. Manage Jenkins

Dashboard par Manage Jenkins option bhi available hota hai.

Ye Jenkins administration aur configuration ke liye important section hai.

Is video mein is section ka detailed practical explanation nahi diya gaya. Abhi hum sirf dashboard par is option ki location identify kar rahe hain.

Iske detailed topics ko aage cover karenge.

---

## 17. Practical Workflow: Jenkins Job ka Basic Concept

Abhi tak humne Jenkins dashboard aur job types samjhe.

Ek simple Java application ka future practical workflow kuch is tarah hoga:

```text
Developer
    |
    v
GitHub Repository
    |
    v
Jenkins Job Trigger
    |
    v
Checkout Source Code
    |
    v
Maven Build
    |
    v
Run Tests
    |
    v
Generate Build Artifact
    |
    v
Build Result
    |
    v
Build History
```

Jenkins mein hum job trigger karenge aur Jenkins configured steps execute karega.

Humein manually har command execute karne ki zaroorat nahi hogi. Hum Jenkins ke logs aur results monitor kar sakte hain.

---

## 18. Important Interview Questions

### Q1. What is a Jenkins Job?

A Jenkins Job is a configured automation task that Jenkins executes, such as building an application, running tests, or deploying software.

### Q2. What is a Jenkins Agent?

A Jenkins Agent is a machine or execution environment that performs build tasks assigned by the Jenkins Controller.

### Q3. What is the difference between Jenkins Controller and Agent?

The Controller manages and schedules jobs, whereas Agents execute the assigned build tasks.

### Q4. What is Build Queue?

Build Queue contains jobs that are waiting for an available executor to execute them.

### Q5. What is a Build Executor?

An executor is an execution slot used by Jenkins to run a build or job.

### Q6. What is a Freestyle Project?

A Freestyle Project is a general-purpose Jenkins job that allows users to configure source code management, build steps, and post-build actions through the Jenkins UI.

### Q7. What is Jenkins Pipeline?

Jenkins Pipeline is a code-based way to define and automate the complete build, test, and deployment workflow using a Jenkinsfile.

### Q8. What is a Jenkinsfile?

A Jenkinsfile is a text file that defines the stages and steps of a Jenkins Pipeline.

### Q9. What is a Stage in Jenkins Pipeline?

A Stage is a logical section of a pipeline that groups related steps, such as Build, Test, and Deploy.

### Q10. What is a Multibranch Pipeline?

A Multibranch Pipeline automatically discovers repository branches and creates pipeline jobs for branches containing a Jenkinsfile.

### Q11. What is a Folder in Jenkins?

A Folder is used to organize Jenkins jobs and other items into logical groups.

### Q12. What is Build History?

Build History displays records of previously executed builds, including their numbers, execution times, and statuses.

### Q13. What is the difference between Freestyle Project and Pipeline?

Freestyle Projects are primarily configured through the Jenkins UI, whereas Pipelines define the workflow as code using a Jenkinsfile.

### Q14. What is a Multi-configuration Project?

A Multi-configuration Project allows the same job to run across multiple configuration combinations, such as different JDK versions or operating systems.

### Q15. What is an Organization Folder?

An Organization Folder discovers repositories within an organization and can organize them into subfolders with Multibranch Pipeline jobs.

---

## 19. Practical Checklist

### Dashboard Basics

- [ ] Jenkins dashboard successfully open kiya.
- [ ] Jenkins login process samjha.
- [ ] Build Queue identify kiya.
- [ ] Build Executor Status identify kiya.
- [ ] Create a Job option identify kiya.
- [ ] Manage Jenkins option identify kiya.

### Jenkins Concepts

- [ ] Jenkins Job samjha.
- [ ] Jenkins Controller samjha.
- [ ] Jenkins Agent samjha.
- [ ] Build Queue vs Executor samjha.
- [ ] Build History samjha.

### Job Types

- [ ] Freestyle Project samjha.
- [ ] Pipeline samjha.
- [ ] Jenkinsfile samjha.
- [ ] Stages samjhe.
- [ ] Multi-configuration Project samjha.
- [ ] Folder samjha.
- [ ] Multibranch Pipeline samjha.
- [ ] Organization Folder samjha.

### User Configuration

- [ ] User Profile identify kiya.
- [ ] Theme settings identify ki.
- [ ] My Views identify ki.

---

## 20. Quick Revision Cheat Sheet

| Term | Meaning |
|---|---|
| Dashboard | Jenkins ka main interface |
| Job | Automation task |
| Build Queue | Waiting jobs |
| Executor | Job execution slot |
| Controller | Jenkins jobs manage aur schedule karta hai |
| Agent | Assigned jobs execute karta hai |
| Freestyle | GUI-based general-purpose job |
| Pipeline | Workflow as Code |
| Jenkinsfile | Pipeline definition file |
| Stage | Pipeline ka logical section |
| Multi-configuration | Multiple configurations mein job execution |
| Folder | Jobs ko organize karna |
| Multibranch Pipeline | Multiple Git branches ke liye pipelines |
| Organization Folder | Organization repositories discover aur organize karna |
| Build History | Previous build records |
| My Views | Personalized job views |

---

## 21. Final Mental Model

Jenkins ko ek automation manager ki tarah samjho:

```text
             Jenkins Dashboard
                     |
                     v
               Create a Job
                     |
                     v
               Select Job Type
                     |
          +----------+----------+
          |          |          |
          v          v          v
       Freestyle  Pipeline   Multibranch
          |          |          |
          +----------+----------+
                     |
                     v
              Job Execution
                     |
                     v
              Controller / Agent
                     |
                     v
              Build Execution
                     |
                     v
               Build History
```

**One-line Summary:**

Jenkins Dashboard se hum jobs manage karte hain, job types se automation ka structure select karte hain, agents ke through distributed execution kar sakte hain aur Build History se previous executions monitor karte hain.

---

## 22. Next Topic

**Next: Creating a Freestyle Project in Jenkins**

Next practical session mein hum:

1. Jenkins mein Freestyle Project create karenge.
2. Java application ko local machine par run karenge.
3. GitHub repository se code checkout karenge.
4. Jenkins ke through Maven build execute karenge.
5. Build logs aur Build History observe karenge.
6. Successful aur failed builds dono scenarios dekhenge.

Is practical se humein samajh aayega ki Jenkins actual mein backend mein automation kaise execute karta hai.
