# **📑 Hospital Lobby Kiosk Hologram - MVP/PoC URS**

**Project:** Hospital Lobby Kiosk Hologram AI - Proof of Concept  
**Version:** 1.0 (MVP)  
**Date:** 07 Sept 2025  
**Author:** System/Software Analyst  
**Approver:** Hospital Management / Project Sponsor

---

## **1. Document Control**

* **Project Name:** Hospital Lobby Kiosk Holo-AI (MVP/PoC)
* **Version:** 1.0 (Minimum Viable Product)
* **Date:** 07 Sept 2025
* **Author:** System/Software Analyst
* **Approver:** Hospital Management / Project Sponsor
* **Project Duration:** 3-4 months (MVP development and testing)

---

## **2. Executive Summary - MVP Approach**

**Why Start with Lobby Kiosk:**
This MVP focuses on **immediate, demonstrable value** through a Hospital Lobby Kiosk Hologram that handles the most common patient interactions: **general inquiries, appointment lookup, and queue ticketing**. This approach allows us to:

- **Validate core holographic technology** in a real hospital environment
- **Demonstrate immediate ROI** through reduced front desk workload
- **Gather real user feedback** from patients and staff
- **Build confidence** before expanding to complex medical functions
- **Minimize risk** with a focused, manageable scope

**MVP Value Proposition:**
- 60-70% reduction in basic inquiry load at reception desk
- Immediate queue management efficiency
- Proof of holographic interaction acceptance by patients
- Foundation for future medical applications

---

## **3. MVP Scope Definition**

### **3.1 In-Scope for MVP**

**PRIMARY FUNCTIONS:**
1. **General Hospital Information**
   - Department locations and directions
   - Visiting hours and hospital policies  
   - Doctor schedules and availability
   - Basic service information (parking, cafeteria, pharmacy)

2. **Appointment Services**
   - Appointment lookup by IC/passport number
   - Appointment confirmation and basic details
   - Queue number generation for existing appointments
   - Next available appointment slots (read-only)

3. **Queue Management**
   - Current queue status display
   - Estimated waiting times
   - Queue number printing/SMS notification

**HOLOGRAM CAPABILITIES:**
- Realistic human-like appearance (hospital staff uniform)
- Two-way voice conversation (English, Bahasa Malaysia)
- Natural lip-sync and basic gestures
- Fallback to text input/display when needed

### **3.2 Out-of-Scope for MVP**

**EXCLUDED FROM INITIAL RELEASE:**
- Patient registration and demographic capture
- Medical triage and symptom assessment  
- Doctor assignment and medical decision-making
- Integration with electronic medical records (EMR)
- Prescription or medical advice
- Complex multilingual support (limited to BM/English)
- Advanced AI medical reasoning

### **3.3 Future Phase Considerations**

**POST-MVP EXPANSIONS:**
- Phase 2: Basic patient registration
- Phase 3: Simple triage and symptom collection  
- Phase 4: Full medical integration per original URS

---

## **4. User Roles & Personas (MVP)**

### **4.1 Primary Users**

**MVP-USER-001: Hospital Visitor/Patient**
- **Goal:** Quick information about hospital services and appointment status
- **Pain Points:** Long queues at reception, unclear directions, appointment confusion
- **MVP Solution:** Instant information access and queue management

**MVP-USER-002: Reception Staff**  
- **Goal:** Reduce repetitive inquiries to focus on complex patient needs
- **Pain Points:** Constant interruption for basic information requests
- **MVP Solution:** Hologram handles 60-70% of routine inquiries

### **4.2 Secondary Users**

**MVP-USER-003: Hospital Administrator**
- **Goal:** Evaluate holographic technology effectiveness  
- **MVP Solution:** Clear metrics and usage analytics dashboard

**MVP-USER-004: IT Support Staff**
- **Goal:** Maintain and monitor holographic system
- **MVP Solution:** Simplified system with basic monitoring tools

---

## **5. MVP User Requirements**

### **5.1 General Information Services**

**MVP-UR-001 – Hospital Navigation & Information**

* *As a visitor, I want to ask the hologram about hospital departments and services so that I can quickly find what I need without queuing at reception.*

* **Acceptance Criteria:**
  1. Hologram provides directions to major departments (Emergency, Pharmacy, Lab, etc.)
  2. Displays basic hospital information (visiting hours, parking, cafeteria locations)
  3. Shows department contact information and basic operating hours
  4. Can display simple maps or directional guidance

* **Priority:** High

**MVP-UR-002 – Doctor & Department Schedules**

* *As a patient, I want to check when my doctor is available so that I can plan my visit accordingly.*

* **Acceptance Criteria:**
  1. Shows basic doctor schedule information (available/not available)
  2. Displays department operating hours
  3. Provides general information about specialist clinic schedules

* **Priority:** High

### **5.2 Appointment Services**

**MVP-UR-101 – Appointment Lookup**

* *As a patient, I want to check my existing appointment details so that I know when and where to go.*

* **Acceptance Criteria:**
  1. Retrieves appointment information using IC/passport number
  2. Shows appointment date, time, doctor name, and department
  3. Confirms appointment status (confirmed, cancelled, rescheduled)
  4. Provides clear directions to appointment location

* **Priority:** High

**MVP-UR-102 – Queue Number Generation**

* *As a patient with an appointment, I want to get my queue number so that I can wait comfortably until called.*

* **Acceptance Criteria:**
  1. Generates queue number for confirmed appointments
  2. Prints queue slip with number, department, and estimated wait time
  3. Option to send queue status via SMS
  4. Clear instructions on where to wait

* **Priority:** High

### **5.3 Queue Management**

**MVP-UR-201 – Queue Status Display**

* *As a waiting patient, I want to check current queue status so that I know approximately when I'll be called.*

* **Acceptance Criteria:**
  1. Shows current number being served by department
  2. Displays estimated waiting time
  3. Updates in real-time as queue progresses
  4. Shows patient's position in queue

* **Priority:** Medium

---

## **6. MVP Functional Requirements**

**MVP-FR-001:** Basic 3D hologram rendering with human-like appearance  
**MVP-FR-002:** Two-way voice interaction in English and Bahasa Malaysia  
**MVP-FR-003:** Text fallback for voice recognition failures  
**MVP-FR-004:** Integration with hospital appointment system (read-only)  
**MVP-FR-005:** Queue management system integration  
**MVP-FR-006:** Basic information database with hospital services and directions  
**MVP-FR-007:** Simple receipt/ticket printing capability  

---

## **7. MVP Non-Functional Requirements**

**MVP-NFR-001:** System response time <2 seconds (relaxed for MVP)  
**MVP-NFR-002:** Voice recognition accuracy ≥85% (reduced target for MVP)  
**MVP-NFR-003:** System uptime ≥95% during hospital operating hours  
**MVP-NFR-004:** Support for 20 concurrent conversations (reduced load)  
**MVP-NFR-005:** Basic data encryption for appointment lookups  
**MVP-NFR-006:** Simple user interface suitable for all age groups  

---

## **8. MVP Technical Architecture (Simplified)**

### **8.1 Simplified Integration Architecture**

```
┌─────────────────────────────────────────────────────────────┐
│                  MVP LOBBY KIOSK SYSTEM                     │
├─────────────────────────────────────────────────────────────┤
│  Hologram Kiosk     │  Basic AI Engine   │  Simple Gateway │
│  ┌─────────────────┐│  ┌───────────────┐ │  ┌─────────────┐ │
│  │ • 3D Projector  ││  │ • Basic NLP   │ │  │ • REST API  │ │
│  │ • Microphones   ││  │ • Info DB     │ │  │ • Basic Auth│ │
│  │ • Touch Screen  ││  │ • Queue Logic │ │  │ • Simple Log│ │
│  │ • Printer       ││  │ • Voice TTS   │ │  └─────────────┘ │
│  └─────────────────┘│  └───────────────┘ │                  │
├─────────────────────────────────────────────────────────────┤
│            SIMPLIFIED HOSPITAL CONNECTIONS                  │
│  ┌─────────────────┐│  ┌───────────────┐ │  ┌─────────────┐ │
│  │ • Appointment   ││  │ • Basic Info  │ │  │ • Usage     │ │
│  │   System (RO)   ││  │   Database    │ │  │   Analytics │ │
│  │ • Queue System  ││  │ • Hospital    │ │  │ • Error Log │ │
│  │ • SMS Gateway   ││  │   Directory   │ │  │ • Basic Mon │ │
│  └─────────────────┘│  └───────────────┘ │  └─────────────┘ │
└─────────────────────────────────────────────────────────────┘
```

### **8.2 MVP Integration Points**

**MVP-INT-001: Hospital Appointment System (Read-Only)**
- Simple REST API connection to existing appointment system
- Read-only access for appointment lookup and queue status
- Basic authentication with service account

**MVP-INT-002: Hospital Information Database**
- Static database with hospital directory information
- Manually maintained department and doctor schedule information
- Simple content management for updating hospital policies

**MVP-INT-003: Queue Management Integration**
- Integration with existing queue management system
- Queue number generation and status updates
- Basic SMS notification capability

---

## **9. MVP Hardware Requirements (Simplified)**

### **9.1 Essential Hardware Components**

**MVP-HW-001: Basic Hologram Display**
- **Projection:** Standard pepper's ghost or simple volumetric display
- **Size:** 150cm human height (fixed, no adjustment needed for MVP)
- **Resolution:** Standard 4K display (cost-effective)
- **Viewing:** Front-facing interaction only (180° not required)

**MVP-HW-002: Interaction Hardware**
- **Audio:** Basic microphone array with noise cancellation
- **Input:** 24" touchscreen for text input backup
- **Output:** Standard speakers for voice response
- **Printer:** Basic thermal printer for queue slips

**MVP-HW-003: Computing Requirements**
- **Processing:** Mid-range server setup (not enterprise-level)
- **Specs:** Intel i7 or equivalent, 32GB RAM, 1TB SSD
- **AI Processing:** Cloud-based NLP services to reduce local requirements
- **Network:** Standard hospital WiFi connection with backup 4G

---

## **10. MVP Development & Deployment Plan**

### **10.1 MVP Development Phases**

**Phase 1: Core Development (6-8 weeks)**
- Basic hologram setup and display
- Simple conversation engine implementation
- Hospital information database creation
- Basic appointment system integration

**Phase 2: Testing & Refinement (3-4 weeks)**
- User acceptance testing with hospital staff
- Voice recognition accuracy tuning
- Interface refinement based on feedback
- Performance optimization

**Phase 3: Pilot Deployment (2-3 weeks)**
- Single hospital lobby installation
- Staff training and support procedures
- Real-world testing and monitoring
- Data collection for success metrics

### **10.2 MVP Success Criteria**

**MVP-SUCCESS-001: User Adoption**
- 50+ unique users per day interacting with hologram
- 70% successful interaction completion rate
- 80% user satisfaction rating (simple survey)

**MVP-SUCCESS-002: Operational Impact**
- 40% reduction in basic inquiries to reception desk
- Average interaction time <3 minutes
- System uptime >95% during business hours

**MVP-SUCCESS-003: Technical Performance**
- Voice recognition accuracy >85%
- Response time <2 seconds for information queries
- No critical system failures during pilot period

---

## **11. MVP Risk Management & Mitigation**

### **11.1 Key MVP Risks**

**MVP-RISK-001: User Acceptance**
- *Risk:* Patients may be hesitant to interact with hologram
- *Mitigation:* Staff demonstration and clear "try me" messaging

**MVP-RISK-002: Technical Complexity**
- *Risk:* Holographic technology too complex for MVP timeline
- *Mitigation:* Fallback to 2D display with holographic "upgrade" option

**MVP-RISK-003: Integration Challenges**
- *Risk:* Hospital systems difficult to integrate
- *Mitigation:* Simplified read-only integration with manual fallbacks

### **11.2 Fallback Options**

**Technical Fallbacks:**
- 2D display screen if 3D hologram not ready
- Text-based interaction if voice recognition problematic
- Manual queue ticket distribution if system integration fails

---

## **12. MVP Cost & Resource Estimates**

### **12.1 Simplified Cost Structure**

**Development Costs (Estimated):**
- Hardware & Setup: RM 80,000 - 120,000
- Software Development: RM 150,000 - 200,000
- Integration & Testing: RM 50,000 - 80,000
- **Total MVP Cost: RM 280,000 - 400,000**

**Ongoing Costs (Monthly):**
- Cloud services & AI processing: RM 2,000 - 3,000
- Maintenance & support: RM 5,000 - 8,000
- **Monthly Operating Cost: RM 7,000 - 11,000**

### **12.2 Resource Requirements**

**Core Team:**
- 1 Holographic Display Specialist
- 2 Software Developers
- 1 Hospital Integration Specialist
- 1 UI/UX Designer
- 1 Project Manager

---

## **13. MVP Acceptance Criteria & Go-Live**

### **13.1 Go-Live Checklist**

**Technical Readiness:**
- [ ] Hologram displays properly with no lag
- [ ] Voice recognition works for common inquiries
- [ ] Appointment lookup functional with test data
- [ ] Queue system integration verified
- [ ] Backup systems (text input, 2D display) operational

**Operational Readiness:**
- [ ] Hospital staff trained on system operation
- [ ] Patient guide materials prepared
- [ ] Support procedures documented
- [ ] Escalation contacts established

**Performance Benchmarks:**
- [ ] Response time <2 seconds achieved
- [ ] Voice recognition >85% accuracy confirmed
- [ ] System stability tested for 48+ hours continuous operation

### **13.2 MVP Success Validation**

**Week 1-2: Initial Adoption**
- Monitor usage patterns and user feedback
- Address immediate technical issues
- Staff feedback collection

**Week 3-4: Performance Assessment**  
- Measure impact on reception desk workload
- Validate user satisfaction through surveys
- Technical performance metrics review

**Month 2-3: Scale Validation**
- Assess system reliability over time
- Cost-benefit analysis completion
- Decision point for Phase 2 expansion

---

## **14. Sign-off & Approval**

**MVP Pilot Approval:**

* **Hospital IT Director:** \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_  
* **Head of Patient Services:** \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_  
* **Project Sponsor:** \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_  
* **Finance Director:** \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_  

**Phase 2 Expansion Approval (Post-MVP Success):**
* Subject to MVP success criteria achievement
* Business case validation and ROI confirmation
* Budget approval for expanded functionality

---

**Document Prepared By:** System/Software Analyst  
**Next Phase Planning:** Subject to MVP success validation  
**Review Schedule:** Bi-weekly during MVP development, monthly post-deployment

---

*This MVP-focused URS provides a practical starting point to demonstrate holographic AI value in hospital environment while minimizing complexity and risk. Success here will build foundation for the comprehensive hospital AI system outlined in the full URS.*