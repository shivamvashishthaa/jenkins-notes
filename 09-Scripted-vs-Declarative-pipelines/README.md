# Jenkins – Declarative vs Scripted Pipeline (Theory + Practical)

## 1. Overview

Jenkins Pipeline ek automated workflow hai jisme application ke multiple operations ko stages aur steps mein divide kiya jata hai.

Example:

```text
Developer Code
      |
      v
    Build
      |
      v
     Test
      |
      v
    Deploy
```

Is practical mein hum do types ki pipelines implement karenge:

1. Declarative Pipeline
2. Scripted Pipeline

Dono pipelines mein same operations perform karenge, taaki unka structure aur execution behavior clearly understand ho sake.

---

## 2. Repository Structure

Pipeline code ko GitHub repository mein maintain kiya ja sakta hai.

Repository mein separate directories rakhi ja sakti hain:

```text
repository/
│
└── Jenkins Pipeline/
    │
    ├── scripted pipeline/
    │   ├── README.md
    │   ├── Jenkinsfile-scripted
    │   └── Jenkinsfile-scripted-without-stage
    │
    └── declarative pipeline/
        ├── README.md
        ├── Jenkinsfile-declarative
        └── Jenkinsfile-declarative-without-stage
```

### Repository ka purpose

- Har pipeline type ka separate implementation.
- README.md mein syntax aur concepts ki documentation.
- Jenkinsfile mein actual pipeline code.
- Git ke through changes ka version control.

**Important:** Jenkinsfile ka naam aur directory structure project ke according alag ho sakta hai. Jenkins configuration mein correct script path dena zaroori hai.

---

## 3. Declarative Pipeline

Declarative Pipeline ek structured aur beginner-friendly approach hai.

Ismein ek predefined syntax follow karni hoti hai.

Isko ek fixed form ki tarah samajh sakte hain jisme har section ki apni responsibility hoti hai.

### 3.1 Basic Syntax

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

### 3.2 Declarative Pipeline Components

**1. pipeline**

Ye Declarative Pipeline ka root block hai.

```groovy
pipeline {
}
```

Pipeline ki complete definition iske andar hoti hai.

**2. agent any**

```groovy
agent any
```

Agent define karta hai ki pipeline kis execution environment par run hogi.

`any` ka meaning hai ki Jenkins kisi bhi available eligible agent ko select kar sakta hai.

Agar abhi separate worker agent configure nahi kiya hai, toh Jenkins controller par bhi job execute ho sakti hai, provided controller par execution allowed ho.

**3. stages**

```groovy
stages {
}
```

Is block mein pipeline ke saare stages define hote hain.

**4. stage**

```groovy
stage('Build') {
}
```

Har stage ek logical activity represent karta hai.

Examples:

- Build
- Test
- Deploy

Stage ka naam Jenkins UI mein display hota hai.

**5. steps**

```groovy
steps {
    echo 'Building application'
}
```

Steps ke andar actual commands aur operations execute hote hain.

Yahan `echo` Jenkins console mein message print karta hai.

### 3.3 Basic Structure yaad rakho

```text
pipeline
   |
   v
 agent
   |
   v
 stages
   |
   v
 stage
   |
   v
 steps
   |
   v
 commands
```

Agar ek additional stage add karna ho, toh `stages` ke andar ek aur `stage` block add kar sakte hain.

### 3.4 Multiple Stages Example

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

        stage('Verify') {
            steps {
                echo 'Verifying deployment'
            }
        }
    }
}
```

Ismein `Verify` ek additional stage hai.

---

## 4. Scripted Pipeline

Scripted Pipeline Groovy programming language par based hoti hai.

Java developers ke liye iska syntax comparatively familiar ho sakta hai, kyunki ismein programming constructs use kiye ja sakte hain.

### 4.1 Basic Syntax

```groovy
node {
    echo 'Hello World'
}
```

Yahan `node` execution environment allocate karta hai.

### 4.2 Scripted Pipeline Without Stages

```groovy
node {
    echo 'Hello'
    echo 'Hello World'
}
```

Is example mein:

- Jenkins node allocate karega.
- First message print hoga.
- Second message print hoga.

Ismein explicitly named stages define nahi kiye gaye hain.

### 4.3 Scripted Pipeline With Multiple Stages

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

Ismein teen stages define kiye gaye hain.

1. Build
2. Test
3. Deploy

Har stage ke andar `echo` command execute hoti hai.

### 4.4 Important Components

| Component | Purpose |
|---|---|
| `node` | Execution node allocate karta hai |
| `stage()` | Logical stage define karta hai |
| `echo` | Console mein message print karta hai |

---

## 5. Declarative vs Scripted – Practical Differences

| Feature | Declarative | Scripted |
|---|---|---|
| Syntax | Structured predefined syntax | Groovy-based |
| Starting block | `pipeline {}` | `node {}` |
| Execution environment | `agent` | `node` |
| Stages | `stages {}` ke andar | `stage()` blocks |
| Readability | Generally easier | Programming logic ke saath complex ho sakti hai |
| Flexibility | Structured flexibility | More programming flexibility |
| Restart from Stage | Supported for eligible stages/configurations | Same built-in feature available nahi hota |
| SCM checkout | Default checkout behavior available | Explicit checkout configure karna pad sakta hai |

### Important Difference 1: Starting Block

Declarative:

```groovy
pipeline {
    agent any
}
```

Scripted:

```groovy
node {
}
```

### Important Difference 2: Checkout from SCM

Declarative Pipeline mein default checkout behavior available hota hai.

Jab pipeline SCM se load hoti hai, Jenkins normally source code checkout bhi karta hai, jab tak checkout behavior disable ya customize na kiya gaya ho.

Scripted Pipeline mein source code checkout ko explicitly configure karna pad sakta hai.

Example:

```groovy
node {
    checkout scm

    stage('Build') {
        echo 'Building application'
    }
}
```

`checkout scm` configured SCM se source code checkout karta hai.

---

## 6. Creating Scripted Pipeline in Jenkins

Ab hum Jenkins UI se Pipeline job create karenge.

### Step 1: New Item

1. Jenkins Dashboard open karo.
2. `New Item` par click karo.
3. Job ka naam enter karo:

```text
Jenkins Scripted Pipeline
```

4. `Pipeline` select karo.
5. `OK` par click karo.

### Step 2: Pipeline Configuration

Pipeline configuration section mein jao.

Yahan Definition select karna hai:

```text
Pipeline script from SCM
```

Iska meaning hai Jenkins pipeline code ko directly UI mein likhne ke bajaye source code repository se load karega.

### Step 3: SCM Select Karo

```text
SCM: Git
```

Ab Git repository URL provide karo.

Example:

```text
https://github.com/username/repository.git
```

Yahan actual repository URL use karna hai.

### Step 4: Credentials

Agar repository public hai, toh generally credentials ki zarurat nahi hoti.

Private repository ke case mein valid Git credentials configure karne honge.

### Step 5: Branch Specification

Example:

```text
*/main
```

Ye Jenkins ko `main` branch use karne ke liye specify karta hai.

Agar repository ki branch `master` hai, toh accordingly branch specification change karna hoga.

### Step 6: Script Path

Jenkins ko batana hota hai ki repository mein Jenkinsfile exactly kahan stored hai.

Example:

```text
Jenkins Pipeline/scripted pipeline/Jenkinsfile-scripted-without-stage
```

Agar Jenkinsfile repository ke root mein nahi hai, toh uska correct relative path provide karna mandatory hai.

### Step 7: Save and Build

1. Apply par click karo.
2. Save par click karo.
3. `Build Now` execute karo.

### Execution Flow

```text
Jenkins Pipeline Job
        |
        v
   Git Repository
        |
        v
   Checkout Source
        |
        v
 Locate Jenkinsfile
        |
        v
 Execute Scripted Pipeline
        |
        v
   Console Output
```

---

## 7. Understanding Jenkins Workspace

Jab Jenkins job execute hoti hai, toh Jenkins us job ke liye workspace use karta hai.

Workspace mein source code aur job execution ke liye required files store hoti hain.

Example:

```text
JENKINS_HOME/
    |
    v
workspace/
    |
    v
Jenkins Scripted Pipeline/
    |
    v
Checked-out source code
```

Workspace ka purpose:

- Source code checkout karna.
- Build files store karna.
- Generated artifacts maintain karna.
- Commands execute karne ke liye working directory provide karna.

**Important:** Workspace ko automatically har build ke baad clean nahi kiya jata. Cleanup behavior configuration aur plugins par depend karta hai.

---

## 8. Pipeline Stage View Plugin

Jab hum Scripted Pipeline execute karte hain, toh Jenkins build result show karta hai.

Lekin named stages ki visual representation dekhne ke liye Stage View feature useful hai.

Iske liye plugin install kiya ja sakta hai:

**Pipeline: Stage View**

### Installation Steps

1. Jenkins Dashboard open karo.
2. Manage Jenkins par jao.
3. Plugins section open karo.
4. Available Plugins search karo.
5. `Pipeline: Stage View` search karo.
6. Plugin install karo.
7. Required restart ya safe restart complete karo.

Plugin install hone ke baad Pipeline job ke andar stage-wise visualization available ho sakta hai.

### Stage View Example

```text
Build          Test          Deploy
  |              |              |
  v              v              v
Success        Success        Success
```

### Stage View ke Benefits

**1. Visual Representation**

Pipeline ke stages ek graphical view mein dikhte hain.

**2. Execution Time**

Har stage ko execute hone mein kitna time laga, ye inspect kar sakte hain.

**3. Stage Logs**

Specific stage ke `Log` option par click karke us stage ke execution logs dekh sakte hain.

**4. Troubleshooting**

Agar kisi stage mein failure hota hai, toh us stage ke logs inspect karke issue identify kar sakte hain.

**Note:** Plugin ka installation Jenkins version aur plugin dependencies ke according safe restart ya restart require kar sakta hai.

---

## 9. Scripted Pipeline With Multiple Stages

Ab existing Scripted Pipeline job ko configure karke multiple stages execute karenge.

### Jenkinsfile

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

### Configuration Changes

1. Jenkins job open karo.
2. Configure par click karo.
3. Pipeline section open karo.
4. SCM configuration same rakho.
5. Script Path ko multiple-stage Jenkinsfile ke path se replace karo.
6. Save karo.
7. Build Now execute karo.

### Expected Stage View

```text
+----------+----------+----------+
|  Build   |   Test   |  Deploy  |
+----------+----------+----------+
| Success  | Success  | Success  |
+----------+----------+----------+
```

Stage View mein stage names Jenkinsfile ke `stage()` blocks se aate hain.

Stage ke logs inspect karne ke liye corresponding stage ke Log option ka use karo.

---

## 10. Creating Declarative Pipeline in Jenkins

Ab same process Declarative Pipeline ke liye follow karenge.

### Step 1: New Item

Jenkins Dashboard mein:

1. New Item par click karo.
2. Job name:

```text
Jenkins Declarative Pipeline
```

3. Pipeline select karo.
4. OK par click karo.

### Step 2: Pipeline from SCM

Pipeline section mein:

```text
Definition: Pipeline script from SCM
SCM: Git
```

### Step 3: Repository URL

Apni GitHub repository ka URL enter karo.

### Step 4: Branch

```text
*/main
```

Actual repository branch ke according value set karo.

### Step 5: Script Path

Example:

```text
Jenkins Pipeline/declarative pipeline/Jenkinsfile-declarative-without-stage
```

### Step 6: Save and Build

Apply → Save → Build Now.

Jenkins repository se Jenkinsfile load karke Declarative Pipeline execute karega.

---

## 11. Declarative Pipeline Default SCM Checkout

Declarative Pipeline ka ek important behavior default SCM checkout hai.

Jab Declarative Pipeline SCM se load hoti hai, toh Jenkins normally source code checkout perform karta hai.

Isliye console output mein pipeline ke actual steps se pehle SCM checkout related logs dikh sakte hain.

Scripted Pipeline mein agar explicitly checkout configure nahi kiya hai, toh pipeline ke andar source checkout step execute nahi hoga.

### Comparison

**Declarative Pipeline**

```text
Load Jenkinsfile from SCM
          |
          v
 Checkout SCM
          |
          v
 Execute Pipeline
          |
          v
 Build / Test / Deploy
```

**Scripted Pipeline**

```text
Load Jenkinsfile from SCM
          |
          v
 Execute Pipeline
          |
          v
 Checkout only if configured
          |
          v
 Build / Test / Deploy
```

**Important clarification:** Jenkinsfile load karne ke liye Jenkins ko repository se Jenkinsfile access karna hi hota hai. Yahan difference pipeline ke workspace mein application source checkout hone ke default behavior ka hai.

Scripted Pipeline mein:

```groovy
node {
    checkout scm

    stage('Build') {
        echo 'Building application'
    }
}
```

Is tarah explicitly checkout add kar sakte hain.

---

## 12. Declarative Pipeline With Multiple Stages

### Jenkinsfile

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

### Explanation

- `pipeline`: Pipeline definition.
- `agent any`: Available eligible agent par execution.
- `stages`: Multiple stages ka container.
- `stage`: Individual stage.
- `steps`: Actual commands.

### Execution Flow

```text
Checkout SCM
     |
     v
   Build
     |
     v
    Test
     |
     v
   Deploy
```

Stage View plugin ke through stages ki execution status aur logs inspect kar sakte hain.

---

## 13. Restart from Stage – Declarative Pipeline

Declarative Pipeline ka important feature hai:

**Restart from Stage**

Is feature ki help se successful previous build ko kisi selected eligible stage se dobara execute kiya ja sakta hai.

Example:

```text
Build
  |
  v
 Test
  |
  v
Deploy
```

Maan lo Build aur Test stages successfully execute ho chuke hain.

Ab kisi reason se Deploy stage ko dobara execute karna hai.

Toh complete pipeline dobara execute karne ki jagah `Restart from Stage` use karke Deploy stage se execution restart kar sakte hain.

### 13.1 Restart from Test

Suppose stages hain:

```text
Build
Test
Deploy
```

Agar Test se restart karte hain:

```text
Build          Test          Deploy
 Skipped        Run            Run
```

Build stage skip ho jayega.

Test aur Deploy execute honge.

### 13.2 Restart from Deploy

Agar Deploy stage select karte hain:

```text
Build          Test          Deploy
 Skipped       Skipped         Run
```

Sirf Deploy stage execute hoga.

### 13.3 Practical Steps

1. Declarative Pipeline job open karo.
2. Successful build select karo.
3. `Restart from Stage` option open karo.
4. Required stage select karo.
5. Run/confirm action execute karo.
6. Stage View aur Console Output inspect karo.

### 13.4 Console Output

Jab pipeline Test stage se restart hoti hai, toh skipped Build stage ke liye output kuch is tarah aa sakta hai:

```text
Stage "Build" skipped due to this build
restarting from stage "Test"
```

### 13.5 Important Behavior

Restart from Stage use karte waqt:

- Selected stage se execution resume hota hai.
- Usse pehle ke eligible stages skip hote hain.
- Baad ke stages normal sequence mein execute hote hain.
- SCM checkout ka behavior phir bhi apply ho sakta hai.

**Important:** Restart from Stage har pipeline situation mein available nahi hota. Ye Declarative Pipeline ke supported stage structure aur Jenkins/plugin configuration par depend karta hai.

---

## 14. Declarative vs Scripted – Final Comparison

| Feature | Declarative | Scripted |
|---|---|---|
| Syntax | `pipeline {}` | `node {}` |
| Agent definition | `agent any` | `node` |
| Stage definition | `stage()` inside `stages` | `stage()` |
| Steps | `steps {}` | Groovy statements |
| SCM checkout | Default checkout behavior | Explicit checkout generally needed |
| Stage View | Supported | Supported |
| Restart from Stage | Supported for eligible pipelines | Same feature not available as Declarative restart |
| Complexity | Structured | Flexible |
| Recommended default | Yes | Special custom logic cases |

### Mentor Clarification

Ek important point yaad rakho:

Scripted Pipeline mein bhi stages define kar sakte hain aur Stage View plugin ke through visualize kar sakte hain.

Difference ye nahi hai ki Scripted Pipeline mein stages nahi hote.

Actual difference syntax, execution model aur kuch Declarative-specific features ka hai.

---

## 15. Troubleshooting

### Problem 1: Jenkinsfile Not Found

Possible reason:

- Script Path incorrect hai.
- File repository ke kisi aur folder mein hai.
- Filename mismatch hai.

Solution:

Repository mein Jenkinsfile ka exact relative path verify karo.

### Problem 2: Branch Not Found

Possible reason:

Jenkins configuration mein `master` set hai, jabki repository mein branch `main` hai.

Solution:

Branch specification correct karo:

```text
*/main
```

### Problem 3: Private Repository Checkout Failed

Possible reason:

Required Git credentials configure nahi hain.

Solution:

Jenkins credentials configuration mein valid credentials add karo aur job mein select karo.

### Problem 4: No Stage View

Possible reason:

Pipeline Stage View plugin installed nahi hai.

Solution:

`Pipeline: Stage View` plugin install karke Jenkins UI refresh/restart karo, as required.

### Problem 5: Declarative Syntax Error

Possible reason:

- Missing curly brace.
- Incorrect block nesting.
- `steps` block missing.
- Invalid Declarative syntax.

Solution:

Jenkinsfile syntax aur indentation/nesting check karo.

### Problem 6: Scripted Pipeline mein Source Code Missing

Possible reason:

Scripted Pipeline mein application source checkout explicitly configure nahi kiya gaya.

Solution:

```groovy
node {
    checkout scm

    stage('Build') {
        echo 'Building application'
    }
}
```

---

## 16. Interview Questions and Answers

### Q1. What is Declarative Pipeline?

Declarative Pipeline is a structured way of defining Jenkins automation using predefined syntax such as `pipeline`, `agent`, `stages`, `stage`, and `steps`.

### Q2. What is Scripted Pipeline?

Scripted Pipeline is a Groovy-based Jenkins Pipeline approach that provides greater programming flexibility.

### Q3. What is the difference between `pipeline` and `node`?

`pipeline` is the root block of Declarative Pipeline, whereas `node` allocates an execution node in Scripted Pipeline.

### Q4. What is the purpose of `agent any`?

It allows Jenkins to execute the pipeline on any available eligible agent.

### Q5. What is the purpose of `steps`?

The `steps` block contains the commands and operations executed within a Declarative Pipeline stage.

### Q6. Does Scripted Pipeline support stages?

Yes. Scripted Pipeline supports named stages using `stage()` blocks.

### Q7. What is Pipeline: Stage View?

It is a Jenkins plugin that provides a visual representation of pipeline stages, their execution status, duration, and logs.

### Q8. What is Restart from Stage?

It allows a supported Declarative Pipeline build to restart from a selected eligible stage instead of executing all earlier stages again.

### Q9. What is the difference between Jenkinsfile and Jenkins Workspace?

Jenkinsfile contains pipeline instructions, whereas Workspace is the directory used by Jenkins to store checked-out source code and build-related files.

### Q10. Why do we use Pipeline script from SCM?

It allows Jenkins to load pipeline definitions directly from a source code repository such as GitHub.

---

## 17. Practical Checklist

### Declarative Pipeline

- [ ] Declarative Pipeline syntax understand karna.
- [ ] `pipeline` block understand karna.
- [ ] `agent any` understand karna.
- [ ] `stages` aur `stage` ka difference.
- [ ] `steps` ke andar commands execute karna.
- [ ] Single-stage Jenkinsfile create karna.
- [ ] Multiple-stage Jenkinsfile execute karna.

### Scripted Pipeline

- [ ] `node` block understand karna.
- [ ] Single-stage-free pipeline execute karna.
- [ ] Multiple-stage pipeline execute karna.
- [ ] Explicit `checkout scm` understand karna.

### Jenkins UI

- [ ] New Pipeline job create karna.
- [ ] Pipeline script from SCM configure karna.
- [ ] Git repository URL configure karna.
- [ ] Correct branch select karna.
- [ ] Script Path configure karna.
- [ ] Build Now execute karna.
- [ ] Console Output inspect karna.
- [ ] Pipeline Stage View plugin install karna.
- [ ] Stage-wise logs inspect karna.
- [ ] Restart from Stage test karna.

---

## 18. Quick Revision Cheat Sheet

| Term | Meaning |
|---|---|
| Declarative Pipeline | Structured Pipeline syntax |
| Scripted Pipeline | Groovy-based Pipeline |
| `pipeline {}` | Declarative root block |
| `node {}` | Scripted execution node |
| `agent any` | Any eligible agent |
| `stages {}` | Multiple stages ka container |
| `stage()` | Individual logical stage |
| `steps {}` | Actual operations |
| `checkout scm` | Configured SCM se source checkout |
| Jenkinsfile | Pipeline definition |
| Workspace | Job execution directory |
| Stage View | Visual pipeline representation |
| Restart from Stage | Selected eligible stage se pipeline restart |

---

## 19. Final Mental Model

```text
                Jenkins Pipeline
                       |
             +---------+---------+
             |                   |
             v                   v
        Declarative           Scripted
             |                   |
             v                   v
        pipeline {}            node {}
             |                   |
             v                   v
          agent                stages
             |                   |
             v                   v
          stages              stage()
             |                   |
             v                   v
          stage()              steps
             |                   |
             v                   v
          steps              Commands
             |
             v
          Commands
```

Dono approaches se automated CI/CD workflows create kar sakte hain.

- Declarative Pipeline: Structured aur recommended default approach.
- Scripted Pipeline: Groovy-based programming flexibility.
- Stage View: Pipeline execution ko visually understand karne ka tool.
- Restart from Stage: Declarative Pipeline ka useful recovery/re-execution feature.

**Next checkpoint:** Declarative Pipeline ka practical project — GitHub se Java application checkout, Maven build, tests execute karna aur Docker image create karne ka workflow.
