# Active Directory Home Lab — Learning How Identity and Access Actually Work

> A self-directed lab I'm building to understand — not just configure — how directory services, authentication, and access control fit together in a Windows environment. I'm preparing for a role in IT/systems administration, and I wanted the concepts I'm studying to become something I could reason about, not just memorize.
---

## Why I built this

I kept running into the same wall while studying: I could recite what Active Directory, DNS, DHCP, and Group Policy *were*, but I couldn't really explain how they depended on each other, or what actually happens when a user logs in. Definitions weren't turning into understanding.

So I built the thing from scratch. One Windows Server, a fake company (`corp.marc.com`), and a rule for myself: **don't move to the next step until I can explain why the last one was necessary.** This repo is the record of that — what I set up, what broke, what confused me, and what finally made it click.

It's a work in progress on purpose. Part 1 (below) builds the foundation of *identity* — who exists on the network. Part 2 is where the study gets to the part I actually care about most: *access* — passwords, permissions, and how credentials are controlled.

---

## The lab

| Piece | What it is | Value |
|---|---|---|
| **NB-DC01** | The domain controller — the "gatekeeper" holding all accounts | `192.168.163.133` (static) |
| **`corp.marc.com`** | The domain — the whole network "kingdom" | NetBIOS: `CORP` |
| **Network** | Isolated lab subnet in VirtualBox | `192.168.163.0/24` |

<img width="2720" height="2000" alt="ad_lab_network_topology" src="https://github.com/user-attachments/assets/b9e53c4a-2ad9-4173-8fd2-6f754650710f" />

---
## The Setup: Getting Things Ready:
### Setting Up Server 2022
<img width="965" height="712" alt="Screenshot 2026-07-14 at 11 33 11 PM" src="https://github.com/user-attachments/assets/452a4737-77c2-4e16-989f-d1ebb8229908" />

### Setting Up Active Directory
*Notice that the Orginal Server name was WIN-LAAM34FL0AK, later changed to NB-DC01*
<img width="1011" height="771" alt="Screenshot 2026-07-15 at 7 33 05 PM" src="https://github.com/user-attachments/assets/c9b6717c-1c19-452a-80d0-5a366e0ea506" />

<img width="1390" height="775" alt="AD DS Conf" src="https://github.com/user-attachments/assets/1391114d-0c15-4499-929d-59188066ae84" />





## Part 1 — Building identity (what I did, and what each step taught me)

### Phase 1: Standing up the domain controller
I installed Windows Server 2022 and promoted it to a domain controller. The first thing that actually taught me something wasn't a feature — it was being forced to give the server a **static IP**.

**What clicked:** every other machine on the network is going to be told "ask this server to log you in and to look up names." If that server's address could change out from under them, the whole network would break. Infrastructure has to sit still. That's the difference between a server and a client, and I didn't really *get* it until I had to configure it.

<img width="1284" height="871" alt="Server Static IP Conf" src="https://github.com/user-attachments/assets/3dd2cf15-2159-4188-9cf3-b922a9607116" />

<img width="1123" height="670" alt="Screenshot 2026-07-26 at 7 46 10 PM" src="https://github.com/user-attachments/assets/19ca9eca-3af1-4e06-a3c4-44d46a0d9b69" />


### Phase 2: DNS — the piece I didn't know I already had
At one point I panicked because I didn't remember ever installing DNS. It turned out DNS had been installed automatically when I promoted the domain controller.

**What clicked:** a Windows domain *cannot exist* without DNS — it's how clients even find the domain controller to authenticate against. DNS isn't a separate add-on to Active Directory; it's the foundation AD stands on. The "phone book" works in both the ways clients rely on: looking up the domain itself, and looking up the server by its full name. If clients can't resolve names, they can't find the DC to log in. Realizing that reframed how I think about the whole stack: names have to resolve before anything else can happen.

#### Test Name Resolve: 
** Host A is pointing too IP 192.168.163.133

<img width="1361" height="968" alt="DNS Manager Conf2 1" src="https://github.com/user-attachments/assets/b64f4859-b940-4ce7-999b-aea604a37e21" />

#### Verify Test Name Resolve:

<img width="1374" height="710" alt="NB-DC01 DNS Res2 1PS" src="https://github.com/user-attachments/assets/8c97e95b-fab3-434b-9201-bf61f9477215" />

#### Creating Reverse Lookup Zones 

**Why: Scavenges stale records and updates them automatically, so the "phone book" stays accurate**

<img width="1321" height="930" alt="Reverese Zone lookup2 2" src="https://github.com/user-attachments/assets/0b49de93-afb5-4396-913d-bce94e1b68f2" />


<img width="1914" height="1045" alt="DNS AutoAging Setup2 2 1" src="https://github.com/user-attachments/assets/64d02981-3970-4f1b-a63f-48c75b95a84f" />



### Phase 3: DHCP — and why the network wouldn't just let me turn it on
I had DHCP installed but it refused to hand out addresses. The error said it wasn't "authorized."

**What clicked:** In a domain, Windows deliberately blocks a DHCP server from handing out addresses  until it's been authorized in Active Directory. It's a security control — it stops a rogue DHCP server from hijacking the network by handing out bad configuration. That was the first moment access control showed up as a *theme*: the system defaults to "no" and makes you prove you're allowed. I authorized it, created the address pool, and set the options that tell every client where to find DNS and the gateway.

####  PowerShell Command (CLI) Running Server Confirmation 

<img width="1746" height="541" alt="Serv Running Conf3 1" src="https://github.com/user-attachments/assets/facc8b3d-2f9e-49eb-b383-727dbc6a9430" />

#### Create Address Pool

<img width="1885" height="1052" alt="Create Address Pool3 2" src="https://github.com/user-attachments/assets/63c3a55f-57f7-4e9b-80bc-439b2691188a" />

##### DHCP Scope Completion:

<img width="1912" height="1052" alt="DHCP Scope Completion3 2 1" src="https://github.com/user-attachments/assets/00bf1559-f4a9-4bf1-93a2-17895c062bdf" />

##### PowerShell Command Line(CLI) DHCP server scope verification:

<img width="1502" height="312" alt="PowerShell CLI Scop Conf3 2 2" src="https://github.com/user-attachments/assets/e1e02ebf-2393-4a29-9032-25ae00948f0b" />

### Phase4: Users, groups, and structure — where automation started to make sense
I built an organized folder structure (OUs) for departments, then created users. Doing the first few by hand in the GUI was tedious; doing 20 that way would have been miserable.

**What clicked:** this is *why* PowerShell exists in this world. I wrote a script that reads a spreadsheet and creates every account with a consistent username scheme, drops each person into their department's folder, and forces a password reset on first login. Then I built security groups and had a script auto-fill them by reading each user's department. Twenty users, correct and identical, in seconds. Automation stopped being a buzzword and became an obvious answer to a real problem I'd just felt.
```
corp.marc.com
└── OU=Northbridge
    ├── OU=Workstations
    ├── OU=Servers
    ├── OU=Groups
    └── OU=Employees
        ├── OU=IT
        ├── OU=Finance
        └── OU=Sales
```
****Why it matters:** OUs are the targets Group Policy links to (Phase 6) and the unit you delegate control over. A departmental tree is what lets me apply "this rule to Finance, not IT" later.**

#### Create a users.csv file
<img width="1095" height="666" alt="UserNameCsv4 2" src="https://github.com/user-attachments/assets/5b514a92-86f1-4174-a858-52e3ae5daeda" />

#### Successful Organizational Unit (OU) and Corp Org Tree Setup:
*Why: A tidy OU tree is how real admins keep a network manageable. Dumping everyone in the default “Users” container is a rookie tell; a departmental structure lets you target policies and delegate control cleanly*

<img width="1484" height="896" alt="OU Tree Setup4 1" src="https://github.com/user-attachments/assets/26e0c0d7-64c0-4050-9e05-e2dc3d9a074a" />

<img width="1180" height="707" alt="CorpOrg Tree4 1 2" src="https://github.com/user-attachments/assets/522033bb-eb30-463c-84dc-4bb0bfa5b381" />

#### Powershell Script to import users from user.csv, build a Username, create a account and account password parameters:
*Why: Creating 15+  users by hand takes an hour of clicking; this script does it in seconds and never makes a naming mistake. “Automated user provisioning from CSV with PowerShell”*

<img width="1339" height="990" alt="Screenshot 2026-08-11 at 8 53 15 PM" src="https://github.com/user-attachments/assets/28125c79-b49b-4fe0-ae98-a7c45d30ca18" />

#### CLI AD User Check:

<img width="1278" height="722" alt="ADUserCheck4 2 2" src="https://github.com/user-attachments/assets/275084a3-e834-4042-b70f-5bd280e68c06" />

#### Powershell Automation Script for adding user to Security Groups:

<img width="1096" height="790" alt="CreateSecGroupScript4 3" src="https://github.com/user-attachments/assets/87309693-6166-4ecd-9ec7-291b56e1c638" />

I redundantly entered the same came cmmd that ran the powershell script containing instuctions to assign users groups to the appropriate Department

<img width="1116" height="597" alt="Redundant Script 4 3 2" src="https://github.com/user-attachments/assets/0482f780-23ea-4b1d-a5b5-cb1494997ff6" />

#### UserName Check:

```Get-ADUser -Filter * -SearchBase "OU=Employees,OU=Corp,DC=corp,DC=marc,DC=com" -Properties Department| Select Name, Department```

<img width="1188" height="645" alt="UserNameDepCheck4 3 3" src="https://github.com/user-attachments/assets/91f29598-4e17-4020-b3af-fad0c2b14a43" />

#### Full Directory Check:

```Get-ADUser -Filter * -SearchBase "OU=Employees,OU=Corp,DC=corp,DC=marc,DC=com" -Properties Department, UserPrincipalName | Select Name, SamAccountName, UserPrincipalName, Department```

<img width="1202" height="702" alt="FullDirectoryCheck4 3 4" src="https://github.com/user-attachments/assets/b7ece018-7855-44bb-bf03-cc0e8a70e4f3" />


---

## Part 2 — Building access (what I'm studying next)

This is the half I started the project for. Part 1 answered *who exists*. Part 2 is about *what they're allowed to do* — and it's where the security concepts I'm studying live.

I want to come out of this able to explain, not just click:

- **Passwords & authentication policy** — how password rules, lockout, and complexity are enforced across a whole domain from one place, and *why* centralizing that matters for security.
- **Group Policy** — how a single policy can shape thousands of machines: screen locks, hardening, restrictions. I want to understand the enforcement model (what applies where, and in what order), not just toggle settings.
- **NTFS & share permissions** — the actual mechanics of access control: how "Finance can open Finance files and no one else can" is really enforced, and the classic distinction between share-level and NTFS permissions.
- **How credentials flow** — what genuinely happens between typing a password and getting access. Kerberos, tickets, and why groups (not individual users) are the unit of access control.

The through-line I'm chasing: **identity, authentication, and authorization are three different things**, and this lab is where I'm learning to feel the difference instead of reciting it.

Planned build: join a client to the domain → enforce password/lockout policy via Group Policy → harden the workstation → stand up a file server with department-restricted permissions → trace how a login actually resolves to access.


# Phase 5 — Join a Client to the Domain

**Goal:** take a standalone Windows client and make it part of `corp.marc.com`, so a domain account can sign in on it. This is the first moment the whole build proves itself.

**What "joining a domain" actually means:** the standalone client only knows its own local accounts. Joining hands control to the DC — afterward any domain account can log in, and the machine obeys domain policy. That's centralized management in one sentence.

### 5.1 — Client prep
Second VM (Windows 10/11) on the **same** Host-Only / Internal network as the server — **not NAT**.

> **Watch out:** client on NAT + server on Host-Only = they can't see each other, and the join fails with "domain not found." Same network is non-negotiable — the single most common mistake in this phase.

<img width="1294" height="969" alt="Screenshot 2026-08-11 at 11 13 58 PM" src="https://github.com/user-attachments/assets/ff7cea07-02c1-41a2-acfa-54e8b369ac65" />

### 5.2 — Confirm the client can reach the DC
```cmd
ipconfig /all          :: 'DNS Servers' must show 192.168.163.133
ping 192.168.163.133
nslookup corp.marc.com
```

**Why:** a domain join works by the client looking up special DNS records to find the DC. If its DNS isn't pointed at the server, it has no way to find the domain — this DNS setting is what makes or breaks the join.

<img width="732" height="808" alt="Screenshot 2026-08-31 at 3 19 47 PM" src="https://github.com/user-attachments/assets/062a9bdd-8c43-4cc6-8ece-24449f004617" />

### 5.3 — Join
```powershell
Add-Computer -DomainName corp.marc.com -Restart
```
(Or GUI: System → Rename this PC (advanced) → Change → Member of Domain → `corp.marc.com` → authenticate as `CORP\Administrator`.)

**Why credentials are required:** joining creates a *computer account* in AD — a privileged change to the directory — so the DC demands proof you're allowed to make it. Same "default to no" posture as DHCP authorization in Part 1.

### 5.4 — Log in as a domain user, then move the object
Logged in as a created account (`CORP\<user>`) — forced a password change on first login. Then, on the server, moved the computer object out of the default `Computers` container into **Workstations**:

<img width="711" height="462" alt="Screenshot 2026-08-31 at 5 01 10 PM" src="https://github.com/user-attachments/assets/294b010e-d128-4d60-a91f-1e4cbed4cb7d" />

<img width="699" height="459" alt="Screenshot 2026-08-31 at 5 01 29 PM" src="https://github.com/user-attachments/assets/ecf06363-c278-4d2b-a4fe-9067ca45eaa8" />

```powershell
Get-ADComputer -Filter * | Select Name, DistinguishedName
```

<img width="487" height="177" alt="Screenshot 2026-08-31 at 5 12 28 PM" src="https://github.com/user-attachments/assets/592edfed-d351-400b-a1f2-72f01faa7e9f" />


**Why the move matters:** the Phase 6 GPOs are linked to the *Workstations* OU. A machine left in the default `Computers` container receives none of them. Moving it is what puts it under management — and it's why the Phase 4 OU structure mattered.


---

## Phase 6 — Group Policy (Centralized Rules)

**Goal:** Enforce rules across users and computers from one place. This is where "access management" becomes concrete.

**What a GPO is:** a bundle of settings you author once and *link* to an OU. Every user/computer inside that OU automatically receives them. Change the GPO, and the change flows to everyone linked. One edit, enforced everywhere.

### 6.1 — Password & lockout policy (authentication)
Edited **Default Domain Policy** → Computer Configuration → Policies → Windows Settings → Security Settings → Account Policies:

| Setting | Value |
|---|---|
| Minimum password length | 12 |
| Password must meet complexity requirements | Enabled |
| Account lockout threshold | 5 invalid attempts |
| Account lockout duration | 15 minutes |


<img width="584" height="432" alt="Screenshot 2026-08-31 at 6 35 23 PM" src="https://github.com/user-attachments/assets/bbc986a9-705e-411a-ad4b-24e345bbd26b" />

<img width="507" height="311" alt="Screenshot 2026-08-31 at 6 41 02 PM" src="https://github.com/user-attachments/assets/c76f6116-0c63-4774-8a68-a2669deb7305" />

**Why:** length and complexity make passwords hard to guess; lockout stops brute-forcing thousands of attempts. Set at the domain level, it applies to *every* account at once — the essence of centralized policy, and a control in every security framework.

### 6.2 — Workstation hardening
New GPO **`SEC - Workstation Hardening`**, linked to the **Workstations** OU:
- Screen-saver timeout 600s + password-protect on resume (auto-lock)
- Interactive-logon legal banner (message text/title)

**Why:** an auto-locking screen closes a real physical-security gap (unattended logged-in machine); the banner establishes legal notice. Linking to Workstations and *not* Servers is deliberate scoping — servers shouldn't auto-lock like desktops.

<img width="490" height="288" alt="Screenshot 2026-08-31 at 6 57 10 PM" src="https://github.com/user-attachments/assets/f58f13c2-ff73-4d8f-b0f7-d88e89809de0" />

<img width="599" height="427" alt="Screenshot 2026-08-31 at 7 02 32 PM" src="https://github.com/user-attachments/assets/443b266b-bafc-4baf-9c33-9e19fcd437c5" />

<img width="572" height="372" alt="Screenshot 2026-08-31 at 7 23 12 PM" src="https://github.com/user-attachments/assets/22e5f5d7-8869-498a-bac9-99afe928b55e" />


### 6.3 — Scoping demonstration
GPO **`USR - Restrict Control Panel`** linked to **Finance** and **Sales** — but **not IT**:
- User Configuration → Administrative Templates → Control Panel → "Prohibit access to Control Panel and PC settings"

Tested: Finance user → Control Panel blocked. IT user → Control Panel works.

**Why this is the point:** policy applies based on *where an object lives in the OU tree*. IT is untouched because it isn't in a linked OU. Being able to show "this rule hit these users and not those" is exactly the access-control reasoning that matters.

<img width="1010" height="687" alt="Screenshot 2026-09-07 at 6 32 10 PM" src="https://github.com/user-attachments/assets/7a3d4e5c-c882-4b42-80a1-62ee113b695b" />

<img width="1139" height="859" alt="Screenshot 2026-09-07 at 6 32 46 PM" src="https://github.com/user-attachments/assets/2c24480a-fc11-442d-bd95-5cc7adf29982" />

<img width="1175" height="891" alt="Screenshot 2026-09-07 at 6 58 34 PM" src="https://github.com/user-attachments/assets/fbb6783d-032a-431c-acc3-e11c98b7bd84" />

<img width="786" height="574" alt="Screenshot 2026-09-07 at 7 02 14 PM" src="https://github.com/user-attachments/assets/226aafef-6401-4bd5-8630-5b6e62f61f5c" />

<img width="825" height="598" alt="Screenshot 2026-09-07 at 7 02 24 PM" src="https://github.com/user-attachments/assets/bd2ee57b-fa58-453c-bba0-21e92944c90c" />

### 6.4 — Apply & prove
```cmd
gpupdate /force     :: refresh immediately instead of waiting
gpresult /r         :: show exactly which policies applied to this user
```

**Screenshots:**
- [ ] Password/lockout settings in Default Domain Policy
- [ ] Hardening GPO linked to Workstations OU
- [ ] Control Panel blocked (Finance) vs working (IT)
- [ ] `gpresult /r` output

---

## Phase 7 — File Server & Permissions (Authorization)

**Goal:** shared folders where each department reaches only its own files. Authorization in its purest form — not *who* you are, but *what* you're allowed to touch.

**The distinction this phase is built around:** logging in proves *who you are* (**authentication**). Permissions decide *what you can then open* (**authorization**). A Finance user and a Sales user both authenticate fine — the file system authorizes them differently. Two separate steps.

### 7.1 — Folders
`C:\Shares\` containing `Finance`, `Sales`, `IT`.

### 7.2 — Share layer (broad)
Each folder → Advanced Sharing → Share this folder → **Authenticated Users = Full Control**.

**Why full?** Two permission layers exist: Share (network) and NTFS (file system). The professional convention is to leave *share* open and do the real gatekeeping at *NTFS*, which is more granular and also governs local access. **Classic interview question — when both apply, the most restrictive wins.**

<img width="1258" height="881" alt="Screenshot 2026-09-07 at 7 35 59 PM" src="https://github.com/user-attachments/assets/98e7356a-0d1a-446f-a328-58390271e9e0" />


### 7.3 — NTFS layer (the real gatekeeping)
On the Finance folder → Security → Advanced:
- Disable inheritance → convert to explicit
- Remove `Users` (everyone); keep `Administrators` and `SYSTEM`
- Add **`GG_Finance` → Modify**

Repeated for Sales and IT with their matching groups.

**Why:** this is **least privilege** — each group gets only what it needs. Because access is assigned to the *group*, onboarding a new hire is automatic: add them to `GG_Finance` and they inherit access. That's why groups, not users, are the unit of access control.


<img width="1190" height="904" alt="Screenshot 2026-09-07 at 7 49 22 PM" src="https://github.com/user-attachments/assets/35462175-a59b-4a7b-8445-b935462d4885" />

<img width="1180" height="848" alt="Screenshot 2026-09-07 at 7 43 53 PM" src="https://github.com/user-attachments/assets/fa6c02c9-2623-4be6-8416-6c77d193f196" />

<img width="1258" height="881" alt="Screenshot 2026-09-07 at 7 35 59 PM" src="https://github.com/user-attachments/assets/96443608-de41-4c1a-a328-1a1d6c1622ae" />


### 7.4 — Access-Based Enumeration & the proof test
Enabled ABE (Server Manager → File and Storage Services → Shares → share Properties → Settings) so users don't even *see* folders they can't open.


<img width="1215" height="944" alt="Screenshot 2026-09-07 at 7 57 13 PM" src="https://github.com/user-attachments/assets/275cc560-8a17-4429-87cd-04cf3574ac8a" />

<img width="1159" height="878" alt="Screenshot 2026-09-07 at 7 56 50 PM" src="https://github.com/user-attachments/assets/ec745296-6e40-44ba-aa95-ec72f29e0f7e" />

<img width="1179" height="867" alt="Screenshot 2026-09-07 at 7 52 36 PM" src="https://github.com/user-attachments/assets/a3cb1896-b5d1-4b9b-8d95-e918365c9a30" />


**The test that proves the whole project:**
- Sales user → open Finance share → **Access Denied**
- Sales user → open Sales share → **works**

A user I created, authenticated by policies I set, correctly authorized to some files and blocked from others. Identity, authentication, and authorization working together.



---

## Still studying: how credentials actually flow

The one thing this lab *demonstrates* but doesn't fully *explain* is what happens in the seconds between typing a password and getting access. My next study goal is to trace it end to end:

- **Kerberos** as the default AD authentication protocol — the AS-REQ / TGT / service-ticket exchange
- Why a **ticket** (not a re-sent password) is what proves identity to each service
- How the groups from Phase 4 land in the token that Phase 7's NTFS ACLs are checked against — the concrete link between "who you are" and "what you can touch"

This is the conceptual layer under everything above: the lab builds the machinery, and this is me learning to narrate what the machinery is doing.

---

## Reference — environment

| Setting | Value |
|---|---|
| Domain (FQDN) | corp.marc.com |
| Domain (NetBIOS) | CORP |
| Domain Controller | NB-DC01 |
| DC IP (static) | 192.168.163.133 |
| Subnet | 192.168.163.0/24 |
| Gateway | 192.168.163.2 |
| DHCP scope | 192.168.163.100–200 |





---

## Troubleshooting log — the part that taught me the most

Honestly, I learned more from things breaking than from things working. A sample:

| What went wrong | What I thought | What was actually happening |
|---|---|---|
| DHCP wouldn't service clients (Event 1046/1059) | "It's broken" | It was doing its job — refusing to run until authorized in AD (a security guardrail) |
| `Add-DhcpServerInDC` threw RPC error 1722 | "It failed" | It had *succeeded*; the service just needed a restart to notice |
| `Resolve-DnsName NB-DC01...` said "does not exist" | "DNS is broken" | The hostname is `NB-DCO1` — a letter **O**, not a zero. One character cost me an hour |
| A stale DNS record pointed at an old machine name | confusion | The server was renamed after first boot; the old record lingered and I learned to clean it up |
| `New-ADUser` rejected my script | "the script is wrong" | Typo — `-SameAccountName` instead of `-SamAccountName`. Precision is the skill |

The meta-lesson: **most "errors" are messages, not disasters.** Reading them slowly, instead of panicking, is most of the job.

---

## What this project is really teaching me

- The pieces aren't separate. DNS lets clients find the DC; the DC authenticates them; DHCP hands them the address and points them at DNS. Break one and the rest fall over. I can finally draw that dependency chain from memory.
- Security is a default posture, not a feature you add. The system kept saying "no" until I proved authorization — DHCP, secure DNS updates, password-at-logon. That mindset is the point.
- Automation is a response to real pain, not a flex.
- Careful reading beats fast clicking. Every hard bug this project threw at me was a detail I skimmed.

---

## Notes

Isolated lab environment for study. The domain, users, and credentials are fictional and live only inside a local VM. Any passwords in scripts are throwaway lab values, changed on first logon.
