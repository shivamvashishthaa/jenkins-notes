# Jenkins Agents – Introduction, SSH Configuration & Worker Node Setup

## 1. Introduction to Jenkins Agents

Jenkins mein **Agent** ek machine ya environment hota hai jahan actual build, test aur deployment jobs execute hoti hain.

Jenkins architecture mein do important components hote hain:

1. **Controller (Master):** Jobs ko manage, schedule aur monitor karta hai.
2. **Agent (Worker):** Controller ke instructions ke according actual jobs execute karta hai.

> Modern Jenkins terminology mein Master ko Controller kaha jata hai.

### Controller vs Agent

| Controller | Agent |
|---|---|
| Jobs manage karta hai | Jobs execute karta hai |
| Pipeline schedule karta hai | Build, test, deployment perform karta hai |
| Agents ko coordinate karta hai | Controller se instructions receive karta hai |
| Jenkins UI host karta hai | Build environment provide karta hai |

### Built-in Node

Jenkins installation ke saath ek built-in node milta hai.

By default, Jenkins jobs isi built-in node par execute ho sakti hain.

Lekin production environment mein har job ko controller par execute karna recommended nahi hai.

Isliye separate agents configure kiye jaate hain.

---

## 2. Why Do We Need Jenkins Agents?

Consider karo organization mein three different applications hain:

- Java-based application
- Angular-based application
- Python-based application

In sab applications ke build environments different ho sakte hain.

| Application | Required Environment |
|---|---|
| Java | JDK, Maven |
| Angular | Node.js, npm |
| Python | Python, pip |

Agar saare builds ek hi machine par execute karenge, toh environment conflicts aur resource contention ho sakta hai.

Jenkins agents ki help se hum different environments maintain kar sakte hain.

### Example Architecture

```text
                  Jenkins Controller
                         |
              -----------------------
              |          |          |
              v          v          v
          Java Agent  Angular Agent Python Agent
              |          |          |
            Maven       npm         pip
              |          |          |
          Java Build  UI Build   Python Tests
```

### Benefits of Agents

1. **Environment Isolation:** Har project ka separate environment.
2. **Parallel Execution:** Multiple agents par jobs parallel execute ho sakti hain.
3. **Resource Distribution:** Controller ka load reduce hota hai.
4. **Scalability:** Requirement ke according additional agents add kar sakte hain.
5. **Specialized Builds:** Different operating systems aur tools ke saath builds execute kar sakte hain.

### Important Clarification

Agent par Jenkins controller install karna required nahi hai.

Lekin agent ko Jenkins agent runtime (Remoting) execute karne ke liye compatible Java runtime aur required connectivity chahiye.

SSH-based setup mein Java agent machine par installed hona chahiye.

---

## 3. Jenkins Agent Communication Using SSH

Is practical mein Jenkins Controller aur Worker Node ke beech SSH communication configure karenge.

Architecture:

```text
Jenkins Controller
Ubuntu Server
     |
     | SSH Authentication
     |
     v
Worker Node
Ubuntu Server
     |
     v
Build / Test / Deployment
```

Is setup mein:

- Controller: Jenkins already installed.
- Worker: New Ubuntu EC2 instance.
- Communication: SSH.
- Authentication: SSH Public/Private Key.
- Agent runtime: Jenkins automatically launch karega.

---

## 4. Launch Worker Node on AWS EC2

AWS EC2 console mein new instance launch karni hai.

### Instance Configuration

| Setting | Value |
|---|---|
| Name | worker-node |
| AMI | Ubuntu |
| Key Pair | Existing Jenkins key pair |
| Instance Type | Requirement ke according |
| Security Group | SSH access required |

### Important Security Group Configuration

SSH connection ke liye:

```text
Protocol: TCP
Port: 22
Source: Jenkins Controller IP
```

Production mein SSH ko `0.0.0.0/0` ke liye expose nahi karna chahiye.

HTTP/HTTPS ports tabhi open karo jab worker ko unki actual requirement ho.

**Note:** Worker machine ko Ubuntu select karna important hai agar hum Ubuntu-specific commands execute karne wale hain.

---

## 5. Generate SSH Key Pair on Jenkins Controller

Ab Jenkins Controller machine par SSH key pair generate karenge.

SSH directory:

```bash
cd ~/.ssh
```

Directory ke andar files check karo:

```bash
ls -la
```

SSH key generate karne ke liye:

```bash
ssh-keygen -t ed25519 -C "jenkins-agent"
```

### Command Explanation

| Option | Meaning |
|---|---|
| `ssh-keygen` | SSH key generate karta hai |
| `-t ed25519` | Key algorithm specify karta hai |
| `-C` | Key ke saath comment add karta hai |

Default location accept karne ke liye Enter press karo.

Generated files:

```text
~/.ssh/id_ed25519
~/.ssh/id_ed25519.pub
```

| File | Purpose |
|---|---|
| `id_ed25519` | Private key |
| `id_ed25519.pub` | Public key |

### Private Key vs Public Key

**Private Key:**
- Controller ke paas securely store hoti hai.
- Isse kisi ke saath share nahi karna chahiye.
- Jenkins credentials mein configure hogi.

**Public Key:**
- Worker node par authorized key ke roop mein add hoti hai.
- Iski help se controller authenticate kar sakta hai.

Public key display:

```bash
cat ~/.ssh/id_ed25519.pub
```

Private key display:

```bash
cat ~/.ssh/id_ed25519
```

Private key ko terminal, Git repository, screenshots ya public logs mein expose mat karo.

---

## 6. Configure Worker Node for SSH Authentication

Ab worker Ubuntu machine mein SSH login karo.

```bash
ssh -i ~/Downloads/jenkins-key.pem ubuntu@WORKER_PUBLIC_IP
```

Yahan:
- `-i` private EC2 login key specify karta hai.
- `ubuntu` Ubuntu EC2 ka default username hai.
- `WORKER_PUBLIC_IP` worker machine ka public IP hai.

### Step 1: SSH Directory Check

```bash
ls -la ~/.ssh
```

Agar `.ssh` directory nahi hai:

```bash
mkdir -p ~/.ssh
```

### Step 2: Add Controller Public Key

Worker node par:

```bash
nano ~/.ssh/authorized_keys
```

Controller ki `id_ed25519.pub` file ka complete content copy karke `authorized_keys` mein add karo.

Alternative:

```bash
echo "CONTROLLER_PUBLIC_KEY" >> ~/.ssh/authorized_keys
```

Yahan `CONTROLLER_PUBLIC_KEY` ko actual public key se replace karna hai.

**Important:** `>>` existing keys ko preserve karte hue new key append karta hai. Single `>` existing content overwrite kar sakta hai.

### Step 3: Set SSH Permissions

```bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
```

Permissions ka meaning:

| Permission | Meaning |
|---|---|
| 700 | Owner ko read, write, execute |
| 600 | Owner ko read, write |

SSH permissions incorrect hone par authentication fail ho sakta hai.

### Step 4: Install Java

Worker node par package list update karo:

```bash
sudo apt update
```

Java 17 install karo:

```bash
sudo apt install openjdk-17-jdk -y
```

Verify:

```bash
java -version
```

Jenkins controller aur agent ke liye compatible Java runtime required hai. Java version Jenkins release ki supported Java requirements ke according select karo.

---

## 7. Verify SSH Connection from Controller

Ab controller machine par wapas aao.

SSH connection test:

```bash
ssh ubuntu@WORKER_PUBLIC_IP
```

Agar custom key location ya key filename use kiya hai:

```bash
ssh -i ~/.ssh/id_ed25519 ubuntu@WORKER_PUBLIC_IP
```

First connection par host authenticity confirmation aa sakta hai.

Host fingerprint verify karne ke baad hi trust karo.

Successful connection ke baad:

```bash
exit
```

Ab controller aur worker ke beech SSH authentication configure ho chuki hai.

### SSH Flow

```text
Controller
    |
    | Private Key
    |
    v
SSH Authentication
    |
    v
Worker authorized_keys
    |
    v
Authentication Successful
```

---

## 8. Configure Jenkins Agent from Jenkins UI

Ab Jenkins dashboard open karo.

Navigation:

```text
Manage Jenkins
    |
    v
Nodes
    |
    v
New Node
```

### Step 1: Create New Node

Node name:

```text
worker-node
```

Select:

```text
Permanent Agent
```

### Step 2: Configure Node Details

| Field | Example Value | Purpose |
|---|---|---|
| Node Name | worker-node | Agent identity |
| Description | Worker node for job execution | Node details |
| Number of Executors | 1 | Concurrent job capacity |
| Remote Root Directory | `/home/ubuntu/jenkins` | Agent working directory |
| Labels | `worker-node` | Job scheduling |
| Usage | Use this node as much as possible | Scheduling preference |
| Launch Method | Launch agents via SSH | SSH connection |

### Number of Executors

Executor define karta hai ki ek agent par kitne jobs simultaneously execute ho sakte hain.

Example:

```text
Number of Executors = 1
```

Matlab ek time par ek executor ek job execute karega.

Executors increase karne se CPU, RAM aur disk usage bhi increase ho sakta hai.

### Remote Root Directory

Example:

```text
/home/ubuntu/jenkins
```

Ye directory Jenkins agent ke data aur workspace ke liye use hoti hai.

Workspace generally is structure mein create hota hai:

```text
/home/ubuntu/jenkins/
    |
    v
workspace/
    |
    v
    agent-job/
```

### Labels

Example:

```text
worker-node
```

Label Jenkins pipeline ko batata hai ki job kis agent par execute karni hai.

---

## 9. Configure SSH Credentials in Jenkins

Node configuration mein SSH credentials add karo.

Credentials section:

```text
Add Credentials
```

Kind:

```text
SSH Username with private key
```

Configuration:

| Field | Value |
|---|---|
| Scope | Global |
| ID | worker-node-ssh |
| Username | ubuntu |
| Private Key | Controller private key |
| Description | SSH credentials for worker agent |

Private key field mein controller ki private key ka complete content add karo.

Private key:

```bash
cat ~/.ssh/id_ed25519
```

**Security Note:** Private key ko Jenkins Credentials Store mein securely maintain karo. Isse Jenkinsfile, Git repository ya plain-text configuration mein store mat karo.

Credentials select karne ke baad SSH host key verification strategy configure karo.

Production mein known host keys ko verify karne wali strategy use karni chahiye. Non-verifying strategy security risk create karti hai, kyunki SSH server ki identity verify nahi hoti.

Ab Save par click karo.

---

## 10. Verify Agent Connection

Worker node ke page par jaakar Logs check karo.

Successful configuration ke baad agent status:

```text
Connected
```

Aur node online show hona chahiye.

Agar connection fail hota hai, toh ye check karo:

1. Worker instance running hai?
2. Controller se worker ka port 22 reachable hai?
3. Security Group SSH allow kar raha hai?
4. Correct username use ho raha hai?
5. Private key correct hai?
6. Worker par public key `authorized_keys` mein present hai?
7. SSH permissions correct hain?
8. Java installed aur supported hai?

---

## 11. Execute Jenkins Pipeline on Specific Agent

Ab verify karenge ki Jenkins job actually worker node par execute ho rahi hai.

Declarative Pipeline example:

```groovy
pipeline {

    agent {
        label 'worker-node'
    }

    stages {

        stage('Build') {
            steps {
                echo 'Building application on worker node'
            }
        }

        stage('Test') {
            steps {
                echo 'Running tests on worker node'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying application from worker node'

                sh 'touch new-file.txt'
            }
        }
    }
}
```

### Important Explanation

```groovy
agent {
    label 'worker-node'
}
```

Iska meaning hai ki pipeline ko `worker-node` label wale available agent par execute karna hai.

### Pipeline Execution Flow

```text
Jenkins Controller
       |
       v
Pipeline Triggered
       |
       v
Agent Label Evaluated
       |
       v
worker-node Selected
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
Pipeline Completed
```

---

## 12. Verify Job Execution on Worker Node

Jenkins pipeline successful hone ke baad worker machine par login karo.

Remote root directory:

```bash
cd /home/ubuntu/jenkins
```

Workspace:

```bash
cd workspace
```

Workspace contents:

```bash
ls -la
```

Job directory:

```bash
cd agent-job
```

Check generated file:

```bash
ls -l new-file.txt
```

Agar `new-file.txt` present hai, toh ye verify karta hai ki pipeline ka shell command worker node par execute hua.

### Important Concept: Workspace

Jenkins workspace ek directory hoti hai jahan particular job ke build-related files checkout, create aur process hote hain.

Example:

```text
/home/ubuntu/jenkins/workspace/agent-job/
```

Har job ka generally apna workspace hota hai.

Workspace ko permanent artifact storage ya backup location nahi samajhna chahiye. Cleanup policies ke according files delete bhi ho sakti hain.

---

## 13. Jenkins Agent vs Built-in Node

| Feature | Built-in Node | Separate Agent |
|---|---|---|
| Default availability | Jenkins ke saath | Manually configure |
| Job execution | Possible | Yes |
| Environment isolation | Limited | Better |
| Resource separation | No separate machine required | Separate resources |
| Parallel builds | Executors par depend | Multiple agents possible |
| Production usage | Controller par builds limit karna better | Dedicated agents preferred |

Production architecture mein controller ko job execution se largely free rakhna better practice hai.

---

## 14. Troubleshooting Common Issues

### Issue 1: Permission Denied (publickey)

Possible reasons:
- Wrong SSH username.
- Public key missing.
- Incorrect private key.
- SSH permissions incorrect.

Solution:

Worker:

```bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
```

Controller:

```bash
ssh -i ~/.ssh/id_ed25519 ubuntu@WORKER_PUBLIC_IP
```

### Issue 2: Connection Timed Out

Possible reasons:
- Worker instance stopped.
- Incorrect IP address.
- Security Group port 22 block kar raha hai.
- Network route issue.

Check:

```bash
ssh -v ubuntu@WORKER_PUBLIC_IP
```

### Issue 3: Java Not Found

Worker:

```bash
java -version
```

Install:

```bash
sudo apt update
sudo apt install openjdk-17-jdk -y
```

### Issue 4: Agent Offline

Check:
- SSH connectivity.
- Jenkins agent logs.
- Java compatibility.
- Remote root directory permissions.
- Worker disk space and memory.

### Issue 5: Pipeline Runs on Wrong Node

Pipeline mein correct label check karo:

```groovy
pipeline {
    agent {
        label 'worker-node'
    }
}
```

Ensure karo ki label Jenkins node configuration mein exactly match karta ho.

---

## 15. Important Technical Clarifications

### 15.1 Controller vs Agent Terminology

Modern Jenkins mein Master terminology ko Controller se replace kiya gaya hai.

Isliye documentation aur interviews mein Controller/Agent terminology use karna better hai.

### 15.2 Java Requirement

Agent par full Jenkins controller install nahi hota, lekin Jenkins Remoting agent process execute karne ke liye compatible Java runtime required hota hai.

### 15.3 Public IP vs Private IP

Same VPC mein controller aur worker communicate kar rahe hain toh private IP use karna generally better hai.

Public IP ka use tabhi karo jab network architecture require kare.

### 15.4 SSH Host Key Verification

Host key verification disable karna convenient ho sakta hai, lekin secure production configuration nahi hai.

Known host key verification use karo.

### 15.5 Agent Labels

Labels scheduling mechanism hain. Label kisi physical machine ka hostname ya IP address nahi hota.

### 15.6 Executors

Executors increase karna automatically performance improve nahi karta. Agent ki CPU, RAM, disk aur application requirements consider karni hoti hain.

---

## 16. Practical Checklist

- [ ] Jenkins Controller running.
- [ ] AWS Ubuntu worker instance launched.
- [ ] SSH key pair generated.
- [ ] Public key worker ke `authorized_keys` mein added.
- [ ] SSH directory permission 700.
- [ ] `authorized_keys` permission 600.
- [ ] Worker par compatible Java installed.
- [ ] Controller se SSH connection verified.
- [ ] Jenkins Credentials Store mein SSH credentials added.
- [ ] Jenkins mein permanent agent created.
- [ ] Remote root directory configured.
- [ ] Agent label configured.
- [ ] SSH launch method selected.
- [ ] Agent status Connected/Online.
- [ ] Pipeline mein worker label configured.
- [ ] Pipeline successfully executed.
- [ ] Worker workspace mein generated file verified.

---

## 17. Interview Questions and Answers

### Q1. What is a Jenkins Agent?

A Jenkins Agent is a machine or execution environment that performs build, test, and deployment tasks assigned by the Jenkins Controller.

### Q2. Why do we need Jenkins Agents?

Agents help distribute workloads, isolate build environments, execute jobs in parallel, and prevent the controller from handling unnecessary build workloads.

### Q3. Do we need to install Jenkins on every agent?

No. We do not need to install the Jenkins controller on every agent. The agent needs a compatible Java runtime and Jenkins Remoting agent process.

### Q4. What is the purpose of SSH in Jenkins Agent configuration?

SSH provides secure communication and authentication between the Jenkins Controller and the remote worker machine.

### Q5. What is the difference between Public Key and Private Key?

The public key is placed on the remote machine in `authorized_keys`, while the private key remains securely stored on the client side and is used for authentication.

### Q6. What is an Executor in Jenkins?

An executor represents a job execution slot on a Jenkins node. It determines how many tasks can run concurrently on that node.

### Q7. What is a Jenkins Workspace?

A workspace is a directory associated with a Jenkins job where source code, build files, and other job-related files are stored during execution.

### Q8. What is a Label in Jenkins?

A label is a logical identifier assigned to one or more Jenkins nodes. Pipelines use labels to select suitable agents.

### Q9. Can multiple Jenkins Agents execute jobs simultaneously?

Yes. Multiple agents can execute jobs in parallel, depending on their availability, executor configuration, and pipeline scheduling requirements.

### Q10. Why should we avoid running builds on the Controller?

Running builds on the controller can consume CPU, memory, and disk resources, potentially affecting Jenkins UI responsiveness and job scheduling.

---

## 18. Quick Revision Cheat Sheet

| Concept | Meaning |
|---|---|
| Controller | Job management and orchestration |
| Agent | Actual job execution |
| Built-in Node | Default Jenkins execution node |
| SSH | Secure remote communication |
| Public Key | Added to worker's authorized_keys |
| Private Key | Stored securely in Jenkins credentials |
| Java | Required for agent runtime |
| Executor | Concurrent execution capacity |
| Remote Root Directory | Agent data directory |
| Workspace | Job-specific working directory |
| Label | Agent selection mechanism |
| Remoting | Jenkins controller-agent communication layer |

### Important Commands

```bash
# Generate SSH key pair
ssh-keygen -t ed25519 -C "jenkins-agent"

# Display public key
cat ~/.ssh/id_ed25519.pub

# Display private key
cat ~/.ssh/id_ed25519

# Create SSH directory
mkdir -p ~/.ssh

# Set SSH directory permission
chmod 700 ~/.ssh

# Set authorized_keys permission
chmod 600 ~/.ssh/authorized_keys

# Test SSH connection
ssh ubuntu@WORKER_PUBLIC_IP

# Check Java version
java -version

# Install Java on Ubuntu
sudo apt install openjdk-17-jdk -y
```

---

## 19. Final Mental Model

Jenkins Controller ek manager ki tarah kaam karta hai.

- Controller decide karta hai ki job kab execute hogi.
- Label decide karne mein help karta hai ki job kis agent par execute hogi.
- Agent actual build, test aur deployment commands execute karta hai.
- SSH controller aur worker ke beech secure connection establish karta hai.
- Workspace job-related files store karta hai.

**Remember:**

```text
Controller = Orchestration
Agent      = Execution
SSH        = Secure Connection
Label      = Agent Selection
Executor   = Concurrent Job Capacity
Workspace  = Job Working Directory
```

## 20. Next Learning Checkpoint

Agla important concept hai **Jenkins Agents ke Use Cases aur Multiple Build Environments**.

Ismein samjhenge ki Java, Angular aur Python applications ke liye separate agents kaise use hote hain, aur Jenkins pipeline mein labels ke through correct environment kaise select kiya jata hai.
