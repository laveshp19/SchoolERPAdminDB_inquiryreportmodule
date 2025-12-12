# INQUIRY REPORT MODULE - TECHNICAL ANALYSIS
**Author:** Lavesh Paryani  
**Date:** 12-Dec-2025  
**Version:** 1.0

---

## TABLE OF CONTENTS
1. [Database Schema Breakdown](#database-schema-breakdown)
2. [Table Relationships & Dependencies](#table-relationships--dependencies)
3. [Data Flow Architecture](#data-flow-architecture)
4. [Existing Stored Procedures Analysis](#existing-stored-procedures-analysis)
5. [Report Generation Strategy](#report-generation-strategy)
6. [SP Design & Deliverables](#sp-design--deliverables)
7. [Notes for API Team](#notes-for-api-team)

---

## DATABASE SCHEMA BREAKDOWN

### Core StudentAdmission Tables

#### 1. **StudentAdmissionInquiryForm** (Primary Transaction Table)
| Column | Type | Purpose | Key |
|--------|------|---------|-----|
| InquiryNo | INT (PK) | Unique inquiry identifier | PK |
| AdmissionID | INT | Links to StudentAdmissionBasicInfo | FK |
| InquiryDate | DATE | Inquiry submission date | Index |
| InquiryType | VARCHAR(50) | New Admission / Transfer / Re-admission | Filter |
| FirstName, MiddlName, LastName | VARCHAR | Student name (Inquiry stage) | Search |
| Gender | BIT | M=1, F=0 | Filter |
| BirthDate | DATE | Student DOB | Report |
| AdmissionAcademicYearID | INT | Academic year of admission | FK/Filter |
| AdmissionBoardID | INT | Board (CBSE, ICSE, etc.) | FK/Filter |
| AdmissionBranchID | INT | Branch ID | FK/Filter |
| AdmissionProgramID | INT | Program (Primary, Secondary) | FK/Filter |
| AdmissionGradeID | INT | Requested grade | FK/Filter |
| CurrentSchoolName, CurrentSchoolCity | VARCHAR | Current school info | Report |
| IsSibling, SiblingRollNo | BIT, VARCHAR | Sibling relationship tracking | Report |
| IsParentWorkingAtFS | INT | Staff children indicator | Report |
| StaffNameWorkingAtFS | VARCHAR | Staff name if applicable | Report |
| IsParentGovtOfficer | BIT | Parent government officer flag | Report |
| FatherFirstName, FatherLastName | VARCHAR | Father names (Inquiry stage) | Report |
| FatherMobileNo, FatherEmailID | VARCHAR | Father contact | Report |
| MotherFirstName, MotherLastName | VARCHAR | Mother names (Inquiry stage) | Report |
| MotherMobileNo, MotherEmailID | VARCHAR | Mother contact | Report |
| **Observation Fields** | | | Report |
| IsObservationRequire | BIT | Observation needed | Filter |
| ObservationComment | VARCHAR(1000) | Initial observation note | Report |
| IsObservationDone | BIT | Observation completed | Filter |
| ObservationDoneDate | DATE | Observation completion date | Report |
| ObservationDoneComment | NVARCHAR(500) | Detailed observation feedback | Report |
| **Parent Interaction Fields** | | | Report |
| IsParentInteractionRequire | BIT | Parent interaction needed | Filter |
| ParentInteractionComment | NVARCHAR(500) | Initial interaction note | Report |
| IsParentInteractionDone | BIT | Interaction completed | Filter |
| ParentInteractionDoneDate | DATE | Interaction completion date | Report |
| ParentInteractionDoneComment | NVARCHAR(500) | Detailed interaction feedback | Report |
| **Admission Decision Fields** | | | Report |
| IsConditionalAdmission | BIT | Conditional admission granted | Report |
| ConditionalAdmissionComment | NVARCHAR(500) | Conditional terms | Report |
| IsConsideredForAdmission | BIT | Under consideration | Report |
| InchargeComment | NVARCHAR(500) | Incharge decision comment | Report |
| IsReviewed | BIT | Reviewer approval status | Report |
| ReviewComment | NVARCHAR(500) | Reviewer feedback | Report |
| ReviewedDateTime | DATETIME | Review completion timestamp | Report |
| InquiryStatus | VARCHAR(50) | Current status (Inquiry, EFT Attended, etc.) | Filter |
| **EFT Fields** | | | Report |
| IsEFTAttended | BIT | EFT session attended | Report |
| EFTType | VARCHAR(50) | Type of EFT | Report |
| EFTAttendanceDate | DATE | EFT attendance date | Report |
| **Admission Form Fields** | | | Report |
| IsAdmissionFormTaken | BIT | Form purchased | Report |
| AdmissionFormDate | DATE | Form purchase date | Report |
| AdmissionFormAmount | DECIMAL(18,2) | Form fee | Report |
| AdmissionFormPaymentType | VARCHAR(50) | Payment method | Report |
| AdmissionFormGivenDateTime | DATETIME | Form given timestamp | Report |
| **Additional Fields** | | | Report |
| SchoolID | INT | School reference | FK/Filter |
| RollNo | VARCHAR(50) | Student roll number (post-admission) | Report |
| StudentID | INT | Student ID (post-admission) | FK |
| WaitListNo, WaitListSeries | INT, VARCHAR | Waitlist tracking | Report |
| CreatedBy, CreatedDateTime | INT, DATETIME | Audit trail | Audit |
| UpdatedBy, UpdatedDateTime | INT, DATETIME | Audit trail | Audit |

---

#### 2. **StudentAdmissionBasicInfo** (Master Information Table)
| Column | Type | Purpose | Key |
|--------|------|---------|-----|
| AdmissionID | INT (PK) | Unique admission identifier | PK |
| InquiryNo | INT | Links to StudentAdmissionInquiryForm | FK |
| AdmissionFormEntryDate | DATETIME | Form entry timestamp | Report |
| FirstName, LastName | VARCHAR(100) | Student name (after form submission) | Report |
| MiddleName | VARCHAR(100) | Student middle name | Report (if available) |
| Gender | BIT | Student gender | Report |
| BirthDate | DATE | Student date of birth | Report |
| AdmissionAcademicYearID | INT | Academic year | FK/Report |
| AdmissionBoardID | INT | Board | FK |
| AdmissionProgramID | INT | Program | FK |
| AdmissionGradeID | INT | Grade | FK |
| BloodGroup | VARCHAR(12) | Blood group | Report |
| AadharCardNo | VARCHAR(100) | Student Aadhar | Report |
| Nationality | VARCHAR(100) | Nationality | Report |
| Caste, SubCaste, Religion | VARCHAR(100) | Religious/caste info | Report |
| EmergencyMobileNo | VARCHAR(15) | Emergency contact | Report |
| FoodOption | VARCHAR(15) | Vegetarian/Non-veg | Report |
| **Address Fields** | | | Report |
| CurrentStreetNo, CurrentAddress1/2 | VARCHAR | Current address details | Report |
| CurrentCity, CurrentState, CurrentCountry, CurrentPinCode | VARCHAR | Current location | Report |
| PermanentStreetNo, PermanentAddress1/2 | VARCHAR | Permanent address details | Report |
| PermanentCity, PermanentState, PermanentCountry, PermanentPinCode | VARCHAR | Permanent location | Report |
| **Identifiers** | | | Report |
| StudentUID | VARCHAR(100) | School UID | Report |
| SchoolDISECode | VARCHAR(100) | School DISE code | Report |
| **Transport** | | | Report |
| IsTransportServiceOpted | BIT | Transport opted | Report |
| **Media** | | | Report |
| AdmissionStudentImagePath | NVARCHAR(MAX) | Student photo path | System |
| Audit Fields | INT, DATETIME | Created/Updated by whom and when | Audit |

---

#### 3. **StudentAdmissionParentInfo** (Parent & Guardian Details)
| Column | Type | Purpose | Key |
|--------|------|---------|-----|
| AdmissionParentInfoID | INT (PK) | Primary key | PK |
| AdmissionID | INT | Links to StudentAdmissionBasicInfo | FK |
| InquiryNo | INT | Links to Inquiry | FK |
| ParentWorkingatFS | BIT | Parent works at school | Report |
| StaffHRISEmployeeID | VARCHAR(50) | Staff employee ID | Report |
| **Father Fields** | | | |
| FatherFirstName, FatherLastName | VARCHAR(50) | Father name | Report |
| FatherBirthDate | DATE | Father DOB | Report |
| FatherMobileNo | VARCHAR(15) | Father phone | Report |
| FatherEmailID | VARCHAR(100) | Father email | Report |
| FatherQualification | VARCHAR(100) | Father education | Report |
| FatherOccupation | VARCHAR(100) | Father job title | Report |
| FatherOccupationOrganization | VARCHAR(100) | Father employer | Report |
| FatherOccupationDtl | NVARCHAR(500) | Father occupation details | Report |
| FatherCareerClusterID | INT | Father career cluster | FK |
| FatherCareePathwayID | INT | Father career pathway | FK |
| FatherCanOfferInternship | VARCHAR(50) | Internship availability | Report |
| FatherCanVisitWorkplace | BIT | Workplace visit allowed | Report |
| FatherWorkplaceInfo | NVARCHAR(500) | Workplace location/info | Report |
| FatherHobbies | VARCHAR(100) | Father hobbies | Report |
| **Mother Fields** | | | |
| MotherFirstName, MotherLastName | VARCHAR(50) | Mother name | Report |
| MotherBirthDate | DATE | Mother DOB | Report |
| MotherMobileNo | VARCHAR(15) | Mother phone | Report |
| MotherEmailID | VARCHAR(100) | Mother email | Report |
| MotherQualification | VARCHAR(100) | Mother education | Report |
| MotherOccupation | VARCHAR(100) | Mother job title | Report |
| MotherOccupationOrganization | VARCHAR(100) | Mother employer | Report |
| MotherOccupationDtl | NVARCHAR(500) | Mother occupation details | Report |
| MotherCareerClusterID | INT | Mother career cluster | FK |
| MotherCareePathwayID | INT | Mother career pathway | FK |
| MotherCanOfferInternship | VARCHAR(50) | Internship availability | Report |
| MotherCanVisitWorkplace | BIT | Workplace visit allowed | Report |
| MotherWorkplaceInfo | NVARCHAR(500) | Workplace location/info | Report |
| MotherHobbies | VARCHAR(100) | Mother hobbies | Report |
| **Family Status Fields** | | | Report |
| IsParentDivorced | BIT | Parents divorced | Report |
| DivorceDocumentFilePath | VARCHAR(500) | Divorce document path | System |
| IsChildAdopted | BIT | Child adopted | Report |
| AdoptionDocumentFilePath | VARCHAR(500) | Adoption document path | System |
| **Guardian Fields** | | | |
| IsParentLocalGuardian | BIT | Local guardian exists | Report |
| GuardianFirstName, GuardianLastName | VARCHAR(50) | Guardian name | Report |
| GuardianRelationwithChild | VARCHAR(50) | Relationship type | Report |
| GuardianChildLivingReason | NVARCHAR(250) | Why child with guardian | Report |
| GuardianMobileNo, GuardianEmailID | VARCHAR | Guardian contact | Report |
| GuardianQualification | VARCHAR(100) | Guardian education | Report |
| GuardianOccupation | VARCHAR(100) | Guardian job title | Report |
| GuardianOccupationDtl | NVARCHAR(500) | Guardian occupation details | Report |
| GuardianCareerClusterID, GuardianCareePathwayID | INT | Guardian career info | FK |
| GuardianCanOfferInternship | VARCHAR(50) | Internship availability | Report |
| GuardianCanVisitWorkplace | BIT | Workplace visit allowed | Report |
| GuardianWorkplaceInfo | NVARCHAR(500) | Workplace location/info | Report |
| GuardianOrganizationName | VARCHAR(100) | Guardian organization | Report |
| **Guardian Address** | | | Report |
| GuardianStreetNo, GuardianAddress1/2 | VARCHAR | Guardian address | Report |
| GuardianCity, GuardianState, GuardianCountry, GuardianPinCode | VARCHAR | Guardian location | Report |
| **Media** | | | System |
| FamilyImageFilePath | VARCHAR(500) | Family photo path | System |
| Audit Fields | INT, DATETIME | Created/Updated tracking | Audit |

---

#### 4. **StudentAdmissionChildEducationHistory**
| Column | Type | Purpose |
|--------|------|---------|
| StudentAdmissionChildEducationHistoryID | INT (PK) | Primary key |
| AdmissionID | INT | Reference to admission |
| InquiryNo | INT | Reference to inquiry |
| FromGrade | VARCHAR(50) | Education period start |
| ToGrade | VARCHAR(50) | Education period end |
| SchoolName | VARCHAR(300) | Previous school name |
| BoardName | VARCHAR(100) | Previous board |
| City | VARCHAR(100) | School location |
| CreatedBy, CreatedDateTime | INT, DATETIME | Audit |
| UpdatedBy, UpdatedDateTime | INT, DATETIME | Audit |

---

#### 5. **StudentAdmissionChildHealthDetails**
| Column | Type | Purpose |
|--------|------|---------|
| StudentAdmissionChildHealthDetailsID | INT (PK) | Primary key |
| AdmissionID | INT | Reference to admission |
| InquiryNo | INT | Reference to inquiry |
| Various health flags | BIT | Chronic illness, allergies, disabilities, vaccines |
| Description fields | VARCHAR/NVARCHAR | Detailed health information |
| Treatment fields | VARCHAR/NVARCHAR | School accommodation needs |

---

#### 6. **StudentAdmissionSiblingDetails**
| Column | Type | Purpose |
|--------|------|---------|
| StudentAdmissionSiblingDetailsID | INT (PK) | Primary key |
| AdmissionID | INT | Reference to admission |
| InquiryNo | INT | Reference to inquiry |
| SiblingName | VARCHAR(200) | Sibling name |
| Audit fields | INT, DATETIME | Tracking |

---

#### 7. **StudentAdmissionAdditionalInfo**
| Column | Type | Purpose |
|--------|------|---------|
| StudentAdmissionAdditionalInfoID | INT (PK) | Primary key |
| AdmissionID | INT | Reference to admission |
| InquiryNo | INT | Reference to inquiry |
| EmergencyContact1/2 fields | VARCHAR | Emergency contact details |
| ParentingBeliefAndPhilosophy | VARCHAR(1000) | Family values |
| ReasonsForAdmission | VARCHAR(1000) | Why seeking admission |
| Audit fields | INT, DATETIME | Tracking |

---

#### 8. **StudentAdmissionLanguageDtl**
| Column | Type | Purpose |
|--------|------|---------|
| StudentAdmissionLanguageDtlID | INT (PK) | Primary key |
| AdmissionID | INT | Reference to admission |
| InquiryNo | INT | Reference to inquiry |
| PrimaryLangatHome | VARCHAR(75) | Home language |
| OtherLangChildKnow | VARCHAR(500) | Languages known |
| IsChildFluentInEnglish | BIT | English proficiency |
| ChildStudyLangPreferance | VARCHAR(75) | Study language preference |
| LangPreferanceWithSchool | VARCHAR(75) | School language preference |
| IsChildHaveReplacedLang | BIT | Replaced language flag |
| RepalcedLangOfChild | VARCHAR(75) | Replaced language name |
| Audit fields | INT, DATETIME | Tracking |

---

#### 9. **StudentAdmissionDocuments**
| Column | Type | Purpose |
|--------|------|---------|
| StudentAdmissionDocumentsID | INT (PK) | Primary key |
| AdmissionID | INT | Reference to admission |
| InquiryNo | INT | Reference to inquiry |
| DocumentName | VARCHAR(500) | Document type |
| OtherDocumentDescription | VARCHAR(1000) | Custom description |
| DocumentFilePath | VARCHAR(500) | File location |
| Audit fields | INT, DATETIME | Tracking |

---

#### 10. **StudentAdmissionInquiryStatusUpdateLog**
| Column | Type | Purpose |
|--------|------|---------|
| StudentAdmissionInquiryStatusUpdateLogID | INT (PK) | Primary key |
| InquiryNo | INT | Reference to inquiry |
| InquiryStatus | VARCHAR(25) | Current status |
| StatusUpdatedBy | INT | Who made change |
| StatusUpdatedDateTime | DATETIME | When changed |

---

#### 11. **StudentAdmissionFieldSetup** (Configuration)
| Column | Type | Purpose |
|--------|------|---------|
| StudentAdmissionFieldSetupID | INT (PK) | Primary key |
| SchoolID | INT | School-specific setup |
| FieldName | VARCHAR(300) | Field identifier |
| GroupName | VARCHAR(300) | Field group |
| IsVisible | BIT | Visibility flag |
| PageName | VARCHAR(200) | Form page reference |
| Audit fields | INT, DATETIME | Tracking |

---

## TABLE RELATIONSHIPS & DEPENDENCIES

```
StudentAdmissionInquiryForm (Root Transaction)
  ├─→ InquiryNo (PK) -- generates after form submit
  ├─→ AdmissionID (nullable, populated after basic form submitted)
  └─→ Multiple reference tables below

StudentAdmissionBasicInfo
  ├─ 1:1 with InquiryNo (from StudentAdmissionInquiryForm)
  ├─→ AdmissionID (PK, used as reference)
  └─→ Links to StudentAdmissionParentInfo via AdmissionID

StudentAdmissionParentInfo
  ├─ 1:1 with AdmissionID (from StudentAdmissionBasicInfo)
  ├─ Contains FatherCareerClusterID → CareerMaster (Career Lookup)
  ├─ Contains MotherCareerClusterID → CareerMaster (Career Lookup)
  └─ Contains GuardianCareerClusterID → CareerMaster (Career Lookup)

StudentAdmissionChildEducationHistory (1:M)
  └─ Many history records per AdmissionID

StudentAdmissionChildHealthDetails (1:1)
  └─ One health record per AdmissionID

StudentAdmissionSiblingDetails (1:M)
  └─ Multiple sibling records per AdmissionID

StudentAdmissionAdditionalInfo (1:1)
  └─ One additional info record per AdmissionID

StudentAdmissionLanguageDtl (1:1)
  └─ One language record per AdmissionID

StudentAdmissionDocuments (1:M)
  └─ Multiple document records per AdmissionID

StudentAdmissionInquiryStatusUpdateLog (1:M)
  └─ Multiple status updates per InquiryNo

StudentAdmissionFieldSetup
  └─ Configuration (not directly linked to inquiry data)
```

---

## DATA FLOW ARCHITECTURE

### Complete Inquiry Lifecycle

```
┌─────────────────────────────────────────────────────────────────────┐
│                        INQUIRY WORKFLOW                               │
└─────────────────────────────────────────────────────────────────────┘

STEP 1: Inquiry Initiation
├─ User creates inquiry
├─ SP_UpsertStudentAdmissionInquiry invoked
├─ StudentAdmissionInquiryForm record created
├─ InquiryNo generated (IDENTITY)
└─ Status: "Inquiry Created"

STEP 2: Inquiry Details Population
├─ Father/Mother contact info filled in StudentAdmissionInquiryForm
├─ Basic inquiry data: Grade, Academic Year, Board, Program
├─ Current school, Sibling info, etc.
└─ Status remains "Inquiry Created"

STEP 3: EFT Process (Optional)
├─ IsEFTAttended flag updated
├─ EFTAttendanceDate, EFTType recorded
└─ Status → "EFT Attended"

STEP 4: Admission Form Purchase
├─ IsAdmissionFormTaken = 1
├─ AdmissionFormDate, Amount, PaymentType recorded
├─ SP_UpdateAdmissionFromTakenDataInStudentAdmissionInquiry called
└─ Status → "Admission Form Taken"

STEP 5: Complete Admission Form Submission
├─ SP_UpsertStudentAdmissionBasicInfo invoked
├─ StudentAdmissionBasicInfo created with AdmissionID
├─ InquiryNo linked to AdmissionID
├─ Student name, DOB, address, identifiers stored
├─ AdmissionFormSubmittedSteps = 1
└─ Status → "Form Submitted - Step 1"

STEP 6: Parent Information Entry
├─ SP_UpsertStudentAdmissionParentInfo invoked
├─ StudentAdmissionParentInfo created
├─ Father/Mother complete details (qualification, occupation)
├─ Guardian info (if applicable)
├─ Career cluster/pathway IDs for parents
├─ Family documents (divorce, adoption)
├─ AdmissionFormSubmittedSteps = 2
└─ Status → "Form Submitted - Step 2"

STEP 7: Child Details Entry
├─ SP_UpsertStudentAdmissionChildEducationDetails invoked
├─ StudentAdmissionChildEducationHistory records created
├─ SP_UpsertStudentAdmissionChildHealthDetails invoked
├─ StudentAdmissionChildHealthDetails created
├─ Language preferences stored
├─ AdmissionFormSubmittedSteps = 3-4
└─ Status → "Form Submitted - Step 3-4"

STEP 8: Supporting Information
├─ StudentAdmissionSiblingDetails (if sibling)
├─ StudentAdmissionAdditionalInfo (emergency contacts, reasons)
├─ StudentAdmissionDocuments (supporting documents)
├─ StudentAdmissionLanguageDtl (language preferences)
└─ Status → "Form Submitted - Complete"

STEP 9: Observation & Parent Interaction
├─ Observation Process:
│  ├─ IsObservationRequire = 1 (marked for observation)
│  ├─ ObservationComment (initial notes)
│  ├─ Observation conducted
│  ├─ IsObservationDone = 1
│  ├─ ObservationDoneDate recorded
│  └─ ObservationDoneComment filled
├─ Parent Interaction Process:
│  ├─ IsParentInteractionRequire = 1
│  ├─ ParentInteractionComment (initial notes)
│  ├─ Interaction conducted
│  ├─ IsParentInteractionDone = 1
│  ├─ ParentInteractionDoneDate recorded
│  └─ ParentInteractionDoneComment filled
└─ Status → "Under Review"

STEP 10: Admission Decision
├─ Decision Maker Reviews Application:
│  ├─ Sets IsConsideredForAdmission = 1 (or 0)
│  ├─ Fills InchargeComment
│  └─ Decision recorded
├─ Reviewer Approves:
│  ├─ Sets IsReviewed = 1
│  ├─ Fills ReviewComment
│  └─ ReviewedDateTime recorded
├─ If conditions:
│  ├─ IsConditionalAdmission = 1
│  └─ ConditionalAdmissionComment filled
└─ Status → "Decision Made" / "Approved" / "Conditional"

STEP 11: Post-Admission
├─ If admitted:
│  ├─ RollNo assigned
│  ├─ StudentID created (post-enrollment)
│  ├─ AdmissionGrantedDate recorded
│  ├─ DateOfJoin set
│  └─ Status → "Admitted"
├─ If waitlisted:
│  ├─ WaitListNo, WaitListSeries assigned
│  └─ Status → "Waitlist"
└─ Inquiry Status Logged in StudentAdmissionInquiryStatusUpdateLog

┌─────────────────────────────────────────────────────────────────────┐
│                    KEY IDENTIFIER MAPPINGS                            │
└─────────────────────────────────────────────────────────────────────┘

InquiryNo (StudentAdmissionInquiryForm.PK)
  └─→ Unique identifier for inquiry
  └─→ Used across all subsequent tables
  └─→ Generated at inquiry creation
  └─→ Immutable

AdmissionID (StudentAdmissionBasicInfo.PK)
  └─→ Generated when first admission form submitted
  └─→ Links to InquiryNo (StudentAdmissionBasicInfo.InquiryNo)
  └─→ Used as parent key for all admission detail tables
  └─→ StudentAdmissionParentInfo, ChildEducationHistory, ChildHealthDetails, etc.

StudentID
  └─→ Created post-admission in student master
  └─→ Stored in StudentAdmissionInquiryForm.StudentID
  └─→ Used for roll number, grade progression

FSK ID / School UID
  └─→ Stored in StudentAdmissionBasicInfo.StudentUID
  └─→ School-specific student identifier
  └─→ DISE Code in StudentAdmissionBasicInfo.SchoolDISECode
```

---

## EXISTING STORED PROCEDURES ANALYSIS

### Review of Existing SPs

1. **SP_GetStudentAdmissionInquiryByInquiryNo**
   - Takes: @InquiryNo, @SchoolDBName, @SchoolID
   - Pattern: Uses QUOTENAME for safe dynamic SQL
   - Populates temporary tables for lookups (BoardMaster, Program, Grade, Staff)
   - Returns all inquiry form details with joined lookup values
   - **Reusability:** Pattern-compatible, can reuse approach for reports

2. **SP_GetStudentAdmissionBasicInfoByAdmissionID**
   - Takes: @AdmissionID
   - Returns: Complete basic information from StudentAdmissionBasicInfo
   - Pattern: Error handling for NULL/missing data
   - **Reusability:** Direct query approach suitable for reports

3. **SP_GetStudentAdmissionParentInfoByInquiryNoMD5**
   - Takes: @InquiryNoMD5 (hashed inquiry number)
   - Returns: Parent/Guardian information with career lookup
   - JOINs: CareerMaster for career clusters and pathways
   - **Reusability:** Career mapping pattern, parent data extraction

4. **SP_UpsertStudentAdmissionInquiry**
   - Takes: ~30+ parameters for inquiry creation/update
   - Creates StudentAdmissionInquiryForm record
   - Returns: New InquiryNo or existing one
   - **Note:** INSERT/UPDATE oriented, not for reporting

5. **SP_UpsertStudentAdmissionBasicInfo**
   - Creates/updates StudentAdmissionBasicInfo
   - Generates AdmissionID (IDENTITY)
   - **Note:** Not for reporting, data entry focused

---

## REPORT GENERATION STRATEGY

### Report 1: Basic Detail Report
**Primary Sources:**
- StudentAdmissionInquiryForm (inquiry metadata, observation/interaction flags)
- StudentAdmissionBasicInfo (student personal info, addresses, identifiers)
- StudentAdmissionSiblingDetails (sibling info)
- Lookups: AcademicYear, Board, Program, Grade

**Key Joins:**
```sql
StudentAdmissionInquiryForm (SAIF)
  LEFT JOIN StudentAdmissionBasicInfo (SABI) 
    ON SAIF.InquiryNo = SABI.InquiryNo
  LEFT JOIN StudentAdmissionSiblingDetails (SASD)
    ON SABI.AdmissionID = SASD.AdmissionID
  LEFT JOIN AcademicYear (AY)
    ON SABI.AdmissionAcademicYearID = AY.AcademicYearID
  LEFT JOIN BoardMaster (BM) -- from school DB
    ON SAIF.AdmissionBoardID = BM.BoardID
  LEFT JOIN Grade (G) -- from school DB
    ON SABI.AdmissionGradeID = G.GradeID
```

**Filters:**
- AcademicYearID
- GradeID
- InquiryDateRange (FromDate, ToDate)
- IsObservationRequired (bit)
- IsParentInteractionRequired (bit)
- InquiryMode (if available)
- InquiryStatus

**Output:** 58+ columns as specified

---

### Report 2: Parent Information Report
**Primary Sources:**
- StudentAdmissionParentInfo (parent/guardian details)
- StudentAdmissionInquiryForm (inquiry metadata)
- StudentAdmissionBasicInfo (student name for context)
- Lookups: CareerMaster (for career fields)

**Key Joins:**
```sql
StudentAdmissionParentInfo (SAPI)
  LEFT JOIN StudentAdmissionInquiryForm (SAIF)
    ON SAPI.InquiryNo = SAIF.InquiryNo
  LEFT JOIN StudentAdmissionBasicInfo (SABI)
    ON SAPI.AdmissionID = SABI.AdmissionID
  LEFT JOIN CareerMaster (CM_FCCluster)
    ON SAPI.FatherCareerClusterID = CM_FCCluster.CareerID
  LEFT JOIN CareerMaster (CM_FCPathway)
    ON SAPI.FatherCareePathwayID = CM_FCPathway.CareerID
  -- Similar for Mother and Guardian
```

**Filters:**
- AcademicYearID
- GradeID
- InquiryDateRange
- IsParentDivorced
- IsChildAdopted
- IsParentLocalGuardian

**Output:** 55+ columns as specified

---

### Report 3: Combined Report
**Strategy:**
- Single SP returning union of both reports with a "ReportType" indicator
- Or: More pragmatically, a single wide result set with all columns from both reports
- **Recommended:** Separate SPs for flexibility, combined logical SP name for API consumption

**Filters:** Union of both report filters

---

## SP DESIGN & DELIVERABLES

### Design Principles
1. **Performance First**: Indexed columns, proper JOINs, avoid SELECT *
2. **Safety**: NULL handling, parameterized inputs
3. **Readability**: Clear aliases (SAIF, SABI, SAPI, etc.), CTEs for complex logic
4. **Consistency**: Same filter pattern across all 3 SPs
5. **API-Ready**: Columns in exact order, no unnecessary nesting
6. **Auditability**: Include created/updated dates where relevant

### Filter Parameters (Common Across All 3 SPs)
```sql
@AcademicYearID INT = NULL         -- NULL = all years
@GradeID INT = NULL                -- NULL = all grades
@FromInquiryDate DATE = NULL       -- NULL = no lower bound
@ToInquiryDate DATE = NULL         -- NULL = no upper bound
@InquiryStatus VARCHAR(50) = NULL  -- Specific status filter
@SchoolID INT = NULL               -- School filter
```

### Additional Filters (Report Specific)

**Basic Detail Report:**
```sql
@IsObservationRequired BIT = NULL  -- Filter: requires observation
@IsParentInteractionRequired BIT = NULL
@InquiryMode VARCHAR(50) = NULL    -- TBD from requirements
```

**Parent Information Report:**
```sql
@IsParentDivorced BIT = NULL
@IsChildAdopted BIT = NULL
@IsParentLocalGuardian BIT = NULL
```

---

## NOTES FOR API TEAM

### SP Naming Convention
```
SP_Report_GetInquiryBasicDetails         -- Basic Detail Report
SP_Report_GetInquiryParentInformation    -- Parent Info Report
SP_Report_GetInquiryComprehensiveData    -- Combined Report (optional)
```

### Output Format (JSON-Ready)
All SPs return flat result sets:
- No nested objects
- Null values represented as NULL (API layer converts to null/undefined)
- DateTime values in ISO 8601 format (YYYY-MM-DDTHH:MM:SS)
- Boolean as 1/0 (API layer converts to true/false)
- Currency as DECIMAL(18,2)

### Column Ordering
- Year/Academic Year (first)
- Grade (second)
- Inquiry Date (third)
- Student identifying info (Name, FSK ID, DOB)
- Contact information
- Address information
- Preference/preference information
- Status/observation/interaction fields
- Review/decision fields
- Audit fields (last)

### Expected Row Counts
- Basic Detail: 1 row per inquiry (or fewer with filters)
- Parent Info: 1 row per admission with parent info
- Combined: Multiple rows possible if 1:M relationships exist (address to requirements)

### Integration Points
- Reports expected to be consumed via REST API
- Filtering typically done server-side (via parameters)
- Pagination typically handled at API layer (not in SP)
- Export to Excel/PDF handled at API layer

### Performance Considerations
- SPs should execute in <5 seconds for full dataset
- Add covering indexes on:
  - StudentAdmissionInquiryForm.InquiryDate
  - StudentAdmissionInquiryForm.AdmissionAcademicYearID
  - StudentAdmissionBasicInfo.AdmissionID
  - StudentAdmissionParentInfo.AdmissionID

### Error Handling
- All 3 SPs include error handling messages
- Return status columns indicating success/failure
- No exceptions thrown (all handled gracefully)

### Audit Trail
- CreatedBy, CreatedDateTime, UpdatedBy, UpdatedDateTime included
- Allows reporting on data entry patterns

---

## DELIVERABLES CHECKLIST

- [ ] SP_Report_GetInquiryBasicDetails
- [ ] SP_Report_GetInquiryParentInformation  
- [ ] SP_Report_GetInquiryComprehensiveData (optional combined)
- [ ] Column mapping validation against requirements
- [ ] Error handling test cases
- [ ] Sample query execution documentation
- [ ] Index recommendations

