# **📑 Hospital - User Requirement Specification (URS)**

**Project:** Hospital Hologram AI for General Inquiry & Outpatient Registration  
**Version:** 1.1  
**Date:** 07 Sept 2025  
**Author:** System/Software Analyst  
**Approver:** Hospital Management / Project Sponsor

---

## **1. Document Control**

* **Project Name:** Hospital Holo-AI (Proof of Concept)
* **Version:** 1.1
* **Date:** 07 Sept 2025
* **Author:** System/Software Analyst
* **Approver:** Hospital Management / Project Sponsor

---

## **2. Introduction**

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

## **3. User Roles & Personas**

* **Patient/Visitor:** Interacts directly with hologram for inquiries or registration.
* **Inquiry Officer / Nurse:** Oversees hologram and assists if escalation is needed.
* **Doctor:** Receives patients after hologram-assisted triage.
* **Hospital Manager/Admin:** Reviews reports, usage, and system efficiency.
* **IT/System Admin:** Maintains the hologram system and integrations.

---

## **4. User Requirements**

### **4.1 Hologram General Inquiry Desk**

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
  2. Replies are spoken back in real time (<1 second delay).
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

### **4.2 Hologram Outpatient Registration & First Diagnosis**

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

## **5. Functional Requirements**

* FR-001: Real-time 3D hologram rendering with natural gestures.
* FR-002: Lip-sync accuracy with <0.1s delay.
* FR-003: Two-way voice interaction with NLP engine.
* FR-004: Integration with hospital HIS, appointment system, and queue system.
* FR-005: Reporting dashboard for management (inquiries, registrations, wait times).

---

## **6. Non-Functional Requirements**

* NFR-001: System response <1 second for conversation.
* NFR-002: Multilingual support (English, Bahasa Malaysia).
* NFR-003: Uptime 99.5%.
* NFR-004: Hologram must project at human scale with 3D depth.
* NFR-005: Comply with PDPA for data security.
* NFR-006: User-friendly interaction, accessible for elderly and first-time users.

---

## **7. System Integration Architecture**

### **7.1 Hospital-Specific Integration Architecture**

```
┌─────────────────────────────────────────────────────────────────┐
│                  HOSPITAL HOLO-AI INTEGRATION                   │
├─────────────────────────────────────────────────────────────────┤
│  Hologram Terminal  │  Medical AI Engine  │  Security Gateway  │
│  ┌─────────────────┐│  ┌─────────────────┐│  ┌───────────────┐  │
│  │ • 3D Projector  ││  │ • Medical NLP   ││  │ • HL7 FHIR    │  │
│  │ • Microphones   ││  │ • Triage Logic  ││  │ • OAuth 2.0   │  │
│  │ • Cameras       ││  │ • Symptom Map   ││  │ • HIPAA Enc   │  │
│  │ • Touch Screen  ││  │ • Queue Engine  ││  │ • Audit Logs  │  │
│  └─────────────────┘│  └─────────────────┘│  └───────────────┘  │
├─────────────────────────────────────────────────────────────────┤
│                    SECURE HL7 MESSAGE QUEUE                     │
├─────────────────────────────────────────────────────────────────┤
│  Hospital Systems   │  Medical Database   │  Monitoring        │
│  ┌─────────────────┐│  ┌─────────────────┐│  ┌───────────────┐  │
│  │ • HIS/EMR       ││  │ • Patient DB    ││  │ • Medical     │  │
│  │ • Queue System  ││  │ • Doctor Sched  ││  │   Analytics   │  │
│  │ • Appointment   ││  │ • Triage Rules  ││  │ • Performance │  │
│  │   System        ││  │ • Medical Audit ││  │   Dashboard   │  │
│  └─────────────────┘│  └─────────────────┘│  └───────────────┘  │
└─────────────────────────────────────────────────────────────────┘
```

### **7.2 Hospital-Specific API Standards**

**HOS-INT-001: Hospital Information System Integration**
- **Standard:** HL7 FHIR R4 for medical data exchange
- **Patient Lookup:** ADT (Admit/Discharge/Transfer) messages
- **Appointment Management:** SIU (Schedule Information Unsolicited) messages
- **Queue Integration:** RESTful API with real-time WebSocket updates

**HOS-INT-002: Medical Data Security**
- **Encryption:** AES-256 for PHI (Protected Health Information)
- **Access Control:** Role-based with medical staff permissions
- **Audit Trail:** Complete HIPAA-compliant logging
- **Data Masking:** PII redaction in non-medical contexts

---

## **8. AI/NLP Enhancement & Medical Fallback Strategies**

### **8.1 Medical-Specific NLP Confidence Thresholds**

**HOS-AI-001: Medical Confidence-Based Routing**
```
┌─────────────────────┬──────────────────────┬───────────────────────┐
│ Medical Context     │ Confidence Required  │ Escalation Action     │
├─────────────────────┼──────────────────────┼───────────────────────┤
│ General Inquiry     │ ≥85%                │ Direct Response       │
│ Symptom Assessment  │ ≥90%                │ Medical Confirmation  │
│ Emergency Signs     │ ≥95%                │ Immediate Nurse Alert │
│ Critical Symptoms   │ Any Level           │ Emergency Protocol    │
└─────────────────────┴──────────────────────┴───────────────────────┘
```

**HOS-AI-002: Medical Terminology Processing**
- **Medical NLP:** Specialized model trained on medical terminology
- **Symptom Recognition:** 95% accuracy for common symptoms
- **Emergency Detection:** Zero-tolerance for missed critical symptoms
- **Multi-language Medical Terms:** BM and English medical vocabulary

### **8.2 Medical Triage Logic**

**HOS-AI-003: Automated Triage Decision Tree**
```
Emergency Symptoms (Red Flag) → Immediate Nurse/Doctor
├── Chest Pain, Difficulty Breathing
├── Severe Bleeding, Loss of Consciousness  
├── High Fever (>39°C) in children
└── Pregnancy-related emergencies

Urgent Symptoms (Yellow) → Priority Queue
├── Moderate Pain, Persistent Symptoms
├── Fever, Vomiting, Diarrhea
└── Medication Side Effects

Routine Symptoms (Green) → Standard Queue
├── General Check-up, Vaccination
├── Minor Injuries, Follow-up Visits
└── Administrative Requests
```

---

## **9. Enhanced Privacy, Security & Medical Data Governance**

### **9.1 Hospital-Specific Data Classification**

**HOS-SEC-001: Medical Data Classification Matrix**
```
┌─────────────────────┬─────────────┬─────────────┬─────────────────┐
│ Medical Data Type   │ Storage     │ Retention   │ Access Level    │
├─────────────────────┼─────────────┼─────────────┼─────────────────┤
│ Patient Demographics│ HIS Database│ 10 years    │ Medical Staff   │
│ Symptom Records     │ Encrypted DB│ 7 years     │ Doctors/Nurses  │
│ Conversation Logs   │ Local Cache │ 30 days     │ Quality Team    │
│ Triage Decisions    │ Medical Audit│ 5 years     │ Medical Director│
│ Voice Recordings    │ Secure Store│ 7 days      │ Quality Assurance│
│ Emergency Alerts    │ Permanent   │ Permanent   │ Emergency Team  │
└─────────────────────┴─────────────┴─────────────┴─────────────────┘
```

**HOS-SEC-002: HIPAA & PDPA Compliance**
- **Patient Consent:** Explicit consent for AI-assisted triage
- **Data Access Rights:** Patients can request interaction history
- **Medical Records Act:** Compliance with Malaysian medical record laws
- **Cross-border Data:** All medical data remains within Malaysia

---

## **10. Hardware & Infrastructure - Hospital Specifications**

### **10.1 Hospital-Optimized Hologram System**

**HOS-HW-001: Medical Environment Display**
- **Hygienic Design:** Antimicrobial coating on all surfaces
- **Hospital Lighting:** Optimized for fluorescent hospital lighting
- **Noise Filtering:** Advanced noise cancellation for hospital environment
- **Emergency Override:** Manual override for emergency announcements

**HOS-HW-002: Medical Integration Hardware**
- **Vital Signs Interface:** Optional integration with basic vital monitors
- **Medical Card Reader:** Support for hospital cards, insurance cards
- **Printer Integration:** Prescription printing, appointment slips
- **Emergency Alert System:** Direct connection to hospital alert systems

### **10.2 Hospital Network Integration**

**HOS-HW-003: Medical Network Specifications**
- **VLAN Isolation:** Separate medical device network
- **Redundancy:** Dual network paths for critical medical functions
- **Bandwidth:** Dedicated 100 Mbps for medical data transmission
- **Backup Power:** 8-hour UPS backup for continuous operation

---

## **11. Scalability - Hospital Deployment Strategy**

### **11.1 Hospital-Specific Rollout Plan**

**HOS-SCALE-001: Hospital Phased Deployment**

**Phase 1: Single Hospital Pilot (Months 1-6)**
- 1 public hospital (major medical center)
- 2 terminals: General inquiry + Registration
- Integration with existing HIS
- Staff training and patient feedback collection

**Phase 2: Hospital Network Expansion (Months 7-18)**
- 5 hospitals across different states
- 3-5 terminals per hospital based on traffic
- Specialized departments (Cardiology, Pediatrics)
- Performance optimization for medical workflows

**Phase 3: National Hospital Network (Months 19-36)**
- 50+ public hospitals nationwide
- Private hospital integration (optional)
- 24/7 medical support and monitoring
- National medical analytics and reporting

### **11.2 Hospital Resource Scaling**

**HOS-SCALE-002: Medical Load Balancing**
```
┌─────────────────┬──────────────┬─────────────┬──────────────────┐
│ Daily Patients  │ Terminals    │ Medical AI  │ HIS Integration  │
├─────────────────┼──────────────┼─────────────┼──────────────────┤
│ 100-300        │ 1-2          │ Basic       │ Single HIS       │
│ 301-800        │ 3-5          │ Enhanced    │ Clustered HIS    │
│ 801-1500       │ 6-10         │ Advanced    │ Multi-HIS        │
│ 1500+          │ 10+          │ Enterprise  │ Regional Medical │
└─────────────────┴──────────────┴─────────────┴──────────────────┘
```

---

## **12. Edge Cases & Exception Handling - Medical Context**

### **12.1 Medical Emergency Edge Cases**

**HOS-EDGE-001: Medical Emergency Detection**
- **Life-threatening Symptoms:** Immediate human medical staff alert
- **Confused/Disoriented Patients:** Simplified interaction mode + staff notification
- **Language Barriers:** Medical interpreter service integration
- **Pediatric Patients:** Parent/guardian involvement protocols

**HOS-EDGE-002: Medical System Failures**
- **HIS Downtime:** Offline patient registration with manual sync
- **Queue System Failure:** Paper-based backup queue management
- **Emergency During Interaction:** Instant medical staff notification
- **Drug Interaction Alerts:** Integration with hospital pharmacy systems

### **12.2 Medical Data Integrity**

**HOS-EDGE-003: Patient Safety Protocols**
- **Duplicate Registration:** Patient verification with biometric/ID
- **Medical History Conflicts:** Flag discrepancies for medical staff review
- **Allergy Information:** Critical allergy alerts highlighted
- **Medication Verification:** Cross-check with patient medical records

---

## **13. Enhanced Accessibility - Hospital-Specific Requirements**

### **13.1 Medical Accessibility Standards**

**HOS-ACCESS-001: Patient-Specific Accessibility**
- **Elderly Patients:** Larger fonts, slower speech, patience settings
- **Disabled Patients:** Full wheelchair accessibility, assistive technology integration
- **Hearing Impaired:** Visual alerts, sign language interpretation
- **Visually Impaired:** Audio navigation, braille label support

**HOS-ACCESS-002: Medical Communication Accessibility**
- **Medical Terminology:** Simplified explanations for patients
- **Cultural Sensitivity:** Culturally appropriate medical communication
- **Family Involvement:** Option to include family members in consultation
- **Language Support:** Medical interpretation in major Malaysian languages

---

## **14. Acceptance & Sign-Off**

**Success Metrics:**

* 70% of general inquiries handled fully by hologram.
* 30% reduction in average outpatient registration time.
* Lip-sync accuracy ≥95% (no visible lag).
* Patient satisfaction ≥85%.
* Medical triage accuracy ≥95% for non-emergency cases.
* Zero missed emergency cases.

**Sign-off:**

* Project Sponsor: \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_
* Head of IT: \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_
* Head of Medical Services: \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_
* Chief Medical Officer: \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

---

**Document Prepared By:** System/Software Analyst  
**Review Required By:** Medical Advisory Committee, Hospital IT, Patient Safety Committee  
**Approval Required By:** Ministry of Health Malaysia, Hospital Management

---

*This Hospital-specific URS ensures the holographic AI assistant integrates seamlessly with medical workflows while maintaining the highest standards of patient safety and medical data security.*