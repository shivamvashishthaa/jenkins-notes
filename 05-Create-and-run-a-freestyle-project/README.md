# Jenkins Freestyle Project – Practical Implementation

## 1. Introduction to Freestyle Project

Previous humne Jenkins dashboard aur different job types ke baare mein padha tha.

Ab hum practically Jenkins ka **Freestyle Project** create karenge aur samjhenge ki Jenkins ke through automation kaise execute hoti hai.

Is practical ka main objective hai:

- Jenkins mein Freestyle Job create karna.
- Job ki configuration samajhna.
- Shell commands execute karna.
- Files create karna aur workspace samajhna.
- Java program ko Jenkins ke through execute karna.
- Build History aur Console Output observe karna.

---

## 2. Creating a Freestyle Project

Jenkins dashboard se new job create karne ke liye do options available ho sakte hain:

1. Create a Job
2. New Item

Fresh Jenkins installation mein dashboard par `Create a Job` option visible ho sakta hai.

Lekin generally jobs create karne ke liye hum `New Item` option use karenge.

### Steps

1. Jenkins Dashboard open karo.
2. New Item par click karo.
3. Item Name enter karo.
4. Freestyle Project select karo.
5. OK par click karo.

Example:

```text
Job Name: First-Jenkins-Freestyle
Job Type: Freestyle Project
```

**Important:** Job Name meaningful hona chahiye, taaki multiple jobs hone par easily identify kar sakein.

---

## 3. Freestyle Project Configuration

Freestyle Project create karne ke baad configuration page open hota hai.

Is page mein multiple configuration sections available hote hain.

### Main Configuration Sections

1. General
2. Source Code Management
3. Build Triggers
4. Environment
5. Build Steps
6. Post-build Actions

Ab in sabko individually samajhte hain.

---

## 4. General Configuration

General section mein job ki basic information aur execution-related options configure kar sakte hain.

### 4.1 Description

Description mein hum job ka purpose explain karte hain.

Example:

```text
This job creates a new file and prints the current location.
```

Isse Jenkins dashboard par job ko identify karna easy hota hai.

Real-time projects mein meaningful descriptions maintain karna useful hota hai.

### 4.2 Discard Old Builds

Is option ka use old build records aur archived data ko manage karne ke liye hota hai.

Suppose humara project har din multiple builds generate karta hai aur har build ke saath large artifacts archive hote hain.

Time ke saath disk space consume hone lagta hai.

Isliye hum old builds ko discard karne ki policy configure kar sakte hain.

Example:

```text
Keep Last 3 Builds
```

Iska purpose unnecessary old build data ko retain karne se bachana hai.

**Important:** Build retention configuration mein build records, console logs aur archived artifacts ki retention policies alag-alag configure ki ja sakti hain. Discard Old Builds option ka exact behavior configured strategy par depend karta hai.

### 4.3 GitHub Project

Agar Jenkins job kisi GitHub repository se related hai, toh GitHub Project option enable kar sakte hain.

Ismein GitHub repository URL provide kiya jata hai.

Example:

```text
https://github.com/username/project-name
```

Isse job configuration mein related GitHub project link maintain hota hai.

### 4.4 This Project Is Parameterized

Is option ka use tab hota hai jab job execution ke time user se input lena ho.

Example:

Suppose hum ek deployment job create kar rahe hain.

Deployment environment user select karega:

```text
Environment:
    - DEV
    - QA
    - PROD
```

Jenkins job parameters ke basis par execution perform kar sakta hai.

Example parameter:

```text
APP_ENV=DEV
```

**Purpose:** Same job ko different input values ke saath execute karna.

### 4.5 Throttle Builds

Is option ka use build execution ko limit karne ke liye kiya ja sakta hai.

Suppose multiple users frequently same job trigger kar rahe hain.

Hum build execution par restrictions configure kar sakte hain, taaki excessive executions control ki ja sakein.

Video mein time-based limits ka example diya gaya hai:

- Per second
- Per minute
- Per hour
- Per day
- Per week
- Per month
- Per year

Exact available options installed throttling configuration/plugin par depend kar sakte hain.

### 4.6 Execute Concurrent Builds If Necessary

Is option se same job ke multiple builds ko parallel execute karne ki permission di ja sakti hai.

Example:

```text
Job A - Build #1 Running
Job A - Build #2 Running
Job A - Build #3 Waiting
```

Agar concurrent builds allowed hain aur sufficient executors available hain, toh multiple builds ek saath execute ho sakte hain.

**Important:** Concurrent builds tabhi enable karne chahiye jab job parallel execution ke liye safe ho.

Agar multiple builds same workspace ya shared resources modify karte hain, toh conflicts ho sakte hain.

---

## 5. Source Code Management

Source Code Management section mein hum define karte hain ki application ka source code kahan stored hai.

Example:

- GitHub
- GitLab
- Other Git repositories

Jenkins job ko source code provide karne ke liye SCM configuration use hoti hai.

### 5.1 Git Configuration

Source Code Management mein Git select karne ke baad generally ye details configure karni hoti hain:

1. Repository URL
2. Credentials
3. Branch specification

Example:

```text
Repository URL:
https://github.com/username/java-learning.git

Branch:
*/main
```

### 5.2 Credentials

Repository public hai toh generally authentication credentials ki requirement nahi hoti.

Private repository ke case mein authentication required hoti hai.

Example:

- Personal Access Token (PAT)
- Supported Git credentials

Credentials ko Jenkins Credentials Store mein securely configure karna chahiye.

**Important:** Token ko directly shell command ya publicly visible configuration mein hardcode nahi karna chahiye.

Video mein Git SCM integration ko abhi practically configure nahi kiya gaya. Isko upcoming practical mein cover kiya jayega.

---

## 6. Build Triggers

Build Triggers section mein define karte hain ki Jenkins job kab execute honi chahiye.

Video mein multiple trigger options explain kiye gaye hain.

### 6.1 Trigger Builds Remotely

Is option se Jenkins job ko remote script ya API-based request ke through trigger kiya ja sakta hai.

Example use case:

Kisi external automation script se Jenkins build trigger karna.

### 6.2 Build After Other Projects Are Built

Is option ka use tab hota hai jab ek Jenkins job doosri job ki execution complete hone ke baad execute honi chahiye.

Example:

```text
Job A: Build Application
          |
          v
Job B: Run Tests
          |
          v
Job C: Deploy Application
```

Yahan Job B ko Job A ke complete hone ke baad execute karaya ja sakta hai.

Trigger configuration mein dependency aur required build result condition define ki ja sakti hai.

### 6.3 Build Periodically

Is option ka use scheduled execution ke liye hota hai.

Ismein Cron expression configure kiya jata hai.

Example:

```text
H 9 * * *
```

Iska matlab approximately daily 9 AM ke around build schedule karna hai. Jenkins `H` value ko job-specific hashed timing ke liye use karta hai.

### 6.4 GitHub Hook Trigger for GITScm Polling

Is option ka use GitHub push events ke basis par build trigger karne ke liye kiya ja sakta hai.

Workflow:

```text
Developer
    |
    v
Push Code to GitHub
    |
    v
GitHub Webhook
    |
    v
Jenkins
    |
    v
Build Triggered
```

Webhook ek event-driven mechanism hai.

Jab GitHub par configured event occur hota hai, GitHub Jenkins ko notification bhej sakta hai.

### 6.5 Poll SCM

Poll SCM mein Jenkins configured schedule ke according repository check karta hai.

Example:

```text
H/2 * * * *
```

Ye approximately har 2 minutes mein repository check karne ke liye schedule hai.

Workflow:

```text
Jenkins
   |
   v
Check Git Repository
   |
   v
New Commit Available?
   |
   +------ Yes ------> Trigger Build
   |
   +------ No -------> No Build
```

### Webhook vs Poll SCM

| Webhook | Poll SCM |
|---|---|
| Event-driven | Schedule-driven |
| GitHub event par notification | Jenkins periodically repository check karta hai |
| New event par build trigger ho sakta hai | New changes detect hone par build trigger hota hai |
| External webhook configuration required | Jenkins polling schedule configure karna hota hai |

**Important:** Poll SCM ka interval Cron syntax se configure hota hai. Video mein 2-minute polling ka example diya gaya hai.

---

## 7. Environment Configuration

Environment section mein build execution environment se related settings configure kar sakte hain.

Video mein kuch important options explain kiye gaye hain.

### 7.1 Delete Workspace Before Build Starts

Is option ka use build start hone se pehle workspace clean karne ke liye hota hai.

Example:

```text
Previous Build Files
        |
        v
Delete Workspace
        |
        v
Fresh Build Execution
```

Isse previous build ke leftover files next build ko affect karne se bach sakte hain.

### 7.2 Use Secret Text(s) or File(s)

Is option ka use build ke time securely credentials ya secret files provide karne ke liye kiya ja sakta hai.

Example:

```text
Database Password
API Token
Private Key File
```

Secrets ko Jenkins Credentials Store mein manage karna better hai.

### 7.3 Add Timestamps to the Console Output

Is option ko enable karne par console logs mein timestamps display ho sakte hain.

Example:

```text
10:30:01 Started by user
10:30:02 Executing shell script
10:30:03 Build successful
```

Isse debugging aur execution timing understand karna easy hota hai.

### 7.4 Inspect Build Log for Published Build Scans

Video mein build log scanning se related option mention kiya gaya hai.

Ye build logs mein scan results ya related information inspect karne ke liye use ho sakta hai.

Exact behavior installed plugin aur configuration par depend karta hai.

### 7.5 Terminate a Build If It's Stuck

Is option ka purpose stuck ya hanging build ko terminate karna hai.

Example:

Suppose application ka build unexpectedly hang ho gaya.

Configured timeout ke basis par Jenkins build terminate kar sakta hai.

### 7.6 Ant Configuration

Video mein Ant-based project configuration ka option bhi mention kiya gaya hai.

Ant ek build automation tool hai.

Lekin is practical mein hum Ant-based project par focus nahi kar rahe hain.

---

## 8. Build Steps

Build Steps section Freestyle Project ka important part hai.

**Yahan hum define karte hain ki Jenkins job execute hone par kaun-se actual tasks perform karegi.**

Example:

- Shell commands execute karna.
- Maven build run karna.
- Scripts execute karna.
- Application compile karna.

Video mein `Execute Shell` option use kiya gaya hai.

### Execute Shell

Is option mein hum Linux shell commands define kar sakte hain.

Example:

```bash
echo "Hello Jenkins"
```

Jab Jenkins job execute hogi, toh ye command run hogi aur console output mein message print hoga.

---

## 9. Post-build Actions

Post-build Actions mein define karte hain ki build complete hone ke baad kya action execute karna hai.

Example:

Suppose Jenkins ne Docker image create karke registry mein push kar di.

Uske baad hum additional cleanup ya notification tasks execute karna chahte hain.

Example:

```text
Build Application
       |
       v
Create Docker Image
       |
       v
Push Image to Registry
       |
       v
Post-build Action
       |
       v
Cleanup / Notification
```

Video mein Docker image push ke baad image cleanup ka example diya gaya hai.

Actual post-build actions configured plugins aur available options par depend karte hain.

---

## 10. First Freestyle Job – Execute Shell

Ab hum practically ek simple Freestyle Job create karenge.

Iska purpose hai Jenkins ke through Linux shell commands execute karna.

### 10.1 Commands Manually Execute Karna

Pehle terminal mein kuch basic Linux commands execute karte hain.

#### Command 1: Create a File

```bash
touch new.txt
```

Purpose:

`new.txt` naam ki empty file create karta hai.

#### Command 2: List Files

```bash
ls -l
```

Purpose:

Current directory ki files aur directories ki detailed listing show karta hai.

#### Command 3: Print Current Working Directory

```bash
pwd
```

Purpose:

Current working directory ka absolute path show karta hai.

#### Command 4: Print a Message

```bash
echo "Hello"
```

Purpose:

Terminal par message print karta hai.

### 10.2 Jenkins Job mein Shell Command Configure Karna

Steps:

1. Jenkins Dashboard open karo.
2. New Item par click karo.
3. Job name enter karo.
4. Freestyle Project select karo.
5. Build Steps section mein jao.
6. Add Build Step select karo.
7. Execute Shell select karo.

Shell command:

```bash
echo "Hello"
```

Uske baad:

1. Apply par click karo.
2. Save par click karo.
3. Build Now par click karo.

### 10.3 Expected Output

Jenkins job execute hogi aur console output mein message show hoga:

```text
Started by user
[workspace] $ /bin/sh -xe
echo "Hello"
Hello
Finished: SUCCESS
```

<text color="success" weight="medium">Expected Result: SUCCESS</text>

Iska matlab Jenkins ne successfully shell command execute kar di.

---

## 11. Understanding Jenkins Workspace

**Workspace ek directory hoti hai jahan Jenkins kisi particular job ka source code aur build-related files store karta hai aur job execute karta hai.**

Har Jenkins job ka generally apna workspace hota hai.

Example:

```text
Jenkins Home
     |
     v
workspace/
     |
     +---- First-Jenkins-Freestyle/
     |
     +---- Java-Freestyle-Project/
```

Workspace ke andar job ki files aur generated output available ho sakta hai.

### 11.1 Workspace Path

Linux-based Jenkins installation mein default workspace path generally is pattern mein hota hai:

```text
$JENKINS_HOME/workspace/<JOB_NAME>
```

Actual location Jenkins installation aur agent configuration par depend karti hai.

### 11.2 Workspace ka Purpose

- Source code checkout karna.
- Build commands execute karna.
- Generated files store karna.
- Build output aur temporary files maintain karna.

---

## 12. Advanced Shell Execution

Ab hum previous job ko modify karke multiple shell commands execute karenge.

### Shell Script

```bash
echo "Hello"

echo "============================"
echo "Printing Current Directory"
pwd

echo "============================"
echo "Creating New File"

touch new.txt

echo "============================"
echo "Listing Files"

ls -l
```

### Command Explanation

| Command | Purpose |
|---|---|
| `echo` | Message print karna |
| `pwd` | Current directory show karna |
| `touch new.txt` | New file create karna |
| `ls -l` | Files ki detailed listing show karna |

### Expected Workflow

```text
Execute Shell
      |
      v
Print Hello
      |
      v
Print Current Directory
      |
      v
Create new.txt
      |
      v
List Files
      |
      v
Build SUCCESS
```

### Expected Output

```text
Hello
============================
Printing Current Directory
.../workspace/First-Jenkins-Freestyle

============================
Creating New File

============================
Listing Files
-rw-r--r-- 1 jenkins jenkins 0 new.txt

Finished: SUCCESS
```

Actual workspace path aur file permissions system ke according different ho sakte hain.

---

## 13. Build Number and Build History

Jenkins mein har job execution ko ek unique sequential build number assign kiya jata hai.

Example:

```text
Build #1
Build #2
Build #3
Build #4
```

Har baar Build Now click karne par next build number generate hota hai.

### Build History

Build History mein previous builds ke records available hote hain.

Example:

```text
Build History
     |
     +---- Build #4 - SUCCESS
     |
     +---- Build #3 - FAILURE
     |
     +---- Build #2 - SUCCESS
     |
     +---- Build #1 - SUCCESS
```

Build History se hum:

- Build number dekh sakte hain.
- Build execution time observe kar sakte hain.
- Build status check kar sakte hain.
- Particular build ke console logs open kar sakte hain.

### Console Output

Agar kisi build par click karte hain, toh us build ka Console Output open kar sakte hain.

Console Output mein execution logs aur errors available hote hain.

---

## 14. Java Project Integration with Freestyle Job

Ab hum simple Java program ko Jenkins ke through execute karenge.

Video mein pehle manually Java program execute kiya gaya aur phir same process Jenkins mein automate kiya gaya.

### 14.1 Clone Git Repository

Terminal mein repository clone karne ke liye:

```bash
git clone <repository-url>
```

Purpose:

Remote Git repository ko local machine par download karna.

### 14.2 Navigate to Project Directory

```bash
cd java-learning
```

Uske baad required source directory mein jaate hain:

```bash
cd first-program
```

### 14.3 Check Java File

```bash
ls -l
```

Isse available files ki listing show hogi.

Suppose directory mein file available hai:

```text
first.java
```

### 14.4 Compile Java Program

Java source code compile karne ke liye:

```bash
javac first.java
```

Purpose:

Java source file ko compile karke bytecode generate karna.

Successful compilation ke baad generally `first.class` file create hoti hai.

### 14.5 Execute Java Program

```bash
java first
```

Purpose:

Compiled Java class execute karna.

Expected output:

```text
Hello World
```

### 14.6 Java Compiler Not Found

Video mein first time `javac` execute karne par error aaya:

```text
javac: command not found
```

Iska meaning hai ki required Java compiler available nahi tha ya PATH mein configure nahi tha.

JDK installation aur configuration required ho sakti hai.

**Important:**

- JRE historically Java applications run karne ke liye use hota tha.
- JDK mein compiler aur development tools available hote hain.
- Java source code compile karne ke liye JDK required hai.

---

## 15. Creating Java Freestyle Job

Ab manually execute kiye gaye Java workflow ko Jenkins mein automate karenge.

### Step 1: Create New Job

Jenkins Dashboard → New Item

Job Name:

```text
Java-Freestyle-Project
```

Job Type:

```text
Freestyle Project
```

OK par click karo.

### Step 2: Configure Build Step

Is practical mein video ne Git SCM configuration ko abhi skip kiya hai.

Repository cloning ke liye shell command use ki jayegi.

### Step 3: Add Shell Commands

Example:

```bash
echo "Cloning Java Repository"

git clone <repository-url>

echo "Changing Directory"

cd java-learning/first-program

echo "Compiling Java Program"

javac first.java

echo "Executing Java Program"

java first
```

Repository URL aur directory names actual repository structure ke according hone chahiye.

### Step 4: Save Job

Apply aur Save par click karo.

### Step 5: Execute Job

Build Now par click karo.

### Step 6: Check Console Output

Build History mein latest build open karo.

Console Output mein verify karo:

1. Git repository clone hui.
2. Project directory mein navigation hua.
3. Java source file compile hui.
4. Java program execute hua.
5. Expected output print hua.

### Expected Workflow

```text
Jenkins Job
     |
     v
Execute Shell
     |
     v
Git Clone
     |
     v
Navigate to Directory
     |
     v
Compile Java File
     |
     v
Execute Java Class
     |
     v
Print Hello World
     |
     v
Build SUCCESS
```

---

## 16. Understanding Build Failure

Video mein ek important failure scenario demonstrate kiya gaya.

First execution successfully complete hui.

Lekin jab same job dobara execute ki gayi, toh build fail ho gaya.

### Failure ka Reason

Shell command:

```bash
git clone <repository-url>
```

First execution mein repository clone ho gayi aur workspace ke andar directory create ho gayi.

Second execution mein same command dobara execute hui.

Lekin repository directory pehle se available thi.

Isliye Git ne existing destination directory ke reason se clone operation reject kar diya.

Example error:

```text
fatal: destination path 'java-learning' already exists
and is not an empty directory.
```

### Failure Workflow

```text
First Build
    |
    v
Git Clone
    |
    v
Repository Created
    |
    v
Build SUCCESS
    |
    v
Second Build
    |
    v
Git Clone Again
    |
    v
Directory Already Exists
    |
    v
Build FAILURE
```

**Important Learning:**

Jenkins job ka workspace previous build ke baad automatically clean ho jayega, aisa assume nahi karna chahiye.

Workspace mein previous execution ki files available reh sakti hain.

---

## 17. Wipe Out Current Workspace

Previous failure ko solve karne ke liye video mein `Wipe Out Current Workspace` option use kiya gaya.

### Workspace Cleanup

Jenkins Job → Workspace → Wipe Out Current Workspace

Is option ka use current job workspace ke contents delete karne ke liye hota hai.

### Workflow

```text
Existing Workspace
       |
       v
Wipe Out Current Workspace
       |
       v
Workspace Cleaned
       |
       v
Build Again
       |
       v
Git Clone
       |
       v
Java Compile
       |
       v
Java Execute
       |
       v
Build SUCCESS
```

Ab repository dobara successfully clone ho sakti hai.

**Important:** Workspace wipe karne se us workspace ki generated files aur checked-out source code delete ho jate hain. Isliye required artifacts ko pehle archive ya preserve karna chahiye.

### Production Perspective

Har build se pehle complete workspace delete karna hamesha necessary ya best solution nahi hota.

Real projects mein:

- Git SCM checkout use kar sakte hain.
- Workspace cleanup configure kar sakte hain.
- Fresh workspace strategy use kar sakte hain.
- Git checkout ke appropriate cleanup options use kar sakte hain.

---

## 18. Build Logs and Troubleshooting

Build History mein successful aur failed dono builds ke records available hote hain.

Agar build fail hota hai, toh us particular build ka Console Output open karke actual error identify kar sakte hain.

### Troubleshooting Workflow

```text
Build Failed
     |
     v
Open Build History
     |
     v
Select Failed Build
     |
     v
Open Console Output
     |
     v
Read Error Message
     |
     v
Identify Root Cause
     |
     v
Fix Configuration / Script
     |
     v
Build Again
```

### Common Failure Scenarios

| Problem | Possible Reason |
|---|---|
| `javac: command not found` | JDK missing ya PATH issue |
| Git clone failed | Repository URL ya authentication issue |
| Directory already exists | Previous clone workspace mein available hai |
| Permission denied | Workspace/file permissions issue |
| Build timeout | Command hang ho rahi hai ya timeout configured hai |

---

## 19. Complete Recap of Freestyle Configuration

| Configuration | Purpose |
|---|---|
| Description | Job ka purpose explain karna |
| Discard Old Builds | Old build data retention manage karna |
| GitHub Project | GitHub project URL associate karna |
| Parameterized Build | Runtime inputs lena |
| Throttle Builds | Build execution limit karna |
| Concurrent Builds | Parallel build execution allow karna |
| Source Code Management | Git repository configure karna |
| Trigger Builds Remotely | Remote script/API se trigger karna |
| Build After Other Projects | Dependency-based trigger |
| Build Periodically | Cron-based scheduling |
| GitHub Hook Trigger | Webhook event se trigger |
| Poll SCM | Schedule ke according repository check |
| Delete Workspace | Previous workspace files clean karna |
| Secret Text/File | Credentials securely provide karna |
| Add Timestamps | Console logs mein timestamps |
| Build Steps | Actual commands execute karna |
| Post-build Actions | Build ke baad actions execute karna |

---

## 20. Important Interview Questions

### Q1. What is a Freestyle Project in Jenkins?

A Freestyle Project is a general-purpose Jenkins job that allows users to configure source code management, build triggers, build steps, environment settings, and post-build actions through the Jenkins UI.

### Q2. What is the purpose of the Jenkins Workspace?

A Jenkins workspace is a job-specific working directory where source code is checked out and build-related commands and operations are performed.

### Q3. What happens when we execute a shell command in Jenkins?

Jenkins executes the configured shell command in the job's execution environment and captures its output in the build console log.

### Q4. What is the difference between Build Steps and Post-build Actions?

Build Steps define tasks executed during the build, whereas Post-build Actions define additional actions performed after the build completes.

### Q5. What is Poll SCM?

Poll SCM periodically checks the configured source code repository for changes and triggers a build when relevant changes are detected.

### Q6. What is a GitHub Webhook?

A GitHub Webhook is an event-driven notification mechanism through which GitHub can notify Jenkins about events such as code pushes.

### Q7. What is the difference between Webhook and Poll SCM?

Webhook sends an event notification when a configured event occurs, whereas Poll SCM periodically checks the repository for changes.

### Q8. Why did the second Git Clone build fail?

The second build failed because the repository directory already existed in the Jenkins workspace, and Git could not clone into an existing non-empty directory.

### Q9. What is Wipe Out Current Workspace?

It is an option used to remove the current job workspace contents, including previously checked-out source code and generated files.

### Q10. Why is JDK required for compiling Java code?

JDK provides development tools such as `javac`, which compiles Java source code into
