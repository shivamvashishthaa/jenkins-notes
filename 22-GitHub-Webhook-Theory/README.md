# Jenkins Webhooks – Introduction, Working & Benefits

## 1. Webhook Kya Hota Hai?

Webhook ek automatic HTTP request hoti hai jo ek system doosre system ko tab send karta hai jab koi specific event occur hota hai.

Simple words mein:

**Webhook = Event hone par automatic notification/request.**

Jenkins CI/CD workflow mein:

- **Source:** GitHub – jahan application ka source code stored hai.
- **Destination:** Jenkins – jo build, test aur deployment execute karta hai.
- **Event:** Developer GitHub repository mein code push karta hai.
- **Action:** GitHub webhook Jenkins ko notify karta hai aur Jenkins pipeline trigger ho sakti hai.

Example:

Developer ne application mein changes kiye aur GitHub par push kar diya. GitHub automatically Jenkins ko HTTP request bhejega. Jenkins request receive karke configured job/pipeline start kar dega.

## 2. Webhook Se Pehle: Manual Build Trigger

Ab tak hamara workflow kuch is tarah tha:

1. Developer local machine par code develop karta hai.
2. Local machine par application test karta hai.
3. Changes GitHub repository mein push karta hai.
4. Jenkins dashboard open karta hai.
5. Required Jenkins job select karta hai.
6. Manually **Build Now** trigger karta hai.
7. Jenkins build aur deployment execute karta hai.

### Manual workflow ki problem

Har code push ke baad developer ko Jenkins dashboard par jaakar build trigger karna padta hai.

Ismein:
- Manual effort lagta hai.
- Build trigger karna bhool sakte hain.
- Developer ko immediate feedback nahi milta.
- Automation ka ek important part manually handle hota hai.

## 3. Webhook Ke Baad: Automatic Build Trigger

Webhook integrate karne ke baad workflow:

1. Developer local machine par code develop karta hai.
2. Code locally test karta hai.
3. GitHub repository mein changes push karta hai.
4. GitHub configured webhook trigger karta hai.
5. GitHub Jenkins ko HTTP request send karta hai.
6. Jenkins request receive karke configured job/pipeline trigger karta hai.
7. Jenkins source code checkout karta hai.
8. Build aur tests execute hote hain.
9. Pipeline mein configured deployment stage execute hota hai.
10. Developer deployed application verify kar sakta hai.

**Important:** Webhook build trigger karta hai. Build, testing aur deployment ka actual execution Jenkins pipeline ki configuration par depend karta hai.

## 4. Webhook Ka Working Flow

```text
Developer
    |
    | 1. Code Changes
    v
Local Application
    |
    | 2. Git Push
    v
GitHub Repository
    |
    | 3. Push Event
    v
GitHub Webhook
    |
    | 4. HTTP Request
    v
Jenkins Server
    |
    | 5. Trigger Pipeline
    v
Jenkins Pipeline
    |
    +------> Checkout
    |
    +------> Build
    |
    +------> Test
    |
    +------> Docker Build & Push
    |
    +------> Deployment
    |
    v
Live Application
```

### Step-by-step explanation

**Step 1: Developer pushes code**

Developer application mein changes karta hai aur GitHub par push karta hai.

**Step 2: GitHub detects the event**

GitHub repository mein configured push event detect hota hai.

**Step 3: Webhook sends HTTP request**

GitHub configured Jenkins webhook endpoint par HTTP request send karta hai.

**Step 4: Jenkins receives the request**

Jenkins request receive karta hai aur configured webhook integration ke according event process karta hai.

**Step 5: Pipeline starts**

Matching Jenkins job automatically trigger ho sakti hai.

**Step 6: Deployment**

Pipeline ke andar deployment stage configured hai toh application deploy ho sakti hai.

## 5. Webhook Ke Benefits

### 5.1 Continuous Integration

Har relevant code push par automatic build trigger kiya ja sakta hai.

Isse developers ke changes frequently integrate aur validate hote hain.

### 5.2 Faster Feedback Loop

Agar developer ke changes ki wajah se build ya test fail hota hai, toh Jenkins failure report kar sakta hai.

Developer ko manually build trigger karne ka wait nahi karna padta.

### 5.3 Reduced Manual Effort

Har push ke baad Jenkins dashboard open karke Build Now click karne ki requirement remove ho jaati hai.

### 5.4 Automatic Synchronization

GitHub aur Jenkins ke beech event-based communication establish hota hai.

GitHub par configured event occur hone par Jenkins ko notification mil sakti hai.

## 6. Webhook vs Manual Build Trigger

| Feature | Manual Trigger | Webhook |
|---|---|---|
| Build initiation | Developer manually | GitHub event se |
| Dashboard interaction | Required | Normally not required |
| Automation | Partial | Higher |
| Human effort | More | Less |
| Feedback | Manual trigger ke baad | Push ke baad automatically |

## 7. Important Technical Clarifications

### 7.1 Webhook aur Poll SCM alag hain

Jenkins mein GitHub changes detect karne ke multiple approaches hain:

- **Webhook:** GitHub event occur hone par Jenkins ko HTTP request bhejta hai.
- **Poll SCM:** Jenkins configured schedule ke according Git repository check karta hai ki changes aaye hain ya nahi.

Webhook event-driven approach hai, jabki Poll SCM scheduled checking approach hai.

### 7.2 Webhook ka matlab deployment guaranteed nahi hai

Webhook sirf configured job ko trigger karne ka mechanism hai.

Deployment tabhi hoga jab:
- Pipeline mein deployment stage configured ho.
- Build aur tests successful hon.
- Required credentials aur deployment environment available hon.

### 7.3 Jenkins publicly reachable hona chahiye

GitHub Cloud ko Jenkins webhook endpoint tak pahunchna hota hai.

Agar Jenkins private network ya local machine par running hai, toh GitHub directly us tak nahi pahunch payega. Securely configured public endpoint, reverse proxy ya suitable tunnel/network integration required ho sakta hai.

### 7.4 Webhook security

Production environment mein webhook endpoint ko secure karna important hai:

- Webhook secret/signature verification use karo.
- HTTPS configure karo.
- Unnecessary public access restrict karo.
- Jenkins credentials aur tokens ko source code mein hardcode mat karo.
- Duplicate webhook deliveries aur repeated builds ko handle karne ka design rakho.

## 8. Practical Implementation Mein Kya Configure Hoga?

Webhook integration ke practical implementation mein broadly ye components configure honge:

1. Jenkins job/pipeline ko GitHub repository se connect karna.
2. Jenkins mein required webhook trigger enable karna.
3. GitHub repository ki Webhooks settings mein Jenkins endpoint configure karna.
4. Push event select karna.
5. Webhook delivery verify karna.
6. GitHub par code push karke automatic build test karna.

Jenkins ke GitHub integration plugin aur job type ke according exact configuration vary kar sakti hai.

## 9. Troubleshooting Checklist

| Problem | Possible Reason |
|---|---|
| Push ke baad build start nahi hua | Jenkins webhook trigger enabled nahi hai |
| GitHub webhook delivery failed | Jenkins endpoint reachable nahi hai |
| HTTP 404 | Incorrect webhook endpoint |
| HTTP 403 | Authentication, permission ya security issue |
| Build multiple times start hua | Multiple triggers/webhooks configured hain |
| Build start hua, deployment fail hua | Pipeline deployment stage ya credentials issue |

## 10. Interview Questions & Answers

**Q1. What is a webhook?**

A webhook is an automated HTTP request sent from one application to another when a specific event occurs. In Jenkins, GitHub can send a webhook notification when code is pushed, triggering a configured pipeline.

**Q2. Why do we use webhooks in Jenkins?**

We use webhooks to automatically trigger Jenkins jobs when relevant events occur in source control systems such as GitHub. This reduces manual effort and improves the CI feedback cycle.

**Q3. What happens when a developer pushes code to GitHub?**

GitHub detects the push event and sends an HTTP request to the configured Jenkins webhook endpoint. Jenkins processes the event and triggers the corresponding job if its configuration matches.

**Q4. What is the difference between Webhook and Poll SCM?**

Webhook is event-driven: GitHub notifies Jenkins when a configured event occurs. Poll SCM is schedule-driven: Jenkins periodically checks the repository for changes.

**Q5. Does a webhook automatically deploy an application?**

No. A webhook can trigger a Jenkins pipeline. Deployment happens only if the pipeline contains a deployment stage and its required conditions are satisfied.

**Q6. Why might a GitHub webhook fail to reach Jenkins?**

Jenkins may not be publicly reachable, the webhook URL may be incorrect, or network, firewall, authentication or security configuration may block the request.

## 11. Practical Understanding Checklist

- [ ] Webhook definition understood.
- [ ] Manual build trigger workflow understood.
- [ ] Automatic webhook workflow understood.
- [ ] GitHub as source and Jenkins as destination understood.
- [ ] HTTP request and push event relationship understood.
- [ ] Webhook vs Poll SCM difference understood.
- [ ] Webhook and deployment distinction understood.
- [ ] Basic webhook security understood.

## 12. Quick Revision Cheat Sheet

| Term | Meaning |
|---|---|
| Webhook | Event-based automatic HTTP request |
| Source | GitHub |
| Destination | Jenkins |
| Event | Push |
| Trigger | Jenkins job/pipeline |
| CI | Continuous Integration |
| Poll SCM | Scheduled repository checking |
| Deployment | Pipeline stage that releases application |

## 13. Final Mental Model

Webhook ko ek automatic messenger ki tarah samjho.

Developer GitHub par code push karta hai. GitHub Jenkins ko message bhejta hai ki repository mein changes aaye hain. Jenkins configured pipeline trigger karta hai, aur pipeline build, testing aur deployment execute kar sakti hai.

**Without Webhook:** Developer → GitHub → Jenkins Dashboard → Manual Build.

**With Webhook:** Developer → GitHub → Webhook → Jenkins → Automatic Pipeline Trigger.

## 14. Next Topic

**Jenkins + GitHub Webhook – Practical Implementation**

Agla practical focus hoga:
- Jenkins mein webhook trigger configuration.
- GitHub repository mein webhook setup.
- Webhook delivery testing.
- Code push karke automatic Jenkins build verify karna.
