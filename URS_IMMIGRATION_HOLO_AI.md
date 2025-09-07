# **📑 Immigration Department - User Requirement Specification (URS)**

**Project:** Immigration Department Hologram AI Assistant  
**Version:** 1.1  
**Date:** 07 Sept 2025  
**Author:** System/Software Analyst  
**Approver:** Jabatan Imigresen Malaysia HQ

---

## **1. Document Control**

* **Project Name:** Immigration Department Holo-AI (Proof of Concept)
* **Version:** 1.1
* **Date:** 07 Sept 2025
* **Author:** System/Software Analyst
* **Approver:** Jabatan Imigresen Malaysia HQ

---

## **2. Introduction**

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

## **3. User Roles & Personas**

* **Citizen/Traveler:** Malaysian applying for/renewing passport, or foreigner seeking visa/work permit info.
* **Hologram AI:** First-line assistant for inquiries and form/document preparation.
* **Immigration Officer:** Reviews & verifies submissions, approves official documents.
* **Admin Staff:** Monitors queue & handles escalations.
* **System Admin:** Maintains hologram system, ensures integration with immigration databases.

---

## **4. User Requirements**

### **4.1 General Inquiry**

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

### **4.2 Passport Services**

**UR-101 – Passport Renewal Guidance**

* *As a citizen, I want the hologram to guide me step by step in renewing my passport so that I don't make mistakes.*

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

### **4.3 Visa & Permit Services**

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

### **4.4 Queue & Appointment Management**

**UR-301 – Queue Number Assignment**

* *As a visitor, I want the hologram to give me a queue number so that I know my turn with the officer.*

**UR-302 – Appointment Scheduling**

* *As a busy traveler, I want the hologram to book my appointment so that I don't wait long at the counter.*

**UR-303 – Case Status Tracking**

* *As an applicant, I want the hologram to check the status of my application so that I know when to collect my document.*

---

## **5. Functional Requirements**

* FR-001: Real-time hologram with lip-sync and natural gestures.
* FR-002: Multi-language natural conversation engine.
* FR-003: Digital form-filling for passport/visa/permit applications.
* FR-004: Document scanning & upload capability.
* FR-005: Integration with Immigration Department core system.
* FR-006: Queue number & appointment booking system.
* FR-007: Draft-to-verification workflow for Immigration Officers.

---

## **6. Non-Functional Requirements**

* NFR-001: Response time <1 sec.
* NFR-002: Multilingual recognition (BM, English, Mandarin, Tamil, Arabic).
* NFR-003: System uptime ≥99.5%.
* NFR-004: Secure encryption of personal data (IC/passport).
* NFR-005: Accessibility for elderly & disabled visitors.
* NFR-006: 24/7 operation at key Immigration Offices & airports.

---

## **7. System Integration Architecture**

### **7.1 Immigration-Specific Integration Architecture**

```
┌─────────────────────────────────────────────────────────────────┐
│               IMMIGRATION HOLO-AI INTEGRATION                   │
├─────────────────────────────────────────────────────────────────┤
│  Hologram Terminal  │  Immigration AI     │  Security Gateway  │
│  ┌─────────────────┐│  ┌─────────────────┐│  ┌───────────────┐  │
│  │ • 3D Projector  ││  │ • Immigration   ││  │ • JIM Auth    │  │
│  │ • Microphones   ││  │   Policy NLP    ││  │ • Secure API  │  │
│  │ • Doc Scanner   ││  │ • Form Engine   ││  │ • Data Vault  │  │
│  │ • Touch Screen  ││  │ • Queue System  ││  │ • Border Sec  │  │
│  └─────────────────┘│  └─────────────────┘│  └───────────────┘  │
├─────────────────────────────────────────────────────────────────┤
│                  SECURE JIM MESSAGE QUEUE                       │
├─────────────────────────────────────────────────────────────────┤
│  Immigration Systems│  Document Database  │  Border Monitoring │
│  ┌─────────────────┐│  ┌─────────────────┐│  ┌───────────────┐  │
│  │ • JIM Core      ││  │ • Passport DB   ││  │ • Border Intel│  │
│  │ • Visa System   ││  │ • Visa Records  ││  │ • Watch Lists │  │
│  │ • Permit System ││  │ • Travel History││  │ • Risk Engine │  │
│  │ • Queue Manager ││  │ • Biometric DB  ││  │ • Analytics   │  │
│  └─────────────────┘│  └─────────────────┘│  └───────────────┘  │
└─────────────────────────────────────────────────────────────────┘
```

### **7.2 Immigration-Specific API Standards**

**IMM-INT-001: JIM (Jabatan Imigresen Malaysia) Integration**
- **Standard:** Secure REST APIs with JIM authentication protocols
- **Passport System:** Integration with Malaysia Passport Management System
- **Visa Processing:** Connection to visa application and approval systems
- **Travel History:** Access to citizen travel records and restrictions

**IMM-INT-002: International Standards Compliance**
- **ICAO Standards:** International Civil Aviation Organization passport standards
- **ASEAN Agreement:** ASEAN visa and travel facilitation protocols
- **Bilateral Agreements:** Integration with bilateral visa agreements
- **Watch Lists:** Connection to international security watch lists

**IMM-INT-003: Document Security & Verification**
- **Biometric Verification:** Fingerprint and facial recognition integration
- **Document Authentication:** Advanced security features verification
- **Anti-fraud Systems:** Connection to document fraud detection systems
- **Digital Signatures:** PKI-based digital document signing

---

## **8. AI/NLP Enhancement & Immigration Fallback Strategies**

### **8.1 Immigration-Specific NLP Confidence Thresholds**

**IMM-AI-001: Immigration Confidence-Based Routing**
```
┌─────────────────────┬──────────────────────┬───────────────────────┐
│ Immigration Context │ Confidence Required  │ Escalation Action     │
├─────────────────────┼──────────────────────┼───────────────────────┤
│ General Information │ ≥85%                │ Direct Response       │
│ Passport Services   │ ≥90%                │ Officer Confirmation  │
│ Visa Applications   │ ≥92%                │ Immigration Review    │
│ Security Concerns   │ ≥95%                │ Senior Officer Alert  │
│ Border Issues       │ Any Level           │ Security Protocol     │
└─────────────────────┴──────────────────────┴───────────────────────┘
```

**IMM-AI-002: Multi-National Language Processing**
- **ASEAN Languages:** Support for major ASEAN languages
- **Diplomatic Languages:** Arabic, French for diplomatic passports
- **Tourism Languages:** Chinese, Japanese, Korean for tourists
- **Immigration Terminology:** Specialized vocabulary for immigration laws

### **8.2 Immigration Document Processing Logic**

**IMM-AI-003: Document Type Classification**
```
Diplomatic/Official Documents → Senior Immigration Officer
├── Diplomatic Passports
├── Official Government Travel
├── UN/International Organization IDs
└── Special Category Visas

Standard Applications → AI Processing + Officer Review
├── Passport Renewal/New Applications
├── Tourist Visa Applications
├── Student Visa Applications
└── Work Permit Applications

Routine Services → AI Complete Processing
├── Queue Number Assignment
├── Status Check Services
├── General Information
└── Appointment Booking
```

---

## **9. Enhanced Privacy, Security & Immigration Data Governance**

### **9.1 Immigration-Specific Data Classification**

**IMM-SEC-001: Immigration Data Classification Matrix**
```
┌─────────────────────┬─────────────┬─────────────┬─────────────────┐
│ Immigration Data    │ Storage     │ Retention   │ Access Level    │
├─────────────────────┼─────────────┼─────────────┼─────────────────┤
│ Passport Records    │ JIM Database│ 20 years    │ Immigration     │
│ Visa Applications   │ Secure Cloud│ 10 years    │ Visa Officers   │
│ Travel History      │ Border DB   │ 15 years    │ Border Control  │
│ Biometric Data      │ Biometric DB│ Permanent   │ Security Team   │
│ Personal Information│ Encrypted DB│ 10 years    │ Authorized Only │
│ Conversation Logs   │ Local Cache │ 90 days     │ Audit Team      │
└─────────────────────┴─────────────┴─────────────┴─────────────────┘
```

**IMM-SEC-002: International Security & Privacy Compliance**
- **GDPR Compliance:** For European citizen data processing
- **PDPA Malaysia:** Local personal data protection compliance
- **Border Security:** National security classification levels
- **International Agreements:** Bilateral data sharing agreements

**IMM-SEC-003: Immigration Document Chain of Custody**
- **Document Integrity:** Cryptographic verification of all documents
- **Application Tracking:** Complete audit trail for all applications
- **Biometric Security:** Secure biometric template storage
- **Cross-border Data:** Secure international data exchange protocols

---

## **10. Hardware & Infrastructure - Immigration Specifications**

### **10.1 Immigration-Optimized Hologram System**

**IMM-HW-001: International Standard Display**
- **Professional Appearance:** Official immigration officer uniform options
- **Multi-cultural Design:** Culturally sensitive appearance configurations
- **Document Display:** High-resolution document preview capabilities
- **Language Indicators:** Visual indicators for available languages

**IMM-HW-002: Immigration Integration Hardware**
- **Document Scanner:** High-resolution passport/visa document scanning
- **Biometric Reader:** Fingerprint scanner for identity verification
- **Card Reader:** Support for IC, passport, and international ID cards
- **Receipt Printer:** Multi-language receipt and token printing

### **10.2 Immigration Network Integration**

**IMM-HW-003: Border Security Network**
- **JIM Network:** Secure connection to Immigration Department network
- **International Links:** Encrypted connections to international databases
- **Redundancy:** Triple redundancy for critical immigration functions
- **Disaster Recovery:** Automated failover to backup immigration centers

**IMM-HW-004: Airport/Border Integration**
- **Airport Systems:** Integration with existing airport immigration systems
- **Border Checkpoints:** Mobile deployment capability for border posts
- **KLIA Integration:** Specialized integration with major international airports
- **Seaport Integration:** Support for maritime immigration checkpoints

---

## **11. Scalability - Immigration Deployment Strategy**

### **11.1 Immigration-Specific Rollout Plan**

**IMM-SCALE-001: Immigration Office Phased Deployment**

**Phase 1: Major Immigration Office Pilot (Months 1-6)**
- 2 major immigration offices (Putrajaya, KLIA)
- 2 terminals per office: General inquiry + Application processing
- Integration with existing JIM systems
- Staff training and international visitor feedback

**Phase 2: State Immigration Network (Months 7-18)**
- 13 state immigration offices
- Airport immigration counters (major airports)
- Specialized services (diplomatic services, appeals)
- 24/7 operation at major entry points

**Phase 3: National Immigration Network (Months 19-36)**
- All immigration offices nationwide
- Border checkpoint integration
- Seaport and land border integration
- Regional ASEAN integration pilot

### **11.2 Immigration Resource Scaling**

**IMM-SCALE-002: Immigration Load Balancing**
```
┌─────────────────┬──────────────┬─────────────┬──────────────────┐
│ Daily Applicants│ Terminals    │ Immigration │ System Capacity  │
├─────────────────┼──────────────┼─────────────┼──────────────────┤
│ 100-300        │ 1-2          │ Basic       │ Single Office    │
│ 301-800        │ 3-5          │ Enhanced    │ Multi-service    │
│ 801-2000       │ 6-10         │ Advanced    │ Airport Level    │
│ 2000+          │ 10+          │ Enterprise  │ KLIA Integration │
└─────────────────┴──────────────┴─────────────┴──────────────────┘
```

### **11.3 International Integration Scaling**

**IMM-SCALE-003: Cross-Border Integration**
- **ASEAN Integration:** Phase integration with ASEAN immigration systems
- **Bilateral Agreements:** Country-specific integration modules
- **International Airports:** Global connectivity for major hubs
- **Diplomatic Services:** Special handling for diplomatic missions

---

## **12. Edge Cases & Exception Handling - Immigration Context**

### **12.1 Immigration Emergency Edge Cases**

**IMM-EDGE-001: Immigration Emergency Detection**
- **Visa Emergencies:** Medical emergency visa applications
- **Travel Restrictions:** Real-time travel restriction updates
- **Document Issues:** Emergency passport replacement services
- **Security Alerts:** Connection to national security alert systems

**IMM-EDGE-002: International Compliance Edge Cases**
- **Diplomatic Immunity:** Special handling for diplomatic personnel
- **Refugee/Asylum Cases:** Specialized processing for asylum seekers
- **Stateless Persons:** Protocol for stateless person documentation
- **International Disputes:** Handling of citizenship disputes

### **12.2 Immigration System Failures**

**IMM-EDGE-003: Immigration System Failover**
- **JIM Database Downtime:** Offline application processing with sync
- **International Network Failure:** Local processing with delayed verification
- **Biometric System Failure:** Alternative verification methods
- **Document Verification Failure:** Manual verification protocols

### **12.3 Cross-Border Security Incidents**

**IMM-EDGE-004: Border Security Protocols**
- **Watch List Match:** Immediate security officer notification
- **Document Fraud Detection:** Automatic fraud alert and investigation
- **Overstay Detection:** Automated overstay alert and processing
- **Security Threat:** Integration with national security response

---

## **13. Enhanced Accessibility - Immigration-Specific Requirements**

### **13.1 International Visitor Accessibility**

**IMM-ACCESS-001: Multi-Cultural Accessibility**
- **Language Diversity:** Support for major international languages
- **Cultural Sensitivity:** Culturally appropriate communication styles
- **Religious Considerations:** Accommodation for religious practices
- **Disability Support:** International disability accommodation standards

**IMM-ACCESS-002: International Communication Standards**
- **Visual Communication:** Universal symbols and icons
- **Translation Services:** Real-time translation for rare languages
- **Document Assistance:** Help with foreign document interpretation
- **Cultural Liaison:** Connection to cultural liaison officers

### **13.3 Diplomatic and VIP Services**

**IMM-ACCESS-003: Special Category Services**
- **Diplomatic Protocol:** Special procedures for diplomatic personnel
- **VIP Services:** Priority processing for VIP travelers
- **Business Facilitation:** Streamlined processes for business travelers
- **Transit Services:** Specialized support for transit passengers

### **13.4 Emergency and Humanitarian Services**

**IMM-ACCESS-004: Humanitarian Accessibility**
- **Emergency Travel:** Fast-track processing for emergencies
- **Medical Travel:** Special consideration for medical travel
- **Family Reunification:** Sensitive handling of family cases
- **Victim Support:** Support for victims of crime or trafficking

---

## **14. Acceptance & Sign-Off**

**Success Metrics:**

* ≥70% of inquiries handled by hologram without officer intervention.
* ≥40% reduction in counter waiting time.
* ≥80% citizen satisfaction rating.
* Lip-sync accuracy ≥95%.
* 100% compliance with immigration laws and international agreements.
* Zero security incidents or data breaches.

**Sign-off:**

* Project Sponsor (JIM HQ): \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_
* IT Director (Immigration): \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_
* Director-General of Immigration: \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_
* Security Director: \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

---

**Document Prepared By:** System/Software Analyst  
**Review Required By:** Immigration Policy Committee, IT Security, International Relations  
**Approval Required By:** Director General of Immigration, Ministry of Home Affairs

---

*This Immigration-specific URS ensures the holographic AI assistant supports immigration operations while maintaining the highest standards of security, international compliance, and diplomatic protocols.*