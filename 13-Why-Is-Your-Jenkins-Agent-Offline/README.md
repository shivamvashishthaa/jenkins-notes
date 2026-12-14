# Jenkins Master (Controller) Configuration – Agent Troubleshooting & Python Application Execution

## 1. Introduction

Previous topic mein humne Jenkins Controller aur Agent configure karna seekha tha.

Ab hum practical scenario mein do important tasks perform karenge:

1. AWS par worker node offline hone ki problem troubleshoot karna.
2. Worker node par Python application ke liye Docker-based pipeline execute karna.

### Controller vs Agent – Quick Revision

| Component | Responsibility |
|---|---|
| Jenkins Controller | Job trigger, scheduling, orchestration |
| Jenkins Agent | Actual build, test aur deployment execution |

Example:

```text
             Jenkins Controller
                     |
                     | Trigger Job
                     v
                Jenkins Agent
                     |
             ------------------
             |        |       |
           Build    Test    Docker
```

Controller ko application build karne ke liye har dependency install karna necessary nahi hai. Dependencies us agent par honi chahiye jahan actual job execute ho rahi hai.

---

## 2. Troubleshooting AWS Worker Node

### Problem: Agent Offline

AWS EC2 par instances restart karne ke baad ek common issue aa sakta hai.

AWS EC2 instance ko stop/start karne par uska public IPv4 address change ho sakta hai, agar static Elastic IP use nahi kiya gaya ho.

Example:

```text
Old Worker Public IP:
13.201.10.100

New Worker Public IP:
13.201.20.200
```

Jenkins ke node configuration mein agar old IP saved hai, toh Jenkins new worker IP se connect nahi kar payega.

### Symptoms

Jenkins dashboard mein:

```text
worker-node = OFFLINE
```

Node logs mein:

```text
Connection timed out
```

Pipeline console mein:

```text
The node is offline
```

### Root Cause

Worker node ka public IP change ho gaya, lekin Jenkins configuration mein old IP stored hai.

---

## 3. Update Jenkins Controller URL

EC2 restart ke baad Controller ka public IP bhi change ho sakta hai.

Jenkins location configuration file:

```bash
/var/lib/jenkins/jenkins.model.JenkinsLocationConfiguration.xml
```

File edit karne ke liye:

```bash
sudo nano /var/lib/jenkins/jenkins.model.JenkinsLocationConfiguration.xml
```

Yahan Jenkins URL ko current accessible address ke according update karna pad sakta hai.

Example:

```text
http://CURRENT_CONTROLLER_PUBLIC_IP:8080/
```

Configuration change ke baad:

```bash
sudo systemctl restart jenkins
```

Status check:

```bash
sudo systemctl status jenkins
```

**Important clarification:** Controller URL update karna aur Agent SSH connection fix karna do alag tasks hain. Controller URL Jenkins ki advertised location ko configure karta hai; worker ka SSH host address node configuration mein separately update hota hai.

Production mein reverse proxy aur DNS-based stable HTTPS URL use karna better hai.

---

## 4. Verify Worker SSH Connectivity

Ab controller se worker node ka SSH connection test karenge.

```bash
ssh ubuntu@WORKER_PUBLIC_IP
```

Agar custom private key use ho rahi hai:

```bash
ssh -i ~/.ssh/id_ed25519 ubuntu@WORKER_PUBLIC_IP
```

Successful connection ka meaning:

- Network connectivity available hai.
- SSH service reachable hai.
- SSH authentication successful hai.

Worker workspace verify karo:

```bash
cd /home/ubuntu/jenkins/workspace
ls -la
```

Agar existing job directory present hai, toh worker ka existing workspace accessible hai.

### Important Observation

Agar SSH successful hai lekin Jenkins agent offline hai, toh iska matlab SSH key exchange necessarily problem nahi hai.

Jenkins UI mein configured SSH host address bhi verify karna chahiye.

---

## 5. Update Worker Node IP in Jenkins UI

Jenkins dashboard open karo.

Navigation:

```text
Manage Jenkins
      |
      v
Nodes
      |
      v
worker-node
      |
      v
Configure
```

Configuration mein SSH host field locate karo.

Old IP replace karke new worker public IP add karo.

Example:

```text
Old:
13.201.10.100

New:
13.201.20.200
```

Save karne ke baad:

1. Worker node ko temporarily offline mark karo.
2. Node ko dobara online lao.
3. Agent launch logs check karo.
4. Connection establish hone ka wait karo.

Expected result:

```text
Agent successfully connected
Status: Online
```

Ab Jenkins pipeline dobara trigger karo.

### Permanent Solution: Elastic IP or DNS

Har restart ke baad manually IP update karna scalable solution nahi hai.

AWS Elastic IP ek static public IPv4 address provide karta hai.

Alternative:

- Private IP through same VPC.
- Stable DNS hostname.
- Private networking / VPN / bastion architecture.

Production environment mein private networking aur stable DNS generally preferred hote hain.

---

## 6. First Pipeline Execution – Docker Not Found

Ab agent online hai, lekin pipeline execute karte waqt ek nayi problem aati hai.

Console output:

```text
docker: command not found
```

### Root Cause

Jenkins job worker node par execute ho rahi hai.

Docker controller par installed ho sakta hai, lekin agent par installed nahi hai.

Remember:

**Pipeline jis agent par execute hoti hai, us agent ke environment aur installed dependencies ka use karti hai.**

Agar Docker command execute karni hai, toh worker node par Docker CLI aur Docker Engine available hone chahiye.

### Verify Docker Installation

Worker node par:

```bash
docker --version
```

Agar command unavailable hai, Docker install karna padega.

---

## 7. Install Docker on Ubuntu Worker Node

Sabse pehle package repository update karo:

```bash
sudo apt update
```

Docker Ubuntu package install karo:

```bash
sudo apt install docker.io -y
```

### Command Explanation

| Command / Option | Purpose |
|---|---|
| `sudo` | Administrative privileges |
| `apt` | Ubuntu package manager |
| `update` | Package index refresh |
| `install` | Package install |
| `docker.io` | Ubuntu repository ka Docker package |
| `-y` | Installation confirmation automatically accept |

Docker service check:

```bash
sudo systemctl status docker
```

Docker version:

```bash
docker --version
```

**Note:** `docker.io` Ubuntu repository ka package hai. Production mein Docker Engine ke supported installation channel aur version requirements ko follow karna chahiye.

---

## 8. Docker Permission Denied Error

Docker install hone ke baad bhi pipeline fail ho sakti hai.

Error:

```text
permission denied while trying to connect
to the Docker daemon socket
```

### Why Does This Happen?

Docker CLI daemon se communicate karne ke liye Unix socket use karta hai.

Default socket:

```text
/var/run/docker.sock
```

Docker daemon ko access karne ke liye user ke paas required permissions honi chahiye.

Example:

```text
Jenkins Pipeline
      |
      v
Worker Node
      |
      v
Ubuntu User
      |
      v
Docker CLI
      |
      v
/var/run/docker.sock
      |
      v
Docker Daemon
```

Agar `ubuntu` user ko Docker socket access nahi hai, toh command permission denied error degi.

### Identify the Executing User

Worker node par:

```bash
whoami
```

Jenkins pipeline mein bhi check kar sakte ho:

```groovy
sh 'whoami'
```

Is practical mein job `ubuntu` user ke through execute ho rahi hai.

### Add User to Docker Group

```bash
sudo usermod -aG docker ubuntu
```

### Command Explanation

| Option | Meaning |
|---|---|
| `usermod` | Existing user configuration modify karta hai |
| `-a` | Existing groups preserve karke append karta hai |
| `-G` | Supplementary groups specify karta hai |
| `docker` | Docker group |
| `ubuntu` | User jise group membership deni hai |

**Important:** `-aG` use karna zaroori hai. Sirf `-G` use karne se existing supplementary groups replace ho sakte hain.

### Apply Group Membership

Existing SSH session mein new group membership immediately available nahi hoti.

Worker machine reboot kar sakte ho:

```bash
sudo reboot
```

Ya fresh login session establish karo.

Verify:

```bash
groups ubuntu
```

Docker group list mein present honi chahiye.

Docker test:

```bash
docker ps
```

### Security Warning

Docker group membership effectively root-level privileges provide kar sakti hai.

Isliye production environments mein arbitrary users ko Docker group membership dena security risk hai.

---

## 9. Verify Docker Access on Worker Node

Worker par:

```bash
docker --version
```

Running containers:

```bash
docker ps
```

Docker daemon status:

```bash
sudo systemctl status docker
```

Agar `docker ps` bina sudo ke successful execute hota hai, toh current user ke paas Docker socket access hai.

Ab Jenkins pipeline dobara execute kar sakte hain.

---

## 10. Understand the Different Pipeline Failures

Is practical mein multiple failures aaye. Unhe separately understand karna important hai.

| Build Stage | Error | Root Cause | Solution |
|---|---|---|---|
| Agent connection | Connection timed out | Old worker IP | Jenkins node host update |
| Docker build | Docker not found | Docker not installed | Install Docker |
| Docker command | Permission denied | Docker socket access missing | User/group permissions |
| Application execution | Application error | Application-level issue | Inspect app logs/configuration |

**Mentor Note:** Har failure ka root cause alag tha. Docker install karne se SSH issue fix nahi hota, aur Docker group permission fix karne se application bugs solve nahi hote.

Production troubleshooting mein ek time par ek problem isolate karni chahiye.

---

## 11. Jenkins Pipeline for Application Execution

Ab pipeline ka objective hai:

1. Git repository clone karna.
2. Application build karna.
3. Tests execute karna.
4. Docker image build karna.
5. Docker container run karna.

Example Declarative Pipeline:

```groovy
pipeline {

    agent {
        label 'worker-node'
    }

    stages {

        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/USERNAME/REPOSITORY.git'
            }
        }

        stage('Build') {
            steps {
                echo 'Building application'

                // Example Python project dependency setup
                sh 'python3 --version'
                sh 'pip3 --version'
            }
        }

        stage('Test') {
            steps {
                echo 'Running application tests'

                sh 'python3 -m pytest'
            }
        }

        stage('Docker Build') {
            steps {
                echo 'Building Docker image'

                sh 'docker build -t python-app:latest .'
            }
        }

        stage('Docker Run') {
            steps {
                echo 'Running Docker container'

                sh '''
                    docker rm -f python-app || true

                    docker run -d \
                        --name python-app \
                        python-app:latest
                '''
            }
        }
    }
}
```

**Note:** Ye illustrative pipeline hai. Actual repository mein `requirements.txt`, tests, Dockerfile aur application-specific startup configuration available honi chahiye.

Agar Python application test nahi use karti, toh pytest command ko actual test command se replace karna hoga.

---

## 12. Dockerfile Example for Python Application

Worker node par Docker image build karne ke liye repository mein Dockerfile hona chahiye.

Example:

```dockerfile
FROM python:3.12-slim

WORKDIR /app

COPY requirements.txt .

RUN pip install --no-cache-dir -r requirements.txt

COPY . .

CMD ["python", "app.py"]
```

### Explanation

| Instruction | Purpose |
|---|---|
| `FROM` | Base Python image |
| `WORKDIR` | Working directory set |
| `COPY` | Project files copy |
| `RUN` | Dependencies install |
| `CMD` | Container startup command |

Example `requirements.txt`:

```text
flask
```

Example `app.py`:

```python
from flask import Flask

app = Flask(__name__)

@app.route("/")
def home():
    return "Python application running on Jenkins Agent!"

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=5000)
```

Container ko external port par expose karne ke liye:

```bash
docker run -d \
  --name python-app \
  -p 5000:5000 \
  python-app:latest
```

Yahan `-p 5000:5000` host port 5000 ko container port 5000 se map karta hai.

---

## 13. Pipeline Execution Flow

Complete execution:

```text
             Jenkins Controller
                     |
                     v
               Trigger Pipeline
                     |
                     v
            Select worker-node label
                     |
                     v
              Jenkins Agent
                     |
                     v
              Git Checkout
                     |
                     v
                Build App
                     |
                     v
                Run Tests
                     |
                     v
              Docker Build
                     |
                     v
               Docker Run
                     |
                     v
              Pipeline Success
```

Yahan actual commands worker node par execute ho rahi hain.

Controller ka primary responsibility orchestration aur monitoring hai.

---

## 14. Important Production-Level Clarifications

### 14.1 Public IP Change Is Not Always a Jenkins Issue

Agar AWS public IP change ho gaya hai aur Jenkins SSH connection fail ho raha hai, toh pehle network endpoint verify karo.

SSH key dobara generate karne ki zaroorat nahi hoti agar existing key pair valid hai aur authorized key unchanged hai.

### 14.2 Controller URL and Agent Host Are Different

- Jenkins Controller URL: Jenkins ki advertised location.
- Agent Host: Worker machine ka SSH endpoint.

Dono ko confuse nahi karna hai.

### 14.3 Docker Group Is Highly Privileged

Docker group membership ko ordinary user permission mat samjho.

Docker daemon access powerful operations allow kar sakta hai. Trusted users aur isolated build environments use karo.

### 14.4 Docker Image Build and Docker Push Are Different

```text
docker build
```

Local Docker image create karta hai.

```text
docker push
```

Image ko configured container registry mein upload karta hai.

Is practical mein focus image build aur container run par hai. Registry push separate topic hai.

### 14.5 Production Pipeline Improvement

Real production pipeline mein additional controls hone chahiye:

- Versioned image tags; `latest` par dependency avoid karo.
- Unit and integration tests.
- Dependency vulnerability scanning.
- Image security scanning.
- Registry authentication through Jenkins credentials.
- Deployment health verification.
- Cleanup of old containers and images.

---

## 15. Practical Troubleshooting Checklist

### Agent Connectivity

- [ ] AWS worker instance running.
- [ ] Correct public/private IP configured.
- [ ] SSH port 22 reachable.
- [ ] Correct SSH username.
- [ ] SSH public key configured.
- [ ] Jenkins agent status online.

### Docker Environment

- [ ] Docker installed on worker.
- [ ] Docker daemon running.
- [ ] Correct user executing pipeline.
- [ ] Docker group permission configured, if using that approach.
- [ ] `docker ps` successful without sudo.

### Pipeline

- [ ] Correct agent label.
- [ ] Git checkout successful.
- [ ] Python available.
- [ ] Dependencies installed.
- [ ] Tests passed.
- [ ] Dockerfile available.
- [ ] Docker image built.
- [ ] Container started successfully.

---

## 16. Interview Questions and Answers

### Q1. Why does a Jenkins Agent become offline after restarting an AWS EC2 instance?

An EC2 instance may receive a different public IPv4 address after a stop/start operation if an Elastic IP is not associated with it. If Jenkins still has the previous SSH host address configured, the agent connection fails.

### Q2. How do you troubleshoot a Jenkins Agent showing Connection Timed Out?

I verify the instance state, current IP address, SSH port connectivity, security group rules, routing, and Jenkins node configuration.

### Q3. Why do we install Docker on the Jenkins Agent instead of the Controller?

Because the pipeline executes on the selected agent. Docker CLI and daemon access must be available in the execution environment where Docker commands are running.

### Q4. What causes Docker permission denied errors in Jenkins?

The user executing the pipeline may not have permission to access the Docker daemon socket at `/var/run/docker.sock`.

### Q5. How can you resolve Docker socket permission issues?

One approach is adding the trusted execution user to the Docker group and establishing a new login session. However, Docker group membership provides highly privileged access, so production security must be considered.

### Q6. What is the difference between Docker not found and Docker permission denied?

- Docker not found: Docker CLI is unavailable in the execution environment or missing from PATH.
- Docker permission denied: Docker CLI exists, but the user cannot access the Docker daemon.

### Q7. What does `usermod -aG docker ubuntu` do?

It adds the Ubuntu user to the Docker supplementary group while preserving existing supplementary group memberships.

### Q8. Does installing Docker on the Controller automatically make it available on Agents?

No. Each agent has its own execution environment. Docker must be installed and configured on the agent where the job executes.

---

## 17. Quick Revision Cheat Sheet

| Command | Purpose |
|---|---|
| `sudo apt update` | Refresh package index |
| `sudo apt install docker.io -y` | Install Docker package |
| `docker --version` | Verify Docker CLI |
| `sudo systemctl status docker` | Check Docker service |
| `docker ps` | List running containers |
| `whoami` | Identify current user |
| `groups ubuntu` | Check user's groups |
| `sudo usermod -aG docker ubuntu` | Add user to Docker group |
| `sudo reboot` | Restart worker machine |
| `ssh ubuntu@IP` | Connect to worker |
| `sudo systemctl restart jenkins` | Restart Jenkins Controller service |

---

## 18. Final Mental Model

Is practical ka complete lesson:

```text
AWS Instance Restart
        |
        v
Public IP Changed
        |
        v
Jenkins Agent Offline
        |
        v
Update Worker SSH Host
        |
        v
Agent Online
        |
        v
Pipeline Execution
        |
        v
Docker Not Found
        |
        v
Install Docker
        |
        v
Docker Permission Denied
        |
        v
Fix User Permissions
        |
        v
Docker Build and Run
        |
        v
Successful Pipeline
```

**Remember:**

- Controller = Job orchestration.
- Agent = Job execution.
- SSH = Controller-Agent communication.
- Docker CLI = Docker commands.
- Docker Socket = CLI aur daemon communication.
- Docker Group = Docker access permission.
- Pipeline Label = Agent selection.
