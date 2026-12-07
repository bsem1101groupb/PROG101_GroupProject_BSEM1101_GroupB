# PROG101_FinalProject_BSEM1101_GroupB

# FixSalone

See it. Snap it. Send it. Fix it.
An open source community problem reporting system that connects citizens to the government bodies responsible for fixing local problems in Sierra Leone.

PROG101: Principles of Pragramming Logic and Design, Limkokwing University of Creative Technology, Sierra Leone
Semester 1 Group Project, Group: Group B Class: BSEM1101 | Examiner: Elijah Fullah

This is a software design project. It contains analysis, algorithms, pseudocode, flowcharts and documentation. It does not contain working code, as the project brief requires.

## The Problem

People in Sierra Leone see problems in their communities every day: burst pipes, blocked drains, uncollected waste, potholes. They stay unfixed because the responsible body does not get clear information about what is wrong and where, citizens do not know whom to contact, and nobody can follow up or see delays.

## The Idea

1. A citizen **takes a photo** of the problem. The phone adds the **location**, and the citizen adds the category and a short description.
2. The report is sent to us (the FixSalone team). It is saved on the phone first, so it also works offline.
3. We verify it: blur faces and number plates, reject unclear photos, merge repeat reports, and set a priority.
4. We forward it to the government body responsible, using a routing table by category and district.
5. The agency fixes it and uploads a proof photo. The citizen gets SMS updates and confirms the fix.
6. If the agency is late, the case is escalated and finally flagged on a public dashboard.

The reporter's phone number is never shared with the agency, only a tracking code.

## Modules
Module  Responsibility

The **Submit a Report (Module )** flowchart handles the end-to-end intake, validation, routing, prioritization, and submission of community issue reports on the **FixSalone Citizen Portal**.

Its specific responsibilities break down across the main workflow and two supporting helper functions:

* **Quota & Pre-Submission Validation (`Main`):**
* Displays the portal welcome banner and submission rules.
* Checks the user's daily report count and blocks further submissions if the limit of **5 reports per day** has been reached.
* Enforces mandatory evidence requirements by ensuring a **photo** is attached and a valid **location** is provided (either via GPS or a manual pin/landmark).


* **Data Collection & Input Validation (`Main` & `AskYesNo`):**
* Prompts for and validates the issue category (1–8), severity level (1–3), non-blank problem description, and whether there is a danger to life.
* Uses the `AskYesNo` helper function to standardize and validate all binary (`1` = yes, `0` = no) user prompts.


* **Emergency Escalation & SLA Prioritization (`Main`):**
* Flags life-threatening emergencies by advising the user to call emergency services directly (999 / 117) and automatically elevating the report's severity to **High**.
* Assigns a Service Level Agreement (SLA) target response window based on severity: **High** (24 hours), **Medium** (3–5 days), or **Low** (7–14 days).


* **Agency Routing (`GetAgency`):**
* Maps the chosen issue category to the responsible Sierra Leonean authority (such as Guma Valley Water Company, EDSA, SLRA, Local City Council, EPA, Ministry of Health, Sierra Leone Police/ONS, or the Central Municipal Desk).


* **Confirmation, Tracking & Delivery (`Main`):**
* Presents a summary of the assigned agency, priority level, and description for final user confirmation before deducting from the daily quota.
* Generates a unique tracking code (`FS-XXXX-XXX`) and either transmits the report immediately (if online) or saves it locally on the device to auto-send once connectivity returns.


## Repository Contents


README.md           This file
pseudocode.md       Pseudocode for the flowchart
flowcharts/         Main flowchart 
docs/               Final report, presentation, meeting minutes

## Open Source, DPG and SDGs

- **Licence:** MIT License
- **Digital Public Goods:** designed to meet the nine indicators of the DPG Standard.
- **SDGs:** mainly SDG 11 (Sustainable Cities and Communities) and SDG 16 (Strong Institutions), supporting SDG 6 and SDG 17.

## Scope

FixSalone collects, checks, forwards and tracks reports. It does not fix problems itself, is **not an emergency service**, and does not handle complaints about individuals.


## Team

   Name                           Student ID  
James John Jeremiah Marke          905006303
Mariama Barrie                     905006320
Oladie Cynthia Coker               905006027
Chernor Osman Iyne                 905006286
Dennis Kamara                      905006024

This repository is the group's own work and is not shared with other groups.
