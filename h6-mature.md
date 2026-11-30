# H6_Mature

## x. Read and summarize (With some bullet points. No tests on computer required.)

### Traficom Cybermeter User guide:

#### Assessment process

* **Initiate:** Management decides to start an assessment, defines its object, and appoints a sponsor and a facilitator.
* **Prepare:** The sponsor and facilitator define the operating area and its critical dependencies (systems, processes, data assets). They also pick the specialists, the assessment method and the schedule.
* **Conduct**: The facilitator and the participants make the assessment with the Cybermeter self-assessment tool.
* **Identify development activities:** The facilitator analyses the results. Participants  set a target level and prioritise development activities in development plans.
* **Perform and update:** The organisation carries out the activities, updates the assessment, and starts a re-assessment when needed.

#### Cybermeter maturity model

* Cybermeter maturity model includes four indicator levels (0-3):
	* **0:** basic requirements not met.
	* **1:** basic, mostly ad hoc.
	* **2:** documented processes, enough resources, defined roles.
	* **3:** activities steered by policy, performance goals monitored, continuous improvement.

* It covers 11 domains (Critical, Risk, Dependencies, Asset, Access, Threat, Situation, Response, Workforce, Architecture, Program) contain 52 objectives, three to five per domain. Each objective is measured by practices tied to a specific level.

* Cybersecurity objectives are specific to each domain. General management objectives are the same in every domain and measure how stable activities are.

* Each practice is rated on a scale of 1-4. "Mostly" (3) and "Completely" (4) count as implemented.\
**Objective level:** level 1 needs 100% of level 1 practices. Levels 2 and 3 need more than 50% of that level's practices plus 100% of all lower-level practices.\
**Domain level:** equal to the lowest objective level in the domain.\
**Key principles:** Levels are domain-specific and cumulative, and the groundwork can't be skipped. Target levels should reflect the organisation's risk, business goals and sector benchmarks. Level 1 everywhere is the general minimum.

#### Cybermeter maturity report
* Cybermeter maturity report is a comprehensive detailed technical report for cybersecurity and risk professionals, used for analysis, reporting and guiding internal development.
* It shows the maturity level (0-3) for each of the 11 domains, plus the level of every objective, which helps point development areas.
* It can show the current level in comparison to a previous assessment and a reference group.

### Traficom Cybermeter spreadsheet
The actual tool is a comprehensive questionnaire used to make the assessment. The spreadsheet is in Finnish, Swedish or English, has separate tabs for each of the 11 domains. Each practice is rated on a four-step scale, and the tool calculates maturity levels automatically. It produces three reports and can export the results.

## a. Make-belief analysis

### The Access workshop at Branded Pixels Studio Oy, creative agency

#### Participants

* Mikko, external facilitator: runs the session and applies the rating rules.
* Andrew, IT manager: knows the infrastruture, accounts, credentials and technical controls.
* Sanna, HR manager: handles new joiners, leavers and freelances, in other words knows when access should start and end.

#### The Access Workshop

**M:** 1a: identities are provisioned, at least in an ad hoc manner. Shared identities are allowed.

**S:** I send Andrew an onboarding form for every new employee and freelancer.

**A:** They get Slack and Figma accounts on starting day. 4 - Completely.

**M:** 1b: credentials such as passwords and keys are issued, at least in an ad hoc manner.

**A:** Slack and Figma users set their own passwords, and two-factor authentication is required. The NAS is the exception: everyone uses one shared admin password.

**S:** And that password has been the same since I started, three years ago.

**M:** Credentials are issued, but the NAS access is a problem. 3 - Mostly.

**M:** 1c: identities are deprovisioned, at least in an ad hoc manner, when no longer required.

**S:** Employee offboarding is on my checklist. Freelancer contracts just expire, and nobody tells IT.

**A:** Eleven old freelancer accounts are still active in Figma.

**M:** 2 - Partly. So the objective, as well as the domain, stay at level 0.

**S:** I'll add contract end dates to the checklist and notify Andrew automatically.

**A:** I'll change the NAS password and move to personal logins.

<figure>
  <img src="assets/images/cybermeter.png" alt="Cybermeter spreadsheet with Access domain being assessed" width="650" />
  <figcaption><em>Figure 1. Cybermeter spreadsheet with Access domain being assessed.</em></figcaption>
</figure>

## b. Sucks or succeeds

## c. Competition

## References

* Trafico**M:** [Cybermeter - User guide](https://terokarvinen.com/kybermittari/files/Kybermittari_Cybermeter_User_Guide_V1.pdf). Version 1. Finnish Transport and Communications Agency Traficom, National Cyber Security Centre Finland. Read on 27.11.2026: Summary and checklist of the assessment process (p. 10), 3 Cybermeter maturity model (p. 11-14), The Cybermeter maturity report (p. 23).
* Traficom 2023: [Kybermittarin arviointityökalu v2.1](https://terokarvinen.com/kybermittari/files/Kybermittarin%20arviointity%C3%B6kalu_v2.1_20230829.xlsx). Cybermeter assessment spreadsheet. Finnish Transport and Communications Agency Traficom. Used on 27.11.2026.
* Karvinen, T.: [Kybermittari](https://terokarvinen.com/kybermittari/). Read on 27.11.2026.
* Karvinen, T. 2026. Cyber Security - 2026 late autumn, homework h6. Accessed 26.11.2026. [https://terokarvinen.com/cyber-security/#h6-mature](https://terokarvinen.com/cyber-security/).
