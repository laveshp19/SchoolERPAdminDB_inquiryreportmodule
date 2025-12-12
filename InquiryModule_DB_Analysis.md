# Inquiry Module Database Analysis
## SchoolERPAdminDB - Student Admission Inquiry Reports

**Author:** Lavesh Paryani  
**Date:** 12-Dec-2025  
**Purpose:** Complete database schema analysis, data flow mapping, and stored procedure specifications for Inquiry Report module

---

## 1. DATABASE SCHEMA BREAKDOWN

### 1.1 Core Tables Overview

#### **StudentAdmissionInquiryForm** (Primary Inquiry Table)
**Purpose:** Stores initial inquiry information when a parent/guardian first expresses interest in admission.

**Key Columns:**
- `InquiryNo` (INT, IDENTITY, PK) - Unique inquiry identifier
- `AdmissionID` (INT, FK → StudentAdmissionBasicInfo) - Links to admission form once submitted
- `InquiryDate` (DATE) - Date inquiry was created
- `InquiryType` (VARCHAR(50)) - Mode of inquiry (e.g., "New Admission", "Online", "Walk-in")
- `FirstName`, `LastName`, `MiddlName` (VARCHAR) - Student name from inquiry
- `Gender` (BIT) - 1=Male, 0=Female
- `BirthDate` (DATE) - Student date of birth
- `AdmissionAcademicYearID` (INT) - Academic year for admission
- `AdmissionBoardID` (INT) - Board selection (CBSE, State Board, etc.)
- `AdmissionBranchID` (INT) - School branch/campus
- `AdmissionProgramID` (INT) - Program selection
- `AdmissionGradeID` (INT) - Grade/class for admission
- `CurrentSchoolName`, `CurrentSchoolCity` (VARCHAR) - Previous school info
- `TwinChildMappingID` (INT) - Links to sibling twin inquiry
- `IsSibling` (BIT) - Whether student has sibling in school
- `SiblingRollNo` (VARCHAR) - Sibling's roll number if applicable
- `IsParentWorkingAtFS` (INT) - Parent employed at school
- `StaffNameWorkingAtFS` (VARCHAR) - Name of staff member if parent works at FS
- `IsParentGovtOfficer` (BIT) - Government officer status
- `FatherFirstName`, `FatherLastName`, `FatherMobileNo`, `FatherEmailID` (VARCHAR) - Father contact info
- `MotherFirstName`, `MotherLastName`, `MotherMobileNo`, `MotherEmailID` (VARCHAR) - Mother contact info
- `InquiryCategory` (VARCHAR(50)) - Auto-calculated: 'A' (Staff/Govt), 'B' (Sibling), 'C' (Preschool), 'Other'
- `HighestInquiryStatus` (VARCHAR(50)) - Priority status
- **Observation Fields:**
  - `IsObservationRequire` (BIT)
  - `ObservationComment` (VARCHAR(1000))
  - `IsObservationDone` (BIT)
  - `ObservationDoneDate` (DATE)
  - `ObservationDoneComment` (NVARCHAR(500))
- **Parent Interaction Fields:**
  - `IsParentInteractionRequire` (BIT)
  - `ParentInteractionComment` (NVARCHAR(500))
  - `IsParentInteractionDone` (BIT)
  - `ParentInteractionDoneDate` (DATE)
  - `ParentInteractionDoneComment` (NVARCHAR(500))
- **Admission Decision Fields:**
  - `IsConditionalAdmission` (BIT)
  - `ConditionalAdmissionComment` (NVARCHAR(500))
  - `IsConsideredForAdmission` (BIT)
  - `InchargeComment` (NVARCHAR(500))
  - `ReviewComment` (NVARCHAR(500))
- **Admission Form Tracking:**
  - `IsAdmissionFormTaken` (BIT)
  - `AdmissionFormDate` (DATE)
  - `AdmissionFormAmount` (DECIMAL(18,2))
  - `AdmissionFormPaymentType` (VARCHAR(50))
  - `AdmissionFormPaymentTransactionID` (VARCHAR(50))
  - `AdmissionFormGivenBy` (INT) - Staff ID
  - `AdmissionFormGivenDateTime` (DATETIME)
  - `IsFormSubmitted` (BIT)
  - `AdmissionFormSubmittedSteps` (TINYINT) - Progress: 0=None, 1=Basic, 2=Parent, 3=Health, etc.
- **EFT (Education Fair/Test) Fields:**
  - `IsEFTAttended` (BIT)
  - `EFTType` (VARCHAR(50))
  - `EFTAttendanceDate` (DATE)
  - `EFTAttendanceUpdatedBy` (INT)
  - `EFTAttendanceUpdateDateTime` (DATETIME)
- **Post-Admission Fields:**
  - `InquiryStatus` (VARCHAR(50)) - Current status
  - `WaitListNo`, `WaitListSeries`, `WaitListSubNo` (INT/VARCHAR) - Waitlist tracking
  - `IsFeesCollectionDone` (BIT)
  - `IsStudentAccountCreated` (BIT)
  - `StudentID` (INT) - Final student ID after admission
  - `RollNo` (VARCHAR(50)) - Assigned roll number
  - `AdmissionGrantedDate` (DATE)
  - `DateOfJoin` (DATE)
  - `YearlySequenceNo` (INT)
- `SchoolID` (INT) - School identifier
- `CreatedBy`, `Createddatetime`, `Updatedby`, `Updateddatetime` - Audit fields

**Relationships:**
- One-to-One with `StudentAdmissionBasicInfo` (via `InquiryNo`)
- One-to-Many with `StudentAdmissionInquiryStatusUpdateLog` (via `InquiryNo`)

---

#### **StudentAdmissionBasicInfo** (Admission Form - Step 1)
**Purpose:** Stores detailed student information after inquiry form is submitted.

**Key Columns:**
- `AdmissionID` (INT, IDENTITY, PK) - Unique admission identifier
- `InquiryNo` (INT, FK → StudentAdmissionInquiryForm) - Links back to inquiry
- `AdmissionFormEntryDate` (DATETIME) - When form was first filled
- `FirstName`, `LastName` (VARCHAR(100)) - Official student name
- `Gender` (BIT) - 1=Male, 0=Female
- `BirthDate` (DATE)
- `AdmissionAcademicYearID`, `AdmissionBoardID`, `AdmissionProgramID`, `AdmissionGradeID` (INT) - Academic details
- `BloodGroup` (VARCHAR(12)) - e.g., "B-ve", "O+"
- `AadharCardNo` (VARCHAR(100)) - Student Aadhar number
- `Nationality` (VARCHAR(100))
- `Caste`, `SubCaste`, `Religion` (VARCHAR(100))
- `EmergencyMobileNo` (VARCHAR(15))
- `FoodOption` (VARCHAR(15)) - e.g., "Veg. Food", "Non-Veg"
- **Current Address:**
  - `CurrentStreetNo`, `CurrentAddress1`, `CurrentAddress2`
  - `CurrentCity`, `CurrentState`, `CurrentCountry`, `CurrentPinCode`
- **Permanent Address:**
  - `PermanentStreetNo`, `PermanentAddress1`, `PermanentAddress2`
  - `PermanentCity`, `PermanentState`, `PermanentCountry`, `PermanentPinCode`
- `StudentUID` (VARCHAR(100)) - FSK ID (e.g., "FSK2024361")
- `SchoolDISECode` (VARCHAR(100)) - DISE code
- `IsTransportServiceOpted` (BIT) - Transport service selection
- `AdmissionStudentImagePath` (NVARCHAR(MAX)) - Student photo path
- Audit fields: `CreatedBy`, `CreatedDateTime`, `UpdatedBy`, `UpdatedDateTime`

**Relationships:**
- One-to-One with `StudentAdmissionInquiryForm` (via `InquiryNo`)
- One-to-One with `StudentAdmissionParentInfo` (via `AdmissionID`)
- One-to-Many with `StudentAdmissionChildEducationHistory` (via `AdmissionID`)
- One-to-One with `StudentAdmissionChildHealthDetails` (via `AdmissionID`)
- One-to-Many with `StudentAdmissionSiblingDetails` (via `AdmissionID`)
- One-to-Many with `StudentAdmissionDocuments` (via `AdmissionID`)
- One-to-One with `StudentAdmissionLanguageDtl` (via `AdmissionID`)
- One-to-One with `StudentAdmissionAdditionalInfo` (via `AdmissionID`)

**Note:** Father/Mother Aadhar Card numbers are NOT stored in this table. They may be in documents or need to be added to schema.

---

#### **StudentAdmissionParentInfo** (Admission Form - Step 2)
**Purpose:** Stores comprehensive parent and guardian information including employment, career details, and family status.

**Key Columns:**
- `AdmissionParentInfoID` (INT, IDENTITY, PK)
- `AdmissionID` (INT, FK → StudentAdmissionBasicInfo, NOT NULL)
- `InquiryNo` (INT, NOT NULL)
- `ParentWorkingatFS` (BIT) - Parent works at school
- `StaffHRISEmployeeID` (VARCHAR(50)) - HRIS employee ID if applicable
- **Father Information:**
  - `FatherFirstName`, `FatherLastName` (VARCHAR(50), NOT NULL)
  - `FatherBirthDate` (DATE)
  - `FatherMobileNo` (VARCHAR(15))
  - `FatherEmailID` (VARCHAR(100))
  - `FatherQualification` (VARCHAR(100))
  - `FatherOccupation` (VARCHAR(100)) - Job title/role
  - `FatherOccupationOrganization` (VARCHAR(100)) - Company/employer
  - `FatherOccupationDtl` (NVARCHAR(500)) - Detailed work description
  - `FatherCareerClusterID` (INT) - FK to CareerMaster (Cluster)
  - `FatherCareePathwayID` (INT) - FK to CareerMaster (Pathway)
  - `FatherCanOfferInternship` (VARCHAR(50)) - Yes/No
  - `FatherCanVisitWorkplace` (BIT) - 1=Yes, 0=No
  - `FatherWorkplaceInfo` (NVARCHAR(500)) - Workplace details
  - `FatherHobbies` (VARCHAR(100))
- **Mother Information:** (Same structure as Father)
  - `MotherFirstName`, `MotherLastName`, `MotherBirthDate`, `MotherMobileNo`, `MotherEmailID`
  - `MotherQualification`, `MotherOccupation`, `MotherOccupationOrganization`, `MotherOccupationDtl`
  - `MotherCareerClusterID`, `MotherCareePathwayID`
  - `MotherCanOfferInternship`, `MotherCanVisitWorkplace`, `MotherWorkplaceInfo`, `MotherHobbies`
- **Family Status:**
  - `IsParentDivorced` (BIT)
  - `DivorceDocumentPath` (NVARCHAR(MAX)) - Legacy field
  - `DivorceDocumentFilePath` (VARCHAR(500)) - Current file path
  - `IsChildAdopted` (BIT)
  - `AdoptionDocumentPath` (NVARCHAR(MAX)) - Legacy field
  - `AdoptionDocumentFilePath` (VARCHAR(500)) - Current file path
  - `FamilyImageFilePath` (VARCHAR(500)) - Family photo
- **Guardian Information:** (If `IsParentLocalGuardian` = 1)
  - `IsParentLocalGuardian` (BIT)
  - `GuardianFirstName`, `GuardianLastName` (VARCHAR(50))
  - `GuardianRelationwithChild` (VARCHAR(50)) - e.g., "Uncle", "Grandmother"
  - `GuardianChildLivingReason` (NVARCHAR(250)) - Why child lives with guardian
  - `GuardianMobileNo`, `GuardianEmailID` (VARCHAR)
  - `GuardianQualification` (VARCHAR(100))
  - `GuardianOccupation`, `GuardianOrganizationName` (VARCHAR(100))
  - `GuardianOccupationDtl` (NVARCHAR(500))
  - `GuardianCareerClusterID`, `GuardianCareePathwayID` (INT)
  - `GuardianCanOfferInternship` (VARCHAR(50))
  - `GuardianCanVisitWorkplace` (BIT)
  - `GuardianWorkplaceInfo` (NVARCHAR(500))
  - **Guardian Address:**
    - `GuardianStreetNo`, `GuardianAddress1`, `GuardianAddress2`
    - `GuardianCity`, `GuardianState`, `GuardianCountry`, `GuardianPinCode`
- `OtherFamilyIssueDtl` (NVARCHAR(500)) - Additional family information
- Audit fields

**Relationships:**
- Many-to-One with `StudentAdmissionBasicInfo` (via `AdmissionID`)
- Many-to-One with `CareerMaster` (via `FatherCareerClusterID`, `FatherCareePathwayID`, etc.)

**Employment Status Derivation:**
- `Father Employment Status` = 'Employed' if `FatherOccupation IS NOT NULL AND FatherOccupation <> ''` ELSE 'Not Employed'
- Same logic applies to Mother and Guardian

---

#### **StudentAdmissionChildHealthDetails** (Admission Form - Step 3)
**Purpose:** Stores comprehensive health, medical, and developmental information about the child.

**Key Columns:**
- `StudentAdmissionChildHealthDetailsID` (INT, IDENTITY, PK)
- `AdmissionID` (INT, FK)
- `InquiryNo` (INT)
- `ChildPersonalityAndHomeRoutine` (VARCHAR(1000))
- `IsChronicIllnessInjurySurgery` (BIT)
- `ChronicIllnessInjurySurgeryDescription` (VARCHAR(1000))
- `ChronicIllnessTreatmentBySchool` (VARCHAR(1000))
- `IsUnderMedicalCareOrRegularMedication` (BIT)
- `MedicalCareOrRegularMedicationDescription` (VARCHAR(1000))
- `IsVaccinated` (BIT)
- `VaccinationFilePath` (VARCHAR(500)) - Vaccination card file path
- `IsSufferingFromAllergies` (BIT)
- `AllergiesDescription` (VARCHAR(1000))
- `AllergiesTreatmentBySchool` (VARCHAR(1000))
- `IsPhysicalDisability` (BIT)
- `PhysicalDisabilityDescription` (VARCHAR(1000))
- `IsRestrictedPhysicalActivity` (BIT)
- `RestrictedPhysicalActivityDescription` (VARCHAR(1000))
- `IsDevelopmentalSeverelyDelay` (BIT)
- `DevelopmentalSeverelyDelayDescription` (VARCHAR(1000))
- `IsADHDOrSimilarCondition` (BIT)
- `ADHDOrSimilarConditionDescription` (VARCHAR(1000))
- `IsRecommendedToPsychiatristOrSpecialist` (BIT)
- `PsychiatristOrSpecialistDescription` (VARCHAR(1000))
- `IsSpecialNeeds` (BIT)
- `SpecialNeedsDescription` (VARCHAR(1000))
- `IsRecommendedForSpecialNeedsProgram` (BIT)
- `SpecialNeedsProgramDescription` (VARCHAR(1000))
- `IsEverExpelledFromSchool` (BIT)
- `DailyElectronicDevicesUsageTime` (VARCHAR(100))
- `ProgramsWatchedOrGamesPlayedName` (VARCHAR(500))
- Audit fields

**Relationships:**
- One-to-One with `StudentAdmissionBasicInfo` (via `AdmissionID`)

---

#### **StudentAdmissionChildEducationHistory** (Multiple Records)
**Purpose:** Stores previous school/education history (one record per school attended).

**Key Columns:**
- `StudentAdmissionChildEducationHistoryID` (INT, IDENTITY, PK)
- `AdmissionID` (INT, FK)
- `InquiryNo` (INT)
- `FromGrade` (VARCHAR(50)) - e.g., "Grade 2"
- `ToGrade` (VARCHAR(50)) - e.g., "Grade 3"
- `SchoolName` (VARCHAR(300))
- `BoardName` (VARCHAR(100)) - e.g., "CBSE", "State Board"
- `City` (VARCHAR(100))
- Audit fields

**Relationships:**
- Many-to-One with `StudentAdmissionBasicInfo` (via `AdmissionID`)

---

#### **StudentAdmissionSiblingDetails** (Multiple Records)
**Purpose:** Stores information about siblings already enrolled in the school.

**Key Columns:**
- `StudentAdmissionSiblingDetailsID` (INT, IDENTITY, PK)
- `AdmissionID` (INT, FK)
- `InquiryNo` (INT)
- `SiblingName` (VARCHAR(200)) - Full name of sibling
- Audit fields

**Relationships:**
- Many-to-One with `StudentAdmissionBasicInfo` (via `AdmissionID`)

**Note:** For reporting, we typically show the first sibling name or concatenate multiple siblings.

---

#### **StudentAdmissionLanguageDtl**
**Purpose:** Stores language preferences and proficiency information.

**Key Columns:**
- `StudentAdmissionLanguageDtlID` (INT, IDENTITY, PK)
- `AdmissionID` (INT, FK)
- `InquiryNo` (INT)
- `PrimaryLangatHome` (VARCHAR(75))
- `OtherLangChildKnow` (VARCHAR(500))
- `IsChildFluentInEnglish` (BIT)
- `ChildStudyLangPreferance` (VARCHAR(75))
- `LangPreferanceWithSchool` (VARCHAR(75))
- `IsChildHaveReplacedLang` (BIT)
- `RepalcedLangOfChild` (VARCHAR(75))
- Audit fields

**Relationships:**
- One-to-One with `StudentAdmissionBasicInfo` (via `AdmissionID`)

**Gujarati Level Selection Derivation:**
- This field is not directly stored. It may be derived from `LangPreferanceWithSchool` or `ChildStudyLangPreferance` if it contains "Gujarati" information, or left as empty string if not available.

---

#### **StudentAdmissionAdditionalInfo**
**Purpose:** Stores additional emergency contacts, parenting philosophy, and admission reasons.

**Key Columns:**
- `StudentAdmissionAdditionalInfoID` (INT, IDENTITY, PK)
- `AdmissionID` (INT, FK)
- `InquiryNo` (INT)
- `EmergencyContact1FirstName`, `EmergencyContact1LastName`, `EmergencyContact1MobileNo`, `EmergencyContact1Relationship` (VARCHAR)
- `EmergencyContact2FirstName`, `EmergencyContact2LastName`, `EmergencyContact2MobileNo`, `EmergencyContact2Relationship` (VARCHAR)
- `IsMedicalEmergencyAuthorized` (BIT)
- `TimeSpentWithChildFather` (VARCHAR(1000))
- `TimeSpentWithChildMother` (VARCHAR(1000))
- `ParentingBeliefAndPhilosophy` (VARCHAR(1000))
- `ReasonsForAdmission` (VARCHAR(1000))
- Audit fields

**Relationships:**
- One-to-One with `StudentAdmissionBasicInfo` (via `AdmissionID`)

---

#### **StudentAdmissionDocuments**
**Purpose:** Stores uploaded document information (Aadhar cards, certificates, etc.).

**Key Columns:**
- `StudentAdmissionDocumentsID` (INT, IDENTITY, PK)
- `AdmissionID` (INT, FK)
- `InquiryNo` (INT)
- `DocumentName` (VARCHAR(500)) - e.g., "Father Aadhar Card", "Birth Certificate"
- `OtherDocumentDescription` (VARCHAR(1000))
- `DocumentFilePath` (VARCHAR(500)) - File storage path
- Audit fields

**Relationships:**
- Many-to-One with `StudentAdmissionBasicInfo` (via `AdmissionID`)

**Father/Mother Aadhar Card No Derivation:**
- These may be stored in `StudentAdmissionDocuments` table with `DocumentName` = 'Father Aadhar Card' or 'Mother Aadhar Card'
- However, the actual Aadhar number is NOT stored as a separate column - only the file path
- **For reporting, we return empty string '' as these are not directly queryable without parsing document names**

---

#### **StudentAdmissionInquiryStatusUpdateLog**
**Purpose:** Audit log of inquiry status changes.

**Key Columns:**
- `StudentAdmissionInquiryStatusUpdateLogID` (INT, IDENTITY, PK)
- `InquiryNo` (INT, FK)
- `InquiryStatus` (VARCHAR(25))
- `StatusUpdatedBy` (INT)
- `StatusUpdatedDateTime` (DATETIME, DEFAULT GETDATE())

**Relationships:**
- Many-to-One with `StudentAdmissionInquiryForm` (via `InquiryNo`)

---

#### **StudentAdmissionFieldSetup**
**Purpose:** Configuration table for field visibility per school (allows schools to show/hide fields).

**Key Columns:**
- `StudentAdmissionFieldSetupID` (INT, IDENTITY, PK)
- `SchoolID` (INT)
- `FieldName` (VARCHAR(300), NOT NULL)
- `GroupName` (VARCHAR(300))
- `IsVisible` (BIT, DEFAULT 1, NOT NULL)
- `PageName` (VARCHAR(200)) - e.g., "StudentAdmissionBasicInfo", "StudentAdmissionParentInfo"
- Audit fields

**Relationships:**
- Many-to-One with `SchoolMaster` (via `SchoolID`)

---

### 1.2 Supporting Tables (Referenced in SPs)

#### **AcademicYear**
- `AcademicYearID` (INT, PK)
- `AcademicYear` (VARCHAR) - e.g., "2024-25"

#### **Grade**
- `GradeID` (INT, PK)
- `GradeName` (VARCHAR) - e.g., "Grade 1", "Grade 2"
- `ProgramID` (INT, FK → Program)

#### **Program**
- `ProgramID` (INT, PK)
- `ProgramName` (VARCHAR) - e.g., "Primary", "Secondary"

#### **BoardMaster**
- `BoardID` (INT, PK)
- `BoardName` (VARCHAR) - e.g., "CBSE", "State Board"

#### **CareerMaster**
- `CareerID` (INT, PK)
- `CareerName` (VARCHAR)
- `MasterCareerID` (INT) - 0 for Cluster, >0 for Pathway

#### **SchoolMaster**
- `SchoolID` (INT, PK)
- `SchoolName` (VARCHAR)
- `SchoolDBName` (VARCHAR) - Tenant database name

---

## 2. DATA FLOW DIAGRAM (Text-Based)

```
┌─────────────────────────────────────────────────────────────────┐
│                    INQUIRY CREATION WORKFLOW                     │
└─────────────────────────────────────────────────────────────────┘

STEP 1: INQUIRY CREATION
┌─────────────────────┐
│  UI Form Submission │
│  (Parent/Guardian)  │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────────────────────────────┐
│  SP_UpsertStudentAdmissionInquiry           │
│  - Creates record in StudentAdmissionInquiryForm │
│  - Auto-calculates InquiryCategory          │
│  - Auto-calculates HighestInquiryStatus     │
│  - Returns InquiryNo (IDENTITY)            │
└─────────────────────────────────────────────┘
           │
           ▼
┌─────────────────────────────────────────────┐
│  StudentAdmissionInquiryForm                 │
│  - InquiryNo (PK)                           │
│  - InquiryDate                              │
│  - Basic student/parent info                │
│  - AdmissionFormSubmittedSteps = 0        │
└─────────────────────────────────────────────┘

STEP 2: ADMISSION FORM - BASIC INFO (Step 1)
┌─────────────────────┐
│  UI: Basic Details  │
│  Form Submission    │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────────────────────────────┐
│  SP_UpsertStudentAdmissionBasicInfo         │
│  - Input: InquiryNoMD5 (hashed InquiryNo)  │
│  - Creates/Updates StudentAdmissionBasicInfo│
│  - Generates AdmissionID (IDENTITY)         │
│  - Updates InquiryForm.AdmissionID          │
│  - Sets AdmissionFormSubmittedSteps = 1     │
└─────────────────────────────────────────────┘
           │
           ▼
┌─────────────────────────────────────────────┐
│  StudentAdmissionBasicInfo                   │
│  - AdmissionID (PK)                        │
│  - InquiryNo (FK)                           │
│  - StudentUID (FSK ID)                      │
│  - Personal details, addresses              │
└─────────────────────────────────────────────┘

STEP 3: ADMISSION FORM - PARENT INFO (Step 2)
┌─────────────────────┐
│  UI: Parent Details │
│  Form Submission    │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────────────────────────────┐
│  SP_UpsertStudentAdmissionParentInfo         │
│  - Input: AdmissionID                       │
│  - Creates/Updates StudentAdmissionParentInfo│
│  - Sets AdmissionFormSubmittedSteps = 2     │
└─────────────────────────────────────────────┘
           │
           ▼
┌─────────────────────────────────────────────┐
│  StudentAdmissionParentInfo                  │
│  - AdmissionParentInfoID (PK)              │
│  - AdmissionID (FK)                        │
│  - Father/Mother/Guardian details           │
└─────────────────────────────────────────────┘

STEP 4: ADMISSION FORM - HEALTH INFO (Step 3)
┌─────────────────────┐
│  UI: Health Details  │
│  Form Submission    │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────────────────────────────┐
│  SP_UpsertStudentAdmissionChildHealthDetails │
│  - Input: AdmissionID                       │
│  - Creates/Updates ChildHealthDetails        │
│  - Sets AdmissionFormSubmittedSteps = 3     │
└─────────────────────────────────────────────┘
           │
           ▼
┌─────────────────────────────────────────────┐
│  StudentAdmissionChildHealthDetails          │
│  - AdmissionID (FK)                        │
│  - Health, medical, developmental info      │
└─────────────────────────────────────────────┘

STEP 5: ADDITIONAL DATA (Optional Steps)
┌─────────────────────────────────────────────┐
│  SP_UpsertStudentAdmissionChildEducationDetails│
│  - Multiple records per AdmissionID         │
│  - Previous school history                  │
└─────────────────────────────────────────────┘
           │
┌─────────────────────────────────────────────┐
│  SP_UpsertStudentAdmissionSiblingDetails     │
│  - Multiple records per AdmissionID         │
│  - Sibling information                     │
└─────────────────────────────────────────────┘

STEP 6: INQUIRY STATUS UPDATES
┌─────────────────────────────────────────────┐
│  Various Update SPs:                        │
│  - SP_UpdateEFTDataInStudentAdmissionInquiry│
│  - SP_UpdateAdmissionFromTakenDataIn...     │
│  - Direct updates to InquiryForm           │
└─────────────────────────────────────────────┘
           │
           ▼
┌─────────────────────────────────────────────┐
│  StudentAdmissionInquiryForm                 │
│  - IsEFTAttended, IsAdmissionFormTaken, etc.│
│  - InquiryStatus updates                    │
│  - Observation/Parent Interaction flags    │
└─────────────────────────────────────────────┘

STEP 7: REPORT GENERATION
┌─────────────────────────────────────────────┐
│  Report Stored Procedures:                  │
│  - SP_Report_GetInquiryBasicDetails         │
│  - SP_Report_GetInquiryParentInformation    │
│  - SP_Report_GetInquiryComprehensiveData    │
└─────────────────────────────────────────────┘
           │
           ▼
┌─────────────────────────────────────────────┐
│  API Layer / UI Reports                     │
│  - JSON/Excel Export                        │
└─────────────────────────────────────────────┘
```

---

## 3. KEY RELATIONSHIPS & DEPENDENCIES

### 3.1 Primary Keys & Foreign Keys

```
StudentAdmissionInquiryForm
  PK: InquiryNo
  FK: AdmissionID → StudentAdmissionBasicInfo.AdmissionID (nullable, set after Step 1)
  FK: SchoolID → SchoolMaster.SchoolID
  FK: AdmissionAcademicYearID → AcademicYear.AcademicYearID
  FK: AdmissionBoardID → BoardMaster.BoardID
  FK: AdmissionGradeID → Grade.GradeID
  FK: AdmissionProgramID → Program.ProgramID (via Grade)

StudentAdmissionBasicInfo
  PK: AdmissionID
  FK: InquiryNo → StudentAdmissionInquiryForm.InquiryNo
  FK: AdmissionAcademicYearID → AcademicYear.AcademicYearID
  FK: AdmissionBoardID → BoardMaster.BoardID
  FK: AdmissionProgramID → Program.ProgramID
  FK: AdmissionGradeID → Grade.GradeID

StudentAdmissionParentInfo
  PK: AdmissionParentInfoID
  FK: AdmissionID → StudentAdmissionBasicInfo.AdmissionID (NOT NULL)
  FK: FatherCareerClusterID → CareerMaster.CareerID (where MasterCareerID = 0)
  FK: FatherCareePathwayID → CareerMaster.CareerID (where MasterCareerID <> 0)
  FK: MotherCareerClusterID → CareerMaster.CareerID (where MasterCareerID = 0)
  FK: MotherCareePathwayID → CareerMaster.CareerID (where MasterCareerID <> 0)
  FK: GuardianCareerClusterID → CareerMaster.CareerID (where MasterCareerID = 0)
  FK: GuardianCareePathwayID → CareerMaster.CareerID (where MasterCareerID <> 0)

StudentAdmissionChildEducationHistory
  PK: StudentAdmissionChildEducationHistoryID
  FK: AdmissionID → StudentAdmissionBasicInfo.AdmissionID

StudentAdmissionSiblingDetails
  PK: StudentAdmissionSiblingDetailsID
  FK: AdmissionID → StudentAdmissionBasicInfo.AdmissionID

StudentAdmissionChildHealthDetails
  PK: StudentAdmissionChildHealthDetailsID
  FK: AdmissionID → StudentAdmissionBasicInfo.AdmissionID

StudentAdmissionLanguageDtl
  PK: StudentAdmissionLanguageDtlID
  FK: AdmissionID → StudentAdmissionBasicInfo.AdmissionID

StudentAdmissionAdditionalInfo
  PK: StudentAdmissionAdditionalInfoID
  FK: AdmissionID → StudentAdmissionBasicInfo.AdmissionID

StudentAdmissionDocuments
  PK: StudentAdmissionDocumentsID
  FK: AdmissionID → StudentAdmissionBasicInfo.AdmissionID
```

### 3.2 Data Dependency Chain

```
InquiryNo (IDENTITY, Auto-generated)
    ↓
StudentAdmissionInquiryForm (Created first)
    ↓
AdmissionID (IDENTITY, Auto-generated after Step 1)
    ↓
StudentAdmissionBasicInfo (Created in Step 1)
    ↓
StudentAdmissionParentInfo (Created in Step 2, requires AdmissionID)
StudentAdmissionChildHealthDetails (Created in Step 3, requires AdmissionID)
StudentAdmissionChildEducationHistory (Multiple, requires AdmissionID)
StudentAdmissionSiblingDetails (Multiple, requires AdmissionID)
StudentAdmissionLanguageDtl (Created, requires AdmissionID)
StudentAdmissionAdditionalInfo (Created, requires AdmissionID)
StudentAdmissionDocuments (Multiple, requires AdmissionID)
```

### 3.3 InquiryNo vs AdmissionID Usage

- **InquiryNo**: Used for initial inquiry tracking, before admission form is filled
- **AdmissionID**: Generated after Step 1 (Basic Info) is submitted
- **Relationship**: One InquiryNo can have zero or one AdmissionID
- **Reporting**: Use `LEFT JOIN` to handle cases where inquiry exists but admission form not yet submitted

---

## 4. FIELD MAPPING: UI → DATABASE

### 4.1 Basic Detail Report Fields

| UI Column Name | Database Source | Table.Column | Notes |
|----------------|----------------|--------------|-------|
| Year | AcademicYear.AcademicYear | AcademicYear | Via SAIF.AdmissionAcademicYearID |
| Grade | Grade.GradeName | Grade | Via SAIF.AdmissionGradeID |
| Inquiry Date | InquiryDate | StudentAdmissionInquiryForm | DATE format |
| Name | FirstName + LastName | StudentAdmissionBasicInfo OR StudentAdmissionInquiryForm | Prefer BasicInfo if exists |
| FSK ID | StudentUID | StudentAdmissionBasicInfo | Empty if not set |
| Birth Date | BirthDate | StudentAdmissionBasicInfo | DATE format |
| Sex | Gender | StudentAdmissionBasicInfo | 1=Male, 0=Female |
| Blood Group | BloodGroup | StudentAdmissionBasicInfo | |
| Emergency Mobile No | EmergencyMobileNo | StudentAdmissionBasicInfo | |
| Student Aadhar Card No | AadharCardNo | StudentAdmissionBasicInfo | |
| Student Name As Per Aadhar Card | FirstName + LastName | StudentAdmissionBasicInfo | Same as Name |
| Father Aadhar Card No | **NOT STORED** | N/A | Return '' (empty string) - May be in Documents table but not queryable |
| Mother Aadhar Card No | **NOT STORED** | N/A | Return '' (empty string) - May be in Documents table but not queryable |
| Nationality | Nationality | StudentAdmissionBasicInfo | |
| Food Option | FoodOption | StudentAdmissionBasicInfo | |
| Present Residential Address | Concatenated | StudentAdmissionBasicInfo | CurrentAddress1 + CurrentAddress2 + CurrentCity + CurrentState + CurrentPinCode |
| Permanent Residential Address | Concatenated | StudentAdmissionBasicInfo | PermanentAddress1 + PermanentAddress2 + PermanentCity + PermanentState + PermanentPinCode |
| Pick Up Zone | **NOT STORED** | N/A | Return '' (empty string) - Transport data not in admission schema |
| Pick Up Area | **NOT STORED** | N/A | Return '' (empty string) |
| Pick Up Stop Name | **NOT STORED** | N/A | Return '' (empty string) |
| Pick Up Stop Code | **NOT STORED** | N/A | Return '' (empty string) |
| Drop Off Zone | **NOT STORED** | N/A | Return '' (empty string) |
| Drop Off Area | **NOT STORED** | N/A | Return '' (empty string) |
| Drop Off Stop Name | **NOT STORED** | N/A | Return '' (empty string) |
| Drop Off Stop Code | **NOT STORED** | N/A | Return '' (empty string) |
| AS Preference1 | **NOT STORED** | N/A | Return '' (empty string) - School preference not in schema |
| AS Preference2 | **NOT STORED** | N/A | Return '' (empty string) |
| PS Preference1 | **NOT STORED** | N/A | Return '' (empty string) |
| PS Preference2 | **NOT STORED** | N/A | Return '' (empty string) |
| House T-shirt | **NOT STORED** | N/A | Return '' (empty string) - House assignment not in admission schema |
| Sibling RollNo | SiblingRollNo | StudentAdmissionInquiryForm | |
| Sibling Student Name | SiblingName | StudentAdmissionSiblingDetails | First sibling or concatenated |
| School UID | StudentUID | StudentAdmissionBasicInfo | Same as FSK ID |
| School DISE Code | SchoolDISECode | StudentAdmissionBasicInfo | |
| Is Observation Required? | IsObservationRequire | StudentAdmissionInquiryForm | 1=Yes, 0=No → 'Yes'/'No' |
| Observation Comment | ObservationComment | StudentAdmissionInquiryForm | |
| Is Observation Done? | IsObservationDone | StudentAdmissionInquiryForm | 1=Yes, 0=No → 'Yes'/'No' |
| Observation Done Comment | ObservationDoneComment | StudentAdmissionInquiryForm | |
| ObservationDoneDateTime | ObservationDoneDate | StudentAdmissionInquiryForm | DATETIME format |
| Is Parent Interaction Required? | IsParentInteractionRequire | StudentAdmissionInquiryForm | 1=Yes, 0=No → 'Yes'/'No' |
| Parent Interaction Comment | ParentInteractionComment | StudentAdmissionInquiryForm | |
| Is Parent Interaction Done? | IsParentInteractionDone | StudentAdmissionInquiryForm | 1=Yes, 0=No → 'Yes'/'No' |
| Parent Interaction Done Comment | ParentInteractionDoneComment | StudentAdmissionInquiryForm | |
| Is Conditional Admission Given? | IsConditionalAdmission | StudentAdmissionInquiryForm | 1=Yes, 0=No → 'Yes'/'No' |
| Conditional Admission Comment | ConditionalAdmissionComment | StudentAdmissionInquiryForm | |
| Is Considered For Admission? | IsConsideredForAdmission | StudentAdmissionInquiryForm | 1=Yes, 0=No → 'Yes'/'No' |
| Incharge Comment | InchargeComment | StudentAdmissionInquiryForm | |
| Incharge Comment DateTime | CreatedDateTime | StudentAdmissionInquiryForm | DATETIME format |
| Reviewer Comment | ReviewComment | StudentAdmissionInquiryForm | |
| Reviewer Comment DateTime | Updateddatetime | StudentAdmissionInquiryForm | DATETIME format |
| Inquiry Mode | InquiryType | StudentAdmissionInquiryForm | |
| Inquiry Done By | StaffNameWorkingAtFS | StudentAdmissionInquiryForm | |
| Gujarati Level Selection | **DERIVED** | StudentAdmissionLanguageDtl | From LangPreferanceWithSchool or ChildStudyLangPreferance, return '' if not available |

### 4.2 Parent Information Report Fields

| UI Column Name | Database Source | Table.Column | Notes |
|----------------|----------------|--------------|-------|
| Year | AcademicYear.AcademicYear | AcademicYear | Via SAIF.AdmissionAcademicYearID |
| Grade | Grade.GradeName | Grade | Via SAIF.AdmissionGradeID |
| Inquiry Date | InquiryDate | StudentAdmissionInquiryForm | DATE format |
| Name | FirstName + LastName | StudentAdmissionBasicInfo OR StudentAdmissionInquiryForm | Prefer BasicInfo |
| FSK ID | StudentUID | StudentAdmissionBasicInfo | |
| Father Name | FatherFirstName + FatherLastName | StudentAdmissionParentInfo | |
| Father-Mobile No | FatherMobileNo | StudentAdmissionParentInfo | |
| Father Email ID | FatherEmailID | StudentAdmissionParentInfo | |
| Father Birth Date | FatherBirthDate | StudentAdmissionParentInfo | DATE format |
| Father Qualification | FatherQualification | StudentAdmissionParentInfo | |
| Father Employment Status | **DERIVED** | StudentAdmissionParentInfo | 'Employed' if FatherOccupation IS NOT NULL AND <> '' ELSE 'Not Employed' |
| Father Employment Sector | FatherOccupationOrganization | StudentAdmissionParentInfo | |
| Father Work Specialty | FatherOccupationDtl | StudentAdmissionParentInfo | |
| Father Occupation Profile | FatherOccupation | StudentAdmissionParentInfo | |
| Father Can Offer Internship? | FatherCanOfferInternship | StudentAdmissionParentInfo | |
| Father Can Visit Workplace? | FatherCanVisitWorkplace | StudentAdmissionParentInfo | 1=Yes, 0=No → 'Yes'/'No' |
| Father Workplace Info | FatherWorkplaceInfo | StudentAdmissionParentInfo | |
| Mother Name | MotherFirstName + MotherLastName | StudentAdmissionParentInfo | |
| Mother-Mobile No | MotherMobileNo | StudentAdmissionParentInfo | |
| Mother Email ID | MotherEmailID | StudentAdmissionParentInfo | |
| Mother Birth Date | MotherBirthDate | StudentAdmissionParentInfo | DATE format |
| Mother Qualification | MotherQualification | StudentAdmissionParentInfo | |
| Mother Employment Status | **DERIVED** | StudentAdmissionParentInfo | 'Employed' if MotherOccupation IS NOT NULL AND <> '' ELSE 'Not Employed' |
| Mother Employment Sector | MotherOccupationOrganization | StudentAdmissionParentInfo | |
| Mother Work Specialty | MotherOccupationDtl | StudentAdmissionParentInfo | |
| Mother Occupation Profile | MotherOccupation | StudentAdmissionParentInfo | |
| Mother Can Offer Internship? | MotherCanOfferInternship | StudentAdmissionParentInfo | |
| Mother Can Visit Workplace? | MotherCanVisitWorkplace | StudentAdmissionParentInfo | 1=Yes, 0=No → 'Yes'/'No' |
| Mother Workplace Info | MotherWorkplaceInfo | StudentAdmissionParentInfo | |
| Guardian Name | GuardianFirstName + GuardianLastName | StudentAdmissionParentInfo | |
| Guardian-Mobile No | GuardianMobileNo | StudentAdmissionParentInfo | |
| Guardian Email ID | GuardianEmailID | StudentAdmissionParentInfo | |
| Guardian Relation with Child | GuardianRelationwithChild | StudentAdmissionParentInfo | |
| Guardian Child Living Reason | GuardianChildLivingReason | StudentAdmissionParentInfo | |
| Guardian Qualification | GuardianQualification | StudentAdmissionParentInfo | |
| Guardian Employment Status | **DERIVED** | StudentAdmissionParentInfo | 'Employed' if GuardianOccupation IS NOT NULL AND <> '' ELSE 'Not Employed' |
| Guardian Employment Sector | GuardianOccupationOrganization | StudentAdmissionParentInfo | |
| Guardian Work Specialty | GuardianOccupationDtl | StudentAdmissionParentInfo | |
| Guardian Occupation Profile | GuardianOccupation | StudentAdmissionParentInfo | |
| Guardian Can Offer Internship? | GuardianCanOfferInternship | StudentAdmissionParentInfo | |
| Guardian Can Visit Workplace? | GuardianCanVisitWorkplace | StudentAdmissionParentInfo | 1=Yes, 0=No → 'Yes'/'No' |
| Guardian Workplace Info | GuardianWorkplaceInfo | StudentAdmissionParentInfo | |
| Is Parent Divorced? | IsParentDivorced | StudentAdmissionParentInfo | 1=Yes, 0=No → 'Yes'/'No' |
| Is Child Adopted? | IsChildAdopted | StudentAdmissionParentInfo | 1=Yes, 0=No → 'Yes'/'No' |

---

## 5. EXISTING STORED PROCEDURES ANALYSIS

### 5.1 Data Retrieval SPs

#### **SP_GetStudentAdmissionBasicInfoByAdmissionID**
- **Purpose:** Get basic info by AdmissionID
- **Input:** @AdmissionID
- **Output:** Complete basic info with joins to AcademicYear, BoardMaster, Program, Grade, Staff
- **Uses:** Dynamic SQL with UNION ALL for multi-tenant support
- **Reusable:** Yes, for single record retrieval

#### **SP_GetStudentAdmissionBasicInfoByInquiryNoMD5**
- **Purpose:** Get basic info by InquiryNo (MD5 hashed)
- **Input:** @InquiryNoMD5
- **Output:** Complete basic info
- **Uses:** MD5 hash matching for security
- **Reusable:** Yes, for API calls with hashed inquiry numbers

#### **SP_GetStudentAdmissionInquiryByInquiryNo**
- **Purpose:** Get complete inquiry form data
- **Input:** @InquiryNo, @SchoolDBName, @SchoolID
- **Output:** All inquiry fields with lookups (Board, Program, Grade, Staff names)
- **Uses:** Dynamic SQL for tenant database lookups
- **Reusable:** Yes, for inquiry detail views

#### **SP_GetStudentAdmissionParentInfoByInquiryNoMD5**
- **Purpose:** Get parent info by InquiryNo (MD5)
- **Input:** @InquiryNoMD5
- **Output:** Complete parent/guardian info with CareerMaster joins
- **Reusable:** Yes, for parent detail views

#### **SP_GetStudentAdmissionChildHealthDetailsByAdmissionID**
- **Purpose:** Get health details
- **Input:** @AdmissionID
- **Output:** All health fields
- **Reusable:** Yes, for health detail views

#### **SP_GetStudentAdmissionChildEducationDetailsByAdmissionID**
- **Purpose:** Get education history
- **Input:** @AdmissionID
- **Output:** Multiple records (one per previous school)
- **Reusable:** Yes, for education history views

#### **SP_GetStudentAdmissionSiblingDetailsByAdmissionID**
- **Purpose:** Get sibling details
- **Input:** @AdmissionID
- **Output:** Multiple records (one per sibling)
- **Reusable:** Yes, for sibling views

### 5.2 Data Modification SPs

#### **SP_UpsertStudentAdmissionInquiry**
- **Purpose:** Create/Update inquiry
- **Input:** Multiple parameters for inquiry form
- **Logic:** Auto-calculates InquiryCategory and HighestInquiryStatus
- **Multi-School:** Supports comma-separated SchoolIDs, creates one inquiry per school
- **Reusable:** Yes, for inquiry creation/editing

#### **SP_UpsertStudentAdmissionBasicInfo**
- **Purpose:** Create/Update basic info (Step 1)
- **Input:** @InquiryNoMD5, all basic info fields
- **Logic:** 
  - Checks if record exists (by InquiryNoMD5)
  - If exists: UPDATE
  - If not: INSERT, then UPDATE InquiryForm.AdmissionID and set AdmissionFormSubmittedSteps = 1
  - Generates custom file name for student image
- **Reusable:** Yes, for basic info submission

#### **SP_UpsertStudentAdmissionParentInfo**
- **Purpose:** Create/Update parent info (Step 2)
- **Input:** @AdmissionID, all parent/guardian fields
- **Logic:**
  - Checks if record exists (by AdmissionID)
  - If exists: UPDATE
  - If not: INSERT, then UPDATE InquiryForm.AdmissionFormSubmittedSteps = 2
  - Handles file path renaming for divorce/adoption/family images
- **Reusable:** Yes, for parent info submission

#### **SP_UpsertStudentAdmissionChildHealthDetails**
- **Purpose:** Create/Update health details (Step 3)
- **Input:** @AdmissionID, all health fields
- **Logic:**
  - Checks if record exists (by AdmissionID)
  - If exists: UPDATE
  - If not: INSERT, then UPDATE InquiryForm.AdmissionFormSubmittedSteps = 3
- **Reusable:** Yes, for health info submission

#### **SP_UpsertStudentAdmissionChildEducationDetails**
- **Purpose:** Insert education history record
- **Input:** @AdmissionID, education details
- **Logic:** Prevents duplicates (checks all fields)
- **Reusable:** Yes, for adding education history

#### **SP_UpsertStudentAdmissionSiblingDetails**
- **Purpose:** Insert sibling record
- **Input:** @AdmissionID, sibling name
- **Logic:** Prevents duplicates (checks AdmissionID + SiblingName)
- **Reusable:** Yes, for adding siblings

### 5.3 Update SPs

#### **SP_UpdateEFTDataInStudentAdmissionInquiry**
- **Purpose:** Update EFT attendance information
- **Input:** @InquiryNo, EFT fields
- **Logic:** Sets IsEFTAttended = 1, updates EFT fields

#### **SP_UpdateAdmissionFromTakenDataInStudentAdmissionInquiry**
- **Purpose:** Update admission form taken status
- **Input:** @InquiryNo, form payment details
- **Logic:** Sets IsAdmissionFormTaken = 1, updates payment fields

### 5.4 Report SPs (Existing)

#### **SP_Report_GetInquiryBasicDetails** ✅
- **Status:** EXISTS
- **Purpose:** Basic detail report
- **Filters:** AcademicYearID, GradeID, DateRange, InquiryStatus, SchoolID, IsObservationRequired, IsParentInteractionRequired
- **Output:** All basic detail columns
- **Notes:** Has placeholders for transport, preferences, house t-shirt, father/mother Aadhar

#### **SP_Report_GetInquiryParentInformation** ✅
- **Status:** EXISTS
- **Purpose:** Parent information report
- **Filters:** AcademicYearID, GradeID, DateRange, InquiryStatus, SchoolID, IsParentDivorced, IsChildAdopted, IsParentLocalGuardian
- **Output:** All parent/guardian columns
- **Notes:** Includes employment status derivation

#### **SP_Report_GetInquiryComprehensiveData** ✅
- **Status:** EXISTS
- **Purpose:** Combined report (80% overlap with Basic + Parent)
- **Filters:** AcademicYearID, GradeID, DateRange, InquiryStatus, SchoolID
- **Output:** Combined dataset
- **Notes:** Includes EFT, admission form, post-admission fields

---

## 6. STORED PROCEDURE REQUIREMENTS & SPECIFICATIONS

### 6.1 SP_Report_GetInquiryBasicDetails

**Required Columns (Exact Order):**
1. Year
2. Grade
3. Inquiry Date
4. Name
5. FSK ID
6. Birth Date
7. Sex
8. Blood Group
9. Emergency Mobile No
10. Student Aadhar Card No
11. Student Name As Per Aadhar Card
12. Father Aadhar Card No ('' - not stored)
13. Mother Aadhar Card No ('' - not stored)
14. Nationality
15. Food Option
16. Present Residential Address
17. Permanent Residential Address
18. Pick Up Zone ('' - not stored)
19. Pick Up Area ('' - not stored)
20. Pick Up Stop Name ('' - not stored)
21. Pick Up Stop Code ('' - not stored)
22. Drop Off Zone ('' - not stored)
23. Drop Off Area ('' - not stored)
24. Drop Off Stop Name ('' - not stored)
25. Drop Off Stop Code ('' - not stored)
26. AS Preference1 ('' - not stored)
27. AS Preference2 ('' - not stored)
28. PS Preference1 ('' - not stored)
29. PS Preference2 ('' - not stored)
30. House T-shirt ('' - not stored)
31. Sibling RollNo
32. Sibling Student Name
33. School UID
34. School DISE Code
35. Is Observation Required?
36. Observation Comment
37. Is Observation Done?
38. Observation Done Comment
39. ObservationDoneDateTime
40. Is Parent Interaction Required?
41. Parent Interaction Comment
42. Is Parent Interaction Done?
43. Parent Interaction Done Comment
44. Is Conditional Admission Given?
45. Conditional Admission Comment
46. Is Considered For Admission?
47. Incharge Comment
48. Incharge Comment DateTime
49. Reviewer Comment
50. Reviewer Comment DateTime
51. Inquiry Mode
52. Inquiry Done By
53. Gujarati Level Selection ('' or derived from LanguageDtl)

**Input Parameters:**
- @AcademicYearID INT = NULL
- @GradeID INT = NULL
- @FromInquiryDate DATE = NULL
- @ToInquiryDate DATE = NULL
- @InquiryStatus VARCHAR(50) = NULL
- @SchoolID INT = NULL
- @IsObservationRequired BIT = NULL
- @IsParentInteractionRequired BIT = NULL

**Output:**
- Result Set 1: Report data (all 53 columns)
- Result Set 2: Status message (IsSuccess, Message)

---

### 6.2 SP_Report_GetInquiryParentInformation

**Required Columns (Exact Order):**
1. Year
2. Grade
3. Inquiry Date
4. Name
5. FSK ID
6. Father Name
7. Father-Mobile No
8. Father Email ID
9. Father Birth Date
10. Father Qualification
11. Father Employment Status (DERIVED)
12. Father Employment Sector
13. Father Work Specialty
14. Father Occupation Profile
15. Father Can Offer Internship?
16. Father Can Visit Workplace?
17. Father Workplace Info
18. Mother Name
19. Mother-Mobile No
20. Mother Email ID
21. Mother Birth Date
22. Mother Qualification
23. Mother Employment Status (DERIVED)
24. Mother Employment Sector
25. Mother Work Specialty
26. Mother Occupation Profile
27. Mother Can Offer Internship?
28. Mother Can Visit Workplace?
29. Mother Workplace Info
30. Guardian Name
31. Guardian-Mobile No
32. Guardian Email ID
33. Guardian Relation with Child
34. Guardian Child Living Reason
35. Guardian Qualification
36. Guardian Employment Status (DERIVED)
37. Guardian Employment Sector
38. Guardian Work Specialty
39. Guardian Occupation Profile
40. Guardian Can Offer Internship?
41. Guardian Can Visit Workplace?
42. Guardian Workplace Info
43. Is Parent Divorced?
44. Is Child Adopted?

**Input Parameters:**
- @AcademicYearID INT = NULL
- @GradeID INT = NULL
- @FromInquiryDate DATE = NULL
- @ToInquiryDate DATE = NULL
- @InquiryStatus VARCHAR(50) = NULL
- @SchoolID INT = NULL
- @IsParentDivorced BIT = NULL
- @IsChildAdopted BIT = NULL
- @IsParentLocalGuardian BIT = NULL

**Output:**
- Result Set 1: Report data (all 44 columns)
- Result Set 2: Status message (IsSuccess, Message)

**Filter Logic:**
- Only include records where `SAPI.AdmissionParentInfoID IS NOT NULL` (parent info exists)

---

### 6.3 SP_Report_GetInquiryComprehensiveData

**Purpose:** Combined report with 80% field overlap from Basic + Parent reports

**Includes:**
- All Basic Detail fields (except transport, preferences, house t-shirt)
- All Parent Information fields
- Additional: EFT info, Admission Form info, Post-Admission info

**Input Parameters:**
- @AcademicYearID INT = NULL
- @GradeID INT = NULL
- @FromInquiryDate DATE = NULL
- @ToInquiryDate DATE = NULL
- @InquiryStatus VARCHAR(50) = NULL
- @SchoolID INT = NULL

**Output:**
- Result Set 1: Comprehensive report data
- Result Set 2: Status message

---

## 7. MISSING FIELDS & PLACEHOLDERS

### 7.1 Fields Not in Database Schema

The following fields are shown in UI but not stored in the admission schema:

1. **Transport Fields:**
   - Pick Up Zone, Pick Up Area, Pick Up Stop Name, Pick Up Stop Code
   - Drop Off Zone, Drop Off Area, Drop Off Stop Name, Drop Off Stop Code
   - **Action:** Return empty string '' in all SPs
   - **Future:** May need separate Transport table or integration with transport module

2. **School Preferences:**
   - AS Preference1, AS Preference2
   - PS Preference1, PS Preference2
   - **Action:** Return empty string '' in all SPs
   - **Future:** May need SchoolPreference table

3. **House T-shirt:**
   - House assignment information
   - **Action:** Return empty string '' in all SPs
   - **Future:** May need HouseMaster table or integration with student management

4. **Father/Mother Aadhar Card No:**
   - **Current:** Stored as document files in StudentAdmissionDocuments, but Aadhar number not queryable
   - **Action:** Return empty string '' in all SPs
   - **Future:** May need to add columns to StudentAdmissionParentInfo or parse from documents

5. **Gujarati Level Selection:**
   - **Current:** May be derivable from StudentAdmissionLanguageDtl.LangPreferanceWithSchool or ChildStudyLangPreferance
   - **Action:** Attempt to derive, return '' if not available
   - **Future:** May need explicit GujaratiLevel field

---

## 8. BEST PRACTICES & OPTIMIZATION

### 8.1 Query Optimization

1. **Use CTEs (Common Table Expressions):** For complex queries, improves readability
2. **LEFT JOINs:** Handle cases where admission form not yet submitted
3. **ISNULL/COALESCE:** Handle NULL values gracefully
4. **Index Suggestions:**
   - `StudentAdmissionInquiryForm`: Index on (SchoolID, AdmissionAcademicYearID, AdmissionGradeID, InquiryDate)
   - `StudentAdmissionBasicInfo`: Index on (InquiryNo), Index on (AdmissionID)
   - `StudentAdmissionParentInfo`: Index on (AdmissionID)
   - `StudentAdmissionInquiryForm`: Index on (IsObservationRequire, IsParentInteractionRequire, InquiryStatus)

### 8.2 Data Type Conversions

- **Dates:** Use `CONVERT(VARCHAR(10), DateColumn, 120)` for DATE → 'YYYY-MM-DD'
- **DateTimes:** Use `CONVERT(VARCHAR(19), DateTimeColumn, 120)` for DATETIME → 'YYYY-MM-DD HH:MI:SS'
- **BIT to Yes/No:** Use `CASE WHEN BitColumn = 1 THEN 'Yes' ELSE 'No' END`

### 8.3 NULL Handling

- Use `ISNULL(Column, '')` for VARCHAR fields
- Use `ISNULL(Column, 0)` for numeric fields
- Use `COALESCE(Column1, Column2, '')` for fallback values

### 8.4 String Concatenation

- Use `ISNULL(Column1, '') + ' ' + ISNULL(Column2, '')` for names
- Use conditional concatenation for addresses: `ISNULL(Address1, '') + CASE WHEN Address2 IS NOT NULL THEN ', ' + Address2 ELSE '' END`

---

## 9. API CONSUMPTION NOTES

### 9.1 Response Format

Each SP returns:
- **Result Set 1:** Report data (all columns as specified)
- **Result Set 2:** Status message with IsSuccess (1/0) and Message (VARCHAR)

### 9.2 Column Naming

- Column names use brackets: `[Column Name]`
- API layer should convert to camelCase or snake_case as needed
- Example: `[FSK ID]` → `fskId` or `fsk_id`

### 9.3 Date Formats

- Dates returned as VARCHAR in 'YYYY-MM-DD' format
- DateTimes returned as VARCHAR in 'YYYY-MM-DD HH:MI:SS' format
- API layer can parse and format as needed for frontend

### 9.4 Empty String Handling

- Fields returning '' (empty string) indicate data not available in schema
- API layer should handle these as NULL or empty string based on frontend requirements

### 9.5 Filtering

- All filter parameters are optional (NULL = no filter)
- Date ranges: If @FromInquiryDate IS NULL, use '1900-01-01'; If @ToInquiryDate IS NULL, use '2999-12-31'
- BIT filters: NULL = all records, 1 = Yes only, 0 = No only

---

## 10. TESTING & VALIDATION

### 10.1 Test Scenarios

1. **Basic Detail Report:**
   - Test with all filters NULL (all records)
   - Test with AcademicYearID filter
   - Test with GradeID filter
   - Test with date range
   - Test with IsObservationRequired = 1
   - Test with IsParentInteractionRequired = 1
   - Test with SchoolID filter

2. **Parent Information Report:**
   - Test with all filters NULL
   - Test with IsParentDivorced = 1
   - Test with IsChildAdopted = 1
   - Test with IsParentLocalGuardian = 1
   - Verify only records with parent info are returned

3. **Comprehensive Data Report:**
   - Test with all filters NULL
   - Verify all combined fields are present
   - Verify no duplicate columns

### 10.2 Sample EXEC Statements

```sql
-- Basic Detail Report
EXEC SP_Report_GetInquiryBasicDetails 
    @AcademicYearID = 1, 
    @GradeID = NULL, 
    @FromInquiryDate = '2024-01-01', 
    @ToInquiryDate = '2024-12-31',
    @InquiryStatus = NULL,
    @SchoolID = 1,
    @IsObservationRequired = NULL,
    @IsParentInteractionRequired = NULL;

-- Parent Information Report
EXEC SP_Report_GetInquiryParentInformation 
    @AcademicYearID = 1, 
    @GradeID = NULL, 
    @FromInquiryDate = '2024-01-01', 
    @ToInquiryDate = '2024-12-31',
    @InquiryStatus = NULL,
    @SchoolID = 1,
    @IsParentDivorced = NULL,
    @IsChildAdopted = NULL,
    @IsParentLocalGuardian = NULL;

-- Comprehensive Data Report
EXEC SP_Report_GetInquiryComprehensiveData 
    @AcademicYearID = 1, 
    @GradeID = NULL, 
    @FromInquiryDate = '2024-01-01', 
    @ToInquiryDate = '2024-12-31',
    @InquiryStatus = NULL,
    @SchoolID = 1;
```

---

## 11. INDEX RECOMMENDATIONS

### 11.1 StudentAdmissionInquiryForm

```sql
-- Composite index for common report filters
CREATE NONCLUSTERED INDEX IX_StudentAdmissionInquiryForm_ReportFilters
ON StudentAdmissionInquiryForm (SchoolID, AdmissionAcademicYearID, AdmissionGradeID, InquiryDate)
INCLUDE (InquiryNo, AdmissionID, InquiryStatus, IsObservationRequire, IsParentInteractionRequire);

-- Index for status filtering
CREATE NONCLUSTERED INDEX IX_StudentAdmissionInquiryForm_Status
ON StudentAdmissionInquiryForm (InquiryStatus, IsObservationRequire, IsParentInteractionRequire)
INCLUDE (InquiryNo, AdmissionID, InquiryDate);
```

### 11.2 StudentAdmissionBasicInfo

```sql
-- Index for InquiryNo lookups
CREATE NONCLUSTERED INDEX IX_StudentAdmissionBasicInfo_InquiryNo
ON StudentAdmissionBasicInfo (InquiryNo)
INCLUDE (AdmissionID, FirstName, LastName, StudentUID);

-- Index for AdmissionID (already PK, but ensure clustered)
-- Already exists as PRIMARY KEY CLUSTERED
```

### 11.3 StudentAdmissionParentInfo

```sql
-- Index for AdmissionID lookups
CREATE NONCLUSTERED INDEX IX_StudentAdmissionParentInfo_AdmissionID
ON StudentAdmissionParentInfo (AdmissionID)
INCLUDE (FatherFirstName, FatherLastName, MotherFirstName, MotherLastName, IsParentDivorced, IsChildAdopted);
```

### 11.4 StudentAdmissionSiblingDetails

```sql
-- Index for AdmissionID lookups
CREATE NONCLUSTERED INDEX IX_StudentAdmissionSiblingDetails_AdmissionID
ON StudentAdmissionSiblingDetails (AdmissionID)
INCLUDE (SiblingName);
```

---

## 12. CONCLUSION

The existing stored procedures (`SP_Report_GetInquiryBasicDetails`, `SP_Report_GetInquiryParentInformation`, `SP_Report_GetInquiryComprehensiveData`) are well-structured and cover the required functionality. They:

✅ Use CTEs for readability  
✅ Handle NULL values gracefully  
✅ Support comprehensive filtering  
✅ Return data in the correct column order  
✅ Include proper JOINs with AcademicYear and Grade  
✅ Derive employment status correctly  
✅ Return empty strings for fields not in schema  

**Recommendations:**
1. The existing SPs are production-ready and match the requirements
2. No changes needed unless new fields are added to the schema
3. Consider adding indexes as specified in Section 11
4. Document the placeholder fields (transport, preferences, house t-shirt) for future enhancement

---

**Document Version:** 1.0  
**Last Updated:** 12-Dec-2025  
**Author:** Lavesh Paryani

