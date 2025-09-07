---

# **📑 General User Requirement Specification (URS) – Project Holo-AI**

---

## **1\. Document Control**

* **Project Name:** Project Holo-AI (Proof of Concept)

* **Version:** 1.0

* **Date:** 02 Sept 2025

* **Author:** \[Your Name\]

* **Approver:** \[Project Sponsor / Steering Committee\]

---

## **2\. Introduction**

**Purpose of the System:**  
 Project Hologram AI aims to provide an **AI-powered holographic assistant** to handle customer inquiries, deliver information, diagnose problem and provide solution and support basic service transactions in real-time. The system should improve **efficiency, accessibility, and user engagement**, while reducing workload on human staff.

**Scope:**

* In-scope: Hologram setup, AI-powered natural language processing (multi-language), integration with existing knowledge base, Artificial Machine Learning Capabilities, inquiry handling, provide solution (should be AI powered to deliver semi complex case), queue management, basic transactions.  
* In-scope: The Hologram can either be Normal Human or Animated \- if not used should be doing something attractive (can also be humorues \- depending on the location it is used).  
* In-Scope: The Hologram to mimic (should not be lagged) when it speaks.   
* In-Scope: Wherever needed, another screen can pop up beside the figure to assist the explanation. 

* Out-of-scope: Complex case handling, backend investigation, advanced legal/official processes.

**Stakeholders:**

* End Users (citizens/customers)

* Frontline Staff (officers who may supervise AI responses)  
  * Target: Government (Police Station, Hospital, Airport, KDN, etc.)

* System Administrators (IT/AI team)

* Management (station/branch managers, reporting team)

---

## **3\. User Roles & Personas**

* **Citizen / Customer:** Uses the hologram for inquiries, find solution to their problem and basic services.

* **Inquiry Officer:** Oversees and assists where AI cannot handle.

* **System Admin / IT:** Maintains and updates AI/hologram system.

* **Manager:** Monitors usage, reports, and system effectiveness.

---

## 

# **📑 Hospital \- User Requirement Specification (URS)**

**Project:** Hospital Hologram AI for General Inquiry & Outpatient Registration  
 **Version:** 1.0  
 **Date:** 02 Sept 2025  
 **Author:** \[Your Name\]  
 **Approver:** \[Hospital Management / Project Sponsor\]

---

## **1\. Introduction**

**Purpose of the System:**  
 The Hospital Hologram AI project aims to enhance patient and visitor experience by deploying a **realistic holographic assistant** that provides inquiry services and outpatient registration support. The hologram should be capable of **real-time two-way conversations, lifelike gestures, and accurate lip-syncing**, ensuring a natural and engaging interaction similar to speaking with a real staff member.

**Scope:**

* In-scope:

  * **General Inquiry Desk Hologram** to answer questions, guide patients, and provide service information.

  * **Outpatient Registration & First Diagnosis Hologram** to capture patient details, record initial symptoms, and assign doctors.

  * **Hologram Realism Features:**

    * Option to display as a **real person** or **animated character**.

    * **No lag** between speech and lip movement.

    * Realistic **facial expressions, gestures, and natural body movement**.

    * Support for **two-way voice interaction** in multiple languages.

* Out-of-scope: Complex inpatient admissions, emergency triage, advanced medical diagnosis.

**Stakeholders:**

* Patients and Visitors

* Inquiry Desk Officers (support/oversight role)

* Registration Staff & Nurses

* Doctors / Specialists

* Hospital IT & Management

---

## **2\. User Roles & Personas**

* **Patient/Visitor:** Interacts directly with hologram for inquiries or registration.

* **Inquiry Officer / Nurse:** Oversees hologram and assists if escalation is needed.

* **Doctor:** Receives patients after hologram-assisted triage.

* **Hospital Manager/Admin:** Reviews reports, usage, and system efficiency.

* **IT/System Admin:** Maintains the hologram system and integrations.

---

## **3\. User Requirements**

### **3.1 Hologram General Inquiry Desk**

**UR-001 – Realistic Hologram Presence**

* *As a visitor, I want the hologram to look and behave like a real person or animated version so that I feel comfortable interacting naturally.*

* **Acceptance Criteria:**

  1. Hologram can be configured as real-person likeness or animated avatar.

  2. Lip-sync has no visible lag between voice and mouth.

  3. Movements and gestures appear natural and human-like.

* **Priority:** High

**UR-002 – Two-Way Natural Conversation**

* *As a patient/visitor, I want to speak to the hologram and receive voice replies so that it feels like a real dialogue.*

* **Acceptance Criteria:**

  1. Hologram recognizes voice input accurately.

  2. Replies are spoken back in real time (\<1 second delay).

  3. Conversation supports English and Bahasa Malaysia.

* **Priority:** High

**UR-003 – General Hospital Information**

* *As a visitor, I want to ask the hologram about hospital services so that I can find the right department or facility quickly.*

* **Acceptance Criteria:**

  1. Hologram retrieves info from a central knowledge base.

  2. Answers are consistent and accurate.

  3. Optional: Provides on-screen map or printed directions.

* **Priority:** High

**UR-004 – Appointment and Service Availability**

* *As a patient, I want the hologram to check my appointment and doctor availability so that I can manage my visit easily.*

* **Acceptance Criteria:**

  1. Appointment retrieved via IC/passport.

  2. Option to confirm, reschedule, or cancel.

  3. Patient receives confirmation slip or SMS/email.

* **Priority:** High

---

### **3.2 Hologram Outpatient Registration & First Diagnosis**

**UR-101 – Patient Registration**

* *As an outpatient, I want the hologram to register me so that I can start my consultation without delays.*

* **Acceptance Criteria:**

  1. Hologram captures demographics for new patients.

  2. Returning patient details retrieved automatically.

  3. Data stored in hospital HIS.

* **Priority:** High

**UR-102 – First Diagnosis (Triage)**

* *As a patient, I want the hologram to record my basic symptoms so that I am assigned to the right department.*

* **Acceptance Criteria:**

  1. Symptoms captured via voice or input screen.

  2. System maps symptoms to correct specialty.

  3. Doctor/department suggestion displayed and stored.

* **Priority:** High

**UR-103 – Doctor Assignment**

* *As a patient, I want to be assigned to a doctor so that I can proceed with my consultation.*

* **Acceptance Criteria:**

  1. Hologram assigns doctor based on specialty & availability.

  2. Queue number generated and displayed.

  3. Patient receives digital/printed slip with details.

* **Priority:** High

**UR-104 – Queue Management**

* *As a patient, I want to see my queue status so that I know when I will be served.*

* **Acceptance Criteria:**

  1. Queue number shown on large screen.

  2. Doctors call patients via queue system.

  3. Real-time updates provided.

* **Priority:** High

---

## **4\. Functional Requirements**

* FR-001: Real-time 3D hologram rendering with natural gestures.

* FR-002: Lip-sync accuracy with \<0.1s delay.

* FR-003: Two-way voice interaction with NLP engine.

* FR-004: Integration with hospital HIS, appointment system, and queue system.

* FR-005: Reporting dashboard for management (inquiries, registrations, wait times).

---

## **5\. Non-Functional Requirements**

* NFR-001: System response \<1 second for conversation.

* NFR-002: Multilingual support (English, Bahasa Malaysia).

* NFR-003: Uptime 99.5%.

* NFR-004: Hologram must project at human scale with 3D depth.

* NFR-005: Comply with PDPA for data security.

* NFR-006: User-friendly interaction, accessible for elderly and first-time users.

---

## **6\. Acceptance & Sign-Off**

**Success Metrics:**

* 70% of inquiries handled fully by hologram.

* 30% reduction in average outpatient registration time.

* Lip-sync accuracy ≥95% (no visible lag).

* Patient satisfaction ≥85%.

**Sign-off:**

* Project Sponsor: \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

* Head of IT: \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

* Head of Medical Services: \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

---

# **📑 Police Station \- User Requirement Specification (URS)**

**Project:** Police Station Hologram AI – General Inquiry & Case Reporting  
 **Version:** 1.0  
 **Date:** 02 Sept 2025  
 **Author:** \[Your Name\]  
 **Approver:** \[Police HQ / Ministry of Home Affairs\]

---

## **1\. Introduction**

**Purpose of the System:**  
 The Police Station Hologram AI aims to improve public service efficiency, reduce wait times, and support police officers by automating **initial inquiries and report collection**. The hologram should behave like a **realistic police representative (human-like or animated)**, capable of holding **two-way conversations**, guiding visitors, and collecting detailed case information before handing it to an Inspector for verification.

**Scope:**

* In-scope:

  * **General Inquiry Desk Hologram** – guidance, forms, process explanation.

  * **Accident Report Hologram** – collects details of road traffic accidents.

  * **Theft/Property Loss Report Hologram** – collects information about stolen/lost items.

  * **Other Common Use Cases** – guidance for fines, bail, lost-and-found, crime victim support.

  * **Hologram Features:**

    * Configurable as **real human or animated police avatar**.

    * **No lag lip-sync** and natural gestures.

    * **Two-way conversation** with natural language.

    * Secure data capture for report handover to Inspector.

* Out-of-scope:

  * Complex investigations.

  * On-site evidence collection.

  * Court/legal proceedings.

**Stakeholders:**

* Citizens & Visitors

* Police Officers (Inspectors, Sergeants)

* Administrative Staff

* Police IT & Records Unit

* Ministry of Home Affairs

---

## **2\. User Roles & Personas**

* **Citizen/Visitor:** Comes to the police station for inquiry or reporting.

* **Hologram AI:** Frontline assistant that handles inquiries and preliminary case reports.

* **Inspector in Charge:** Reviews and verifies the hologram-prepared report in person.

* **Police Admin Staff:** Oversees queue, record-keeping, and escalation.

* **IT/System Admin:** Maintains system and ensures secure integration with police database.

---

## **3\. User Requirements**

### **3.1 General Inquiry Desk**

**UR-001 – Realistic Police Hologram**

* *As a visitor, I want the hologram to look and act like a real police officer (or animated version) so that I feel confident in interacting with it.*

* **Acceptance Criteria:**

  1. Configurable hologram (realistic officer look or animated avatar).

  2. Natural body gestures and no-lag lip sync.

  3. Hologram speaks in Bahasa Malaysia & English.

**UR-002 – Police Services Information**

* *As a citizen, I want to ask the hologram about services so that I know where to go and what to do.*

* **Acceptance Criteria:**

  1. Provides directions within station (reporting counters, bail office, payment counters).

  2. Explains procedures for common services.

  3. Can print or send SMS with guidance info.

**UR-003 – Form Guidance**

* *As a citizen, I want the hologram to guide me on filling police forms so that I can do it correctly the first time.*

* **Acceptance Criteria:**

  1. Step-by-step guidance on filling digital/paper forms.

  2. Option to fill directly via touchscreen or dictation.

---

### **3.2 Accident Report**

**UR-101 – Collect Accident Details**

* *As a driver, I want the hologram to capture my accident details so that the report is ready before meeting the Inspector.*

* **Acceptance Criteria:**

  1. Captures date, time, location, vehicles involved, witness info.

  2. Option to upload photos/videos (from phone).

  3. Auto-generates draft report for Inspector verification.

**UR-102 – Generate Police Report Draft**

* *As a citizen, I want the hologram to prepare a police report draft so that the Inspector only needs to verify it.*

* **Acceptance Criteria:**

  1. Report structured in official police format.

  2. Forwarded digitally to Inspector.

  3. Citizen reviews & signs after Inspector verification.

---

### **3.3 Stolen Items / Lost Property Report**

**UR-201 – Collect Theft/Loss Details**

* *As a victim of theft, I want the hologram to record details so that I can quickly get my police report.*

* **Acceptance Criteria:**

  1. Captures description of lost/stolen items (make, model, value).

  2. Captures location & time of theft.

  3. Option to upload supporting documents (receipts, pictures).

**UR-202 – Inspector Verification**

* *As a citizen, I want the Inspector to validate my report so that it is legally binding.*

* **Acceptance Criteria:**

  1. Draft sent to Inspector’s dashboard.

  2. Inspector verifies with citizen present.

  3. Report finalized, signed, and stored in police system.

---

### **3.4 Other Common Police Station Use Cases**

**UR-301 – Lost & Found Property Inquiry**

* *As a citizen, I want to check with the hologram if my lost item has been handed in so that I don’t queue unnecessarily.*

**UR-302 – Bail & Compound Fine Information**

* *As a citizen, I want to know about my fine/bail payment process so that I can settle it easily.*

**UR-303 – Crime Victim Support Guidance**

* *As a victim, I want the hologram to inform me about available support services so that I know what help I can receive.*

**UR-304 – Queue & Case Status Tracking**

* *As a visitor, I want to see my queue number and case status so that I know when to meet the Inspector.*

---

## **4\. Functional Requirements**

* FR-001: Real-time 3D hologram with accurate lip-sync.

* FR-002: Two-way voice interaction in Bahasa Malaysia & English.

* FR-003: Digital form-filling for accident/theft cases.

* FR-004: Integration with police database & reporting system.

* FR-005: Queue & case management integration.

* FR-006: Draft-to-verification workflow for Inspectors.

---

## **5\. Non-Functional Requirements**

* NFR-001: Response time \<1 sec for conversation.

* NFR-002: Multilingual voice recognition.

* NFR-003: System uptime ≥99.5%.

* NFR-004: Data confidentiality & compliance with national security standards.

* NFR-005: Accessibility for elderly and disabled visitors.

* NFR-006: CCTV/audio recording backup for accountability.

---

## **6\. Acceptance & Sign-Off**

**Success Metrics:**

* ≥70% of inquiries resolved by hologram without human intervention.

* ≥50% reduction in Inspector time spent on basic reporting tasks.

* Lip-sync accuracy ≥95%.

* Citizen satisfaction ≥85%.

**Sign-off:**

* Project Sponsor (Police HQ): \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

* IT Lead (Police): \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

* Chief Inspector / Station Commander: \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

---

✅ This URS ensures the hologram **does the heavy lifting of inquiries and report drafting**, while **Inspectors only handle final verification**, keeping the legal and trust aspect intact.

# **📑 User Requirement Specification (URS)**

**Project:** Immigration Department Hologram AI Assistant  
 **Version:** 1.0  
 **Date:** 02 Sept 2025  
 **Author:** \[Your Name\]  
 **Approver:** \[Jabatan Imigresen Malaysia HQ\]

---

## **1\. Introduction**

**Purpose of the System:**  
 The Immigration Department Hologram AI aims to enhance **customer service, reduce long queues, and automate document preparation**. It will provide **realistic human-like or animated holographic officers** capable of **two-way conversations**, giving visitors **clear instructions** and **collecting preliminary information** before handing over to an Immigration Officer for verification and approval.

**Scope:**

* In-scope:

  * **General Inquiries** (passport, visa, work permit, PR, travel restrictions).

  * **Passport Services** (renewal, new applications, lost passport reports).

  * **Visa & Permit Services** (tourist visa, student visa, work permit guidance).

  * **Lost/Stolen Passport Report Preparation**.

  * **Queue & Appointment Management**.

  * **Hologram Features:**

    * Realistic or animated persona (official uniform style).

    * Natural two-way conversation.

    * **No lag lip-sync** and natural gestures.

    * Ability to scan/upload documents.

* Out-of-scope:

  * Passport/visa issuance itself (remains with Immigration Officer).

  * Legal enforcement & deportation activities.

**Stakeholders:**

* Citizens (Malaysians & Foreigners)

* Immigration Officers (frontline & approval staff)

* Immigration IT Unit

* Ministry of Home Affairs

---

## **2\. User Roles & Personas**

* **Citizen/Traveler:** Malaysian applying for/renewing passport, or foreigner seeking visa/work permit info.

* **Hologram AI:** First-line assistant for inquiries and form/document preparation.

* **Immigration Officer:** Reviews & verifies submissions, approves official documents.

* **Admin Staff:** Monitors queue & handles escalations.

* **System Admin:** Maintains hologram system, ensures integration with immigration databases.

---

## **3\. User Requirements**

### **3.1 General Inquiry**

**UR-001 – Realistic Immigration Hologram**

* *As a visitor, I want the hologram to look and behave like an immigration officer (or animated version) so that I feel assured when asking questions.*

* **Acceptance Criteria:**

  1. Configurable hologram (realistic officer persona or animated).

  2. No lip-sync lag, natural gestures.

  3. Multi-language support (BM, English, Mandarin, Tamil, Arabic).

**UR-002 – Immigration Services Information**

* *As a traveler, I want to ask the hologram about passport, visa, and permit services so that I know what to prepare.*

* **Acceptance Criteria:**

  1. Explains procedures (passport renewal, visa requirements, work permits).

  2. Provides checklist of required documents.

  3. Can send SMS/email with guidance.

---

### **3.2 Passport Services**

**UR-101 – Passport Renewal Guidance**

* *As a citizen, I want the hologram to guide me step by step in renewing my passport so that I don’t make mistakes.*

* **Acceptance Criteria:**

  1. Explains eligibility & renewal process.

  2. Assists in completing online/digital form.

  3. Accepts scanned IC & old passport details.

**UR-102 – New Passport Application**

* *As a first-time applicant, I want the hologram to prepare my application so that the officer only needs to verify it.*

* **Acceptance Criteria:**

  1. Guides applicant through new passport form.

  2. Accepts required documents upload (IC, birth certificate).

  3. Generates draft application for officer review.

**UR-103 – Lost/Stolen Passport Report**

* *As a traveler, I want the hologram to capture details of my lost passport so that I can quickly get a replacement.*

* **Acceptance Criteria:**

  1. Collects details of loss (when, where, how).

  2. Allows upload of police report.

  3. Generates case file for officer verification.

---

### **3.3 Visa & Permit Services**

**UR-201 – Visa Application Assistance**

* *As a foreign visitor, I want the hologram to guide me through visa requirements so that I know what documents are needed.*

* **Acceptance Criteria:**

  1. Explains tourist, student, and work visa categories.

  2. Helps fill draft visa form.

  3. Provides cost estimate & processing time.

**UR-202 – Work/Student Permit Information**

* *As an expatriate or student, I want the hologram to provide details about permit application so that I can prepare correctly.*

* **Acceptance Criteria:**

  1. Lists required documents (employer letter, university letter).

  2. Explains renewal process.

  3. Sends checklist via SMS/email.

---

### **3.4 Queue & Appointment Management**

**UR-301 – Queue Number Assignment**

* *As a visitor, I want the hologram to give me a queue number so that I know my turn with the officer.*

**UR-302 – Appointment Scheduling**

* *As a busy traveler, I want the hologram to book my appointment so that I don’t wait long at the counter.*

**UR-303 – Case Status Tracking**

* *As an applicant, I want the hologram to check the status of my application so that I know when to collect my document.*

---

## **4\. Functional Requirements**

* FR-001: Real-time hologram with lip-sync and natural gestures.

* FR-002: Multi-language natural conversation engine.

* FR-003: Digital form-filling for passport/visa/permit applications.

* FR-004: Document scanning & upload capability.

* FR-005: Integration with Immigration Department core system.

* FR-006: Queue number & appointment booking system.

* FR-007: Draft-to-verification workflow for Immigration Officers.

---

## **5\. Non-Functional Requirements**

* NFR-001: Response time \<1 sec.

* NFR-002: Multilingual recognition (BM, English, Mandarin, Tamil, Arabic).

* NFR-003: System uptime ≥99.5%.

* NFR-004: Secure encryption of personal data (IC/passport).

* NFR-005: Accessibility for elderly & disabled visitors.

* NFR-006: 24/7 operation at key Immigration Offices & airports.

---

## **6\. Acceptance & Sign-Off**

**Success Metrics:**

* ≥70% inquiries handled by hologram without officer intervention.

* ≥40% reduction in counter waiting time.

* ≥80% citizen satisfaction rating.

* Lip-sync accuracy ≥95%.

**Sign-off:**

* Project Sponsor (JIM HQ): \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

* IT Director (Immigration): \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

* Director-General of Immigration: \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

---

✅ This URS positions the hologram AI as a **frontline Immigration Officer assistant**, easing congestion and allowing **human officers to focus on verification & approvals**.

---

# **📋 Gaps Analysis & System Enhancements**

**Document Version:** 1.1  
**Update Date:** 07 Sept 2025  
**Analyst:** System Analyst  

---

## **🔍 Critical Gaps Identified & Addressed**

During comprehensive review, several critical gaps were identified that could impact project success, security, and operational viability. The following sections provide detailed enhancements to address these gaps.

---

## **7. System Integration Architecture**

**GAP ADDRESSED:** Integration details missing - API standards, security layers, data governance

### **7.1 Integration Architecture Diagram**

```
┌─────────────────────────────────────────────────────────────────┐
│                    HOLO-AI INTEGRATION LAYER                    │
├─────────────────────────────────────────────────────────────────┤
│  Hologram Terminal  │  AI/NLP Engine  │  Security Gateway      │
│  ┌─────────────────┐│  ┌─────────────┐│  ┌─────────────────┐   │
│  │ • 3D Projector  ││  │ • Voice STT ││  │ • API Gateway   │   │
│  │ • Microphones   ││  │ • NLP Core  ││  │ • OAuth 2.0     │   │
│  │ • Cameras       ││  │ • TTS       ││  │ • Rate Limiting │   │
│  │ • Touch Screen  ││  │ • ML Models ││  │ • Encryption    │   │
│  └─────────────────┘│  └─────────────┘│  └─────────────────┘   │
├─────────────────────────────────────────────────────────────────┤
│                    SECURE MESSAGE QUEUE (Redis/RabbitMQ)        │
├─────────────────────────────────────────────────────────────────┤
│  Legacy System APIs │  Database Layer │  Audit & Monitoring    │
│  ┌─────────────────┐│  ┌─────────────┐│  ┌─────────────────┐   │
│  │ • HIS REST API  ││  │ • PostgreSQL││  │ • ELK Stack     │   │
│  │ • Police SOAP   ││  │ • MongoDB   ││  │ • Prometheus    │   │
│  │ • Immigration   ││  │ • Redis     ││  │ • Grafana       │   │
│  │   Web Services  ││  │ • Backup DB ││  │ • Security SIEM │   │
│  └─────────────────┘│  └─────────────┘│  └─────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
```

### **7.2 API Standards & Protocols**

**INT-001: API Gateway Requirements**
- **Standard:** RESTful APIs with OpenAPI 3.0 specification
- **Authentication:** OAuth 2.0 with JWT tokens (15-minute expiry)
- **Rate Limiting:** 100 requests/minute per hologram terminal
- **Data Format:** JSON with UTF-8 encoding
- **Versioning:** Semantic versioning (v1.0, v1.1, etc.)

**INT-002: Legacy System Integration**
- **Hospital HIS:** RESTful API wrapper over existing SOAP services
- **Police Database:** Secure HTTPS tunnel with certificate pinning
- **Immigration System:** Message queue integration for async processing
- **Fallback:** Read-only mode if upstream systems unavailable

**INT-003: Security Layers**
- **Network:** VPN tunnels between hologram terminals and backend
- **Application:** TLS 1.3 encryption for all API calls
- **Data:** AES-256 encryption for sensitive fields (IC, passport numbers)
- **Access Control:** Role-based permissions with multi-factor authentication

---

## **8. AI/NLP Enhancement & Fallback Strategies**

**GAP ADDRESSED:** Ambitious AI/NLP assumptions without fallback scenarios

### **8.1 NLP Confidence Thresholds**

**AI-001: Confidence-Based Routing**
```
┌─────────────────────┬────────────────────┬─────────────────────┐
│ Confidence Level    │ Action             │ Escalation Path     │
├─────────────────────┼────────────────────┼─────────────────────┤
│ ≥90%               │ Direct AI Response │ None                │
│ 70-89%             │ AI + Confirmation  │ "Did you mean...?"  │
│ 50-69%             │ Multiple Options   │ Human Backup Alert  │
│ <50%               │ Immediate Transfer │ Human Officer       │
└─────────────────────┴────────────────────┴─────────────────────┘
```

**AI-002: Multilingual Fallback Matrix**
- **Primary:** Bahasa Malaysia, English (90% accuracy target)
- **Secondary:** Mandarin, Tamil (80% accuracy target)
- **Fallback:** Text-to-speech with on-screen translation
- **Ultimate Fallback:** Human officer call button (always visible)

**AI-003: Context-Aware Error Handling**
- **Misunderstood Query:** "I'm not sure I understood. Could you rephrase?"
- **Incomplete Information:** "I need a few more details to help you..."
- **System Timeout:** "Let me connect you with an officer who can assist."

### **8.2 AI Model Performance Requirements**

**AI-004: Response Time SLA**
- **Voice Recognition:** <500ms
- **NLP Processing:** <300ms
- **Response Generation:** <200ms
- **Total End-to-End:** <1000ms (as specified)

**AI-005: Accuracy Targets**
- **Speech-to-Text:** ≥95% accuracy
- **Intent Recognition:** ≥90% accuracy
- **Entity Extraction:** ≥92% accuracy
- **Response Relevance:** ≥88% user satisfaction

---

## **9. Enhanced Privacy, Security & Data Governance**

**GAP ADDRESSED:** Incomplete data handling policies and storage requirements

### **9.1 Data Storage & Retention Policies**

**SEC-001: Data Classification Matrix**
```
┌─────────────────────┬─────────────┬─────────────┬─────────────────┐
│ Data Type          │ Storage     │ Retention   │ Access Level    │
├─────────────────────┼─────────────┼─────────────┼─────────────────┤
│ Conversation Logs  │ On-Premise  │ 30 days     │ System Admin    │
│ Personal Info (IC) │ Encrypted DB│ 7 years     │ Authorized Only │
│ Medical Records    │ Hospital DB │ 10 years    │ Medical Staff   │
│ Police Reports     │ Police DB   │ Permanent   │ Law Enforcement │
│ Immigration Docs   │ Secure Cloud│ 5 years     │ Immigration     │
│ Audio Recordings   │ Local Cache │ 7 days      │ Quality Assurance│
└─────────────────────┴─────────────┴─────────────┴─────────────────┘
```

**SEC-002: Data Processing Locations**
- **Voice Processing:** Local edge servers (on-premise)
- **NLP Analysis:** Secure government cloud (Malaysia-based)
- **Long-term Storage:** Government data centers only
- **Backup:** Encrypted off-site storage within Malaysia

**SEC-003: PDPA Compliance Framework**
- **Consent Management:** Explicit opt-in for data processing
- **Right to Access:** Citizens can request their interaction history
- **Right to Deletion:** 30-day deletion upon request (where legally permitted)
- **Data Portability:** Standardized export format available

### **9.2 Audit & Monitoring Requirements**

**SEC-004: Audit Trail Specifications**
- **User Interactions:** Timestamp, user ID, conversation summary
- **System Access:** Login attempts, permission changes, data exports
- **Data Modifications:** Before/after values, authorized personnel
- **Security Events:** Failed authentications, suspicious activities

**SEC-005: Real-time Monitoring**
- **Performance Metrics:** Response times, error rates, system health
- **Security Monitoring:** Intrusion detection, data breach alerts
- **Usage Analytics:** Peak hours, popular queries, success rates
- **Compliance Reports:** Monthly PDPA compliance status

---

## **10. Hardware & Infrastructure Technical Specifications**

**GAP ADDRESSED:** Missing hardware requirements and infrastructure specifications

### **10.1 Hologram Projection System**

**HW-001: 3D Hologram Display Requirements**
- **Projection Technology:** Volumetric display or high-resolution pepper's ghost
- **Display Size:** 150-180cm human height, 60cm width
- **Resolution:** Minimum 4K per viewing angle (8K recommended)
- **Viewing Angles:** 180° horizontal, 120° vertical
- **Refresh Rate:** 60fps minimum for natural movement
- **Brightness:** 3000-5000 lumens for daylight visibility

**HW-002: Audio-Visual Input/Output**
- **Microphones:** Directional array with 5-meter pickup range
- **Speakers:** 360° surround sound, voice clarity optimization
- **Cameras:** 4K cameras for gesture recognition and user presence
- **Ambient Sensors:** Light, noise level, occupancy detection

### **10.2 Computing Infrastructure**

**HW-003: Local Processing Unit (per terminal)**
- **CPU:** Intel Xeon Gold or AMD EPYC (32+ cores)
- **GPU:** NVIDIA RTX 4090 or equivalent (AI acceleration)
- **RAM:** 64GB DDR4 minimum (128GB recommended)
- **Storage:** 2TB NVMe SSD + 4TB backup storage
- **Network:** Gigabit Ethernet + 5G/WiFi 6 backup

**HW-004: Backend Server Cluster (centralized)**
- **AI Processing Servers:** GPU clusters for NLP/ML models
- **Database Servers:** High-availability PostgreSQL cluster
- **Load Balancers:** Redundant load balancing for traffic distribution
- **Network Infrastructure:** 10Gbps backbone with redundancy

### **10.3 Environmental & Physical Requirements**

**HW-005: Operating Environment**
- **Temperature:** 18-25°C optimal, 10-35°C operational
- **Humidity:** 30-70% relative humidity
- **Power:** Uninterruptible Power Supply (UPS) for 4-hour backup
- **Space:** 3x3 meter footprint including user interaction zone
- **Accessibility:** ADA-compliant height adjustments

---

## **11. Scalability & Multi-Location Deployment Strategy**

**GAP ADDRESSED:** Single-site focus without multi-location scalability plan

### **11.1 Deployment Architecture Models**

**SCALE-001: Hybrid Deployment Model**
```
Central AI Core (Government Data Center)
├── Regional Hubs (State Level)
│   ├── Hospital Cluster A (5-10 terminals)
│   ├── Police Station Cluster B (3-8 terminals)
│   └── Immigration Office Cluster C (2-15 terminals)
└── Edge Processing (Local Terminals)
    ├── Real-time Voice/Video Processing
    ├── Local Caching of Common Responses
    └── Offline Fallback Mode (limited functionality)
```

**SCALE-002: Phased Rollout Strategy**

**Phase 1: Pilot (Months 1-6)**
- 3 locations: 1 hospital, 1 police station, 1 immigration office
- Single terminal per location
- Centralized monitoring and support
- User feedback collection and system refinement

**Phase 2: Regional Expansion (Months 7-18)**
- 15 locations across Klang Valley
- 2-3 terminals per high-traffic location
- Regional support teams established
- Performance optimization based on usage patterns

**Phase 3: National Rollout (Months 19-36)**
- 100+ locations nationwide
- Automated deployment and configuration
- 24/7 monitoring and maintenance
- Full integration with national systems

### **11.2 Resource Scaling Requirements**

**SCALE-003: Performance Scaling Matrix**
```
┌─────────────────┬──────────────┬─────────────┬──────────────────┐
│ Concurrent Users│ Terminals    │ Server Specs│ Network Bandwidth│
├─────────────────┼──────────────┼─────────────┼──────────────────┤
│ 1-50           │ 1-5          │ 2x Server   │ 100 Mbps        │
│ 51-200         │ 6-20         │ 4x Server   │ 500 Mbps        │
│ 201-500        │ 21-50        │ 8x Server   │ 1 Gbps          │
│ 500+           │ 50+          │ 16x Server  │ 2+ Gbps         │
└─────────────────┴──────────────┴─────────────┴──────────────────┘
```

**SCALE-004: Multi-Tenancy Support**
- **Data Isolation:** Separate databases per government department
- **Customization:** Department-specific UI themes and workflows
- **Resource Allocation:** Dynamic scaling based on usage patterns
- **Cost Allocation:** Usage-based billing and reporting

---

## **12. Edge Cases & Exception Handling**

**GAP ADDRESSED:** Missing edge case scenarios and failure handling

### **12.1 Communication Edge Cases**

**EDGE-001: Linguistic Challenges**
- **Heavy Dialect/Accent:** ASR confidence <70% → Text input option
- **Multiple Speakers:** Interrupt detection → "Please speak one at a time"
- **Background Noise:** Noise cancellation → Move to quieter area prompt
- **Speech Impediments:** Extended timeout allowance → Alternative input methods

**EDGE-002: User Behavior Edge Cases**
- **Elderly Users:** Slower speech processing, larger UI elements
- **Children Unattended:** Parental guidance prompt, officer notification
- **Intoxicated/Distressed Users:** Immediate human officer escalation
- **Aggressive Behavior:** Security protocol activation, camera recording

### **12.2 Technical Failure Scenarios**

**EDGE-003: System Failure Handling**
```
┌─────────────────────┬────────────────────┬─────────────────────┐
│ Failure Type        │ Detection Time     │ Automated Response  │
├─────────────────────┼────────────────────┼─────────────────────┤
│ Hologram Projection │ <5 seconds        │ 2D Screen Mode      │
│ Voice Recognition   │ <10 seconds       │ Text Input Only     │
│ Network Connectivity│ <30 seconds       │ Offline Cache Mode  │
│ AI Processing       │ <15 seconds       │ Rule-based Responses│
│ Complete System     │ Immediate         │ Human Officer Alert │
└─────────────────────┴────────────────────┴─────────────────────┘
```

**EDGE-004: Data Integrity Issues**
- **Partial Form Completion:** Auto-save every 30 seconds
- **Session Timeout:** Warning at 5 minutes, graceful logout at 10 minutes
- **Database Unavailable:** Queue requests, sync when restored
- **Corrupted User Input:** Data validation and sanitization

### **12.3 Security Exception Handling**

**EDGE-005: Security Incident Response**
- **Unauthorized Access Attempt:** Immediate lockdown, security notification
- **Suspicious Data Queries:** Rate limiting, admin alert
- **Physical Tampering:** Hardware sensor triggers, security response
- **Data Breach Detected:** Automatic system isolation, incident response team activation

---

## **13. Enhanced Accessibility Requirements**

**GAP ADDRESSED:** Vague accessibility requirements without concrete specifications

### **13.1 Physical Accessibility**

**ACCESS-001: Universal Design Standards**
- **Height Adjustability:** Hologram display 120-180cm adjustable height
- **Wheelchair Accessibility:** Clear approach space 80cm width, 120cm depth
- **Standing/Sitting Options:** Adjustable interaction surface 70-110cm
- **Visual Indicators:** High contrast LED strips for terminal boundaries

### **13.2 Sensory Accessibility**

**ACCESS-002: Visual Impairment Support**
- **Screen Reader Integration:** Full text-to-speech for all interface elements
- **High Contrast Mode:** Yellow on black, white on black options
- **Font Scaling:** 150%, 200%, 300% size options
- **Audio Descriptions:** Hologram actions described verbally

**ACCESS-003: Hearing Impairment Support**
- **Real-time Captions:** All spoken content displayed as text
- **Sign Language Option:** Pre-recorded sign language interpreter videos
- **Visual Alerts:** Flashing lights for attention, status indicators
- **Vibration Feedback:** Tactile confirmation for touch interactions

### **13.3 Cognitive Accessibility**

**ACCESS-004: Cognitive Support Features**
- **Simplified Interface Mode:** Reduced options, larger buttons
- **Reading Speed Control:** Adjustable text display speed
- **Repeat Function:** "Could you repeat that?" always available
- **Progress Indicators:** Clear step-by-step visual progress
- **Help Mode:** Contextual assistance at each step

**ACCESS-005: Multi-Modal Interaction**
- **Voice + Touch:** Parallel input methods for redundancy
- **Gesture Recognition:** Basic hand gestures for navigation
- **Eye Tracking:** Future enhancement for hands-free operation
- **Companion App:** Smartphone app for pre-filling forms

---

## **🎯 Implementation Priority Matrix**

```
┌─────────────────────┬──────────┬──────────────┬─────────────────┐
│ Update Category     │ Priority │ Effort (weeks)│ Risk if Delayed │
├─────────────────────┼──────────┼──────────────┼─────────────────┤
│ Integration Arch    │ Critical │ 8-10         │ Project Failure │
│ AI/NLP Fallbacks    │ Critical │ 6-8          │ User Frustration│
│ Security/Privacy    │ Critical │ 10-12        │ Compliance Issue│
│ Hardware Specs      │ High     │ 4-6          │ Budget Overrun  │
│ Scalability Plan    │ High     │ 6-8          │ Limited Growth  │
│ Edge Cases          │ Medium   │ 8-10         │ Operational Risk│
│ Accessibility       │ Medium   │ 6-8          │ Legal Compliance│
└─────────────────────┴──────────┴──────────────┴─────────────────┘
```

---

## **📋 Next Steps & Recommendations**

1. **Immediate Actions (Week 1-2)**
   - Review and approve these URS updates
   - Establish technical architecture review committee
   - Begin vendor evaluation for hologram hardware

2. **Short-term Planning (Month 1-2)**
   - Detailed technical design for integration layer
   - Security audit and compliance framework setup
   - Pilot location selection and preparation

3. **Long-term Strategy (Month 3-12)**
   - Phased development and deployment
   - Continuous monitoring and improvement
   - National rollout planning

---

**Enhanced Document Version:** 1.1  
**Gap Analysis By:** System/Software Analyst  
**Review Required By:** Technical Architecture Team, Security Team, Project Steering Committee  
**Approval Required By:** Ministry of Digital Affairs, Project Sponsor

---

*This enhanced URS addresses the critical gaps identified in the original specification and provides a comprehensive framework for successful Holo-AI implementation across Malaysian government services.*

