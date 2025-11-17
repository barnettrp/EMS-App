# County EMS ePCR Application - Build Instructions

## Project Overview
Building a custom Electronic Patient Care Record (ePCR) system for county fire-based EMS operations. This will replace the current Fireworks ePCR system with a NEMSIS 3.5 compliant, offline-capable application tailored to county-specific needs.

## System Requirements

### Operational Context
- **Volume**: 25,000 calls annually
- **Units**: 12 medic units
- **Staffing**: 2 personnel per ambulance on rotating day/night shifts (X/Y rotation)
- **Network**: WiFi on ambulances + Verizon cellular on iPads
- **Primary Use**: iPad-based interface
- **Must Support**: Offline operation with automatic sync when online

### Integration Requirements
- **CAD System**: Freedom CAD (has API capability)
  - Pull: Unit times, incident location, CAD notes
- **Protocols**: Piedmont Newnan Hospital medical director protocols
- **Billing**: National billing company (integration required)
- **Compliance**: Georgia OEMS NEMSIS 3.5 submission
- **Controlled Substances**: DEA-compliant narc log with waste signatures

### QA/QI Requirements
- Medical director dashboard
- Automated flagging for:
  - 12-lead ECG captures
  - Failed IV attempts
  - Medication errors
  - Protocol deviations
  - Stroke alerts
  - Cardiac arrests
- Community health data reporting

## Technical Architecture

### Technology Stack
- **Frontend**: React (iPad-optimized)
- **Offline Storage**: IndexedDB for local data persistence
- **Deployment**: Progressive Web App (PWA) for iPad installation
- **Backend**: Node.js (for sync, NEMSIS export, CAD integration)
- **Database**: PostgreSQL (cloud-hosted, HIPAA-compliant)
- **Hosting**: AWS or Azure with HIPAA compliance

### Offline-First Architecture
- All data entry happens locally in IndexedDB
- Automatic background sync when connectivity available
- Manual sync trigger option
- Conflict resolution: Local copy takes precedence over server copy
- Queue pending syncs with retry logic

## Application Structure

### Main Navigation Tabs (Top Level)
1. **INCIDENT** - Basic call information
2. **TIMES** - Unit timestamps (dispatch, enroute, on-scene, etc.)
3. **PATIENT** - Patient demographics
4. **ASSESSMENT** - Clinical assessment (see subsections below)
5. **DISPOSITION** - Transport and destination information
6. **PAYMENT** - Billing and insurance information
7. **OTHER** - Additional fields
8. **SIGNATURES** - Electronic signature capture
9. **NARRATIVE** - Free text documentation

### Assessment Subsections (Left Sidebar)
- Complaint
- Vital Signs
- Cardiac Monitor
- Exam
- Procedures
- Medications
- Protocols
- Invasive Airway

### Disposition Subsections
- Disposition
- Hospital Team Activation
- External Data

### Payment Subsections
- General
- Phys. Cert. Statement
- Insurance
- Closest Relative
- Employer
- Transport & Supply

## Key UI Features (from Fireworks Screenshots)

### Global Elements
- **Online/Offline Indicator**: Green "Online" status badge (top left)
- **User Profile**: Display logged-in user name (top right)
- **Navigation Icons**: Icon + text labels for each main tab
- **Warning Indicators**: Red clock icon on TIMES tab when incomplete
- **Save Status**: "Saved ✓" indicator when data persisted

### Toolbar (Below Main Navigation)
- Patient selector/navigator (#1, #2, etc.)
- Save button
- Print button
- Search
- Clock/timestamp
- Lock (for signed reports)
- Checkmark (completion status)
- Flash (priority/urgent)
- Star (bookmark/flag)
- Refresh/sync
- Counter badge (showing pending items)
- More options menu

### Narrative Section Features
- Rich text editor with formatting toolbar:
  - Bold, Italic, Underline, Strikethrough
  - Text alignment (left, center, right, justify)
  - Lists (bulleted, numbered)
  - Indentation
  - Undo/Redo
  - Font size and color
- "Generate" button (for AI-assisted narrative generation)
- "Copy from Incident Narrative" button
- "Add Timestamp" button (inserts current time)
- "Narrative History" button (version control)
- "Clear" button
- Voice input button (microphone icon)

### Signatures Section Features
- **Quick Signatures**: Pre-defined signature types
  - EMS Provider
  - Full Signatures
  - Patient Refusal
  - Transfer of Care
- Table with columns:
  - Time (with clock icon for timestamp)
  - Person Signing (Patient, EMS, etc. with icon)
  - Last Name
  - First Name
  - Status (Signed status indicator)
  - Reason (dropdown: Permission to Transport, Permission to Treat, HIPAA acknowledgement/Release, Acknowledgement of Service)
  - Disclaimer fields
- Electronic signature capture with stylus/finger drawing

### Disposition Section Features
- Dropdowns for NEMSIS-coded values:
  - Unit Disposition (Patient Contact Made, etc.)
  - Crew Disposition (Initiated and Continued Primary Care, etc.)
  - Transport Disposition (Transport by This EMS Unit, etc.)
  - Patient Evaluation/Care (Patient Evaluated and Care Provided, etc.)
  - ET3 Alternative Disposition Offer and Result
- Destination fields:
  - Name (dropdown with hospital list - e.g., "Piedmont Newnan Hospital")
  - Code (e.g., "HOSPA0189")

### Payment Section Features
- Toggle switches:
  - "No Payment Info"
  - "Not For Billing"
- Dropdowns:
  - Primary Method of Payment (No Insurance Identified, etc.)
  - Response Urgency
  - Patient Resides in Service Area
  - Prior Authorization Code Payer
  - Payer Type
  - CMS Service Level (ALS-Level 2, etc.)
  - Transport Authorization Code
  - EMS Condition Code

### Complaint Section Features
- Date/Time pickers:
  - Date of Symptom Onset (with calendar icon and clear X)
  - Date of Last Known Well
- Dropdowns for NEMSIS codes:
  - Chief Complaint Anatomic Location (General/Global, etc.)
  - Chief Complaint Organ System (Global/General, etc.)
  - Primary Symptom (Alcohol use, etc.)
  - Other Associated Symptoms
  - Other Associated Symptoms (Symptom Not Present)
  - Provider's Primary Impression

## Development Build Order

### Phase 1: Foundation (START HERE)
1. Initialize React app with TypeScript
2. Set up project structure and routing
3. Create main navigation shell
4. Implement online/offline detection
5. Set up IndexedDB wrapper utilities
6. Create basic layout with header, tabs, and content area

### Phase 2: INCIDENT Tab
1. Create INCIDENT form with basic fields:
   - Incident number (from CAD)
   - Date/Time
   - Location (address from CAD)
   - Incident type
   - Response priority
2. Implement CAD integration placeholder (will connect to Freedom CAD API)
3. Add form validation
4. Save to IndexedDB

### Phase 3: PATIENT Tab
1. Patient demographics form:
   - Name (Last, First, Middle)
   - Date of Birth
   - Age calculation
   - Gender
   - Race/Ethnicity (NEMSIS codes)
   - Address
   - Phone
   - Social Security (optional, encrypted)
2. Form validation
3. IndexedDB persistence

### Phase 4: ASSESSMENT - Vital Signs
1. Create vital signs entry table with:
   - Time (timestamp)
   - BP (systolic/diastolic)
   - Pulse
   - Respirations
   - SpO2
   - Temp
   - Pain scale (0-10)
   - GCS (Eye/Verbal/Motor)
   - Blood glucose
2. Add/delete rows functionality
3. Validation (realistic ranges with warnings)
4. Trend graphs/visualization

### Phase 5: ASSESSMENT - Medications
1. Medication administration form:
   - Medication name (searchable dropdown)
   - Dose
   - Route
   - Time administered
   - Provider
   - Response/Effect
2. Controlled substance tracking:
   - Narc log integration
   - Waste documentation
   - Witness signature requirement
3. Medication library with protocols
4. Dosage calculators

### Phase 6: DISPOSITION Tab
1. Disposition dropdowns (NEMSIS codes)
2. Hospital destination selector
3. Transfer of care information
4. Transport times

### Phase 7: SIGNATURES Tab
1. Electronic signature capture (canvas-based)
2. Quick signature templates
3. Signature table with:
   - Timestamp
   - Person type (Patient, EMS, Receiving)
   - Name fields
   - Reason/disclaimer selections
4. Signature validation and locking

### Phase 8: NARRATIVE Tab
1. Rich text editor implementation (consider TipTap or similar)
2. Formatting toolbar
3. Timestamp insertion
4. AI-assisted narrative generation (future)
5. Copy from incident narrative
6. Auto-save functionality
7. Narrative history/versioning

### Phase 9: TIMES Tab
1. Unit time tracking:
   - Dispatched
   - Enroute
   - On Scene
   - Patient Contact
   - Departed Scene
   - At Destination
   - Available
   - Back in Service
2. Automatic timestamp buttons
3. Manual time entry/editing
4. Time validation (logical sequence)
5. Warning indicators for missing times

### Phase 10: PAYMENT Tab
1. Insurance information forms
2. Billing codes and modifiers
3. CMS level of service
4. Authorization codes
5. Integration with billing company export format

### Phase 11: QA/QI Features
1. Automated flagging system:
   - Rule engine for triggers
   - Alert notifications
2. Medical director dashboard:
   - Flagged cases list
   - Case review interface
   - Approval/feedback workflow
3. Reports:
   - Call volume
   - Response times
   - Clinical indicators
   - Protocol compliance
   - Medication usage

### Phase 12: Sync & Export
1. Background sync service
2. Conflict resolution UI
3. NEMSIS 3.5 XML export
4. Georgia OEMS submission format
5. Billing company data export
6. CAD integration (bidirectional)

### Phase 13: Testing & Deployment
1. Offline functionality testing
2. Data integrity validation
3. NEMSIS validation tool integration
4. User acceptance testing
5. Training materials
6. PWA deployment
7. iPad optimization

## NEMSIS 3.5 Compliance Notes

### Critical Data Elements (Required)
- All demographics (name, DOB, gender, race, ethnicity)
- Incident times (complete timestamp chain)
- Complaint and impression
- Vital signs (at least one set)
- Interventions/procedures
- Medications administered
- Disposition
- Destination facility
- Crew information
- Agency information

### Data Validation Rules
- NEMSIS codes must match official value sets
- Date/time fields must be in ISO format
- Required fields must be present for submission
- Conditional fields based on incident type
- Cross-field validation (e.g., transport time > scene time)

### XML Export Structure
- Follow NEMSIS 3.5.0 XSD schema
- Include all required sections:
  - Header
  - PatientCareReport
  - Times
  - Patient
  - Complaint
  - Vitals
  - Procedures
  - Medications
  - Narrative
  - Disposition

## Security & Compliance

### HIPAA Requirements
- Encryption at rest (IndexedDB encryption)
- Encryption in transit (TLS/HTTPS)
- Access controls (role-based)
- Audit logging (all data access)
- Session timeouts
- User authentication
- Data backup procedures

### DEA Compliance (Controlled Substances)
- Complete narc log with:
  - Initial count
  - Amount administered
  - Amount wasted
  - Witness signatures
  - Running totals
- Tamper-evident audit trail
- Secure storage of records

## Testing Strategy
1. Unit tests for all components
2. Integration tests for data flow
3. Offline scenario testing
4. NEMSIS validation testing
5. Load testing (multiple simultaneous users)
6. iPad-specific testing (touch, gestures, orientation)
7. Battery impact testing

## Deployment Checklist
- [ ] HIPAA compliance audit
- [ ] Georgia OEMS approval
- [ ] Medical director sign-off on protocols
- [ ] Billing company integration testing
- [ ] CAD integration testing
- [ ] User training completion
- [ ] Data migration plan (if applicable)
- [ ] Rollback plan
- [ ] Go-live support schedule

## Current Status
**Starting fresh in Codespaces**
- Need to initialize React project
- Need to set up basic navigation structure
- Ready to begin Phase 1 development

## Notes from Planning Session
- Project lead: Rick Barnett (EMS training manager)
- Target go-live: Q2 2026 (revised from January 2026)
- Budget: Approved, no grants currently
- Stakeholder notification: Pending
- Vendor evaluation status: Encharge demoed, but moving to custom build
- Reason for custom build: Cost savings + complete customization control

---

## Instructions for Claude in Codespaces

When you start working in Codespaces:

1. **Initialize the project**:
   ```bash
   npx create-react-app epcr-app --template typescript
   cd epcr-app
   ```

2. **Install initial dependencies**:
   ```bash
   npm install react-router-dom
   npm install dexie  # IndexedDB wrapper
   npm install @types/react-router-dom
   ```

3. **Create the folder structure**:
   ```
   src/
   ├── components/
   │   ├── Navigation/
   │   ├── Incident/
   │   ├── Patient/
   │   ├── Assessment/
   │   ├── Disposition/
   │   ├── Payment/
   │   ├── Signatures/
   │   ├── Narrative/
   │   └── Times/
   ├── services/
   │   ├── db.ts (IndexedDB setup)
   │   ├── sync.ts (online/offline sync)
   │   └── nemsis.ts (NEMSIS export)
   ├── types/
   │   └── nemsis.ts (TypeScript interfaces)
   └── utils/
       ├── validation.ts
       └── offline.ts
   ```

4. **Start with the navigation shell** - Create the top tab bar and routing structure first

5. **Build incrementally** - Complete each section fully before moving to the next

6. **Test offline** - Regularly test offline functionality as you build

7. **Follow NEMSIS specs** - Reference NEMSIS 3.5 documentation for field requirements

Rick will provide additional screenshots and clarification as needed during development.
