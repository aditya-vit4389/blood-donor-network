# Part 2: Experiment 2, Work Breakdown Structure and Estimation

| | |
|---|---|
| **Register number** | 24BCE0115 |
| **Name** | Aditya Karthik |
| **Course Code** | BCSE301P |
| **Date** | 17-12-2026 |

## 1. Experiment number, title and date

- **Experiment:** 2 of 10
- **Title:** Work breakdown structure and estimation
- **Project:** Blood Donor Network (project no. 9)
- **Date:** 17-12-2026

---

## 2. Aim

To break Blood Donor Network down into a work breakdown structure (WBS) in four ways (process, product, geographic and role based), and to estimate its effort, duration, staffing and cost, producing a schedule in ProjectLibre.

---

## 3. Tools used (with versions)

**Table 2.1: Tools used**

| Tool | Version | Used for |
|---|---|---|
| draw.io (app.diagrams.net) | Web version, December 2026 | Drawing the four WBS trees |
| Microsoft Excel | Microsoft 365 | COCOMO and PERT calculation sheet |
| ProjectLibre | 1.9.8 | Schedule, Gantt chart, network diagram and resource assignment |
| GitHub | Web | Storing the files in docs/exp2-wbs/ and tagging exp2-final |

---

## 4. Brief theory

A **work breakdown structure** splits the whole project into smaller pieces until each piece (a work package) can be estimated, given to one owner and finished in roughly 8 to 80 hours. The **100% rule** says the children of every box must cover all of the parent's work and nothing more, so no work is missed and nothing is counted twice. The same work can be grouped in four ways: by **process** (life-cycle phases), by **product** (parts of the system), by **geography** (where the teams sit) and by **role** (who is responsible).

**Basic COCOMO** estimates the effort for the whole project from its size in thousands of lines of code (KLOC). In organic mode, used for small teams on familiar problems, effort E = 2.4 × KLOC^1.05 person-months, duration D = 2.5 × E^0.38 months and staff = E ÷ D. **Three-point (PERT) estimation** works at task level. Each task gets an optimistic (O), most likely (M) and pessimistic (P) time, and the expected time is Te = (O + 4M + P) ÷ 6 with standard deviation σ = (P − O) ÷ 6. The **critical path** is the longest chain of dependent tasks. Any delay on it delays the whole project.

---

## 5. Procedure followed

1. I listed the main deliverables from the Experiment 1 backlog and the fixed feature list F1 to F12.
2. I built the product-based WBS first, three levels deep, in draw.io, and checked the 100% rule at each level (Table 2.3).
3. I rearranged the same work packages into process-based, geographic-based and role-based views.
4. I wrote WBS dictionary entries for six work packages.
5. I estimated the size of the system in lines of code per module and applied basic COCOMO.
6. I gave O, M and P values for every work package and computed Te and σ in Excel.
7. In ProjectLibre I created the project starting on Monday 4 January 2027, entered the work packages as tasks with Te as the duration, linked them with finish-to-start dependencies, added sprint review milestones and assigned resources.
8. I checked the resource view for overloads, viewed the Gantt chart and network diagram, noted the critical path and saved the baseline.

**Deviations from the manual.**

- The project has one member right now. For estimation and scheduling I planned for the team size that COCOMO suggests (about 2.3 people): myself, Developer B who joins in Sprint 1, and a QA and DevOps member C who joins before testing. This matches the "team that will grow" assumption from Experiment 1.
- The geographic view assumes two locations, Vellore and Chennai, as the manual asks, plus cloud work that is not tied to either city.
- In the first plan, Developer B had packages 4.2 and 4.3 running at the same time. I moved 4.2 to myself, which removed the overload without moving the end date.

---

## 6. Outputs

### 6.1 The four WBS views

**Figure 2.1: Product-based WBS (three levels)**

![Figure 2.1: Product-based WBS](images/fig2.1-wbs-product.png)

**Figure 2.2: Process-based WBS**

![Figure 2.2: Process-based WBS](images/fig2.2-wbs-process.png)

**Figure 2.3: Geographic-based WBS (Vellore and Chennai)**

![Figure 2.3: Geographic-based WBS](images/fig2.3-wbs-geographic.png)

**Figure 2.4: Role-based WBS**

![Figure 2.4: Role-based WBS](images/fig2.4-wbs-role.png)

**Table 2.2: Level 1 elements in each WBS view**

| WBS type | Level 1 elements for Blood Donor Network |
|---|---|
| Product based | 1 User accounts and access, 2 Blood requests, 3 Donor matching, 4 Notifications, 5 Blood bank stock, 6 Project management |
| Process based | 1 Project management, 2 Requirements, 3 Design, 4 Implementation, 5 Testing, 6 Deployment |
| Geographic based | 1 Vellore team (backend, database), 2 Chennai team (web UI, SMS), 3 Cloud (deployment, monitoring) |
| Role based | 1 Product owner, 2 Architect, 3 Developers, 4 Quality lead, 5 DevOps |

### 6.2 100% rule check (product-based WBS)

**Table 2.3: 100% rule check**

| Level 1 element | Work packages | Covers |
|---|---|---|
| 1 User accounts and access | 1.1, 1.2, 1.3 | F1, F2, F12 |
| 2 Blood requests | 2.1, 2.2, 2.3 | F3, F4, F9 |
| 3 Donor matching | 3.1, 3.2 | F5, F7 (design-depth features D1, D2, D3) |
| 4 Notifications | 4.1, 4.2, 4.3 | F6, F10, F11 |
| 5 Blood bank stock | 5.1, 5.2 | F8 and accepting requests from hospitals |
| 6 Project management | 6.1, 6.2, 6.3, 6.4 | Planning, design documents, testing, deployment |

Every feature F1 to F12 appears exactly once, and the project management branch covers the work that is not a feature. So the six branches together cover 100% of the project, with no overlap.

### 6.3 WBS dictionary

**Table 2.4: WBS dictionary**

| ID | Description | Deliverable | Owner | Acceptance criterion |
|---|---|---|---|---|
| 1.2 | Donor profile with blood group, location and last donation date, and the next eligible date calculation | Donor profile page and eligibility rule | Developer B | A donor who donated less than the minimum gap ago is never shown as likely eligible |
| 2.2 | Check stock at nearby blood banks for a hospital request, nearest first | Stock check service and results list | Aditya Karthik | If one blood bank has enough units, the request becomes "Filled from stock" and no donors are alerted |
| 3.1 | Find likely-eligible donors of a compatible group near the blood bank, widening from 5 km to 10 km to 20 km | Matching module (design-depth feature D1) | Aditya Karthik | Donors are returned nearest first, and the radius widens only after the set wait with too few confirmations |
| 3.2 | Hold a place for a donor who replies YES, release it on timeout, and record the donation | Confirmation hold and donation record (D2, D3) | Aditya Karthik | An expired hold alerts the next donor, and a recorded donation sets the next eligible date |
| 4.1 | Send SMS alerts with a unique message ID and read YES/NO replies and delivery reports | SMS alert module behind an interface, with a stub | Developer B | Each reply is matched to the right alert, and a failed delivery is retried once |
| 5.1 | Let blood bank staff update stock per blood group and component | Stock publishing page | Developer B | Stock cannot go below zero, and the time of the last update is shown |

### 6.4 COCOMO estimate

**Table 2.5: Size estimate by module**

| Module | Estimated lines of code |
|---|---|
| Accounts, login and admin verification (F1, F12) | 1,100 |
| Donor profile and eligibility (F2) | 500 |
| Requests, stock check and status (F3, F4, F9) | 1,300 |
| Matching and confirmation hold (F5, F7) | 1,000 |
| SMS alerts, replies, language templates, SMS-only mode (F6, F10, F11) | 900 |
| Blood bank stock (F8) | 500 |
| Web pages and shared code | 1,200 |
| **Total** | **6,500 (6.5 KLOC)** |

**Calculation (organic mode, KLOC = 6.5)**

- Effort: E = 2.4 × 6.5^1.05 = 2.4 × 7.14 ≈ **17.1 person-months**
- Duration: D = 2.5 × 17.1^0.38 = 2.5 × 2.94 ≈ **7.4 months**
- Staff: 17.1 ÷ 7.4 ≈ **2.3 full-time people**
- Cost: at an assumed ₹60,000 per person-month (the rate used in the manual, close to a fresher developer's cost to the company), 17.1 × 60,000 ≈ **₹10.3 lakh**

**Table 2.6: COCOMO results**

| Item | Value |
|---|---|
| Size | 6.5 KLOC |
| Effort (E) | 17.1 person-months |
| Duration (D) | 7.4 months |
| Staff (E ÷ D) | 2.3 people |
| Cost at ₹60,000 per person-month | ₹10.3 lakh |

### 6.5 PERT estimates

**Table 2.7: PERT estimates for every work package (days)**

| WP | Work package | O | M | P | Te | σ |
|---|---|---|---|---|---|---|
| 1.1 | Registration and login | 2 | 3 | 6 | 3.3 | 0.67 |
| 1.2 | Donor profile and eligibility | 2 | 4 | 7 | 4.2 | 0.83 |
| 1.3 | Admin verification of hospitals | 2 | 3 | 5 | 3.2 | 0.50 |
| 2.1 | Request form | 1 | 2 | 4 | 2.2 | 0.50 |
| 2.2 | Stock check across blood banks | 3 | 5 | 9 | 5.3 | 1.00 |
| 2.3 | Request status tracking | 2 | 3 | 6 | 3.3 | 0.67 |
| 3.1 | Match by group and distance | 4 | 6 | 12 | 6.7 | 1.33 |
| 3.2 | Confirmation hold and donation record | 3 | 5 | 9 | 5.3 | 1.00 |
| 4.1 | SMS alerts and YES/NO replies | 3 | 5 | 10 | 5.5 | 1.17 |
| 4.2 | Language templates | 1 | 2 | 4 | 2.2 | 0.50 |
| 4.3 | SMS-only low bandwidth mode | 2 | 3 | 6 | 3.3 | 0.67 |
| 5.1 | Stock publishing | 2 | 3 | 5 | 3.2 | 0.50 |
| 5.2 | Accept requests from hospitals | 1 | 2 | 4 | 2.2 | 0.50 |
| 6.1 | Planning and backlog | 2 | 3 | 4 | 3.0 | 0.33 |
| 6.2 | Design documents (Exp 3 to 8) | 8 | 10 | 15 | 10.5 | 1.17 |
| 6.3 | Testing (Exp 9) | 5 | 7 | 12 | 7.5 | 1.17 |
| 6.4 | Deployment and pilot | 3 | 5 | 8 | 5.2 | 0.83 |

Worked example for 3.1: Te = (4 + 4×6 + 12) ÷ 6 = 40 ÷ 6 = 6.7 days, and σ = (12 − 4) ÷ 6 = 1.33 days.

**Spreadsheet formulas.** With O, M and P in columns C, D and E starting at row 2, Te is `=ROUND((C2+4*D2+E2)/6,1)` and σ is `=ROUND((E2-C2)/6,2)`, dragged down to row 18. For COCOMO, with KLOC in cell H2: effort `=2.4*H2^1.05`, duration `=2.5*H3^0.38`, staff `=H3/H4`, cost `=H3*60000`.

### 6.6 ProjectLibre plan

The project starts on Monday 4 January 2027. Each work package is a task with Te as its duration, indented under its level 1 element as in the product-based WBS.

**Table 2.8: Tasks, dependencies and resources entered in ProjectLibre**

| WP | Task | Duration (days) | Predecessors (finish to start) | Resource |
|---|---|---|---|---|
| 6.1 | Planning and backlog | 3.0 | None | Aditya Karthik |
| 6.2 | Design documents (Exp 3 to 8) | 10.5 | 6.1 | Aditya Karthik |
| M1 | Milestone: Sprint 0 review, design baseline | 0 | 6.2 | |
| 1.1 | Registration and login | 3.3 | 6.2 | Aditya Karthik |
| 5.1 | Stock publishing | 3.2 | 6.2 | Developer B |
| 1.2 | Donor profile and eligibility | 4.2 | 1.1 | Developer B |
| 1.3 | Admin verification of hospitals | 3.2 | 1.1 | Aditya Karthik |
| 2.1 | Request form | 2.2 | 1.3 | Aditya Karthik |
| 2.2 | Stock check across blood banks | 5.3 | 2.1, 5.1 | Aditya Karthik |
| 5.2 | Accept requests from hospitals | 2.2 | 2.1, 5.1 | Developer B |
| 2.3 | Request status tracking | 3.3 | 2.2 | Developer B |
| M2 | Milestone: Sprint review, accounts, requests and stock | 0 | 1.2, 2.3, 5.2 | |
| 3.1 | Match by group and distance | 6.7 | 2.2, 1.2 | Aditya Karthik |
| 3.2 | Confirmation hold and donation record | 5.3 | 3.1 | Aditya Karthik |
| 4.1 | SMS alerts and YES/NO replies | 5.5 | 3.1 | Developer B |
| 4.2 | Language templates | 2.2 | 4.1 | Aditya Karthik |
| 4.3 | SMS-only low bandwidth mode | 3.3 | 4.1 | Developer B |
| M3 | Milestone: Sprint review, matching and SMS | 0 | 3.2, 4.2, 4.3 | |
| 6.3 | Testing (Exp 9) | 7.5 | 3.2, 4.2, 4.3, 2.3, 5.2 | QA and DevOps C |
| 6.4 | Deployment and pilot | 5.2 | 6.3 | QA and DevOps C |
| M4 | Milestone: Pilot release | 0 | 6.4 | |

**Table 2.9: Critical path**

| Item | Value |
|---|---|
| Critical path | 6.1 → 6.2 → 1.1 → 1.3 → 2.1 → 2.2 → 3.1 → 4.1 → 4.3 → 6.3 → 6.4 |
| Length | 55.7 working days (about 11 weeks) |
| Expected finish | Around 22 March 2027 |
| Standard deviation of the path | √(sum of σ² on the path) ≈ 3.0 days |
| Tasks with the most slack | 5.2 (18.6 days), 2.3 (12.2 days), 1.2 (6.5 days) |

**Figure 2.5: COCOMO and PERT calculation sheet in Excel**

![Figure 2.5: COCOMO and PERT sheet](images/fig2.5-estimation-sheet.png)

**Figure 2.6: ProjectLibre schedule for Blood Donor Network**

**Figure 2.6(a): Gantt chart with the critical path in red (finish 22/03/27)**

![Figure 2.6(a): Gantt chart](images/fig2.6a-gantt.png)

**Figure 2.6(b): Task table with durations, dates, predecessors and resources**

![Figure 2.6(b): Task table](images/fig2.6b-task-table.png)

**Figure 2.6(c): Project information showing the start and finish dates**

![Figure 2.6(c): Project information](images/fig2.6c-project-info.png)

**Figure 2.7: Network diagram in ProjectLibre (red boxes are on the critical path)**

The network is too wide for one screen, so it is shown in three parts.

**Figure 2.7(a): Project and phase boxes, start of the network**

![Figure 2.7(a): Network part 1](images/fig2.7a-network.png)

**Figure 2.7(b): User accounts, blood requests and stock tasks**

![Figure 2.7(b): Network part 2](images/fig2.7b-network.png)

**Figure 2.7(c): Matching and notification tasks**

![Figure 2.7(c): Network part 3](images/fig2.7c-network.png)

**Figure 2.8: Resources in ProjectLibre after levelling**

**Figure 2.8(a): Resource usage, work hours per person per day**

![Figure 2.8(a): Resource usage](images/fig2.8a-resource-usage.png)

**Figure 2.8(b): Resource histogram for Aditya Karthik, no day above 100%**

![Figure 2.8(b): Resource histogram](images/fig2.8b-histogram.png)

---

## 7. Consistency check against earlier experiments

**Table 2.10: Consistency check with Experiment 1**

| Item from Experiment 1 | How Experiment 2 matches it |
|---|---|
| Fixed feature list F1 to F12 | Every feature maps to exactly one work package in the product-based WBS (Table 2.3) |
| Design-depth features D1, D2, D3 | Covered by work packages 3.1 and 3.2, which are on or near the critical path |
| Scrum with two-week sprints and a Sprint 0 | 6.1 and 6.2 form Sprint 0, and milestones M1 to M4 are the sprint reviews |
| Team of one that will grow | The plan adds Developer B and QA and DevOps C, which matches the COCOMO staff figure of 2.3 |
| Actors (donor, hospital staff, blood bank staff, administrator, SMS service) | Each actor's features appear in the WBS, including admin verification (1.3) and SMS (4.1) |
| Artefacts for Experiments 3 to 10 | Package 6.2 covers the design documents (Exp 3 to 8) and 6.3 covers testing (Exp 9) |

**Note on the two estimates.** COCOMO gives about 7.4 months, but the PERT schedule finishes in about 11 weeks. The difference is expected. COCOMO is a top-down model that includes everything around the coding: meetings, rework, reviews, documentation and support. The PERT durations only cover the planned work in each package. COCOMO's figure is the safer number to quote, and the PERT schedule is the plan the team works from day to day.

---

## 8. Result

The Blood Donor Network project was broken down into product, process, geographic and role-based work breakdown structures, all following the 100% rule, with a WBS dictionary for six work packages. Basic COCOMO estimated 6.5 KLOC at 17.1 person-months, 7.4 months, 2.3 people and about ₹10.3 lakh. PERT gave expected times for all 17 work packages, and the ProjectLibre schedule finishes in about 55.7 working days with a critical path running through design, accounts, requests, matching, SMS, testing and deployment.

---

## 9. Repository link and tag

- Repository link: https://github.com/aditya-vit4389/blood-donor-network
- Folder: docs/exp2-wbs/
- Tag: exp2-final
- Commit: [PLACEHOLDER: commit hash after tagging exp2-final]

---

## 10. Viva questions and answers

**1. State the 100% rule. Why does it matter?**

The 100% rule says the children of every WBS element must together cover all of the parent's work, and nothing outside it. If a child is missing, some work is never estimated or assigned, and the project overruns. If two children overlap, the same work is counted twice and the estimate is too high. In my product WBS, every feature F1 to F12 appears in exactly one work package, which is how I checked the rule.

**2. What makes a good work package?**

A good work package has one clear deliverable, one owner and a clear acceptance criterion. It is small enough to estimate with confidence, about 8 to 80 hours of work, but big enough to be worth tracking. For example, "3.1 Match by group and distance" has one owner, produces the matching module and is done when donors are returned nearest first with the radius widening correctly.

**3. When would a geographic WBS be more useful than a product WBS?**

A geographic WBS is more useful when teams sit in different places, such as offshore or distributed teams. It shows which location owns which work, which helps with time zones, communication and hand-offs. For Blood Donor Network, if the backend team were in Vellore and the web and SMS team in Chennai, the geographic view would show the hand-off points between the two cities.

**4. What are the three modes of COCOMO and how do they differ?**

The three modes are organic, semi-detached and embedded. Organic is for small, experienced teams on familiar problems with flexible requirements, and uses E = 2.4 × KLOC^1.05. Semi-detached is for medium teams with mixed experience (E = 3.0 × KLOC^1.12). Embedded is for projects with tight hardware, software or regulatory limits (E = 3.6 × KLOC^1.20). The higher constants and exponents mean effort grows faster as the project gets larger and more constrained.

**5. Why does PERT weight the most likely value by 4?**

PERT assumes task times follow a beta distribution, where the most likely value is much more probable than the extremes. Giving M a weight of 4 and O and P a weight of 1 each, then dividing by 6, gives a weighted average close to the mean of that distribution. This keeps one very pessimistic guess from pulling the estimate too far. For example, for 3.1 the pessimistic value of 12 days only raises Te from 6 to 6.7 days.

**6. What is the critical path, and what happens if a task on it slips?**

The critical path is the longest chain of dependent tasks from start to finish, and its tasks have zero slack. If any task on it slips, the whole project finishes late by the same amount, unless the time is made up later. In my plan, if matching (3.1) takes two extra days, the pilot release moves two days later. A task off the path, such as 5.2 with 18.6 days of slack, can slip without changing the end date.

**7. What is the difference between effort and duration?**

Effort is the total amount of work, measured in person-days or person-months. Duration is the calendar time from start to finish. They differ because several people can work in parallel, and because people are not always available full time. For example, COCOMO gives 17.1 person-months of effort, but with 2.3 people working together the duration is about 7.4 months.

---

## 11. AI-use declaration

| Item | Details |
|---|---|
| Tool used | |
| What I asked | |
| What I accepted | |
| What I corrected and why | |
