# **📑 Police Station - User Requirement Specification (URS)**

**Project:** Police Station Hologram AI – General Inquiry & Case Reporting  
**Version:** 1.1  
**Date:** 07 Sept 2025  
**Author:** System/Software Analyst  
**Approver:** Police HQ / Ministry of Home Affairs

---

## **1. Document Control**

* **Project Name:** Police Station Holo-AI (Proof of Concept)
* **Version:** 1.1
* **Date:** 07 Sept 2025
* **Author:** System/Software Analyst
* **Approver:** Police HQ / Ministry of Home Affairs

---

## **2. Introduction**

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

## **3. User Roles & Personas**

* **Citizen/Visitor:** Comes to the police station for inquiry or reporting.
* **Hologram AI:** Frontline assistant that handles inquiries and preliminary case reports.
* **Inspector in Charge:** Reviews and verifies the hologram-prepared report in person.
* **Police Admin Staff:** Oversees queue, record-keeping, and escalation.
* **IT/System Admin:** Maintains system and ensures secure integration with police database.

---

## **4. User Requirements**

### **4.1 General Inquiry Desk**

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

### **4.2 Accident Report**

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

### **4.3 Stolen Items / Lost Property Report**

**UR-201 – Collect Theft/Loss Details**

* *As a victim of theft, I want the hologram to record details so that I can quickly get my police report.*

* **Acceptance Criteria:**
  1. Captures description of lost/stolen items (make, model, value).
  2. Captures location & time of theft.
  3. Option to upload supporting documents (receipts, pictures).

**UR-202 – Inspector Verification**

* *As a citizen, I want the Inspector to validate my report so that it is legally binding.*

* **Acceptance Criteria:**
  1. Draft sent to Inspector's dashboard.
  2. Inspector verifies with citizen present.
  3. Report finalized, signed, and stored in police system.

---

### **4.4 Other Common Police Station Use Cases**

**UR-301 – Lost & Found Property Inquiry**

* *As a citizen, I want to check with the hologram if my lost item has been handed in so that I don't queue unnecessarily.*

**UR-302 – Bail & Compound Fine Information**

* *As a citizen, I want to know about my fine/bail payment process so that I can settle it easily.*

**UR-303 – Crime Victim Support Guidance**

* *As a victim, I want the hologram to inform me about available support services so that I know what help I can receive.*

**UR-304 – Queue & Case Status Tracking**

* *As a visitor, I want to see my queue number and case status so that I know when to meet the Inspector.*

---

## **5. Functional Requirements**

* FR-001: Real-time 3D hologram with accurate lip-sync.
* FR-002: Two-way voice interaction in Bahasa Malaysia & English.
* FR-003: Digital form-filling for accident/theft cases.
* FR-004: Integration with police database & reporting system.
* FR-005: Queue & case management integration.
* FR-006: Draft-to-verification workflow for Inspectors.

---

## **6. Non-Functional Requirements**

* NFR-001: Response time <1 sec for conversation.
* NFR-002: Multilingual voice recognition.
* NFR-003: System uptime ≥99.5%.
* NFR-004: Data confidentiality & compliance with national security standards.
* NFR-005: Accessibility for elderly and disabled visitors.
* NFR-006: CCTV/audio recording backup for accountability.

---

## **7. System Integration Architecture**

### **7.1 Police-Specific Integration Architecture**

```
┌─────────────────────────────────────────────────────────────────┐
│                  POLICE HOLO-AI INTEGRATION                     │
├─────────────────────────────────────────────────────────────────┤
│  Hologram Terminal  │  Law Enforcement AI │  Security Gateway  │
│  ┌─────────────────┐│  ┌─────────────────┐│  ┌───────────────┐  │
│  │ • 3D Projector  ││  │ • Legal NLP     ││  │ • Police Auth │  │
│  │ • Microphones   ││  │ • Report Gen    ││  │ • Secure VPN  │  │
│  │ • Cameras       ││  │ • Case Logic    ││  │ • Data Encrypt│  │
│  │ • Touch Screen  ││  │ • Queue System  ││  │ • Access Ctrl │  │
│  └─────────────────┘│  └─────────────────┘│  └───────────────┘  │
├─────────────────────────────────────────────────────────────────┤
│                    SECURE POLICE MESSAGE QUEUE                  │
├─────────────────────────────────────────────────────────────────┤
│  Police Systems     │  Law Enforcement DB │  Security Monitor  │
│  ┌─────────────────┐│  ┌─────────────────┐│  ┌───────────────┐  │
│  │ • PDRM Core     ││  │ • Case Records  ││  │ • SIEM System │  │
│  │ • Report System ││  │ • Criminal DB   ││  │ • Audit Trails│  │
│  │ • Queue Mgmt    ││  │ • Evidence Store││  │ • Threat Intel│  │
│  │ • Inspector UI  ││  │ • Legal Archive ││  │ • Compliance  │  │
│  └─────────────────┘│  └─────────────────┘│  └───────────────┘  │
└─────────────────────────────────────────────────────────────────┘
```

### **7.2 Police-Specific API Standards**

**POL-INT-001: Police Database Integration**
- **Standard:** Secure SOAP/REST hybrid for legacy police systems
- **Authentication:** Multi-factor authentication with police credentials
- **Case Management:** Integration with PDRM case management system
- **Evidence Chain:** Digital evidence chain-of-custody tracking

**POL-INT-002: Legal Document Standards**
- **Report Format:** Official police report templates (Form Polis)
- **Digital Signatures:** PKI-based digital signatures for legal validity
- **Case Numbers:** Automated police case number generation
- **Legal Compliance:** Adherence to Evidence Act 1950 requirements

**POL-INT-003: Security & Surveillance Integration**
- **CCTV Integration:** Connection to station CCTV systems
- **Incident Recording:** All interactions recorded for legal purposes
- **Emergency Protocols:** Direct connection to emergency response systems
- **Backup Communication:** Satellite/radio backup for critical communications

---

## **8. AI/NLP Enhancement & Law Enforcement Fallback Strategies**

### **8.1 Police-Specific NLP Confidence Thresholds**

**POL-AI-001: Law Enforcement Confidence-Based Routing**
```
┌─────────────────────┬──────────────────────┬───────────────────────┐
│ Case Complexity     │ Confidence Required  │ Escalation Action     │
├─────────────────────┼──────────────────────┼───────────────────────┤
│ General Inquiry     │ ≥80%                │ Direct Response       │
│ Accident Report     │ ≥90%                │ Officer Confirmation  │
│ Theft/Loss Report   │ ≥85%                │ Inspector Review      │
│ Serious Crime       │ ≥95%                │ Immediate Officer     │
│ Emergency           │ Any Level           │ Emergency Protocol    │
└─────────────────────┴──────────────────────┴───────────────────────┘
```

**POL-AI-002: Legal Terminology Processing**
- **Legal NLP:** Specialized model trained on Malaysian legal terminology
- **Police Procedures:** 95% accuracy for standard police procedures
- **Crime Classification:** Automatic classification based on Penal Code
- **Multi-language Legal Terms:** BM and English legal vocabulary

### **8.2 Police Report Generation Logic**

**POL-AI-003: Automated Report Classification**
```
Serious Crimes → Immediate Officer Handover
├── Violent Crimes (Assault, Robbery)
├── Sexual Offenses
├── Drug-related Offenses
└── Organized Crime Activities

Standard Reports → AI Processing + Inspector Review
├── Traffic Accidents (Non-fatal)
├── Theft & Property Loss
├── Vandalism & Damage
└── Lost & Found Items

Administrative → AI Complete Processing
├── Character References
├── Police Verification
├── General Inquiries
└── Form Guidance
```

---

## **9. Enhanced Privacy, Security & Law Enforcement Data Governance**

### **9.1 Police-Specific Data Classification**

**POL-SEC-001: Law Enforcement Data Classification Matrix**
```
┌─────────────────────┬─────────────┬─────────────┬─────────────────┐
│ Police Data Type    │ Storage     │ Retention   │ Access Level    │
├─────────────────────┼─────────────┼─────────────┼─────────────────┤
│ Case Reports        │ Police DB   │ Permanent   │ Law Enforcement │
│ Citizen Information │ Encrypted DB│ 10 years    │ Authorized Only │
│ Conversation Logs   │ Secure Store│ 7 years     │ Audit Team      │
│ Evidence Photos     │ Evidence DB │ Permanent   │ Investigation   │
│ Voice Recordings    │ Legal Archive│ 10 years   │ Legal Affairs   │
│ Emergency Records   │ Permanent   │ Permanent   │ Emergency Ops   │
└─────────────────────┴─────────────┴─────────────┴─────────────────┘
```

**POL-SEC-002: National Security & Legal Compliance**
- **OSA Compliance:** Official Secrets Act 1972 classification levels
- **Evidence Act:** Compliance with Evidence Act 1950 for digital evidence
- **Criminal Procedure Code:** Adherence to CPC requirements for statements
- **Data Sovereignty:** All law enforcement data remains within Malaysia

**POL-SEC-003: Legal Chain of Custody**
- **Digital Evidence:** Cryptographic hash verification for all digital evidence
- **Witness Statements:** Digital signature and timestamp verification
- **Case Integrity:** Immutable audit trail for all case modifications
- **Legal Admissibility:** Court-ready digital evidence standards

---

## **10. Hardware & Infrastructure - Police Specifications**

### **10.1 Police-Optimized Hologram System**

**POL-HW-001: Law Enforcement Environment Display**
- **Security Design:** Tamper-proof housing with intrusion detection
- **Authority Presence:** Professional police uniform appearance options
- **Badge Integration:** Display of official police badge and rank
- **Emergency Features:** Panic button integration, emergency lighting

**POL-HW-002: Law Enforcement Integration Hardware**
- **Evidence Scanner:** Document and photo scanning capabilities
- **Biometric Reader:** Fingerprint scanner for identity verification
- **Secure Printer:** Tamper-evident printing for official documents
- **Communication System:** Direct line to emergency services and backup officers

### **10.2 Police Network Security**

**POL-HW-003: Law Enforcement Network Specifications**
- **Classified Network:** Connection to police classified network (PDRM-NET)
- **Encryption:** End-to-end AES-256 encryption for all communications
- **Redundancy:** Triple redundancy for critical law enforcement functions
- **Backup Communication:** Satellite uplink for disaster recovery

**POL-HW-004: Physical Security Measures**
- **CCTV Integration:** 360° surveillance with facial recognition
- **Access Control:** Biometric access for maintenance and configuration
- **Tamper Detection:** Immediate alert for physical interference
- **Secure Installation:** Bolt-down installation with reinforced mounting

---

## **11. Scalability - Police Deployment Strategy**

### **11.1 Police-Specific Rollout Plan**

**POL-SCALE-001: Police Station Phased Deployment**

**Phase 1: District Police Station Pilot (Months 1-6)**
- 2 district police stations (urban & suburban)
- 1 terminal per station: General inquiry + Report collection
- Integration with existing police systems
- Officer training and public acceptance testing

**Phase 2: State Police Network (Months 7-18)**
- 20 police stations across 3 states
- 2-3 terminals per high-traffic station
- Specialized units (Traffic police, Criminal Investigation)
- 24/7 operation capabilities

**Phase 3: National Police Network (Months 19-36)**
- 300+ police stations nationwide
- Border checkpoint integration
- Airport and seaport police integration
- National crime database integration

### **11.2 Police Resource Scaling**

**POL-SCALE-002: Law Enforcement Load Balancing**
```
┌─────────────────┬──────────────┬─────────────┬──────────────────┐
│ Daily Visitors  │ Terminals    │ Police AI   │ System Integration│
├─────────────────┼──────────────┼─────────────┼──────────────────┤
│ 50-150         │ 1            │ Basic       │ Single Station   │
│ 151-400        │ 2-3          │ Enhanced    │ District Network │
│ 401-800        │ 4-6          │ Advanced    │ State Network    │
│ 800+           │ 6+           │ Enterprise  │ National Network │
└─────────────────┴──────────────┴─────────────┴──────────────────┘
```

---

## **12. Edge Cases & Exception Handling - Law Enforcement Context**

### **12.1 Police Emergency Edge Cases**

**POL-EDGE-001: Law Enforcement Emergency Detection**
- **Violent Incidents:** Immediate officer alert and emergency protocols
- **Domestic Violence:** Sensitive handling with trained officer escalation
- **Mental Health Crisis:** Specialized response team notification
- **Language Barriers:** Police interpreter service integration

**POL-EDGE-002: Legal Compliance Edge Cases**
- **Minor Reporting:** Parent/guardian involvement protocols
- **Legal Representation:** Right to lawyer notification processes
- **Court Orders:** Integration with court order database
- **Witness Protection:** Special handling for protected witness cases

### **12.2 Law Enforcement System Failures**

**POL-EDGE-003: Police System Failover**
- **Database Downtime:** Secure offline case recording with sync capability
- **Communication Failure:** Radio backup to control room
- **Emergency During Report:** Instant police response protocols
- **Evidence Integrity:** Blockchain verification for critical evidence

### **12.3 Security Incident Response**

**POL-EDGE-004: Police Security Protocols**
- **Unauthorized Access:** Immediate lockdown and security team alert
- **Data Breach:** Cybercrime unit notification and forensic response
- **Physical Threats:** Emergency lockdown and officer response
- **System Compromise:** Incident response team activation and system isolation

---

## **13. Enhanced Accessibility - Police-Specific Requirements**

### **13.1 Law Enforcement Accessibility Standards**

**POL-ACCESS-001: Citizen-Specific Accessibility**
- **Elderly Citizens:** Simplified reporting interface, patient interaction
- **Disabled Citizens:** Full ADA compliance with assistive technology
- **Non-native Speakers:** Multi-language support with cultural sensitivity
- **Literacy Support:** Audio guidance for citizens with reading difficulties

**POL-ACCESS-002: Legal Communication Accessibility**
- **Legal Rights:** Clear explanation of citizen rights in simple language
- **Procedure Guidance:** Step-by-step explanation of police procedures
- **Documentation Support:** Assistance with legal document completion
- **Victim Support:** Sensitive communication for crime victims

### **13.3 Community Policing Integration**

**POL-ACCESS-003: Community Engagement Features**
- **Public Education:** Crime prevention tips and safety information
- **Community Feedback:** Channel for community policing feedback
- **Cultural Sensitivity:** Culturally appropriate communication styles
- **Youth Programs:** Information about police youth programs

---

## **14. Acceptance & Sign-Off**

**Success Metrics:**

* ≥70% of inquiries resolved by hologram without human intervention.
* ≥50% reduction in Inspector time spent on basic reporting tasks.
* Lip-sync accuracy ≥95%.
* Citizen satisfaction ≥85%.
* 100% legal compliance for all generated reports.
* Zero security breaches or data leaks.

**Sign-off:**

* Project Sponsor (Police HQ): \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_
* IT Lead (Police): \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_
* Chief Inspector / Station Commander: \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_
* Cybersecurity Officer: \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

---

**Document Prepared By:** System/Software Analyst  
**Review Required By:** Police IT Committee, Legal Affairs, Cybersecurity Unit  
**Approval Required By:** Inspector General of Police, Ministry of Home Affairs

---

*This Police-specific URS ensures the holographic AI assistant supports law enforcement operations while maintaining the highest standards of legal compliance, security, and public safety.*