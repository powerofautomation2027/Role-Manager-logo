

<div align="center">

<img src="app/src/brand/logo.svg" alt="Role Manager logo" width="96">

# Role Manager

### Self-service Dataverse security roles, with admin-grade control

⭐⭐⭐⭐⭐

**People build the roles they need. Guardrails check every change. Admins see everything.**
<br>No tickets. No System Administrator rights handed out. No Azure app registration.

![Rating](https://img.shields.io/badge/rating-%E2%98%85%E2%98%85%E2%98%85%E2%98%85%E2%98%85-FFB400)
![Power Apps](https://img.shields.io/badge/Power%20Apps-Code%20App-742774?logo=powerapps&logoColor=white)
![Dataverse](https://img.shields.io/badge/Dataverse-Web%20API-0B556A)
![Power Automate](https://img.shields.io/badge/Power%20Automate-3%20flows-0066FF?logo=powerautomate&logoColor=white)
![React](https://img.shields.io/badge/React-TypeScript-61DAFB?logo=react&logoColor=black)
![No App Registration](https://img.shields.io/badge/app%20registration-none-success)
![Deploy](https://img.shields.io/badge/deploy-one%20command-orange)
![Dark mode](https://img.shields.io/badge/dark%20mode-yes-1f2937)

<br>

<img src="docs/media/role-manager-promo.gif" alt="Role Manager in action" width="880">

<br>

▶️ **[Watch the full 67-second promo video (MP4)](docs/media/role-manager-promo.mp4)**

<a href="docs/media/role-manager-promo.mp4"><img src="docs/media/promo-poster.jpg" alt="Play the Role Manager promo video" width="560"></a>

</div>

---

## 📑 Contents

- [Highlights](#-highlights)
- [Why Role Manager](#-why-role-manager)
- [Feature tour: workers](#-feature-tour-workers)
- [Feature tour: admins](#-feature-tour-admins)
- [How sign-in works](#-how-sign-in-works)
- [Architecture](#-architecture)
- [Security model](#-security-model)
- [Deploy in one command](#-deploy-in-one-command)
- [Operations](#-operations)
- [Customise the look](#-customise-the-look)
- [Project layout](#-project-layout)
- [FAQ](#-faq)
- [Credits](#-credits)

---

## 🌟 Highlights

<table>
<tr>
<td width="33%" valign="top">

### 🧑‍💻 For workers
- Visual role builder grid
- Templates from **your own** roles
- Edit only roles **you** created
- "What this role can do" summary
- My activity with change receipts

</td>
<td width="33%" valign="top">

### 🛡️ For admins
- Live dashboard and **Activity report**
- Before → after **change view**
- **Assign roles** with a people picker
- Insights, Policy lab, Weekly digest
- **CSV and PDF** reports

</td>
<td width="33%" valign="top">

### 🔐 Secure by design
- Admin roles **never** editable
- Creator-only edits, enforced by Dataverse
- Server-side guardrails, fail closed
- Tamper-proof audit log
- **No app registration**

</td>
</tr>
</table>

---

## 💡 Why Role Manager

Teams constantly need "a role that can read accounts and update contacts in my business unit". Today that means a ticket, an admin, and someone with **System Administrator** clicking through the role editor. Role Manager turns that into safe self-service:

| | Without Role Manager | With Role Manager |
|---|---|---|
| Who builds the role | A System Administrator | The person who needs it |
| What they can grant | Anything | Only allowlisted tables, up to a limit you set per environment |
| Admin roles | One click away | **Never editable, never grantable** |
| Who can edit a role later | Any admin | **Only the person who created it** |
| Giving the role to people | Manual, per environment | **Assign roles** tab with a people picker |
| Reporting | Scattered | Live dashboard, Activity report, CSV and PDF |
| Setup | — | One PowerShell command, **no app registration** |

---

## 🧑‍💻 Feature tour: workers

### 🚀 Launch: permissions decided before anything is shown
A full-screen progress bar with a percentage and steps (**Connect → Your access → Admin check → Ready**) runs while the app works out what you can use. Workers are ready in about a second.

<p align="center"><img src="docs/screenshots/01-launch-progress.png" alt="Launch progress" width="820"></p>

| Worker home | Admin home |
|---|---|
| <img src="docs/screenshots/03-home-worker.png" alt="Worker home" width="430"> | <img src="docs/screenshots/02-home-admin.png" alt="Admin home" width="430"> |

### 🧱 Build a role in a visual grid
- **🔒 My roles gallery:** a card per role you created, with tables, privileges, an access-level bar and a risk badge.
- **Smart grid:** each cell offers only the access levels that table supports and your environment allows.
- **Templates:** copy one of your own roles, even into another environment. Anything not allowed there is adjusted, with a note.
- **Live summary and review:** "What this role can do" in plain English, then the exact changes before you submit.

<p align="center"><img src="docs/screenshots/04-worker-my-roles-create.png" alt="Create a role" width="900"></p>

### ✏️ Edit only what you own
Only roles **you** created are listed. Nobody else's roles are shown, not even an admin's.

<p align="center"><img src="docs/screenshots/05-worker-edit-own-role.png" alt="Edit own role" width="900"></p>

### 📒 My activity
Totals, a timeline of your requests with change receipts, plain-language reasons when something is blocked, **Fix & resubmit**, and side-by-side role comparison.

<p align="center"><img src="docs/screenshots/06-worker-my-activity.png" alt="My activity" width="900"></p>

### 🙋 Clear help when access is missing
<p align="center"><img src="docs/screenshots/12-access-needed.png" alt="Access needed" width="700"></p>

---

## 🛡️ Feature tour: admins

### 📊 Live dashboard
Every create and edit: timestamp, user, email, role, environment name and ID, outcome and risk. Search any field, filter by date and outcome, and export.

<p align="center"><img src="docs/screenshots/07-admin-dashboard.png" alt="Admin dashboard" width="900"></p>

### 🔬 See exactly what changed
A table × access-type grid with Dataverse-style depth circles, **before → after**, marked + new / ↑ raised / ↓ lowered / × removed, with Organization grants outlined in red.

<p align="center"><img src="docs/screenshots/08-admin-change-visual.png" alt="Change visual" width="900"></p>

### 📈 Activity report: 24h · 48h · 7d · 30d
- **Every change:** each role created, updated, assigned or removed, with who did it, which tables and privileges changed, and who received the role.
- **Live:** refreshes every 30 seconds, with a per-hour or per-day chart.
- **Top lists:** busiest environments, people and tables.
- **Exports:** CSV and PDF.

<p align="center"><img src="docs/screenshots/17-admin-activity-report.png" alt="Activity report" width="900"></p>

### 🎯 Assign roles with a people picker
Pick a role and see **who has it**. Type to get instant suggestions for people and teams, with avatars, keyboard navigation and **Has role ✓** badges. Assign or remove in one click; the change runs on the server, so you need no rights in the target environment.

<p align="center"><img src="docs/screenshots/16-admin-assign-roles.png" alt="Assign roles with people picker" width="900"></p>

### 🧭 Insights, ownership, environments and requests
| Insights | Role ownership |
|---|---|
| <img src="docs/screenshots/09-admin-insights.png" alt="Insights" width="430"> | <img src="docs/screenshots/10-admin-role-ownership.png" alt="Role ownership" width="430"> |

| Environments | All requests with change detail |
|---|---|
| <img src="docs/screenshots/11-admin-environments.png" alt="Environments" width="430"> | <img src="docs/screenshots/13-admin-all-requests.png" alt="All requests" width="430"> |

### 🧾 Branded PDF report and 🌙 dark mode everywhere
| PDF report | Dark mode |
|---|---|
| <img src="docs/screenshots/15-pdf-report.png" alt="PDF report" width="430"> | <img src="docs/screenshots/14-dark-mode-dashboard.png" alt="Dark mode dashboard" width="430"> |

| Activity report (dark) | Assign roles (dark) |
|---|---|
| <img src="docs/screenshots/18-admin-activity-report-dark.png" alt="Activity report dark" width="430"> | <img src="docs/screenshots/19-assign-roles-dark.png" alt="Assign roles dark" width="430"> |

---

## 🔐 How sign-in works

There is no separate login: people open the app from Power Apps with their normal Microsoft Entra ID account. The app then decides what to show, and **every decision is enforced again on the server**.

```mermaid
flowchart TD
    A([User opens Role Manager<br/>from Power Apps]) --> B[Entra ID sign-in<br/>via Power Apps]
    B --> C{{"Launch screen<br/>progress bar"}}
    C --> D{Preflight: can read own requests?<br/><i>Role Manager User role</i>}
    D -- No --> X[/Access needed screen<br/>with the fix/]
    D -- Yes --> E{Can Dataverse read<br/>the audit log?<br/><i>Role Manager Admin role</i>}
    E -- No --> W[Worker home<br/>Manage security roles only]
    E -- Yes --> F[AdminCheck request]
    F --> G[[Access flow<br/>runs as the worker identity]]
    G --> H{Is the requester in the<br/>Role Manager Admins group team?<br/><i>synced from PP Admin + Global Admin</i>}
    H -- No / timeout --> W
    H -- Yes --> AD[Admin home<br/>worker screen + Admin center]
    W --> S[[Access flow verifies which<br/>environments the user can use]]
```

**What the checks mean in practice**

- A host **System Administrator who isn't a Power Platform admin** can read the audit table, but fails the group check, so they get the worker home only.
- Failures, timeouts and missing data all **fail closed**: you get the worker home, never the Admin center.
- Admin screens are code-split, so their code is only downloaded for confirmed admins.

---

---

## 🏗️ Architecture

```mermaid
flowchart LR
    subgraph Browser["Browser: Power Apps Code App (React + TS)"]
      UI[Worker screens<br/>Admin center]
    end
    subgraph Host["Host Dataverse environment"]
      T1[(rm_environment<br/>catalog per env)]
      T2[(rm_managedrole<br/>owned by creator)]
      T3[(rm_request<br/>queue)]
      T4[(rm_auditevent<br/>admin read-only)]
      T5[(rm_envaccess<br/>verified access)]
    end
    subgraph Flows["Power Automate (worker identity)"]
      W[Role Manager Worker<br/>create · edit · refresh<br/>one at a time]
      AC[Role Manager Access<br/>access + admin checks<br/>parallel]
      R[Role Manager Reconcile<br/>daily]
    end
    subgraph Targets["Any Dataverse environment in the tenant"]
      ROLES[[Security roles]]
    end
    UI -- "create request" --> T3
    UI -- "read (row-level security)" --> T1 & T2
    T3 -- trigger --> W & AC
    W -- "ReplacePrivilegesRole" --> ROLES
    W --> T2 & T4
    AC --> T5
    R --> T5
```

**Request lifecycle**

```mermaid
sequenceDiagram
    autonumber
    actor U as Worker
    participant App as Code App
    participant Q as rm_request
    participant WF as Worker flow
    participant Env as Target environment
    participant Log as rm_auditevent
    U->>App: Build role, click Submit
    App->>Q: Create request (identity = createdby)
    Q-->>WF: Trigger
    WF->>WF: Guardrails: access · allowlist · depth · protected roles · no self-escalation · ownership
    alt Blocked
      WF->>Log: Write audit (Blocked + reason)
    else Allowed
      WF->>Env: Create role / ReplacePrivilegesRole
      WF->>Log: Write audit (before → after)
    end
    WF->>Q: Close request (sanitised result)
    App->>U: Succeeded / Blocked / Failed
```

---

---

## 🧱 Security model

> **The browser is treated as untrusted.** Every rule below is enforced by Dataverse permissions or by the worker flow, not by hiding buttons.

### 🚫 Nobody can edit admin roles or gain admin access

- **Protected roles** are never editable: System Administrator, System Customizer, Environment Maker, Delegate, Support User, Basic User, the Role Manager roles, and roles from managed solutions. They're matched by template ID, by the root role behind each business-unit copy, and by name.
- **Only record-level rights** (Create, Read, Write, Delete, Append, Append To, Assign, Share) on **tables an admin allowlists**. These are always refused, even if listed: role, user, team, business unit, organization, customization, plugin, workflow, solution, connection reference, environment variable, audit and every `rm_*` table.
- **A maximum access level per environment** (default *Parent: Child BU*). Organization-owned tables allow only *Organization*, and the grid shows exactly that.
- **No self-escalation:** you can't edit a role you hold directly or through a team. Roles held by the worker identity are also locked.
- **The requester is always the real one.** It comes from the row's `createdby`, never from anything the browser sends.

### 👤 Each person sees, edits and copies only their own roles

- **Row ownership:** each `rm_managedrole` row is **owned by its creator** and stamped with `rm_creatorid`. Workers have user-level (*Basic*) read, so Dataverse returns only their own rows.
- **Worker check:** an edit is accepted only if the tracked role's creator is the requester. This applies to admins too. Every refusal gives the same message, so nothing reveals that other roles exist.
- **Column security:** the environment-wide role catalog (`rm_rolesjson`, `rm_roleprivsjson`) is readable only by the *Role Manager Admins* team and the worker.
- **Templates:** only your own roles can be used as templates.

### 🌍 Each person sees only environments they actually use

- **Owner teams:** each environment's registry row belongs to an opaque owner team that holds only *RM Env Reader*.
- **Verified membership:** the Access flow adds you to an environment's team only if you are an **enabled, read-write user with a role other than Basic User or App Opener** there.
- **Re-checked:** on every create and edit, and daily by Reconcile. Anything stale is removed, and a lookup failure never grants access.
- **Leaving the app:** anyone who loses the *Role Manager User* role also loses environment visibility.

### 🎯 Role assignment (admins)

- **Server-side assignment:** done by the Access flow, so admins need no rights in the target environment. The flow first proves the requester is in the *Role Manager Admins* group.
- **Self-service roles only:** only roles created in Role Manager and tracked for that environment can be assigned. Managed, template-based and protected roles are refused.
- **Valid principals only:** enabled, interactive users, and owner or Entra group teams. Refused: business-unit default teams (everyone in the unit), access teams, Role Manager's internal teams, the worker account and **yourself**.
- **Correct business unit:** the role copy in the principal's business unit is used.
- **Repeat-safe:** assigning twice or removing twice is a no-op.
- **Audited:** every Assign and Remove is logged (Assign/Unassign), and directory searches stay out of the dashboards.

### 🧾 Audit you can trust

- **Write-protected log:** only the worker writes audit rows. Users have no access to them; admins have read-only access.
- **Generic user messages:** requesters see a plain message, while the exact step and Dataverse error go to the admin log.

### ⚠️ Known limits (by design)

- **Host System Administrators** can read Role Manager tables directly in Dataverse, outside the app. The deploy lists who they are so you can keep the list short.
- **Admin group lag:** changes to Entra group membership reach Dataverse group teams at the person's next sign-in. PIM-eligible admins count only while their role is active.

---

---

## 🚀 Deploy in one command

**Prerequisites:** PowerShell 7, Azure CLI, Power Platform CLI (`pac`), Node.js 18+, and a Power Platform admin account (it becomes the **worker identity**).

```powershell
cd .\deploy
.\Deploy-RoleManager.ps1 -EnvironmentId <host-environment-guid>
```

That's it. The script is **safe to re-run** and does everything:

| # | Step | Result |
|---|---|---|
| 1 | Sign-in | Azure CLI and a fresh `pac` profile for the host |
| 2 | Worker identity | Self-elevates to System Administrator in the host (logged to Purview) |
| 3 | Solution | `Role Manager` solution, with Dataverse auditing on |
| 4 | Tables | `rm_environment`, `rm_managedrole`, `rm_request`, `rm_auditevent`, `rm_envaccess` |
| 5 | Roles | *Role Manager User*, *RM Env Reader*, *Role Manager Admin*. None has admin privileges |
| 6 | Groups | *Role Manager Users* and *Role Manager Admins* (auto-synced from Power Platform and Global Administrators), each bound to a Dataverse group team |
| 7 | Access mode | By default, anyone you **share the app with** can use the worker screen |
| 8 | Isolation | Column security on the catalog; each role re-owned by its creator (back-filled from the audit log) |
| 9 | Flows | Worker, Access and Reconcile, bound to your own Dataverse connection |
| 10 | Environments | Registers every Dataverse environment in the tenant (or `-HostOnly`) and queues catalog refreshes |
| 11 | App | Builds and pushes the Code App, shares it with both groups and prints the play URL |

**Optional parameters**

| Parameter | Default | Purpose |
|---|---|---|
| `-UserAccess AppShare\|Group` | `AppShare` | `AppShare`: anyone the app is shared with can use the worker screen. `Group`: only members of *Role Manager Users*. |
| `-AllowedTables` | `account,contact,annotation,task,email,phonecall,appointment,*custom` | Starter allowlist. `*custom` adds every custom table. |
| `-HostOnly` | off | Register only the host and any `-TargetEnvironmentIds`. |
| `-TargetEnvironmentIds` | — | Extra environments to register. |
| `-UsersGroupId` / `-AdminsGroupId` | created | Use existing Entra groups. |

> **Production tip:** run the deploy as a dedicated, licensed service account (Power Automate Premium) that is a Power Platform admin, and exclude it from Conditional Access re-prompts.

---

---

## 🔧 Operations

| Task | Command |
|---|---|
| Keep the admin list in sync (schedule daily) | `.\Sync-Admins.ps1 -EnvironmentId <host>` |
| Register environments created since deploy | `.\Sync-Environments.ps1 -HostEnvironmentId <host>` |
| Add one environment | `.\Add-TargetEnvironment.ps1 -HostEnvironmentId <host> -EnvironmentId <target>` |
| Explain why someone can't get in | `.\Test-User.ps1 -EnvironmentId <host> -User someone@contoso.com` |
| Allow *Organization* access in an environment | Admin center › Environments › Max depth |
| Add tables users may grant | Admin center › Environments › Allowed tables |

When `Sync-Admins` removes someone from the admins group, it moves them into *Role Manager Users*, so they keep worker access. Use `-NoDemote` to remove app access entirely instead.

---

---

## 🎨 Customise the look

- **Brand text and logo:** `app/src/brand/brand.ts` (product, organisation, tagline) and `app/src/brand/logo.svg`. Replace the placeholder with your **approved** logo file.
- **Colours:** all theme tokens are at the top of `app/src/index.css`, with a full light and dark set.
- **Exports:** the PDF report reads the same brand settings.

---

---

## 📁 Project layout

```
role-manager/
├─ app/                       Power Apps Code App (React + TypeScript + Vite)
│  └─ src/
│     ├─ App.tsx              shell, launch screen, worker screens, admin tabs
│     ├─ MyRoles.tsx          "My roles" gallery
│     ├─ RoleAssist.tsx       templates, summary, draft changes, compare
│     ├─ ChangeVisual.tsx     before → after privilege matrix
│     ├─ Dashboard.tsx        live dashboard + CSV/PDF export
│     ├─ Activity.tsx         Activity report (24h · 48h · 7d · 30d)
│     ├─ AssignRoles.tsx      role assignment with people picker
│     ├─ Insights.tsx  PolicyLab.tsx  Digest.tsx  MyActivity.tsx
│     ├─ report.ts            branded PDF (jsPDF, in the browser)
│     ├─ data.ts              Dataverse access, admin gate, friendly errors
│     └─ brand/               logo + brand text
├─ deploy/
│  ├─ Deploy-RoleManager.ps1  one-command deploy
│  ├─ common.ps1              shared helpers
│  ├─ build-flow.mjs          generates + validates the 3 flow definitions
│  └─ Sync-Admins.ps1  Sync-Environments.ps1  Add-TargetEnvironment.ps1  Test-User.ps1
├─ sim/                       offline simulator used for screenshots and the video (not shipped)
└─ docs/
   ├─ screenshots/            every screen in this README
   └─ media/                  promo video, GIF and poster
```

---

## ❓ FAQ

<details>
<summary><b>What is Role Manager in one sentence?</b></summary>

A Power Apps Code App that lets people build and edit their own Dataverse security roles safely, while Power Platform admins keep full visibility and control: live dashboards, an activity report, role assignment and a tamper-proof audit log.
</details>

<details>
<summary><b>Does this use an Azure / Entra app registration?</b></summary>

No. The app uses the Power Apps Code App SDK with the signed-in user. The flows run on the deploying admin's own Dataverse connection, and the deploy script uses Azure CLI and `pac` tokens.
</details>

<details>
<summary><b>Can a regular user edit System Administrator or give themselves admin access?</b></summary>

No. Protected roles are blocked by template, root role and name. Admin-level tables are on a hard deny list. You can't edit roles you hold, and every check runs in the worker flow, so crafting requests by hand doesn't help.
</details>

<details>
<summary><b>Can a worker see or edit roles that someone else (or an admin) created?</b></summary>

No. Each role belongs to its creator. Dataverse returns only your own rows, the worker refuses edits to anyone else's role, and the environment-wide role catalog is column-secured. Templates come only from your own roles.
</details>

<details>
<summary><b>Why can't I choose "Organization" in the grid?</b></summary>

Each environment has a maximum access level, which defaults to *Parent: Child BU*. An admin can raise it under **Admin center › Environments › Max depth**. Organization-owned tables are the exception: they show *Organization (whole table)*, because that is the only level they support.
</details>

<details>
<summary><b>What does "Business Unit" mean?</b></summary>

A business unit is a group of users and records (a department or region, for example). **User**: your own records. **Business Unit**: everything in your unit. **Parent: Child BU**: your unit and every unit below it. **Organization**: everything in the environment.
</details>

<details>
<summary><b>Who sees the Admin center?</b></summary>

Only people who are **both** in the *Role Manager Admins* group (synced from Power Platform Administrator and Global Administrator) **and** allowed by Dataverse to read the audit log. Everyone else, including host System Administrators who aren't Power Platform admins, sees the worker screen only.
</details>

<details>
<summary><b>How do I give a role someone created to other people?</b></summary>

Go to **Admin center › Assign roles**, pick the environment and role, search for a user or team, and click **Assign**. The flow does the assignment in that environment, using the role copy in the person's business unit. **Remove** takes it away again.
</details>

<details>
<summary><b>A user sees "Access needed". What now?</b></summary>

Run `Test-User.ps1` for them. Usually they need the app shared with them (in the default `AppShare` mode) or to be added to *Role Manager Users* (in `Group` mode). Then they sign out of Power Apps and back in.
</details>

<details>
<summary><b>A catalog refresh failed. How do I find out why?</b></summary>

Open **Admin center › All requests**, tick **Failed and blocked only** and click the row. You'll see the exact flow step and the Dataverse error.
</details>

<details>
<summary><b>Can I export the audit log?</b></summary>

Yes. The Dashboard has **⬇ CSV** (every matching event) and **⬇ PDF report**. Both respect the current date range, search and filter, and both are generated in the browser.
</details>

<details>
<summary><b>What does the Activity report show?</b></summary>

For the last 24 hours, 48 hours, 7 days or 30 days, it shows every role created, updated, assigned or removed, with the role, environment name and ID, who did it, which tables and privileges changed (before → after), and who received or lost the role. It refreshes every 30 seconds and exports to CSV and PDF.
</details>

<details>
<summary><b>Can I rebrand it for my organisation?</b></summary>

Yes. Change the product name, organisation and tagline in `app/src/brand/brand.ts`, replace `app/src/brand/logo.svg` with your approved logo, and adjust the colour tokens at the top of `app/src/index.css`. The app, PDF report and both light and dark themes pick these up.
</details>

<details>
<summary><b>Is it safe to re-run the deploy?</b></summary>

Yes. Every step checks before it creates, and re-running upgrades flows, roles, column security and ownership in place.
</details>

<details>
<summary><b>Which environments are supported?</b></summary>

Any environment with Dataverse. The deploy registers every one in the tenant by default; use `-HostOnly` to limit it. Avoid using the tenant's Default environment as the host, and the deploy warns you if you do.
</details>

---

---

## 🙌 Credits

<div align="center">

<img src="app/src/brand/logo.svg" alt="" width="56">

### Created by **Kerolos** · **Power of Automation**

⭐⭐⭐⭐⭐

*Built for Power Platform teams who want self-service without giving up control.*

If Role Manager helps you, **give the repo a star** ⭐ and share it with your Power Platform community.

</div>


https://github.com/user-attachments/assets/ee95068f-a5bf-40ce-a3e2-46ea78e47777


