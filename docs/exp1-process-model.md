# Part 1: Experiment 1, Process Model Selection

| | |
|---|---|
| **Register number** | 24BCE0115 |
| **Name** | Aditya Karthik |
| **Course Code** | BCSE301P |
| **Date** | 17-12-2026 |

**Aim.** To analyse the characteristics of my project(Blood Donor Network) and select, with written justification, the most suitable software process model.

## 1. Project title and author

- **Project title:** Blood Donor Network (project no. 9)

- **Author:** Aditya Karthik, 24BCE0115

---

## 2. Project description

Blood Donor Network helps hospitals get blood quickly by connecting them with nearby blood banks and, when stock runs short, with voluntary donors. Hospital staff raise a request with the blood group, component (red cells, plasma or platelets), number of units and urgency. The system first checks the stock published by nearby blood banks. If enough tested units are available, the request is filled from stock and no donors are called. If stock is short or the blood group is rare, the blood bank that accepts the request starts an urgent donor search. The system alerts donors who are likely eligible and live close to that blood bank by SMS, and donors reply YES or NO. A donor who replies YES goes to the blood bank, where staff screen them and record the donation. The donated unit is tested at the blood bank before it is issued to the hospital.

**Table 1.1: Actors**

| Actor | Type | What they do in Blood Donor Network |
|---|---|---|
| Donor | Human | Registers, keeps blood group, location and last donation date up to date, receives alerts, replies YES or NO, donates at the blood bank |
| Hospital staff | Human | Raises blood requests, sees which blood bank accepted the request, tracks the request until it is filled |
| Blood bank staff | Human | Publishes stock by blood group and component, accepts requests, starts a donor search when stock is short, records donations |
| SMS service | External system | Sends alert messages to donors, returns delivery reports and YES/NO replies |
| Administrator | Human | Verifies hospitals and blood banks before they can use the system, manages user accounts, deactivates fake or misused accounts |

**Actor change from the manual.** The manual lists the actors as donor, hospital, blood bank and SMS service. I added an Administrator whose job is to ensure that only verified hospitals should be able to raise urgent requests, otherwise fake requests could send alerts to many donors, so someone must check each hospital and blood bank before they can use the system.

**How blood actually reaches a patient.** A donor never gives blood directly to a hospital patient. Every unit is collected at a licensed blood bank, tested for infections, grouped and cross-matched before it is issued. Testing takes hours, so emergencies are first met from tested stock. Calling donors is the fallback when stock fails, which happens when a blood bank runs out of a group, for rare groups such as Rh-negative or the Bombay blood group, for platelets because they last only about five days, and after accidents with many injured people. This is why my system checks stock first and calls donors second. The system also cannot decide that a donor may donate. It only shows that a donor is likely eligible based on dates, and the final check (haemoglobin, weight, blood pressure, health questions) is done by blood bank staff.

**Table 1.2: Semester scope**

| In scope | Out of scope |
|---|---|
| Registration and login for all four human actors | Expiry dates and batch tracking of individual units |
| Donor eligibility tracking based on donation dates | Medical screening records and infection test results |
| Hospital blood requests and stock check across nearby blood banks | Donation camp scheduling |
| Urgent donor matching by blood group and distance when stock is short | Automatic verification of hospital licences with government records (the administrator checks them manually) |
| SMS alerts with YES/NO replies and donor confirmation hold | Integration with national blood bank portals |
| Blood bank stock per blood group and component | Native Android or iOS app (the web app is responsive instead) |
| Administrator verification of hospitals and blood banks, and user management | Reports and analytics dashboards |
| Regional language alerts and low-bandwidth use | Payments of any kind |

**Features that add design depth.**

| ID | Feature | Why it adds design depth |
|---|---|---|
| D1 | Stock-first urgent matching by blood group and distance (from the manual) | The request first checks blood bank stock. Only if stock is short does the donor search start, beginning at 5 km from the blood bank and widening to 10 km and then 20 km if not enough donors confirm within a set time. It needs rules, timers and a clear order of steps, which suits the activity diagram in Experiment 5. |
| D2 | Donor eligibility and availability states (added) | Each donor moves between states such as Likely eligible, Alerted, Confirmed, Donated, Deferred and Not available. The next eligible date is calculated after each donation. This is a natural state diagram for Experiment 5. |
| D3 | Donor confirmation hold with timeout (added) | When a donor replies YES, one place is held for them at the blood bank for a fixed time (for example 3 hours). If they do not arrive, the hold is released and the next donor in the list is alerted. This prevents the request from being stuck on donors who said YES but did not come. |

**Table 1.3: Fixed feature list** (later experiments will refer to these IDs unchanged)

| ID | Feature | Actors |
|---|---|---|
| F1 | Registration and login | Donor, Hospital staff, Blood bank staff, Administrator |
| F2 | Donor profile and eligibility tracking (blood group, location, last donation date, next eligible date) | Donor |
| F3 | Hospital blood request (blood group, component, units, urgency) | Hospital staff |
| F4 | Stock check across nearby blood banks | Hospital staff, Blood bank staff |
| F5 | Urgent donor matching by blood group and distance, with a widening search radius (D1) | Blood bank staff, Donor |
| F6 | SMS alerts with YES/NO reply | Donor, SMS service |
| F7 | Donor confirmation hold, arrival and donation recording (D2, D3) | Donor, Blood bank staff |
| F8 | Blood bank stock publishing per blood group and component | Blood bank staff |
| F9 | Request status tracking (open, filled from stock, donor search, partly filled, fulfilled, closed) | Hospital staff, Blood bank staff |
| F10 | Regional language alerts (English, Tamil, Hindi) | Donor, Administrator |
| F11 | Low-bandwidth use (SMS-only participation and light pages) | Donor |
| F12 | Administration (verify hospitals and blood banks, manage users) | Administrator |

---

## 3. Project characteristics

**Table 1.4: Project characteristics**

| Factor | Rating (1 to 5) | Reason |
|---|---|---|
| Requirement clarity | 3 | The main flow (request, stock check, donor alert, reply, donation) is clear, but the matching radius, hold time and escalation rules are not fixed yet |
| Expected requirement change | 4 | Matching rules, alert wording and language options will change once I walk through real request scenarios |
| Technical risk | 4 | Matching is time critical, depends on an external SMS service, and handles personal and health data |
| Need for early delivery | 4 | Parts like the stock check are useful to hospitals on their own, so they should be released as soon as they are ready |
| Availability of users for feedback | 2 | Student donors are easy to reach, but hospital and blood bank staff are not |
| Need for formal documentation or compliance | 3 | Personal data must be protected and requests need an audit trail, but there is no formal certification like medical devices |

> *Not in the CampusConnect example: the example describes these factors in a short paragraph and does not rate them. The table follows step 2 of the procedure.*

---

## 4. Models considered

**Table 1.5: Shortlisted models**

| Model | Short description | Fit for this project |
|---|---|---|
| Waterfall | Phases run once in order: requirements, design, code, test, deploy | Clear phases and good documentation, but the matching radius, hold time and escalation rules will change once the system is used with real requests. Hospitals and blood banks would see nothing until the end, and a late change means redoing earlier phases. Poor fit. |
| Incremental | The system is built in planned pieces, each adding features (for example F1 and F2 first, then F3 to F6) | Delivers useful parts early, for example the stock check can be used before donor matching is ready. Weak point is that the increments are planned up front, so it handles changing rules only partly. Good fit. |
| Prototyping | A quick prototype is built to clarify unclear requirements, then thrown away or evolved | Very useful for the request and alert screens, which hospital staff and donors must understand within seconds in an emergency. On its own it gives no plan for the full system and little documentation. Good for an early phase only. |
| Spiral | Repeated cycles of planning, risk analysis, engineering and evaluation | Best at handling the matching, SMS and data privacy risks, but a formal risk analysis in every cycle is costly for a project of this size. Partial fit. |
| Scrum | Fixed-length sprints deliver a working increment from a prioritised backlog, with planning, review and retrospective | Handles changing rules by re-ordering the backlog every sprint, delivers a working increment in short sprints, and gets regular feedback from hospital and blood bank staff at sprint reviews. Clear roles and a shared backlog also make it easy for new team members to join. Weak on documentation. Good fit. |
| Kanban | Continuous flow of work items on a board with work-in-progress limits, no fixed sprints | Good for continuous work such as fixing issues after launch, but it has no sprint goals or planned releases, so large features like stock-first matching get no planned delivery or regular review. Better suited after launch. Partial fit. |

V-Model and RUP were left out because their heavy documentation and change control slow down a project whose rules are still changing. XP was not chosen as the main model, but some of its practices, such as test-first development for the matching and eligibility rules, can be used inside Scrum.

> *Not in the CampusConnect example: the example lists the models in the matrix but does not describe each one or explain why it fits. Section 4 of the report template asks for this.*
---

## 5. Weighted decision matrix

**Criteria and weights.** Changing requirements and risk control get high weights because of the matching rules and the external SMS service. Fit for a small team that will grow gets an equally high weight because the project starts with one member and more will join later, so the process must work for a very small team today and let new members join without changing how work is done. User feedback gets the lowest weight because hospital staff are hard to reach, so no model can use frequent feedback fully.

**Table 1.6: Weighted decision matrix for Blood Donor Network**

| Criterion | Weight | Waterfall | Incremental | Prototyping | Spiral | Scrum | Kanban |
|---|---|---|---|---|---|---|---|
| C1. Handles changing requirements | 20 | 1 | 3 | 4 | 4 | 5 | 5 |
| C2. Early working release | 15 | 1 | 4 | 2 | 2 | 5 | 3 |
| C3. Frequent user feedback | 10 | 1 | 3 | 5 | 3 | 4 | 3 |
| C4. Risk control | 20 | 2 | 3 | 3 | 5 | 4 | 2 |
| C5. Fits a small team that will grow | 20 | 3 | 4 | 3 | 2 | 5 | 4 |
| C6. Documentation and traceability | 15 | 5 | 3 | 2 | 4 | 2 | 2 |
| **Weighted score (out of 5)** | **100** | **2.20** | **3.35** | **3.10** | **3.40** | **4.25** | **3.25** |

Check of weights: 20 + 15 + 10 + 20 + 20 + 15 = 100.

**Reasons for the scores that differ from CampusConnect.**

- Scrum gets 5 for team fit because it is designed for small teams, and its clear roles, shared backlog and fixed events let new members join without changing the process.

- Kanban gets 3 for early release because it has no sprint goals or planned releases, so a large feature like stock-first matching has no fixed point at which it is delivered.

- Kanban gets 2 for risk control because it has no planning point where risks are reviewed.

- Spiral gets 2 for team fit because it needs people experienced in formal risk analysis, and a full analysis every cycle is costly for a small team.

**Calculation.** Weighted score = Σ (weight × score) ÷ 100

| Model | Weight × score for C1 to C6 | Sum | Score |
|---|---|---|---|
| Waterfall | 20×1 + 15×1 + 10×1 + 20×2 + 20×3 + 15×5 = 20 + 15 + 10 + 40 + 60 + 75 | 220 | 220 ÷ 100 = **2.20** |
| Incremental | 20×3 + 15×4 + 10×3 + 20×3 + 20×4 + 15×3 = 60 + 60 + 30 + 60 + 80 + 45 | 335 | 335 ÷ 100 = **3.35** |
| Prototyping | 20×4 + 15×2 + 10×5 + 20×3 + 20×3 + 15×2 = 80 + 30 + 50 + 60 + 60 + 30 | 310 | 310 ÷ 100 = **3.10** |
| Spiral | 20×4 + 15×2 + 10×3 + 20×5 + 20×2 + 15×4 = 80 + 30 + 30 + 100 + 40 + 60 | 340 | 340 ÷ 100 = **3.40** |
| Scrum | 20×5 + 15×5 + 10×4 + 20×4 + 20×5 + 15×2 = 100 + 75 + 40 + 80 + 100 + 30 | 425 | 425 ÷ 100 = **4.25** |
| Kanban | 20×5 + 15×3 + 10×3 + 20×2 + 20×4 + 15×2 = 100 + 45 + 30 + 40 + 80 + 30 | 325 | 325 ÷ 100 = **3.25** |

**Ranking:** Scrum 4.25, Spiral 3.40, Incremental 3.35, Kanban 3.25, Prototyping 3.10, Waterfall 2.20.

### Spreadsheet layout (Excel or LibreOffice Calc)

Sheet name: Matrix

**Table 1.7: Spreadsheet layout**

| Cell(s) | Content |
|---|---|
| A1 to H1 | Criterion, Weight, Waterfall, Incremental, Prototyping, Spiral, Scrum, Kanban |
| A2 to A7 | The six criteria C1 to C6 |
| B2 to B7 | Weights 20, 15, 10, 20, 20, 15 |
| C2 to H7 | Scores from Table 1.6 |
| A8 | Weighted score |
| B8 | =SUM(B2:B7) (must show 100) |
| C8 | =SUMPRODUCT(\$B\$2:\$B\$7,C2:C7)/100, then drag right to H8 |
| A9 | Rank |
| C9 | =RANK(C8,\$C\$8:\$H\$8), then drag right to H9 |
| A11 | Selected model |
| B11 | =INDEX(\$C\$1:\$H\$1,MATCH(MAX(\$C\$8:\$H\$8),\$C\$8:\$H\$8,0)) |

\$B\$2:\$B\$7 is an absolute reference, so the weights stay fixed when the formula is dragged across. If your Calc uses semicolons as the separator, replace each comma inside a formula with a semicolon.

### CSV version (save as `docs/exp1-matrix.csv`)

```csv
Criterion,Weight,Waterfall,Incremental,Prototyping,Spiral,Scrum,Kanban
C1. Handles changing requirements,20,1,3,4,4,5,5
C2. Early working release,15,1,4,2,2,5,3
C3. Frequent user feedback,10,1,3,5,3,4,3
C4. Risk control,20,2,3,3,5,4,2
C5. Fits a small team that will grow,20,3,4,3,2,5,4
C6. Documentation and traceability,15,5,3,2,4,2,2
Weighted score,"=SUM(B2:B7)","=SUMPRODUCT($B$2:$B$7,C2:C7)/100","=SUMPRODUCT($B$2:$B$7,D2:D7)/100","=SUMPRODUCT($B$2:$B$7,E2:E7)/100","=SUMPRODUCT($B$2:$B$7,F2:F7)/100","=SUMPRODUCT($B$2:$B$7,G2:G7)/100","=SUMPRODUCT($B$2:$B$7,H2:H7)/100"
```

After import, row 8 should show 100, 2.20, 3.35, 3.10, 3.40, 4.25, 3.25. If a formula imports as plain text, retype it in the cell.

---

## 6. Selected model and justification

**Decision.** Blood Donor Network will use Scrum with two-week sprints, starting with a one-week Sprint 0 that works as a prototyping sprint. While I am the only member, the Scrum events are scaled down, and they return to their normal form as the team grows.

Scrum wins clearly, by 0.85 over Spiral (4.25 against 3.40), so the numbers do not force a combination. I still combine it with Prototyping for Sprint 0, because Prototyping has the highest score for user feedback (5), and the request and alert screens are the least clear part of the requirements. I also borrow the spiral idea of reviewing risks at every sprint planning, because Spiral scores highest on risk control.

1.  **My matching rules will change.** The radius, hold time and escalation steps will be adjusted as real requests are tried. Scrum lets the backlog be re-ordered every sprint instead of freezing requirements at the start, which is why it scores 5 on C1.

2.  **Useful parts can be released early.** A stock check across nearby blood banks is useful to hospitals even before donor matching is ready. Each sprint ends with a working increment like this, so hospitals and blood banks can start using parts of the system early and give feedback on them.

3.  **The risky parts can go first.** Distance matching and the SMS service are the biggest risks. In Scrum I put them at the top of the backlog and explore them in Sprint 0, so problems show up early instead of at the end.

4.  **The process scales as the team grows.** Scrum is designed for small teams. When new members join, the roles are split, the daily log becomes a daily stand-up, and pull requests are reviewed by a teammate. The backlog, board and Definition of Done stay the same, so nothing has to be restarted.

---

## 7. Tailoring

**Table 1.8: Scrum tailoring (one member now, a growing team later)**

| Aspect | How it works (now: one member, later: a bigger team) |
|---|---|
| Sprint length | Each sprint is two weeks long, with a one-week Sprint 0 at the start for planning and prototypes. Two weeks is enough to finish a useful piece, like the stock check, but short enough to change direction if the matching rules change. It also suits how often hospital and blood bank staff can give feedback. |
| Roles | Now: I do all three Scrum roles myself (Product Owner, Scrum Master and Developer). Later: I stay Product Owner, one new member becomes Scrum Master, and the others are Developers. |
| Sprint planning | At the start of each sprint (about one hour), I choose which stories to work on, write a one-line goal for the sprint, and check the list of risks. |
| Daily stand-up | Now: I write three short lines each day in docs/daily-log.md: what I did, what I will do next, and what is stopping me. Later: a 15-minute meeting each day that answers the same three questions. |
| Sprint review | At the end of each sprint, I show the finished work to hospital and blood bank staff, or to my faculty if they are not available. Their comments are added to the backlog. |
| Retrospective | At the end of each sprint, I note in docs/retro.md what went well, what went badly, and one thing to change. Later, the whole team does this together in a short meeting. |
| Definition of Done | A task is finished only when: (1) it does what its acceptance criteria say, (2) it matches the existing design documents and uses feature IDs F1 to F12, (3) any design document it affects (WBS, ERD, DFD, UML diagrams, architecture, tests, UI) is updated in the same sprint, (4) it is merged through a reviewed pull request, and (5) the experiment is tagged expN-final. |
| Board | A GitHub Projects board with five columns: Backlog, Sprint, In progress, Review and Done. Each task is a card that moves across the columns. |
| Git workflow | main is locked, so changes can only be added through pull requests. Each task gets its own branch named after its card, for example feature/exp3-erd. Commit messages look like docs(exp3): add ERD for blood requests. Now: GitHub does not let me approve my own pull request, so no approval is required, but I check my changes against a short checklist before merging. Later: every pull request needs approval from one teammate. |
| Tools | GitHub, GitHub Projects, LibreOffice Calc or Excel, ProjectLibre, MySQL Workbench, draw.io, Modelio, JUnit, Selenium, JMeter |

**Artefacts for Experiments 2 to 10** (folder layout from the manual)

| Experiment | Artefact | Folder |
|---|---|---|
| 2 | Work breakdown structure and Gantt chart | docs/exp2-wbs/ |
| 3 | ER diagram and schema.sql | docs/exp3-erd/ |
| 4 | Data flow diagrams and data dictionary | docs/exp4-dfd/ |
| 5 | State diagrams (donor availability D2, request status F9) and activity diagram (stock-first matching D1 with confirmation hold D3) | docs/exp5-behaviour/ |
| 6 | Use case and class diagrams | docs/exp6-usecase-class/ |
| 7 | Sequence and communication diagrams | docs/exp7-interaction/ |
| 8 | Architecture (component and deployment diagrams) | docs/exp8-architecture/ |
| 9 | Test cases and test plan (JUnit, Selenium, JMeter) | docs/exp9-testing/ |
| 10 | UI design | docs/exp10-ui/ |

**Sprint 0 (prototyping sprint).** No code is written in Sprint 0. It only produces early design drafts.

- **UI prototype:** simple screen sketches (wireframes) in draw.io of the hospital request form, the donor alert and reply, and the request status page.

- **API-first design:** before writing any code, list the web addresses (endpoints) the system will offer, for example POST /requests, GET /requests/{id}/stock-check, POST /requests/{id}/donor-search, POST /alerts/{id}/responses, POST /donations, PUT /bloodbanks/{id}/stock, PUT /admin/hospitals/{id}/verify. Fixing these early keeps the later diagrams (DFD, sequence, class) in agreement with each other.

- **Schema draft:** a first list of database tables (donor, hospital, blood_bank, administrator, blood_request, stock, donor_alert, donation), which Experiment 3 will expand into the full ER diagram.

- **Fake SMS service (stub):** instead of a real paid SMS service, a fake version is used that always answers "delivered" and can pretend a donor replied YES or NO. This lets the design and testing be done without the real service.

- **Location:** donor and hospital locations are saved as latitude and longitude, taken from the browser's location during registration. This lets the system calculate distance without a separate maps service.

---

## 8. Risks of the chosen model and mitigation

**Table 1.9: Risks and mitigation**

| \# | Risk | Mitigation |
|---|---|---|
| R1 | All project knowledge sits with one person, so members who join later take long to get up to speed and may undo earlier design decisions | Key design decisions are written as short decision notes in the repository, every story has acceptance criteria, and the README explains how to set up and run the project. A new member's first sprint uses small, low-risk stories |
| R2 | Scrum focuses on working software, so design documents fall behind the code. For a system that handles health data and urgent requests, out-of-date design records make audits and bug fixes harder | Updating the affected design documents is part of the Definition of Done, they are checked in every sprint review, and each release is tagged in Git |
| R3 | Scope creep from extra features such as camp scheduling or inventory | Fixed feature list F1 to F12, and no new stories added in the middle of a sprint |
| R4 | Pressure to release every sprint leaves shortcuts in the matching and eligibility code (technical debt), which later causes wrong or missed matches | Automated tests for the matching and eligibility rules are part of the Definition of Done, and part of every sprint is kept for clean-up work |
| R5 | Hospital and blood bank staff are too busy to attend sprint reviews, so features are built on guesses | One contact person at a partner hospital and blood bank, short recorded demos they can watch in five minutes, and an early pilot with one hospital and one blood bank |
| R6 | Dependence on the external SMS service | It is designed behind an interface with a stub, so the design and tests do not need the real service |
| R7 | Matching logic is complex and could be designed wrongly | Matching rules, timers and hold times are drafted in Sprint 0 and checked again in the state and activity diagrams of Experiment 5 |
| R8 | Exposure of personal and health data | Only made-up test data is used, and a donor's phone number is shown to the blood bank only after the donor replies YES |
| R9 | Too many alerts (from fake, repeated or non-urgent requests) make donors start ignoring them, which defeats urgent matching | Only verified hospitals can raise requests (F12), donors are alerted only when stock is short, each donor gets at most a set number of alerts per month, and each hospital has a limit on open urgent requests |

---

## 9. Results

**Figure 1.1: Decision matrix spreadsheet with weighted scores**

![Figure 1.1: Decision matrix spreadsheet](images/exp1-matrix.png)

**Figure 1.2: Decision matrix in formula view**

![Figure 1.2 (part 1): Formula view of the matrix](images/exp1-matrix-formulas-1.png)

![Figure 1.2 (part 2): Formula view of the matrix](images/exp1-matrix-formulas-2.png)

**Figure 1.3: GitHub Projects board with the first product backlog**

![Figure 1.3: GitHub Projects board](images/exp1-board.png)

**Figure 1.4: Repository showing the Experiment 1 commit and tag**

![Figure 1.4: Repository commit and tag](images/exp1-repo-tag.png)

- Repository link: https://github.com/aditya-vit4389/blood-donor-network

- Tag: exp1-final

- Commit: the commit tagged `exp1-final`

**Result.** The project's characteristics were analysed, six process models were compared using a weighted decision matrix, and Scrum with two-week sprints and a prototyping Sprint 0 was selected with a score of 4.25 out of 5.

> *Not in the CampusConnect example or the 8-section report template: this Results section is added at my faculty's request.*

---

## 10. Viva questions and answers

> *Not in the CampusConnect example: the manual lists the viva questions without answers. They are answered here as my faculty asked.*

**1. Why is the waterfall model a poor fit for most web applications today?**

Waterfall runs each phase only once and expects requirements to be fixed at the start. Web applications change often because users give feedback and needs keep changing. In waterfall, users see nothing until the end, so a change found late means going back through design, code and testing. For example, if I found during testing that a 5 km radius finds too few donors, waterfall would force me to reopen the requirements and design phases.

**2. How does the V-Model link each development phase to a test level?**

The left side of the V has the development phases and the right side has the matching test levels. Requirements are checked by acceptance testing, system design by system testing, architecture design by integration testing, and module design by unit testing. Test plans are written during the matching development phase, so every requirement can be traced to a test. For example, the requirement "alert only eligible donors" would get an acceptance test written while the requirements are being written.

**3. What is the difference between incremental and iterative development?**

Incremental development builds the system piece by piece, and each piece adds new finished features. Iterative development builds a rough version first and improves the same parts over repeated cycles. Incremental means adding, iterative means refining. In my project, building donor registration first and blood requests next is incremental, while improving the matching rules over several sprints is iterative. Scrum uses both.

**4. Why is risk analysis central to the spiral model?**

The spiral model is made for large, high-risk projects, so each cycle begins by finding the biggest risks and reducing them before more work is done. Prototypes, simulations or analysis are used to resolve each risk. The result of the risk analysis decides what happens in the next cycle, and even whether the project should continue. For example, the risk that SMS alerts arrive too late would be tested first with a small trial before the rest of the alert flow is designed.

**5. When should a prototype be thrown away rather than evolved?**

A prototype should be thrown away when it was built quickly only to understand requirements, using shortcuts such as hard-coded data, no security and no error handling. Turning such code into the real product carries all these weaknesses forward. It should be evolved only if it was built with proper structure from the start. My Sprint 0 wireframes are throwaway prototypes, because they only help me decide what the request and alert screens should show.

**6. Name the three Scrum roles, the five events and the three artefacts.**

The three roles are the Product Owner, the Scrum Master and the Developers. The five events are the Sprint, Sprint Planning, the Daily Scrum, the Sprint Review and the Sprint Retrospective. The three artefacts are the Product Backlog, the Sprint Backlog and the Increment. The Sprint is the container that holds the other four events. Right now I hold all three roles myself, and they will be split when more members join.

**7. Which XP practices support quality, and how?**

Test-first development means writing a test before the code, so every feature is checked and old features do not break silently. Pair programming means two people work at one computer, so the second person catches mistakes as the code is written. Continuous integration means merging and testing code many times a day, so integration problems stay small. Refactoring and simple design keep the code clean and easy to change. For example, writing a test for "a donor who donated 30 days ago must not be matched" before writing the eligibility code would catch errors in that rule early.

**8. Can a team combine two process models? Give an example.**

Yes. Most real teams tailor and combine models so that one model covers another's weakness. My project combines Scrum with Prototyping, because Sprint 0 is a prototyping sprint for the unclear screens and the remaining sprints follow Scrum. I also borrow the spiral idea of reviewing risks at every sprint planning. Another common example is Scrum combined with V-Model traceability in banking or medical software.

---

## 11. AI-use declaration

| Item | Details |
|---|---|
| Tool used | |
| What I asked | |
| What I accepted | |
| What I corrected and why | |
