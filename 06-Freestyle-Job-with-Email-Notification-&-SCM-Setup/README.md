# Jenkins Freestyle Job – Git SCM, Email Notifications & Troubleshooting

## 1. Introduction

Jenkins Freestyle Job ko configure karke hum source code checkout, application build, execution aur email notifications automate kar sakte hain.

Is documentation mein hum ye concepts cover karenge:

1. Git ko Source Code Management (SCM) ke roop mein configure karna.
2. Jenkins se automatically Git repository checkout karwana.
3. Java application compile aur execute karna.
4. Jenkins plugins install karna.
5. SMTP ke through email notification configure karna.
6. Build failure par email notification receive karna.
7. Build failure ko troubleshoot karna.

---

## 2. Creating a Freestyle Job

Sabse pehle Jenkins Dashboard open karo.

1. **New Item** par click karo.
2. Job name enter karo:

```text
Java Freestyle Job
```

3. **Freestyle Project** select karo.
4. Description optional hai.
5. OK par click karo.

Ab Jenkins job configuration page open ho jayega.

---

## 3. Source Code Management (SCM)

### 3.1 SCM Kya Hai?

SCM ka full form hai **Source Code Management**.

Iska use source code ko manage karne aur version control system se code retrieve karne ke liye hota hai.

Jenkins mein SCM configure karne ke baad Jenkins automatically Git repository se source code checkout kar sakta hai.

Isse humein har build ke liye manually `git clone` command execute karne ki zarurat nahi padti.

### 3.2 Git Configure Karna

Job configuration mein:

1. Source Code Management section par jao.
2. Git select karo.
3. Repository URL enter karo.

Example:

```text
https://github.com/username/repository-name.git
```

**Credentials:**

- Public repository ke liye generally credentials ki requirement nahi hoti.
- Private repository ke liye authentication credentials configure karne padte hain.

Private repository ke credentials Jenkins Credentials Management ke through securely configure kiye ja sakte hain.

### 3.3 Branch Configuration

Repository mein available branch check karo.

Example:

```text
main
```

Jenkins ke Branch Specifier mein enter karo:

```text
*/main
```

Agar repository ki default branch `main` hai, toh Jenkins ko bhi wahi branch checkout karni chahiye.

**Important:** Branch name repository ke actual branch name ke according hona chahiye. `main` aur `master` interchangeable nahi hain.

---

## 4. Building and Running the Java Application

Ab Build Steps section mein Java application compile aur execute karenge.

### 4.1 Execute Shell

Build Steps mein:

1. Add Build Step par click karo.
2. Execute Shell select karo.

### 4.2 Current Working Directory Check Karna

```bash
echo "Printing the current directory"
pwd
```

`pwd` current working directory print karta hai.

Jenkins Git SCM se repository checkout karta hai, toh source code job ke workspace mein available hota hai.

### 4.3 Directory Change Karna

Repository ke andar Java source code `first program` directory mein present hai.

```bash
echo "Changing the directory"
cd "first program"
```

Directory name mein space hone ke kaaran double quotes use kiye gaye hain.

### 4.4 Java File Compile Karna

```bash
echo "Let's compile the Java file"
javac first.java
```

`javac` Java compiler hai.

Ye `.java` source file ko compile karke `.class` bytecode file generate karta hai.

### 4.5 Java Application Execute Karna

```bash
echo "Running the Java application"
java first
```

Java command compiled class ko execute karti hai.

Dhyan rahe:

```bash
java first
```

Yahan `.class` extension nahi lagate.

### 4.6 Complete Build Script

```bash
echo "Printing the current directory"
pwd

echo "Changing the directory"
cd "first program"

echo "Compiling Java file"
javac first.java

echo "Running Java application"
java first
```

Ab Apply → Save → Build Now par click karo.

### Expected Result

Build successful hone par:

- Jenkins repository checkout karega.
- Workspace mein source code available hoga.
- Java file compile hogi.
- Java application execute hogi.
- Console Output mein application ka output dikhega.

---

## 5. Understanding Jenkins Workspace

Jenkins har job ke liye workspace maintain karta hai.

Workspace mein job se related files hoti hain, jaise:

- Git repository ka checked-out source code.
- Compiled `.class` files.
- Build ke dauraan generate hui files.
- Application ke temporary outputs.

Example:

```text
JENKINS_HOME/
    workspace/
        Java Freestyle Job/
            first program/
                first.java
                first.class
```

Actual workspace path Jenkins installation aur configuration par depend karta hai.

**Important:** Git SCM checkout hone ke baad repository ka source code Jenkins workspace mein available hota hai.

Workspace automatically har build ke baad clean nahi hota. Cleanup ke liye separate configuration ya build step ki zarurat ho sakti hai.

---

## 6. Jenkins Plugins

Jenkins plugins ke through additional functionality provide karta hai.

Is configuration mein email notifications ke liye do plugins use honge:

1. Mailer Plugin
2. Email Extension Plugin

### 6.1 Mailer Plugin Install Karna

Jenkins Dashboard → Manage Jenkins → Plugins → Available Plugins.

Search karo:

```text
Mailer
```

### 6.2 Email Extension Plugin Install Karna

Available Plugins mein search karo:

```text
Email Extension
```

Dono plugins install karo.

Installation ke baad agar Jenkins restart required ho, toh restart complete hone do.

### 6.3 Installed Plugins Verify Karna

Manage Jenkins → Plugins → Installed Plugins.

Check karo:

- Mailer
- Email Extension

**Plugin ka purpose:** Jenkins ki basic functionality ko extend karna. Email plugins Jenkins jobs se email notifications send karne mein help karte hain.

---

## 7. Configuring Email Notifications

Plugins install hone ke baad email configuration karni hogi.

Jenkins Dashboard → Manage Jenkins → System.

Email Notification section tak scroll karo.

### 7.1 SMTP Kya Hai?

SMTP ka full form hai:

**Simple Mail Transfer Protocol**

SMTP ka use email send karne ke liye hota hai.

Jenkins SMTP server ke through recipient ko email send karta hai.

### 7.2 Gmail SMTP Configuration

Configuration mein ye values use ki ja sakti hain:

| Setting | Value |
|---|---|
| SMTP Server | `smtp.gmail.com` |
| Default User Email Suffix | `@gmail.com` |
| SMTP Port | `465` |
| Security | SSL |
| Username | Sender Gmail address |
| Password | Google App Password |

### 7.3 Google App Password

Gmail ka normal account password directly use nahi karna chahiye.

Google App Password generate karke Jenkins mein configure kiya ja sakta hai, agar Google Account ke liye ye feature available hai.

Steps:

1. Google Account mein login karo.
2. App Password settings open karo.
3. New App Password create karo.
4. Application name enter karo, example: `Jenkins`.
5. Generate kiya hua App Password copy karo.
6. Jenkins SMTP configuration mein password ke roop mein use karo.

**Security Notes:**

- App Password ko source code mein store mat karo.
- Password ko Git repository mein commit mat karo.
- Jenkins Credentials Management ka use karke secrets securely manage karo.
- Google account ki security requirements aur App Password availability check karo.

### 7.4 Test Email Configuration

Jenkins ke Email Notification section mein:

1. Test configuration by sending test e-mail option select karo.
2. Recipient email address enter karo.
3. Test configuration execute karo.

Agar configuration sahi hai, toh Jenkins success message show karega aur recipient ko test email receive hogi.

Test successful hone ke baad Save par click karo.

---

## 8. Configuring Post-build Actions

Ab Jenkins Job → Configure open karo.

Build Steps ke baad **Post-build Actions** section par jao.

### 8.1 Post-build Action Kya Hai?

Post-build Action woh operation hai jo build execution ke baad perform hota hai.

Examples:

- Email notification send karna.
- Test reports publish karna.
- Build artifacts archive karna.
- Build result ko doosre system ke saath integrate karna.

Is configuration mein hum email notification setup karenge.

### 8.2 Email Notification Configure Karna

Post-build Actions mein:

1. Add post-build action par click karo.
2. Email Notification select karo.
3. Recipient email address enter karo.

Build failure par notification receive karna objective hai.

**Note:** Basic Email Notification aur Email Extension ke triggers alag ho sakte hain. Exact notification behavior selected post-build action aur uski configuration par depend karta hai.

---

## 9. Simulating a Build Failure

Ab hum intentionally ek error create karenge, taaki email notification test kar saken.

### 9.1 Incorrect Branch Configure Karna

Maan lo repository mein branch `main` available hai.

Lekin Jenkins configuration mein hum enter kar dete hain:

```text
*/master
```

Ab Apply → Save → Build Now karo.

### 9.2 Expected Result

Jenkins repository se configured branch checkout karne ki koshish karega.

Lekin agar `master` branch exist nahi karti, toh checkout fail ho jayega.

Build status:

```text
FAILURE
```

### 9.3 Console Output Check Karna

Build History mein failed build open karo.

Console Output check karo.

Error kuch is tarah ho sakta hai:

```text
Couldn't find any revision to build.
Verify the repository and branch configuration for this job.
```

Iska matlab Jenkins configured branch par required revision find nahi kar pa raha.

Possible reasons:

- Incorrect branch name.
- Incorrect repository URL.
- Repository access issue.
- Required branch repository mein available nahi hai.

---

## 10. Troubleshooting the Failure

Ab issue identify karne ke baad repository open karo aur available branch verify karo.

Agar actual branch `main` hai, toh Jenkins job configuration mein wapas jao.

Source Code Management → Branch Specifier:

```text
*/main
```

Save karo aur Build Now execute karo.

### Expected Result

Ab Jenkins:

1. Correct branch checkout karega.
2. Repository source code workspace mein layega.
3. Java directory mein enter karega.
4. Java file compile karega.
5. Application execute karega.
6. Build successful mark karega.

---

## 11. Email Notifications After Build

Build execution ke baad Jenkins configured email recipient ko notification send kar sakta hai.

Email notification mein build result aur Jenkins job ka link mil sakta hai.

Us link se Jenkins job open karke:

- Build details dekh sakte hain.
- Console Output inspect kar sakte hain.
- Build execution ka result verify kar sakte hain.

Is tarah developer ko har baar manually Jenkins Dashboard check karne ki zarurat nahi padti.

### 11.1 Failure Notification Flow

```text
Developer pushes code
        |
        v
Jenkins starts build
        |
        v
Git checkout
        |
        v
Build execution
        |
        v
Build FAILURE
        |
        v
Email Notification
        |
        v
Developer investigates
```

### 11.2 Successful Build Flow

```text
Jenkins starts build
        |
        v
Git checkout
        |
        v
Java compilation
        |
        v
Java application execution
        |
        v
Build SUCCESS
        |
        v
Email Notification
```

---

## 12. Key Learnings

### 12.1 Source Code Management

Pehle Git repository manually shell command se clone ki ja rahi thi.

Ab Jenkins ke Source Code Management section mein Git configure kar diya.

Isse Jenkins automatically repository checkout karta hai.

### 12.2 Email Notifications

Mailer aur Email Extension plugins install kiye.

SMTP configure kiya.

Post-build Action ke through email notification enable ki.

### 12.3 Troubleshooting

Intentionally incorrect branch configure karke build failure generate ki.

Console Output se issue identify kiya aur correct branch configure karke problem resolve ki.

---

## 13. Interview Questions and Answers

### Q1. What is Source Code Management in Jenkins?

Source Code Management allows Jenkins to retrieve source code from version control systems such as Git before executing a build.

### Q2. Why do we configure Git in Jenkins?

To automate source code checkout instead of manually cloning the repository through shell commands.

### Q3. What is a Jenkins Workspace?

A workspace is the directory where Jenkins checks out source code and performs job-related build operations.

### Q4. What is a Jenkins Plugin?

A plugin extends Jenkins functionality by adding additional features and integrations.

### Q5. What is SMTP?

SMTP stands for Simple Mail Transfer Protocol. It is used to send emails between mail clients and mail servers.

### Q6. What is the purpose of the Mailer Plugin?

It provides basic email notification functionality in Jenkins.

### Q7. What is the Email Extension Plugin?

It provides advanced email notification capabilities and configurable email templates and triggers.

### Q8. What is a Post-build Action?

A Post-build Action performs an operation after build execution, such as sending notifications or publishing reports.

### Q9. How do you troubleshoot a Git branch checkout failure?

Check the repository URL, branch name, credentials, repository access, and Jenkins Console Output.

### Q10. Why should we not use a normal Gmail password in Jenkins?

Using an account password directly is not recommended. An application-specific credential or an appropriately configured secure authentication mechanism should be used.

---

## 14. Practical Checklist

- [ ] Create a new Freestyle Job.
- [ ] Configure Git as Source Code Management.
- [ ] Enter repository URL.
- [ ] Configure correct branch.
- [ ] Execute `pwd` to verify workspace.
- [ ] Navigate to Java source directory.
- [ ] Compile Java file using `javac`.
- [ ] Execute Java application.
- [ ] Verify Console Output.
- [ ] Install Mailer Plugin.
- [ ] Install Email Extension Plugin.
- [ ] Configure SMTP settings.
- [ ] Generate and configure Google App Password.
- [ ] Send test email.
- [ ] Configure Post-build Email Notification.
- [ ] Test incorrect branch configuration.
- [ ] Inspect failed build Console Output.
- [ ] Correct branch configuration.
- [ ] Verify successful build and email notification.

---

## 15. Quick Revision Cheat Sheet

| Concept | Purpose |
|---|---|
| SCM | Source code checkout |
| Git | Version control system |
| Branch Specifier | Selects branch to build |
| Workspace | Job's working directory |
| `pwd` | Prints current directory |
| `javac` | Compiles Java source |
| `java` | Executes compiled Java class |
| Plugin | Extends Jenkins functionality |
| SMTP | Sends email |
| Mailer | Basic email notification |
| Email Extension | Advanced email notification |
| Post-build Action | Executes operation after build |
| Console Output | Helps troubleshoot build |

---

## 16. Final Mental Model

```text
Git Repository
      |
      v
Jenkins SCM Checkout
      |
      v
Jenkins Workspace
      |
      v
Java Compilation
      |
      v
Java Application Execution
      |
      v
Build Result
      |
      +------------------+
      |                  |
      v                  v
   SUCCESS             FAILURE
      |                  |
      v                  v
Email Notification  Email Notification
```

**Core Understanding:**

Jenkins Freestyle Job mein SCM configure karne se source code checkout automate hota hai. Build Steps application ko compile aur execute karte hain. Post-build Actions build ke baad additional operations perform karte hain, jaise email notifications.

---

## 17. Next Learning Topic

Freestyle Job ke advanced configuration aur automation concepts ko continue karna. SCM, build execution aur notification workflow ko practically understand karna next concepts ke liye foundation hai.
