# wquickfleet-main App Analysis & Alignment Report

**Date:** June 30, 2026  
**Analyzed By:** Kiro AI  
**Purpose:** Assess alignment with Rider Hiring Proposal and recommend enhancements

---

## EXECUTIVE SUMMARY

After analyzing the **wquickfleet-main** folder (mobile app + API server), I found that the application is **NOT properly aligned** with the Rider Hiring Proposal. The app currently focuses on general workforce, IT support, and CCTV services, but **lacks specific rider recruitment features** that are central to the proposal.

### Critical Gaps Identified:
1. ❌ No dedicated rider recruitment service in the services list
2. ❌ No rider-specific job categories in the careers module
3. ❌ No rider eligibility criteria or verification workflow
4. ❌ Database schema is empty - no tables for riders, applications, or verification
5. ❌ API specification only has health check endpoint
6. ❌ Mobile app doesn't highlight rider recruitment as a primary service
7. ❌ No document upload/verification features for rider onboarding
8. ❌ No rider management dashboard or tracking system

---

## DETAILED ANALYSIS

### 1. Mobile App Structure (wquickfleet-main/artifacts/mobile)

#### Current State:
- **Stack:** Expo SDK 54, React Native, Expo Router
- **Tabs:** Home, Services, Careers, Gallery, Contact
- **Features:**
  - CMS-driven content
  - Service listings (general workforce, IT, CCTV)
  - Job applications with resume upload
  - Contact forms
  - Gallery with photos

#### Gaps for Rider Recruitment:
- ❌ No "Rider Recruitment" service in fallback data
- ❌ No rider-specific job categories
- ❌ No document verification interface (DL, Aadhaar, PAN)
- ❌ No rider eligibility checker
- ❌ No rider onboarding workflow
- ❌ Career application form is generic - needs rider-specific fields:
  - Driving license number & expiry
  - Vehicle ownership details
  - Previous delivery experience
  - Navigation app proficiency
  - Willingness to work shifts
  - Multiple document uploads (DL, Aadhaar, PAN, etc.)

---

### 2. Java Backend (quickfleet-backend)

#### Current Modules:
✅ Analytics  
✅ Audit  
✅ Auth  
✅ Banner  
✅ Career (Jobs & Applications)  
✅ Chatbot  
✅ CMS  
✅ Dashboard  
✅ Gallery  
✅ Inquiry  
✅ Media  
✅ Notification  
✅ Services  
✅ Settings  
✅ Testimonial  

#### Career Module Analysis:
**Entities:**
- `Job` - Generic job postings with title, location, department, description
- `JobApplication` - Generic applications with resume upload

**Missing for Rider Recruitment:**
- ❌ No rider-specific fields in Job entity (vehicle requirement, license type, zone coverage)
- ❌ No JobApplication fields for rider documents (DL, Aadhaar, PAN)
- ❌ No document verification status tracking
- ❌ No background verification workflow
- ❌ No rider category (permanent, contract, temporary, bulk)
- ❌ No eligibility criteria validation

#### Services Module Analysis:
**Current Structure:**
- Service entity with title, slug, description, features
- Generic service status (DRAFT, PUBLISHED)

**Missing:**
- ❌ No "Rider Recruitment" service entry
- ❌ No service categorization (Workforce/IT/CCTV/Rider Recruitment)
- ❌ No rider-specific service attributes

---

### 3. Database Schema (wquickfleet-main/lib/db)

#### Current State:
- **Schema:** COMPLETELY EMPTY (only placeholder comments)
- **Status:** NOT READY for production

#### Required Tables for Rider Recruitment:
❌ `rider_applications` - Rider-specific applications
❌ `rider_documents` - Document storage & verification status
❌ `rider_profiles` - Rider information & eligibility
❌ `verification_logs` - Document verification audit trail
❌ `background_checks` - Background verification tracking
❌ `onboarding_tasks` - Onboarding checklist & progress
❌ `rider_deployments` - Deployment tracking
❌ `rider_performance` - Performance metrics
❌ `rider_attendance` - Attendance tracking
❌ `replacement_requests` - Replacement workflow

---

### 4. API Specification (wquickfleet-main/lib/api-spec)

#### Current State:
```yaml
paths:
  /healthz:
    get:
      operationId: healthCheck
```

**Only 1 endpoint exists!** The API spec is essentially empty.

#### Required Endpoints for Rider Recruitment:
❌ `POST /api/v1/riders/applications` - Submit rider application
❌ `GET /api/v1/riders/jobs` - Get rider-specific job listings
❌ `POST /api/v1/riders/documents/upload` - Upload documents
❌ `GET /api/v1/riders/eligibility-check` - Check eligibility
❌ `GET /api/v1/riders/applications/{id}` - Get application status
❌ `PUT /api/v1/riders/applications/{id}/verify` - Update verification status
❌ `GET /api/v1/riders/onboarding/{id}/checklist` - Get onboarding tasks
❌ `POST /api/v1/riders/onboarding/{id}/complete` - Complete onboarding step

---

### 5. Mobile App Fallback Data

#### Current Services:
1. ✅ Workforce Solutions - Generic staffing
2. ✅ IT Infrastructure Support
3. ✅ CCTV & Security Solutions

#### Missing:
❌ **Delivery Rider Recruitment** as a standalone service
❌ Rider recruitment features list
❌ Industries served by riders (e-commerce, food delivery, etc.)
❌ Hiring models (permanent, contract, temporary, bulk)
❌ Rider eligibility criteria

---

## RECOMMENDATIONS & IMPLEMENTATION PLAN

### PHASE 1: Backend Enhancements (quickfleet-backend)

#### 1.1 Create Rider Module
```
/rider
  /controller
    - RiderApplicationController.java
    - RiderDocumentController.java
    - RiderOnboardingController.java
  /dto
    - RiderApplicationRequest.java
    - RiderApplicationResponse.java
    - RiderDocumentUploadRequest.java
    - RiderEligibilityCheckRequest.java
    - RiderOnboardingTaskResponse.java
  /entity
    - RiderApplication.java (extends JobApplication with rider-specific fields)
    - RiderDocument.java
    - RiderProfile.java
    - BackgroundVerification.java
    - OnboardingTask.java
  /service
    - RiderApplicationService.java
    - RiderVerificationService.java
    - RiderOnboardingService.java
  /repository
    - RiderApplicationRepository.java
    - RiderDocumentRepository.java
```

#### 1.2 Enhance Job Entity
Add rider-specific fields:
- `jobCategory` (GENERAL, RIDER_PERMANENT, RIDER_CONTRACT, RIDER_TEMPORARY, RIDER_BULK)
- `vehicleRequired` (boolean)
- `licenseType` (TWO_WHEELER, FOUR_WHEELER)
- `zonesCovered` (JSON array)
- `shiftType` (DAY, NIGHT, ROTATIONAL, FLEXIBLE)

#### 1.3 Enhance JobApplication Entity
Add rider-specific fields:
- `drivingLicenseNumber`
- `licenseExpiryDate`
- `vehicleOwnership` (OWN, RENTAL, COMPANY_PROVIDED)
- `vehicleRegistrationNumber`
- `deliveryExperienceMonths`
- `navigationAppProficiency` (BEGINNER, INTERMEDIATE, ADVANCED)
- `shiftPreference`
- `documentsVerified` (boolean)
- `backgroundCheckStatus` (PENDING, IN_PROGRESS, COMPLETED, FAILED)
- `eligibilityStatus` (ELIGIBLE, NOT_ELIGIBLE, PENDING_REVIEW)

#### 1.4 Create Service Entry
Add "Delivery Rider Recruitment" service with:
- Title: "Delivery Rider Recruitment"
- Slug: "delivery-rider-recruitment"
- Summary: "End-to-end rider recruitment, verification, and deployment"
- Features: "Document Verification;Background Checks;Training;Deployment;Replacement Support"
- Status: PUBLISHED
- Featured: true

---

### PHASE 2: Database Schema (wquickfleet-main/lib/db)

#### 2.1 Create Rider Application Table
```typescript
export const riderApplicationsTable = pgTable("rider_applications", {
  id: serial("id").primaryKey(),
  jobId: integer("job_id").references(() => jobsTable.id),
  fullName: text("full_name").notNull(),
  email: text("email").notNull(),
  phone: text("phone").notNull(),
  
  // Rider-specific fields
  drivingLicenseNumber: text("driving_license_number").notNull(),
  licenseExpiryDate: date("license_expiry_date").notNull(),
  aadhaarNumber: text("aadhaar_number").notNull(),
  panNumber: text("pan_number").notNull(),
  vehicleOwnership: text("vehicle_ownership").notNull(), // OWN, RENTAL, NONE
  vehicleRegistrationNumber: text("vehicle_registration_number"),
  deliveryExperienceMonths: integer("delivery_experience_months"),
  navigationAppProficiency: text("navigation_app_proficiency"), // BEGINNER, INTERMEDIATE, ADVANCED
  shiftPreference: text("shift_preference"),
  
  // Verification status
  documentsVerified: boolean("documents_verified").default(false),
  backgroundCheckStatus: text("background_check_status").default("PENDING"),
  eligibilityStatus: text("eligibility_status").default("PENDING_REVIEW"),
  
  // Application metadata
  applicationStatus: text("application_status").default("SUBMITTED"),
  resumeUrl: text("resume_url"),
  createdAt: timestamp("created_at").defaultNow(),
  updatedAt: timestamp("updated_at").defaultNow(),
});
```

#### 2.2 Create Rider Documents Table
```typescript
export const riderDocumentsTable = pgTable("rider_documents", {
  id: serial("id").primaryKey(),
  applicationId: integer("application_id").references(() => riderApplicationsTable.id),
  documentType: text("document_type").notNull(), // DL, AADHAAR, PAN, PHOTO, etc.
  documentUrl: text("document_url").notNull(),
  verificationStatus: text("verification_status").default("PENDING"),
  verifiedBy: integer("verified_by"),
  verifiedAt: timestamp("verified_at"),
  rejectionReason: text("rejection_reason"),
  createdAt: timestamp("created_at").defaultNow(),
});
```

#### 2.3 Create Onboarding Tasks Table
```typescript
export const onboardingTasksTable = pgTable("onboarding_tasks", {
  id: serial("id").primaryKey(),
  applicationId: integer("application_id").references(() => riderApplicationsTable.id),
  taskName: text("task_name").notNull(),
  taskStatus: text("task_status").default("PENDING"),
  completedAt: timestamp("completed_at"),
  notes: text("notes"),
  createdAt: timestamp("created_at").defaultNow(),
});
```

---

### PHASE 3: API Specification Updates

#### 3.1 Add Rider Endpoints to openapi.yaml
```yaml
/api/v1/riders/jobs:
  get:
    summary: Get rider-specific job listings
    
/api/v1/riders/applications:
  post:
    summary: Submit rider application
    
/api/v1/riders/applications/{id}:
  get:
    summary: Get application status
    
/api/v1/riders/documents/upload:
  post:
    summary: Upload rider documents
    
/api/v1/riders/eligibility-check:
  post:
    summary: Check rider eligibility
```

---

### PHASE 4: Mobile App Enhancements

#### 4.1 Update Fallback Data
Add to `FALLBACK_SERVICES`:
```typescript
{
  id: "4",
  slug: "delivery-rider-recruitment",
  title: "Delivery Rider Recruitment",
  summary: "End-to-end rider recruitment, verification, onboarding, and deployment for delivery operations.",
  description: "We provide verified and trained delivery riders for e-commerce, food delivery, groceries, and logistics. Complete document verification, background checks, training, and ongoing support.",
  features: "Rider Sourcing;Document Verification;Background Checks;Driving Test;Safety Training;Deployment Support;Replacement Guarantee",
  status: "PUBLISHED",
  featured: true,
}
```

#### 4.2 Create Rider Application Screen
New file: `app/apply-rider.tsx`
- Custom form for rider applications
- Multiple document upload interface
- Eligibility checker
- Real-time validation
- Application status tracking

#### 4.3 Enhance Careers Tab
- Add filter for "Rider Jobs"
- Show rider-specific job cards
- Link to rider application form
- Display eligibility criteria

#### 4.4 Create Rider Service Detail Page
New section in service detail for rider recruitment:
- Industries served (e-commerce, food delivery, etc.)
- Hiring models (permanent, contract, temporary, bulk)
- Eligibility criteria
- Application process timeline
- Pricing (if public)

---

### PHASE 5: Admin Dashboard (admin folder)

#### 5.1 Create Rider Management Pages
- `admin/src/routes/riders/applications.tsx` - View all applications
- `admin/src/routes/riders/verification.tsx` - Document verification dashboard
- `admin/src/routes/riders/onboarding.tsx` - Onboarding tracking
- `admin/src/routes/riders/deployed.tsx` - Deployed riders tracking

#### 5.2 Add Navigation Menu Item
Update sidebar to include "Rider Management" section

---

## PRIORITY IMPLEMENTATION ORDER

### HIGH PRIORITY (Week 1)
1. ✅ Add "Delivery Rider Recruitment" service to backend
2. ✅ Update mobile app fallback data with rider service
3. ✅ Create rider-specific job category
4. ✅ Enhance job application form with rider fields

### MEDIUM PRIORITY (Week 2-3)
5. ✅ Implement database schema for riders
6. ✅ Create rider application API endpoints
7. ✅ Build document upload functionality
8. ✅ Create rider application screen in mobile app

### LOW PRIORITY (Week 4+)
9. ✅ Implement verification workflow
10. ✅ Build onboarding tracking system
11. ✅ Create admin dashboard for rider management
12. ✅ Add analytics and reporting

---

## CONCLUSION

The **wquickfleet-main** app requires significant enhancements to align with the Rider Hiring Proposal. The current implementation is too generic and lacks:
- Rider-specific service offerings
- Document verification workflows
- Specialized job application forms
- Backend support for rider management
- Database schema for rider data

**Estimated Development Effort:** 4-6 weeks for full alignment

**Next Steps:**
1. Review and approve this analysis
2. Prioritize features based on business needs
3. Begin implementation starting with high-priority items
4. Conduct testing and quality assurance
5. Deploy and monitor

---

**Report Generated:** June 30, 2026  
**Status:** Ready for Implementation
