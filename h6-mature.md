# H6_Mature

## x. Read and summarize (With some bullet points. No tests on computer required.)

### Traficom Cybermeter User guide:

#### Assessment process

(Traficom, User guide, p. 10)

* **Initiate:** Management decides to start an assessment, defines its object, and appoints a sponsor and a facilitator.
* **Prepare:** The sponsor and facilitator define the operating area and its critical dependencies (systems, processes, data assets). They also pick the specialists, the assessment method and the schedule.
* **Conduct**: The facilitator and the participants make the assessment with the Cybermeter self-assessment tool.
* **Identify development activities:** The facilitator analyses the results. Participants set a target level and prioritise development activities in development plans.
* **Perform and update:** The organisation carries out the activities, updates the assessment, and starts a re-assessment when needed.

#### Cybermeter maturity model

(Traficom, User guide, pp. 11–14)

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

(Traficom, User guide, p. 23)

* Cybermeter maturity report is a comprehensive detailed technical report for cybersecurity and risk professionals, used for analysis, reporting and guiding internal development.
* It shows the maturity level (0-3) for each of the 11 domains, plus the level of every objective, which helps point development areas.
* It can show the current level in comparison to a previous assessment and a reference group.

### Traficom Cybermeter spreadsheet

The actual tool is a comprehensive questionnaire used to make the assessment (Traficom 2023). The spreadsheet is in Finnish, Swedish or English, has separate tabs for each of the 11 domains. Each practice is rated on a four-step scale, and the tool calculates maturity levels automatically. It produces three reports and can export the results.

## a. Make-belief analysis

### The Access workshop at Branded Pixels Studio Oy, creative agency

The workshop applies Cybermeter's rating rules and response options (Traficom, User guide, pp. 13–14).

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

**S:** I'll add contract end dates to the checklist and notify Andrew .

**A:** I'll change the NAS password and move to personal logins.

<figure>
  <img src="assets/images/cybermeter.png" alt="Cybermeter spreadsheet with Access domain being assessed" width="650" />
  <figcaption><em>Figure 1. Cybermeter spreadsheet with Access domain being assessed.</em></figcaption>
</figure>

## b. Sucks or succeeds

Like any assessment tool Cybermieter is only useful if the organization does something with the result.

**Sucks when:**

* Answers are too optimistic. Objectivity of self-assessment and cognitive biases are open issues (Traficom 2026).
* Maturity persieved as security compliance.
* Nobody owns the actions afterwards.
* Fixing actions have no deadlines.
* It's done once and the results are filed.
* It's too heavy. The number of practices in the current version can be a lot for a small organisation.

**Succeeds when:**

* Has named responsible persons.
* The workshop uncovers problems that no one sees, like the freelancer accounts in the example (btw. real one).
* It's repeated periodically to compare and monitor progress.
* It gives a common language with clients and authorities, who might be using other frameworks, such as NIS2, ISO/IEC 27001 (ISO/IEC 2022a) and IEC 62443.

## c. Competition

| Framework | Benefits | Downsides |
|---|---|---|
| **ISO/IEC 27001 / 27002** (ISO/IEC 2022a; 2022b) | Certifiable, and recognized worldwide by clients and partners. Covers the whole management system. Maps to NIS2 and GDPR. | Paid standard documents. Certification is expensive and documentation-heavy. Fits small organizations poorly. A certificate shows a working process, not necessarily strong security. |
| **NIST CSF 2.0** (NIST 2024) | Free and flexible. Its six functions are easy to explain to management. Has quick-start guides for small businesses and mappings to other frameworks. | Not certifiable and not a maturity model, so measuring progress is up to an organization. Outcomes are abstract and need interpreting. |
| **CIS Controls v8.1** (CIS 2024) | Very concrete and prioritised. Implementation groups scale it to organisation size. Free self-assessment tool (CSAT). | Mostly technical, weak on governance and risk management. Not certifiable. Licence restricts commercial derivative works. |
| **COBIT 2019** (ISACA 2018) | Ties IT and security to business goals and board-level governance. Includes a capability model for measuring processes. | Complex and large. Requires expertise to apply. Not security-specific, so it usually needs another framework alongside it. Some material is paid. |

## References
* CIS 2024: [CIS Critical Security Controls Version 8.1](https://www.cisecurity.org/controls/v8-1). Version 8.1. Center for Internet Security. Read on 30.11.2026.
* ISACA 2018: [COBIT 2019 Framework: Introduction and Methodology](https://www.isaca.org/resources/cobit). COBIT 2019. ISACA. Read on 30.11.2026.
* ISO/IEC 2022a: [ISO/IEC 27001:2022 Information security, cybersecurity and privacy protection — Information security management systems — Requirements](https://www.iso.org/standard/27001). International Organization for Standardization, International Electrotechnical Commission. Read on 30.11.2026.
* ISO/IEC 2022b: [ISO/IEC 27002:2022 Information security, cybersecurity and privacy protection — Information security controls](https://www.iso.org/standard/75652.html). International Organization for Standardization, International Electrotechnical Commission. Read on 30.11.2026.
* Karvinen, T. 2026: [Kybermittari](https://terokarvinen.com/kybermittari/). Read on 27.11.2026.
* Karvinen, T. 2026: Cyber Security - 2026 late autumn, homework h6. [https://terokarvinen.com/cyber-security/#h6-mature](https://terokarvinen.com/cyber-security/). Read on 26.11.2026.
* NIST 2024: [The NIST Cybersecurity Framework (CSF) 2.0](https://doi.org/10.6028/NIST.CSWP.29). Version 2.0. NIST CSWP 29. National Institute of Standards and Technology. Read on 30.11.2026.
* Traficom, User guide: [Cybermeter - User guide](https://terokarvinen.com/kybermittari/files/Kybermittari_Cybermeter_User_Guide_V1.pdf). Version 1.0. Finnish Transport and Communications Agency Traficom, National Cyber Security Centre Finland. Read on 27.11.2026: Summary and checklist of the assessment process (p. 10), 3 Cybermeter maturity model (p. 11-14), The Cybermeter maturity report (p. 23).
* Traficom 2023: [Kybermittarin arviointityökalu v2.1](https://terokarvinen.com/kybermittari/files/Kybermittarin%20arviointity%C3%B6kalu_v2.1_20230829.xlsx). Cybermeter assessment spreadsheet. Finnish Transport and Communications Agency Traficom. Used on 27.11.2026.
* Traficom 2026: [Kybermittari esittely](https://www.kyberturvallisuuskeskus.fi/files/media/file/Kybermittari_esittely_V2.1_202604.pdf). Version 2.1. Finnish Transport and Communications Agency Traficom, National Cyber Security Centre Finland (NCSC-FI). Read on 27.11.2026.