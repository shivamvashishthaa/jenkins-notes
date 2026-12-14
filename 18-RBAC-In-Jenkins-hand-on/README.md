# Jenkins RBAC – Practical Implementation (User Creation, Role Configuration & Permission Testing)

## 1. Practical Objective

Is practical ka objective Jenkins mein Role-Based Access Control implement karna hai.

Hum following activities perform karenge:

1. New Jenkins user create karna.
2. New user ke default access ko verify karna.
3. Role-Based Authorization Strategy plugin install karna.
4. Jenkins authorization strategy change karna.
5. Developer Global Role create karna.
6. Role ko required permissions assign karna.
7. User ko role assign karna.
8. Different permissions ke saath user access test karna.

**Expected Result:**

Developer user Jenkins jobs ko view kar sakega, lekin build ya configure nahi kar sakega, kyunki humne usko ye permissions grant nahi ki hain.

---

## 2. Step 1 – Create a New Jenkins User

Sabse pehle Jenkins dashboard open karo.

Navigate:

```text
Dashboard
   |
   v
Manage Jenkins
   |
   v
Users
   |
   v
Create User
```

Jenkins user creation form mein following details provide karni hoti hain:

| Field | Example |
|---|---|
| Username | barry-allen |
| Password | Strong password |
| Confirm Password | Same password |
| Full Name | Barry Allen |
| Email Address | Valid email |

Example:

```text
Username: barry-allen
Full Name: Barry Allen
Email: barry@example.com
```

Yahan `barry-allen` user ka unique login ID hai.

**Important:** Practical mein example credentials use kiye gaye hain. Real environment mein strong unique password use karo. Password ko README, source code ya Git repository mein store mat karo.

User create karne ke baad Jenkins user list mein uska account visible hona chahiye.

---

## 3. Step 2 – Verify Default User Access

Ab Admin account se sign out karo.

Login:

```text
Username: barry-allen
Password: <configured-password>
```

Ab check karo:

- Kya user dashboard access kar pa raha hai?
- Kya existing jobs visible hain?
- Kya console output accessible hai?
- Kya user Jenkins settings access kar pa raha hai?
- Kya user additional users create kar pa raha hai?

### Important Observation

Practical ke initial setup mein Barry ko existing jobs aur administrative areas tak access mil raha tha.

Iska reason tha Jenkins ki existing authorization configuration:

```text
Logged-in users can do anything
```

Is strategy ke under authenticated users ko extensive permissions mil sakti hain.

Isliye sirf new user create karna sufficient nahi hai.

Humein authorization strategy configure karni hogi.

**Security lesson:** User creation aur authorization alag concepts hain. User create hone ka matlab automatically restricted access milna nahi hai.

---

## 4. Step 3 – Install Role-Based Authorization Strategy Plugin

Ab Admin account se login karo.

Navigate:

```text
Manage Jenkins
   |
   v
Plugins
   |
   v
Available Plugins
```

Search:

```text
Role-based Authorization Strategy
```

Plugin select karke install karo.

<text>Plugin documentation:</text>

[Role-Based Authorization Strategy – Jenkins Plugin](https://plugins.jenkins.io/role-strategy/)

### Plugin Ka Purpose

Ye plugin Jenkins mein role-based authorization mechanism provide karta hai.

Iske through hum different types ke roles create kar sakte hain:

| Role Type | Purpose |
|---|---|
| Global Roles | Jenkins-wide permissions |
| Item Roles | Specific jobs/items par permissions |
| Agent Roles | Jenkins agents/nodes par permissions |

Is practical mein hum Global Role create karenge.

### Jenkins Restart

Plugin installation ke baad agar Jenkins restart required ho, toh restart complete hone do.

Restart ke baad verify karo:

```text
Manage Jenkins
   |
   v
Plugins
   |
   v
Installed Plugins
```

Search:

```text
Role-based Authorization Strategy
```

Plugin installed status verify karo.

**Note:** Har plugin installation mein restart mandatory nahi hota. Jenkins plugin manager installation ke dauran jo restart requirement show kare, uske according proceed karo.

---

## 5. Step 4 – Change Jenkins Authorization Strategy

Ab authorization configuration change karni hai.

Navigate:

```text
Manage Jenkins
   |
   v
Security
   |
   v
Authorization
```

Existing authorization strategy kuch is tarah ho sakti hai:

```text
Logged-in users can do anything
```

Ab ise change karke select karo:

```text
Role-Based Strategy
```

Uske baad:

```text
Apply
Save
```

### Is Change Ka Meaning

Pehle authenticated users ko broad permissions mil rahi thi.

Ab Jenkins permissions role assignments ke according evaluate karega.

**Important Warning:**

Authorization strategy change karne se administrator bhi lock out ho sakta hai agar usko required permissions nahi mili hain.

Isliye:

- Admin account ka access verify karo.
- Admin role/permissions pehle plan karo.
- Configuration change karne se pehle recovery/backup approach ready rakho.
- Production Jenkins par bina testing ke authorization strategy change mat karo.

---

## 6. Step 5 – Manage and Assign Roles

Authorization strategy change karne ke baad Jenkins mein role management option available hota hai.

Navigate:

```text
Manage Jenkins
   |
   v
Manage and Assign Roles
```

Yahan generally do important sections milenge:

```text
Manage Roles
Assign Roles
```

In dono ka purpose alag hai:

| Section | Purpose |
|---|---|
| Manage Roles | Roles create karna aur permissions define karna |
| Assign Roles | Users ko roles assign karna |

Pehle role create karenge.

---

## 7. Step 6 – Create Developer Global Role

Navigate:

```text
Manage Jenkins
   |
   v
Manage and Assign Roles
   |
   v
Manage Roles
```

Global Roles section mein new role add karo.

Role name:

```text
developer
```

Add button click karo.

Ab Developer role ke liye permissions select karni hain.

### Permission Configuration

Practical mein Developer role ko basic read access dena hai.

Example permission matrix:

| Permission Category | Permission | Developer |
|---|---|---|
| Overall | Read | Yes |
| Overall | Administer | No |
| Job | Create | Yes |
| Job | Read | Yes |
| Job | Configure | No |
| Job | Build | No |
| Job | Delete | No |
| Run | Delete | No |
| View | Read | Yes |

Workspace aur other categories ki permissions sirf actual requirement ke according select karo.

### Permission Categories Ka Meaning

**Overall/Read**

Jenkins dashboard aur permitted Jenkins pages access karne ke liye.

**Job/Create**

New Jenkins jobs create karne ke liye.

**Job/Read**

Existing jobs aur unki details view karne ke liye.

**Job/Configure**

Job configuration modify karne ke liye.

**Job/Build**

Job execute karne ke liye.

**Job/Delete**

Job delete karne ke liye.

**Run/Delete**

Build records delete karne ke liye.

**View/Read**

Jenkins views read karne ke liye.

### Important Correction

Practical ke demonstration mein Job/Create permission enabled thi, lekin Job/Build aur Job/Configure permissions disabled rakhi gayi thi.

Iska matlab Developer user:

- Existing jobs read kar sakta hai.
- Job creation ki permission rakhta hai.
- Existing jobs configure nahi kar sakta.
- Existing jobs build nahi kar sakta.

`Job/Create` aur `Job/Configure` alag permissions hain.

Job creation permission ko existing jobs modify karne ki permission mat samajhna.

Permissions configure karne ke baad:

```text
Add
Apply
Save
```

Ab Developer Global Role create ho chuka hai.

---

## 8. Step 7 – Add User to Role Assignment Configuration

Ab humein Barry user ko role assignment ke liye register karna hai.

Navigate:

```text
Manage Jenkins
   |
   v
Manage and Assign Roles
   |
   v
Assign Roles
```

Global Roles section mein:

```text
Add User
```

Click karo.

Username provide karo:

```text
barry-allen
```

Okay click karo.

Ab user role assignment table mein visible hona chahiye.

**Important:** Is step mein user ko assignment table mein add kiya ja raha hai. Abhi role ka checkbox select nahi kiya hai.

Ye distinction samajhna important hai:

```text
User Created
     |
     v
User Added to Role Assignment Table
     |
     v
Role Checkbox Selected
     |
     v
Permissions Applied
```

Abhi role checkbox select nahi karoge toh user ko required role permissions nahi milengi.

Apply aur Save karne ke baad Barry se login karke verify karo.

### Expected Result

Agar user ke paas Overall/Read permission nahi hai, toh dashboard access denied ho sakta hai.

Ye expected behavior hai, kyunki user ko abhi Developer role assign nahi kiya gaya hai.

---

## 9. Step 8 – Assign Developer Role to Barry

Ab Admin account se login karo.

Navigate:

```text
Manage Jenkins
   |
   v
Manage and Assign Roles
   |
   v
Assign Roles
```

Global Roles table mein:

```text
User: barry-allen
Role: developer
```

Developer role ke checkbox ko select karo.

Configuration:

| User | Developer Role |
|---|---|
| barry-allen | Checked |

Ab:

```text
Apply
Save
```

Barry ko Developer role assign ho chuka hai.

Ab uski permissions Developer role ke configured permissions ke according evaluate hongi.

---

## 10. Step 9 – Verify Developer User Permissions

Ab Admin account se logout karo aur Barry ke account se login karo.

Check karo:

### Test 1 – Dashboard Access

Expected:

```text
Dashboard accessible
```

Reason:

Developer role ko Overall/Read permission di gayi hai.

### Test 2 – View Existing Jobs

Expected:

```text
Existing jobs visible
```

Reason:

Developer role ko Job/Read permission di gayi hai.

### Test 3 – View Console Output

Expected:

```text
Console output accessible
```

Reason:

User ko job aur permitted run information read karne ki permission hai.

Actual visibility additional permission checks aur job-level configuration par depend kar sakti hai.

### Test 4 – Execute Job

Expected:

```text
Build permission denied
```

Reason:

Humne Developer role ko Job/Build permission nahi di.

### Test 5 – Configure Existing Job

Expected:

```text
Configure permission denied
```

Reason:

Humne Job/Configure permission nahi di.

### Test 6 – Delete Existing Job

Expected:

```text
Delete permission denied
```

Reason:

Humne Job/Delete permission nahi di.

### Final Verification Matrix

| Operation | Expected Result |
|---|---|
| Dashboard access | Allowed |
| View jobs | Allowed |
| View permitted console output | Allowed |
| Create new job | Allowed |
| Build existing job | Denied |
| Configure existing job | Denied |
| Delete existing job | Denied |

Ye results tab expected hain jab kisi other role, group ya permission se additional access inherit nahi ho raha ho.

---

## 11. Important Technical Clarifications

### 11.1 Jenkins Permissions Additive Ho Sakti Hain

Jenkins authorization mein user ko multiple roles ya groups se permissions mil sakti hain.

Example:

```text
Barry Allen
    |
    +---- Developer Role
    |
    +---- QA Role
```

Agar Developer role mein Job/Build denied hai, lekin QA role mein Job/Build allowed hai, toh Barry ko QA role ke through build permission mil sakti hai.

Isliye sirf ek role check karna sufficient nahi hai.

### 11.2 Overall/Read Important Permission Hai

Agar user ko required Overall/Read access nahi milta, toh woh Jenkins dashboard ya basic pages access nahi kar paayega.

Role assignment mein is permission ko carefully configure karna chahiye.

### 11.3 Job/Read, Job/Build Aur Job/Configure Different Hain

```text
Job/Read
   |
   +---- Job details view

Job/Build
   |
   +---- Job execute

Job/Configure
   |
   +---- Job settings modify
```

Ek permission dene ka matlab doosri permissions automatically milna nahi hai.

### 11.4 Global Role vs Item Role

Global Role Jenkins-wide scope mein permissions define karta hai.

Item Role specific jobs/items par permissions control karne ke liye use hota hai.

Example:

```text
Global Role:
developer

Item Role:
payment-job-developer
```

Agar developer ko sirf Payment Service ke jobs ka access dena hai, toh Item Role aur appropriate item pattern use karna zyada suitable ho sakta hai.

### 11.5 Agent Roles

Agent Roles se Jenkins agents/nodes par access control define kiya ja sakta hai.

Example:

- QA agents
- Deployment agents
- Build agents

Ye practical Global Role tak limited hai; Agent Role configure nahi kiya gaya.

---

## 12. Troubleshooting

| Problem | Possible Reason | Check |
|---|---|---|
| User dashboard access nahi kar pa raha | Overall/Read missing | Assigned roles |
| User job nahi dekh pa raha | Job/Read missing | Role permissions |
| User build nahi kar pa raha | Job/Build missing | Build permission |
| User configure kar pa raha hai | Additional role grants permission | All assigned roles |
| Plugin option visible nahi hai | Plugin unavailable/not loaded | Installed plugins |
| Admin access lost | Incorrect authorization configuration | Recovery plan and configuration backup |
| User permissions expected se different hain | Multiple roles/groups | Effective permissions |

---

## 13. Practical Checklist

- [ ] New Jenkins user create kiya.
- [ ] New user ke initial access ko verify kiya.
- [ ] Role-Based Authorization Strategy plugin install kiya.
- [ ] Plugin installation verify ki.
- [ ] Authorization strategy change ki.
- [ ] Developer Global Role create kiya.
- [ ] Overall/Read permission configure ki.
- [ ] Job permissions configure ki.
- [ ] User ko role assignment table mein add kiya.
- [ ] Developer role assign kiya.
- [ ] Barry account se dashboard access verify kiya.
- [ ] Existing jobs read access verify kiya.
- [ ] Build permission restriction test ki.
- [ ] Configure permission restriction test ki.
- [ ] Delete permission restriction test ki.
- [ ] Admin access verify kiya.

---

## 14. Interview Questions

### Q1. How do you implement RBAC in Jenkins?

We can implement RBAC using the Role-Based Authorization Strategy plugin. First, we install the plugin, select Role-Based Strategy under Jenkins authorization settings, create roles with specific permissions, and assign those roles to users.

### Q2. What is the difference between Manage Roles and Assign Roles?

Manage Roles is used to create roles and configure their permissions. Assign Roles is used to associate users with the roles.

### Q3. What happens if a user does not have Overall/Read permission?

The user may be unable to access the Jenkins dashboard and other basic Jenkins pages.

### Q4. Can a user view a job but not execute it?

Yes. Grant Job/Read permission without granting Job/Build permission.

### Q5. What is the difference between Global Role and Item Role?

Global Roles define permissions across Jenkins globally, whereas Item Roles define permissions for specific jobs or items based on configured patterns.

### Q6. Does creating a Jenkins user automatically restrict its permissions?

No. Access depends on the configured authorization strategy and the permissions assigned to that user directly or through roles/groups.

### Q7. Why should we test permissions with separate user accounts?

Testing with separate accounts verifies that authorization rules work as expected and that users cannot perform unauthorized operations.

---

## 15. Quick Revision Cheat Sheet

| Action | Jenkins Location |
|---|---|
| Create User | Manage Jenkins → Users |
| Install RBAC Plugin | Manage Jenkins → Plugins |
| Change Authorization | Manage Jenkins → Security |
| Create Role | Manage and Assign Roles → Manage Roles |
| Assign Role | Manage and Assign Roles → Assign Roles |
| View Jobs | Job/Read |
| Execute Jobs | Job/Build |
| Modify Jobs | Job/Configure |
| Delete Jobs | Job/Delete |

## 16. Final Mental Model

```text
Create Jenkins User
        |
        v
Install Role-Based Authorization Strategy
        |
        v
Select Role-Based Strategy
        |
        v
Create Developer Global Role
        |
        v
Configure Permissions
        |
        v
Add User to Assignment Table
        |
        v
Assign Developer Role
        |
        v
Login with Developer Account
        |
        v
Test Allowed and Denied Operations
```

**Core takeaway:**

Jenkins RBAC mein user identity aur user permissions separate concepts hain.

User create karna first step hai. Actual access control authorization strategy, role configuration aur role assignment se implement hota hai.

Least Privilege principle follow karo: user ko sirf wahi permissions do jo uski responsibility ke liye required hain.

---

## 17. Mentor Checkpoint

Is practical ke baad tumhe ye 3 differences clearly samajhne chahiye:

1. **Create User:** Jenkins mein identity create karna.
2. **Manage Roles:** Role aur uski permissions define karna.
3. **Assign Roles:** User ko defined role dena.

Agla practical karne se pehle ek important exercise: Developer role mein Job/Build permission enable karo aur Barry account se same job execute karke dekho. Isse tum permission change ka actual impact verify kar paoge.
