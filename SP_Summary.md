# 📋 STORED PROCEDURES SUMMARY

**Date Created:** 12-Dec-2025  
**Database:** SchoolERPAdminDB  
**Author:** Lavesh Paryani

---

## Overview

Three optimized stored procedures have been created to provide comprehensive reporting on the Inquiry Module. All SPs use **multi-table JOINs** to combine student inquiry data, basic info, parent information, and academic year lookups.

| SP Name | Purpose | Output Columns | Primary Join Strategy | Use Case |
|---------|---------|-----------------|----------------------|----------|
| SP_Report_GetInquiryBasicDetails | Student inquiry roster with personal info | 44 columns | InquiryForm → BasicInfo (LEFT) → ParentInfo (LEFT) → AcademicYear (LEFT) | Daily inquiry tracking, admission roster |
| SP_Report_GetInquiryParentInformation | Parent & guardian profile data | 21 columns | InquiryForm → BasicInfo (LEFT) → ParentInfo (INNER) → AcademicYear (LEFT) | Parent engagement, career partnerships |
| SP_Report_GetInquiryComprehensiveData | All-in-one unified report | 55+ columns | InquiryForm → BasicInfo (LEFT) → ParentInfo (LEFT) → AcademicYear (LEFT) | Detailed case analysis, Excel export |

---

## 1️⃣ SP_Report_GetInquiryBasicDetails

### Purpose
Provides a complete roster of student inquiries with personal information, tracking status, observation/interaction records, and admission decisions.

### Input Parameters

```sql
@AcademicYearID INT = NULL
```
Filters by Academic Year ID. NULL = all years.

```sql
@GradeID INT = NULL
```
Filters by Admission Grade ID. NULL = all grades.

```sql
@FromInquiryDate DATE = NULL
```
Start date for inquiry date range. NULL = no limit.

```sql
@ToInquiryDate DATE = NULL
```
End date for inquiry date range. NULL = no limit.

```sql
@InquiryStatus VARCHAR(50) = NULL
```
Filters by inquiry status (e.g., 'Registered', 'Processed'). NULL = all statuses.

```sql
@SchoolID INT = NULL
```
Filters by school branch. NULL = all schools.

```sql
@IsObservationRequired BIT = 0
```
If 1, only returns inquiries requiring observation. Default 0 = all inquiries.

```sql
@IsParentInteractionRequired BIT = 0
```
If 1, only returns inquiries requiring parent interaction. Default 0 = all inquiries.

### Output Columns (44 Total)

#### Academic & Inquiry Info
- **AcademicYearID** - Academic year identifier
- **GradeID** - Grade/Class ID
- **InquiryDate** - Date inquiry was created (YYYY-MM-DD)

#### Student Personal Info
- **StudentName** - Full name (FirstName + MiddleName + LastName)
- **FSKAdmissionID** - Admission master record ID
- **BirthDate** - Date of birth (YYYY-MM-DD)
- **Gender** - 'Male', 'Female', or 'Not Specified'
- **CurrentSchool** - School student is currently studying at

#### Sibling Information
- **HasSibling** - 'Yes' or 'No'
- **SiblingRollNo** - Roll number if sibling is enrolled

#### Parent Employment
- **IsParentWorkingAtFS** - 'Yes' or 'No' (if parent is staff member)
- **StaffName** - Name of staff member (if applicable)
- **IsParentGovtOfficer** - 'Yes' or 'No'
- **GovtDesignation** - Government officer designation (if applicable)

#### Inquiry Processing
- **InquiryCategory** - Type of inquiry
- **InquiryStatus** - Current status
- **InquiryComment** - Comments from inquiry initiator

#### Observation Tracking
- **ObservationRequired** - 'Yes' or 'No'
- **ObservationDone** - 'Yes' or 'No'
- **ObservationDate** - Date observation was completed
- **ObservationComment** - Observation notes

#### Parent Interaction Tracking
- **ParentInteractionRequired** - 'Yes' or 'No'
- **ParentInteractionDone** - 'Yes' or 'No'
- **ParentInteractionDate** - Date interaction occurred
- **ParentInteractionComment** - Interaction notes

#### Admission Decision
- **ConsideredForAdmission** - 'Yes' or 'No'
- **ConditionalAdmission** - 'Yes' or 'No'
- **AdmissionComment** - Admission decision notes

#### Post-Admission
- **StudentID** - Student ID (if admitted)
- **RollNumber** - Roll number (if admitted)
- **AdmissionGrantedDate** - Date admission was granted
- **DateOfJoin** - Student joining date

#### Audit Trail
- **CreatedBy** - User ID who created record
- **CreatedDateTime** - Creation timestamp (YYYY-MM-DD HH:MM:SS)
- **UpdatedBy** - User ID who last updated
- **UpdatedDateTime** - Last update timestamp

### Example Usage

```sql
-- Get all inquiries from Jan 2025
EXEC SP_Report_GetInquiryBasicDetails
    @FromInquiryDate = '2025-01-01',
    @ToInquiryDate = '2025-01-31';

-- Get only Grade 4 inquiries that require observation
EXEC SP_Report_GetInquiryBasicDetails
    @GradeID = 4,
    @IsObservationRequired = 1;

-- Get all pending inquiries for School 5
EXEC SP_Report_GetInquiryBasicDetails
    @SchoolID = 5,
    @InquiryStatus = 'Pending';
```

### Data Source
- **Primary Table:** StudentAdmissionInquiryForm

### Data Source
- **Primary Table:** StudentAdmissionInquiryForm (transaction records)
- **Joined Tables:** StudentAdmissionBasicInfo (student master), StudentAdmissionParentInfo (parent details), AcademicYear (labels)
- **Join Type:** LEFT JOINs (preserves inquiries without BasicInfo/ParentInfo)
- **Join Conditions:**
  - BasicInfo: `SAIF.InquiryNo = SABI.InquiryNo OR SAIF.AdmissionID = SABI.AdmissionID`
  - ParentInfo: `COALESCE(SABI.AdmissionID, SAIF.AdmissionID) = SAPI.AdmissionID`
  - AcademicYear: `COALESCE(SABI.AdmissionAcademicYearID, SAIF.AdmissionAcademicYearID) = AY.AcademicYearID`

### Output Format
- **Order By:** InquiryDate DESC (most recent first)
- **Result Type:** Flat table, API-ready JSON conversion
- **Max Rows:** 114 (current inquiry count)

---

## 2️⃣ SP_Report_GetInquiryParentInformation

### Purpose
Extracts parent and guardian information for parent engagement programs, career partnership identification, and parent communication.

### Input Parameters

```sql
@AcademicYearID INT = NULL
@GradeID INT = NULL
@FromInquiryDate DATE = NULL
@ToInquiryDate DATE = NULL
@InquiryStatus VARCHAR(50) = NULL
@SchoolID INT = NULL
@IsParentDivorced BIT = 0
@IsChildAdopted BIT = 0
@IsParentLocalGuardian BIT = 0
```

All parameters are optional (NULL = no filter). Last 3 parameters are for future expansion when parent info table is integrated.

### Output Columns (21 Total)

#### Basic Inquiry Info
- **AcademicYearID** - Academic year
- **GradeID** - Grade/Class
- **InquiryDate** - Inquiry date
- **StudentName** - Student full name
- **FSKAdmissionID** - Admission ID

#### Father Information
- **FatherName** - Father's full name
- **FatherMobile** - Father's mobile number
- **FatherEmail** - Father's email address

#### Mother Information
- **MotherName** - Mother's full name
- **MotherMobile** - Mother's mobile number
- **MotherEmail** - Mother's email address

#### Government Officer Status
- **IsParentGovtOfficer** - 'Yes' or 'No'
- **GovtOfficerParent** - Which parent (Father/Mother) is officer
- **GovtDesignation** - Government designation

#### Parent Employment at School
- **IsParentStaffMember** - 'Yes' or 'No' (if parent works at school)
- **StaffName** - Name of staff member
- **CurrentSchool** - Student's current school

#### Inquiry Status
- **InquiryStatus** - Current inquiry status

#### Audit Trail
- **CreatedBy** - User ID
- **CreatedDateTime** - Creation time
- **UpdatedBy** - User ID
- **UpdatedDateTime** - Update time

### Example Usage

```sql
-- Get parent info for all inquiries
EXEC SP_Report_GetInquiryParentInformation;

-- Get parent info for Grade 5 students in 2025
EXEC SP_Report_GetInquiryParentInformation
    @AcademicYearID = 1,
    @GradeID = 5;

-- Get parent info for government officer parents
EXEC SP_Report_GetInquiryParentInformation
    @InquiryStatus = 'Registered';
```

### Key Logic
- **Join Strategy:** LEFT JOIN BasicInfo + INNER JOIN ParentInfo (ensures parent data exists)
- **Auto-filters:** Only returns inquiries that have matching ParentInfo records
- **Handles NULL:** Empty strings returned for missing parent data
- **Parent Names:** Concatenated from FirstName + LastName with proper spacing
- **COALESCE Fallback:** Uses BasicInfo AdmissionID first, falls back to InquiryForm AdmissionID for join

### Data Source
- **Primary Table:** StudentAdmissionInquiryForm
- **Joined Tables:** StudentAdmissionBasicInfo (LEFT), StudentAdmissionParentInfo (INNER - parent data required), AcademicYear (LEFT)
- **Join Type:** INNER JOIN on ParentInfo ensures only inquiries with parent details are returned
- **Note:** INNER JOIN on ParentInfo filters to records with parent/guardian information

### Output Format
- **Order By:** InquiryDate DESC
- **Result Type:** Flat table, API-ready
- **Row Filter:** Only inquiries with parent info (automatic via INNER JOIN on ParentInfo)

---

## 3️⃣ SP_Report_GetInquiryComprehensiveData

### Purpose
Unified all-in-one report combining student, parent, inquiry, and process data for detailed case analysis and decision support.

### Input Parameters

```sql
@AcademicYearID INT = NULL
@GradeID INT = NULL
@FromInquiryDate DATE = NULL
@ToInquiryDate DATE = NULL
@InquiryStatus VARCHAR(50) = NULL
@SchoolID INT = NULL
```

All optional parameters. No data filtering restrictions - returns all inquiries by default.

### Output Columns (55+ Total)

Organized in logical sections:

#### Academic & Inquiry Info
- AcademicYearID, GradeID, InquiryDate

#### Student Personal Information
- StudentFullName, FSKAdmissionID, BirthDate, Gender, CurrentSchool, CurrentSchoolCity

#### Sibling Information
- HasSibling, SiblingRollNo

#### Parent Information (Father)
- FatherName, FatherMobile, FatherEmail

#### Parent Information (Mother)
- MotherName, MotherMobile, MotherEmail

#### Government Officer Status
- IsParentGovtOfficer, GovtOfficerParent, GovtDesignation

#### Parent Employment at School
- IsParentStaffMember, StaffName

#### Inquiry Processing
- InquiryCategory, InquiryStatus, InquiryComment, InchargeComment

#### Observation Tracking
- ObservationRequired, ObservationDone, ObservationDate, ObservationComment

#### Parent Interaction Tracking
- ParentInteractionRequired, ParentInteractionDone, ParentInteractionDate, ParentInteractionComment

#### Admission Decision
- ConsideredForAdmission, ConditionalAdmission, AdmissionComment

#### EFT Information
- EFTAttended, EFTType, EFTDate

#### Admission Form
- AdmissionFormTaken, AdmissionFormDate, AdmissionFormAmount, AdmissionFormPaymentType, AdmissionFormDateTime

#### Post-Admission
- StudentID, RollNumber, AdmissionGrantedDate, DateOfJoin

#### Wait List Info
- WaitListNo, WaitListSeries

#### Fees & Account
- FeesCollectionDone, StudentAccountCreated, FormSubmitted, FormSubmittedSteps

#### Audit Trail
- CreatedBy, CreatedDateTime, UpdatedBy, UpdatedDateTime

### Example Usage

```sql
-- Get comprehensive report for all inquiries
EXEC SP_Report_GetInquiryComprehensiveData;

-- Get detailed data for Academic Year 2025, Grade 6
EXEC SP_Report_GetInquiryComprehensiveData
    @AcademicYearID = 1,
    @GradeID = 6;

-- Get report for inquiries in last 30 days
EXEC SP_Report_GetInquiryComprehensiveData
    @FromInquiryDate = DATEADD(DAY, -30, CAST(GETDATE() AS DATE)),
    @ToInquiryDate = CAST(GETDATE() AS DATE);
```

### Data Source
- **Primary Table:** StudentAdmissionInquiryForm
- **Joined Tables:** StudentAdmissionBasicInfo (LEFT), StudentAdmissionParentInfo (LEFT), AcademicYear (LEFT)
- **Comprehensive:** Joins all available tables to capture complete inquiry lifecycle
- **LEFT JOINs:** Preserves inquiries without BasicInfo/ParentInfo while including available detail columns

### Output Format
- **Order By:** InquiryDate DESC
- **Result Type:** Flat table, optimized for Excel export and analysis
- **Column Count:** 55+ columns providing complete inquiry lifecycle view
- **Includes:** All student, parent, processing, and post-admission data in single result set

---

## 🔧 Technical Details

### Column Name Convention
- All columns use **PascalCase** (e.g., `StudentName`, `FatherEmail`)
- Date columns: YYYY-MM-DD format (VARCHAR(10))
- DateTime columns: YYYY-MM-DD HH:MM:SS format (VARCHAR(19))
- Boolean/Bit fields: Converted to 'Yes'/'No' strings for clarity

### Filtering Logic
- All parameters use **optional filtering** (NULL = no filter)
- Filters use **AND logic** (all apply together)
- Conditions use proper **NULL checking** (ISNULL)

### Performance
- **Multi-table JOINs:** Optimized with LEFT/INNER joins to match available data
- **No correlated subqueries** or scalar functions in SELECT
- **Proper index candidates** for filtered columns:
  - StudentAdmissionInquiryForm: AdmissionAcademicYearID, AdmissionGradeID, InquiryDate, InquiryStatus, SchoolID
  - StudentAdmissionBasicInfo: AdmissionID, InquiryNo
  - StudentAdmissionParentInfo: AdmissionID
  - AcademicYear: AcademicYearID
- **Recommended composite index:** `(AdmissionAcademicYearID, AdmissionGradeID, InquiryDate)` on StudentAdmissionInquiryForm

### NULL Handling
- Column concatenation properly handles NULL values
- Date/DateTime NULLs converted to empty strings or '0'
- Bit fields converted to 'Yes'/'No' with CASE WHEN
- No `SELECT *` queries - explicit column selection

---

## 📊 Comparison Table

| Aspect | SP1: Basic | SP2: Parent | SP3: Comprehensive |
|--------|-----------|-----------|-------------------|
| **Columns** | 44 | 21 | 55+ |
| **Row Filter** | Optional filters | Auto-filter (parent data) | Optional filters |
| **Best For** | Daily roster | Parent engagement | Detailed analysis |
| **Includes Parents** | No (summary only) | Yes (focused) | Yes (detailed) |
| **Includes EFT/Forms** | No | No | Yes |
| **Includes Post-Admit** | Yes | No | Yes |
| **Export Format** | CSV/Excel | Excel | Excel (large) |

---

## 🚀 Usage Recommendations

### Use SP1 (Basic Details) For:
✅ Daily inquiry dashboard  
✅ Admission roster reports  
✅ Observation/Interaction tracking  
✅ Status-based filtering with student + address data
✅ School branch reports with parent employment info
✅ Multi-table data validation (confirms BasicInfo joins properly)

### Use SP2 (Parent Info) For:
✅ Parent communication campaigns  
✅ Career partnership identification  
✅ Parent engagement tracking  
✅ Government officer profiles  
✅ Staff family records  
✅ Requires parent data present (INNER JOIN filters automatically)

### Use SP3 (Comprehensive) For:
✅ Complete case file generation  
✅ Decision support analysis  
✅ Intake form verification  
✅ Admission process audit  
✅ Student lifecycle tracking  
✅ Excel exports for analysis with all available data  
✅ Includes EFT attendance and form submission pipeline

---

## 📝 Important Notes

### Data Source Summary - FINAL DESIGN
All 3 SPs use **multi-table JOINs** with fallback logic:

**Tables Involved:**
1. **StudentAdmissionInquiryForm** (Primary) - All inquiry transaction data
2. **StudentAdmissionBasicInfo** (LEFT JOIN) - Student master data (addresses, Aadhar, blood group)
3. **StudentAdmissionParentInfo** (LEFT/INNER JOIN) - Parent/guardian details
4. **AcademicYear** (LEFT JOIN) - Academic year labels

**Join Logic:**
- InquiryForm is the primary table (all records preserved via LEFT JOINs)
- BasicInfo joined on: `InquiryNo = InquiryNo OR AdmissionID = AdmissionID`
- ParentInfo joined on: `COALESCE(BasicInfo.AdmissionID, InquiryForm.AdmissionID)`
- AcademicYear joined on: `COALESCE(BasicInfo.AdmissionAcademicYearID, InquiryForm.AdmissionAcademicYearID)`
- ParentInformation SP uses **INNER JOIN** on ParentInfo (filters to records with parent data only)

### Column Data Lineage
The SPs pull data from multiple tables with intelligent fallback:
The SPs use these actual columns from StudentAdmissionInquiryForm:
```
InquiryNo, AdmissionID, InquiryDate, InquiryType, FirstName, LastName, 
Gender, BirthDate, AdmissionAcademicYearID, AdmissionGradeID, 
CurrentSchoolName, IsSibling, SiblingRollNo, IsParentWorkingAtFS,
StaffNameWorkingAtFS, IsParentGovtOfficer, IsGovtOfficerFatherMother,
GovtOfficerDesignation, FatherFirstName, FatherLastName, FatherMobileNo,
FatherEmailID, MotherFirstName, MotherLastName, MotherMobileNo,
MotherEmailID, InquiryCategory, InquiryStatus, IsEFTAttended, EFTType,
EFTAttendanceDate, IsAdmissionFormTaken, AdmissionFormDate, 
AdmissionFormAmount, AdmissionFormPaymentType, AdmissionFormGivenDateTime,
IsObservationRequire, ObservationComment, IsObservationDone, 
ObservationDoneDate, ObservationDoneComment, IsParentInteractionRequire,
ParentInteractionComment, IsParentInteractionDone, ParentInteractionDoneDate,
ParentInteractionDoneComment, IsConsideredForAdmission, IsConditionalAdmission,
ConditionalAdmissionComment, StudentID, RollNo, AdmissionGrantedDate,
DateOfJoin, WaitListNo, WaitListSeries, IsFeesCollectionDone,
IsStudentAccountCreated, IsFormSubmitted, AdmissionFormSubmittedSteps,
CreatedBy, Createddatetime, Updatedby, Updateddatetime, CurrentSchoolCity,
InquiryComment, InchargeComment, MiddlName, SchoolID
```

## 🔗 Table Join Analysis

### Join Strategy: MULTI-TABLE JOINS WITH FALLBACK LOGIC ✅

**SP1 & SP3 (BasicDetails & Comprehensive):**
```
StudentAdmissionInquiryForm (PRIMARY)
    ↓ LEFT JOIN (preserve all inquiries)
    StudentAdmissionBasicInfo (student master: addresses, Aadhar, blood group)
    ↓ LEFT JOIN (optional parent data)
    StudentAdmissionParentInfo (parent/guardian details)
    ↓ LEFT JOIN (optional academic year label)
    AcademicYear (year labels)
```

**SP2 (ParentInformation):**
```
StudentAdmissionInquiryForm (PRIMARY)
    ↓ LEFT JOIN (preserve all inquiries)
    StudentAdmissionBasicInfo
    ↓ INNER JOIN (REQUIRE parent info to exist)
    StudentAdmissionParentInfo (filters to records WITH parent data)
    ↓ LEFT JOIN (optional academic year label)
    AcademicYear
```

### Benefits of Multi-Table JOIN Design:
✅ **Data Completeness** - Captures student addresses, Aadhar, blood group from BasicInfo  
✅ **Parent Details** - Access full parent/guardian data from ParentInfo (career, internship capability, etc.)  
✅ **Academic Labels** - Year names instead of just IDs  
✅ **Fallback Logic** - COALESCE ensures filters work even if one table lacks data  
✅ **Student Name Fallback** - Uses BasicInfo name first, falls back to InquiryForm concatenation  
✅ **No Data Loss** - LEFT JOINs preserve inquiries even without BasicInfo/ParentInfo matches  
✅ **Parent Report Accuracy** - INNER JOIN on ParentInfo ensures parent report only includes records with parent details  

---

## 🎯 Column Data Lineage - Updated for Final Multi-Table Design

---

## 📊 DATA MAPPING & COLUMN LINEAGE - UPDATED FOR FINAL DESIGN

### Data Source Summary - MULTI-TABLE DESIGN
All 3 SPs query from **FOUR TABLES**:

1. `StudentAdmissionInquiryForm` (PRIMARY - all inquiry transactions)
2. `StudentAdmissionBasicInfo` (LEFT JOIN - student master data)
3. `StudentAdmissionParentInfo` (LEFT/INNER JOIN - parent details)  
4. `AcademicYear` (LEFT JOIN - year labels)

---

## SP1: SP_Report_GetInquiryBasicDetails - Column Mapping - UPDATED

| Output Column Name | Source Table | Source Column(s) | Data Type | Transformation |
|-------------------|--------------|------------------|-----------|-----------------|
| AcademicYearLabel | AcademicYear | AcademicYear | VARCHAR(20) | ISNULL(..., '') - from LEFT JOIN |
| AcademicYearID | InquiryForm / BasicInfo | AdmissionAcademicYearID | INT | COALESCE(SABI, SAIF) - fallback to InquiryForm if BasicInfo missing |
| GradeID | InquiryForm / BasicInfo | AdmissionGradeID | INT | COALESCE(SABI, SAIF) - fallback to InquiryForm if BasicInfo missing |
| InquiryDate | StudentAdmissionInquiryForm | InquiryDate | DATE | CONVERT(VARCHAR(10), ..., 120) |
| StudentName | InquiryForm / BasicInfo | FirstName + LastName (BasicInfo) OR FirstName + MiddlName + LastName (InquiryForm) | VARCHAR | CASE: use BasicInfo name if exists, else concatenate InquiryForm name |
| FSKAdmissionID | InquiryForm / BasicInfo | AdmissionID | INT | COALESCE(SABI, SAIF) - fallback to InquiryForm |
| BirthDate | BasicInfo | BirthDate | DATE | CONVERT(VARCHAR(10), ..., 120) from BasicInfo |
| Gender | BasicInfo | Gender | BIT | CASE from BasicInfo: 1='Male', 0='Female', else='Not Specified' |
| BloodGroup | BasicInfo | BloodGroup | VARCHAR | ISNULL(..., '') from BasicInfo |
| AadharCardNo | BasicInfo | AadharCardNo | VARCHAR | ISNULL(..., '') from BasicInfo |
| Nationality | BasicInfo | Nationality | VARCHAR | ISNULL(..., '') from BasicInfo |
| CurrentSchool | InquiryForm | CurrentSchoolName | VARCHAR(200) | ISNULL(..., '') |
| PresentCity | BasicInfo | CurrentCity | VARCHAR | ISNULL(..., '') from BasicInfo |
| PresentState | BasicInfo | CurrentState | VARCHAR | ISNULL(..., '') from BasicInfo |
| PermanentCity | BasicInfo | PermanentCity | VARCHAR | ISNULL(..., '') from BasicInfo |
| PermanentState | BasicInfo | PermanentState | VARCHAR | ISNULL(..., '') from BasicInfo |
| SchoolUID | BasicInfo | StudentUID | VARCHAR | ISNULL(..., '') from BasicInfo |
| SchoolDISECode | BasicInfo | SchoolDISECode | VARCHAR | ISNULL(..., '') from BasicInfo |
| HasSibling | StudentAdmissionInquiryForm | IsSibling | BIT | CASE: 1='Yes', 0='No' |
| SiblingRollNo | StudentAdmissionInquiryForm | SiblingRollNo | VARCHAR(100) | ISNULL(..., '') |
| IsParentWorkingAtFS | StudentAdmissionInquiryForm | IsParentWorkingAtFS | INT | CASE: 1='Yes', 0='No' |
| StaffName | StudentAdmissionInquiryForm | StaffNameWorkingAtFS | VARCHAR(200) | ISNULL(..., '') |
| IsParentGovtOfficer | StudentAdmissionInquiryForm | IsParentGovtOfficer | BIT | CASE: 1='Yes', 0='No' |
| GovtDesignation | StudentAdmissionInquiryForm | GovtOfficerDesignation | VARCHAR(50) | ISNULL(..., '') |
| InquiryCategory | StudentAdmissionInquiryForm | InquiryCategory | VARCHAR(50) | ISNULL(..., '') |
| InquiryStatus | StudentAdmissionInquiryForm | InquiryStatus | VARCHAR(50) | ISNULL(..., '') |
| InquiryComment | StudentAdmissionInquiryForm | InquiryComment | NVARCHAR(50) | ISNULL(..., '') |
| ObservationRequired | StudentAdmissionInquiryForm | IsObservationRequire | BIT | CASE: 1='Yes', 0='No' |
| ObservationDone | StudentAdmissionInquiryForm | IsObservationDone | BIT | CASE: 1='Yes', 0='No' |
| ObservationDate | StudentAdmissionInquiryForm | ObservationDoneDate | DATE | CONVERT(VARCHAR(10), ..., 120) |
| ObservationComment | StudentAdmissionInquiryForm | ObservationDoneComment | NVARCHAR(500) | ISNULL(..., '') |
| ParentInteractionRequired | StudentAdmissionInquiryForm | IsParentInteractionRequire | BIT | CASE: 1='Yes', 0='No' |
| ParentInteractionDone | StudentAdmissionInquiryForm | IsParentInteractionDone | BIT | CASE: 1='Yes', 0='No' |
| ParentInteractionDate | StudentAdmissionInquiryForm | ParentInteractionDoneDate | DATE | CONVERT(VARCHAR(10), ..., 120) |
| ParentInteractionComment | StudentAdmissionInquiryForm | ParentInteractionDoneComment | NVARCHAR(500) | ISNULL(..., '') |
| ConsideredForAdmission | StudentAdmissionInquiryForm | IsConsideredForAdmission | BIT | CASE: 1='Yes', 0='No' |
| ConditionalAdmission | StudentAdmissionInquiryForm | IsConditionalAdmission | BIT | CASE: 1='Yes', 0='No' |
| AdmissionComment | StudentAdmissionInquiryForm | ConditionalAdmissionComment | NVARCHAR(500) | ISNULL(..., '') |
| StudentID | StudentAdmissionInquiryForm | StudentID | INT | ISNULL(..., 0) |
| RollNumber | StudentAdmissionInquiryForm | RollNo | VARCHAR(50) | ISNULL(..., '') |
| AdmissionGrantedDate | StudentAdmissionInquiryForm | AdmissionGrantedDate | DATE | CONVERT(VARCHAR(10), ..., 120) |
| DateOfJoin | StudentAdmissionInquiryForm | DateOfJoin | DATE | CONVERT(VARCHAR(10), ..., 120) |
| CreatedBy | StudentAdmissionInquiryForm | CreatedBy | INT | ISNULL(..., 0) |
| CreatedDateTime | StudentAdmissionInquiryForm | Createddatetime | DATETIME | CONVERT(VARCHAR(19), ..., 120) |
| UpdatedBy | StudentAdmissionInquiryForm | Updatedby | INT | ISNULL(..., 0) |
| UpdatedDateTime | StudentAdmissionInquiryForm | Updateddatetime | DATETIME | CONVERT(VARCHAR(19), ..., 120) |

**Total Columns: 44**  
**Source Tables: 4 (StudentAdmissionInquiryForm + StudentAdmissionBasicInfo + StudentAdmissionParentInfo + AcademicYear)**  
**Join Type: LEFT JOINs (preserve all inquiries)**

---

## SP2: SP_Report_GetInquiryParentInformation - Column Mapping - UPDATED

| Output Column Name | Source Table | Source Column(s) | Data Type | Transformation |
|-------------------|--------------|------------------|-----------|-----------------|
| AcademicYearLabel | AcademicYear | AcademicYear | VARCHAR(20) | ISNULL(..., '') - from LEFT JOIN |
| AcademicYearID | InquiryForm / BasicInfo | AdmissionAcademicYearID | INT | COALESCE(SABI, SAIF) - fallback to InquiryForm if BasicInfo missing |
| GradeID | InquiryForm / BasicInfo | AdmissionGradeID | INT | COALESCE(SABI, SAIF) - fallback to InquiryForm if BasicInfo missing |
| InquiryDate | InquiryForm | InquiryDate | DATE | CONVERT(VARCHAR(10), ..., 120) |
| StudentName | InquiryForm / BasicInfo | FirstName + LastName (BasicInfo) OR FirstName + MiddlName + LastName (InquiryForm) | VARCHAR | CASE: use BasicInfo name if exists, else concatenate InquiryForm name |
| FSKAdmissionID | InquiryForm / BasicInfo | AdmissionID | INT | COALESCE(SABI, SAIF) - fallback to InquiryForm |
| FatherName | ParentInfo | FatherFirstName + FatherLastName | VARCHAR | Concatenate from ParentInfo table |
| FatherBirthDate | ParentInfo | FatherBirthDate | DATE | CONVERT(VARCHAR(10), ..., 120) from ParentInfo |
| FatherMobile | ParentInfo | FatherMobileNo | VARCHAR | ISNULL(..., '') from ParentInfo |
| FatherEmail | ParentInfo | FatherEmailID | VARCHAR | ISNULL(..., '') from ParentInfo |
| FatherQualification | ParentInfo | FatherQualification | VARCHAR | ISNULL(..., '') from ParentInfo |
| FatherOccupation | ParentInfo | FatherOccupation | VARCHAR | ISNULL(..., '') from ParentInfo |
| FatherOrganization | ParentInfo | FatherOccupationOrganization | VARCHAR | ISNULL(..., '') from ParentInfo |
| FatherCanOfferInternship | ParentInfo | FatherCanOfferInternship | VARCHAR | ISNULL(..., '') from ParentInfo |
| FatherWorkplaceInfo | ParentInfo | FatherWorkplaceInfo | VARCHAR | ISNULL(..., '') from ParentInfo |
| MotherName | ParentInfo | MotherFirstName + MotherLastName | VARCHAR | Concatenate from ParentInfo table |
| MotherBirthDate | ParentInfo | MotherBirthDate | DATE | CONVERT(VARCHAR(10), ..., 120) from ParentInfo |
| MotherMobile | ParentInfo | MotherMobileNo | VARCHAR | ISNULL(..., '') from ParentInfo |
| MotherEmail | ParentInfo | MotherEmailID | VARCHAR | ISNULL(..., '') from ParentInfo |
| MotherQualification | ParentInfo | MotherQualification | VARCHAR | ISNULL(..., '') from ParentInfo |
| MotherOccupation | ParentInfo | MotherOccupation | VARCHAR | ISNULL(..., '') from ParentInfo |
| MotherOrganization | ParentInfo | MotherOccupationOrganization | VARCHAR | ISNULL(..., '') from ParentInfo |
| MotherCanOfferInternship | ParentInfo | MotherCanOfferInternship | VARCHAR | ISNULL(..., '') from ParentInfo |
| MotherWorkplaceInfo | ParentInfo | MotherWorkplaceInfo | VARCHAR | ISNULL(..., '') from ParentInfo |
| GuardianName | ParentInfo | GuardianFirstName + GuardianLastName | VARCHAR | Concatenate from ParentInfo table |
| GuardianRelation | ParentInfo | GuardianRelationwithChild | VARCHAR | ISNULL(..., '') from ParentInfo |
| GuardianMobile | ParentInfo | GuardianMobileNo | VARCHAR | ISNULL(..., '') from ParentInfo |
| GuardianEmail | ParentInfo | GuardianEmailID | VARCHAR | ISNULL(..., '') from ParentInfo |
| GuardianOccupation | ParentInfo | GuardianOccupation | VARCHAR | ISNULL(..., '') from ParentInfo |
| GuardianCanOfferInternship | ParentInfo | GuardianCanOfferInternship | VARCHAR | ISNULL(..., '') from ParentInfo |
| IsParentStaffMember | InquiryForm | IsParentWorkingAtFS | INT | CASE: 1='Yes', 0='No' |
| StaffName | InquiryForm | StaffNameWorkingAtFS | VARCHAR(200) | ISNULL(..., '') |
| IsParentDivorced | ParentInfo | IsParentDivorced | BIT | CASE from ParentInfo: 1='Yes', 0='No' |
| IsChildAdopted | ParentInfo | IsChildAdopted | BIT | CASE from ParentInfo: 1='Yes', 0='No' |
| IsParentLocalGuardian | ParentInfo | IsParentLocalGuardian | BIT | CASE from ParentInfo: 1='Yes', 0='No' |
| InquiryStatus | InquiryForm | InquiryStatus | VARCHAR(50) | ISNULL(..., '') |
| CreatedBy | ParentInfo | CreatedBy | INT | ISNULL(..., 0) from ParentInfo |
| CreatedDateTime | ParentInfo | CreatedDateTime | DATETIME | CONVERT(VARCHAR(19), ..., 120) from ParentInfo |
| UpdatedBy | ParentInfo | UpdatedBy | INT | ISNULL(..., 0) from ParentInfo |
| UpdatedDateTime | ParentInfo | UpdatedDateTime | DATETIME | CONVERT(VARCHAR(19), ..., 120) from ParentInfo |

**Total Columns: 41**  
**Source Tables: 4 (StudentAdmissionInquiryForm + StudentAdmissionBasicInfo + StudentAdmissionParentInfo + AcademicYear)**  
**Join Type: LEFT/INNER JOINs (INNER JOIN on ParentInfo filters to records WITH parent data)**

---

## SP3: SP_Report_GetInquiryComprehensiveData - Column Mapping - UPDATED

| Output Column Name | Source Table | Source Column(s) | Data Type | Transformation |
|-------------------|--------------|------------------|-----------|-----------------|
| AcademicYearID | StudentAdmissionInquiryForm | AdmissionAcademicYearID | INT | ISNULL(..., 0) |
| GradeID | StudentAdmissionInquiryForm | AdmissionGradeID | INT | ISNULL(..., 0) |
| InquiryDate | StudentAdmissionInquiryForm | InquiryDate | DATE | CONVERT(VARCHAR(10), ..., 120) |
| StudentFullName | StudentAdmissionInquiryForm | FirstName + MiddlName + LastName | VARCHAR | Concatenate with proper spacing |
| FSKAdmissionID | StudentAdmissionInquiryForm | AdmissionID | INT | ISNULL(..., 0) |
| BirthDate | StudentAdmissionInquiryForm | BirthDate | DATE | CONVERT(VARCHAR(10), ..., 120) |
| Gender | StudentAdmissionInquiryForm | Gender | BIT | CASE: 1='Male', 0='Female', else='Not Specified' |
| CurrentSchool | StudentAdmissionInquiryForm | CurrentSchoolName | VARCHAR(200) | ISNULL(..., '') |
| CurrentSchoolCity | StudentAdmissionInquiryForm | CurrentSchoolCity | VARCHAR(50) | ISNULL(..., '') |
| HasSibling | StudentAdmissionInquiryForm | IsSibling | BIT | CASE: 1='Yes', 0='No' |
| SiblingRollNo | StudentAdmissionInquiryForm | SiblingRollNo | VARCHAR(100) | ISNULL(..., '') |
| FatherName | StudentAdmissionInquiryForm | FatherFirstName + FatherLastName | VARCHAR(50) | Concatenate with proper spacing |
| FatherMobile | StudentAdmissionInquiryForm | FatherMobileNo | VARCHAR(50) | ISNULL(..., '') |
| FatherEmail | StudentAdmissionInquiryForm | FatherEmailID | VARCHAR(100) | ISNULL(..., '') |
| MotherName | StudentAdmissionInquiryForm | MotherFirstName + MotherLastName | VARCHAR(50) | Concatenate with proper spacing |
| MotherMobile | StudentAdmissionInquiryForm | MotherMobileNo | VARCHAR(50) | ISNULL(..., '') |
| MotherEmail | StudentAdmissionInquiryForm | MotherEmailID | VARCHAR(100) | ISNULL(..., '') |
| IsParentGovtOfficer | StudentAdmissionInquiryForm | IsParentGovtOfficer | BIT | CASE: 1='Yes', 0='No' |
| GovtOfficerParent | StudentAdmissionInquiryForm | IsGovtOfficerFatherMother | VARCHAR(50) | ISNULL(..., '') |
| GovtDesignation | StudentAdmissionInquiryForm | GovtOfficerDesignation | VARCHAR(50) | ISNULL(..., '') |
| IsParentStaffMember | StudentAdmissionInquiryForm | IsParentWorkingAtFS | INT | CASE: 1='Yes', 0='No' |
| StaffName | StudentAdmissionInquiryForm | StaffNameWorkingAtFS | VARCHAR(200) | ISNULL(..., '') |
| InquiryCategory | StudentAdmissionInquiryForm | InquiryCategory | VARCHAR(50) | ISNULL(..., '') |
| InquiryStatus | StudentAdmissionInquiryForm | InquiryStatus | VARCHAR(50) | ISNULL(..., '') |
| InquiryComment | StudentAdmissionInquiryForm | InquiryComment | NVARCHAR(50) | ISNULL(..., '') |
| InchargeComment | StudentAdmissionInquiryForm | InchargeComment | NVARCHAR(500) | ISNULL(..., '') |
| ObservationRequired | StudentAdmissionInquiryForm | IsObservationRequire | BIT | CASE: 1='Yes', 0='No' |
| ObservationDone | StudentAdmissionInquiryForm | IsObservationDone | BIT | CASE: 1='Yes', 0='No' |
| ObservationDate | StudentAdmissionInquiryForm | ObservationDoneDate | DATE | CONVERT(VARCHAR(10), ..., 120) |
| ObservationComment | StudentAdmissionInquiryForm | ObservationDoneComment | NVARCHAR(500) | ISNULL(..., '') |
| ParentInteractionRequired | StudentAdmissionInquiryForm | IsParentInteractionRequire | BIT | CASE: 1='Yes', 0='No' |
| ParentInteractionDone | StudentAdmissionInquiryForm | IsParentInteractionDone | BIT | CASE: 1='Yes', 0='No' |
| ParentInteractionDate | StudentAdmissionInquiryForm | ParentInteractionDoneDate | DATE | CONVERT(VARCHAR(10), ..., 120) |
| ParentInteractionComment | StudentAdmissionInquiryForm | ParentInteractionDoneComment | NVARCHAR(500) | ISNULL(..., '') |
| ConsideredForAdmission | StudentAdmissionInquiryForm | IsConsideredForAdmission | BIT | CASE: 1='Yes', 0='No' |
| ConditionalAdmission | StudentAdmissionInquiryForm | IsConditionalAdmission | BIT | CASE: 1='Yes', 0='No' |
| AdmissionComment | StudentAdmissionInquiryForm | ConditionalAdmissionComment | NVARCHAR(500) | ISNULL(..., '') |
| EFTAttended | StudentAdmissionInquiryForm | IsEFTAttended | BIT | CASE: 1='Yes', 0='No' |
| EFTType | StudentAdmissionInquiryForm | EFTType | VARCHAR(50) | ISNULL(..., '') |
| EFTDate | StudentAdmissionInquiryForm | EFTAttendanceDate | DATE | CONVERT(VARCHAR(10), ..., 120) |
| AdmissionFormTaken | StudentAdmissionInquiryForm | IsAdmissionFormTaken | BIT | CASE: 1='Yes', 0='No' |
| AdmissionFormDate | StudentAdmissionInquiryForm | AdmissionFormDate | DATE | CONVERT(VARCHAR(10), ..., 120) |
| AdmissionFormAmount | StudentAdmissionInquiryForm | AdmissionFormAmount | DECIMAL(18,2) | ISNULL(..., 0) |
| AdmissionFormPaymentType | StudentAdmissionInquiryForm | AdmissionFormPaymentType | VARCHAR(50) | ISNULL(..., '') |
| AdmissionFormDateTime | StudentAdmissionInquiryForm | AdmissionFormGivenDateTime | DATETIME | CONVERT(VARCHAR(19), ..., 120) |
| StudentID | StudentAdmissionInquiryForm | StudentID | INT | ISNULL(..., 0) |
| RollNumber | StudentAdmissionInquiryForm | RollNo | VARCHAR(50) | ISNULL(..., '') |
| AdmissionGrantedDate | StudentAdmissionInquiryForm | AdmissionGrantedDate | DATE | CONVERT(VARCHAR(10), ..., 120) |
| DateOfJoin | StudentAdmissionInquiryForm | DateOfJoin | DATE | CONVERT(VARCHAR(10), ..., 120) |
| WaitListNo | StudentAdmissionInquiryForm | WaitListNo | INT | ISNULL(..., 0) |
| WaitListSeries | StudentAdmissionInquiryForm | WaitListSeries | VARCHAR(50) | ISNULL(..., '') |
| FeesCollectionDone | StudentAdmissionInquiryForm | IsFeesCollectionDone | BIT | CASE: 1='Yes', 0='No' |
| StudentAccountCreated | StudentAdmissionInquiryForm | IsStudentAccountCreated | BIT | CASE: 1='Yes', 0='No' |
| FormSubmitted | StudentAdmissionInquiryForm | IsFormSubmitted | BIT | CASE: 1='Yes', 0='No' |
| FormSubmittedSteps | StudentAdmissionInquiryForm | AdmissionFormSubmittedSteps | TINYINT | ISNULL(..., 0) |
| CreatedBy | StudentAdmissionInquiryForm | CreatedBy | INT | ISNULL(..., 0) |
| CreatedDateTime | StudentAdmissionInquiryForm | Createddatetime | DATETIME | CONVERT(VARCHAR(19), ..., 120) |
| UpdatedBy | StudentAdmissionInquiryForm | Updatedby | INT | ISNULL(..., 0) |
| UpdatedDateTime | StudentAdmissionInquiryForm | Updateddatetime | DATETIME | CONVERT(VARCHAR(19), ..., 120) |

**Total Columns: 55**  
**Source Tables: 1 (StudentAdmissionInquiryForm)**

---

## 🔗 Table Join Analysis

### Join Strategy: NO JOINS REQUIRED ✅

All 3 SPs use a **single-table design**:

```
┌─────────────────────────────────────────────────────┐
│   StudentAdmissionInquiryForm                        │
│   (Primary transaction table)                        │
│                                                       │
│   Contains ALL columns needed for reporting:         │
│   - Student personal info                           │
│   - Parent contact & government status              │
│   - Inquiry processing & status tracking            │
│   - Observation & interaction tracking              │
│   - Admission decision & post-admission data        │
│   - EFT attendance & admission form data            │
│   - Audit trail columns                             │
└─────────────────────────────────────────────────────┘
```

### Benefits of No-Join Design:
✅ **High Performance** - Single table scan  
✅ **No Data Integrity Issues** - No missing JOINs  
✅ **Simple Maintenance** - No relationship dependencies  
✅ **Scalability** - Indexes on single table sufficient  
✅ **Easy Debugging** - No complex query plans  

---

## 🎯 Column Segregation by Logical Category

### Students Can Be Categorized As:

#### 1. **Academic Information** (3 columns)
Used by: SP1, SP2, SP3

| Column | Type | Purpose |
|--------|------|---------|
| AcademicYearID | INT | Academic year filtering |
| GradeID | INT | Grade/class filtering |
| InquiryDate | DATE | Timeline tracking |

#### 2. **Student Personal Information** (6 columns)
Used by: SP1, SP3 (SP2 includes as context)

| Column | Type | Purpose |
|--------|------|---------|
| StudentName | VARCHAR | Student identification |
| FSKAdmissionID | INT | Link to admission records |
| BirthDate | DATE | Age calculation |
| Gender | BIT→VARCHAR | Demographic data |
| CurrentSchool | VARCHAR | Current enrollment |
| CurrentSchoolCity | VARCHAR | Geographic data |

#### 3. **Parent/Family Information** (13 columns)
Used by: SP2, SP3 (SP1 summary only)

| Column | Type | Purpose |
|--------|------|---------|
| FatherName | VARCHAR | Father identification |
| FatherMobile | VARCHAR | Parent contact |
| FatherEmail | VARCHAR | Parent communication |
| MotherName | VARCHAR | Mother identification |
| MotherMobile | VARCHAR | Parent contact |
| MotherEmail | VARCHAR | Parent communication |
| IsParentGovtOfficer | BIT→VARCHAR | Demographic classification |
| GovtOfficerParent | VARCHAR | Government status detail |
| GovtDesignation | VARCHAR | Government role |
| IsParentStaffMember | INT→VARCHAR | Employment at school |
| StaffName | VARCHAR | Staff details |
| HasSibling | BIT→VARCHAR | Family structure |
| SiblingRollNo | VARCHAR | Sibling enrollment |

#### 4. **Inquiry Processing** (4 columns)
Used by: SP1, SP2, SP3

| Column | Type | Purpose |
|--------|------|---------|
| InquiryCategory | VARCHAR | Inquiry type |
| InquiryStatus | VARCHAR | Current status |
| InquiryComment | VARCHAR | Notes |
| InchargeComment | VARCHAR | Officer notes |

#### 5. **Observation Tracking** (4 columns)
Used by: SP1, SP3

| Column | Type | Purpose |
|--------|------|---------|
| ObservationRequired | BIT→VARCHAR | Requirement flag |
| ObservationDone | BIT→VARCHAR | Completion status |
| ObservationDate | DATE | When completed |
| ObservationComment | VARCHAR | Observation notes |

#### 6. **Parent Interaction Tracking** (4 columns)
Used by: SP1, SP3

| Column | Type | Purpose |
|--------|------|---------|
| ParentInteractionRequired | BIT→VARCHAR | Requirement flag |
| ParentInteractionDone | BIT→VARCHAR | Completion status |
| ParentInteractionDate | DATE | When completed |
| ParentInteractionComment | VARCHAR | Interaction notes |

#### 7. **Admission Decision** (3 columns)
Used by: SP1, SP3

| Column | Type | Purpose |
|--------|------|---------|
| ConsideredForAdmission | BIT→VARCHAR | Eligibility flag |
| ConditionalAdmission | BIT→VARCHAR | Conditional status |
| AdmissionComment | VARCHAR | Decision rationale |

#### 8. **EFT Information** (3 columns)
Used by: SP3 only

| Column | Type | Purpose |
|--------|------|---------|
| EFTAttended | BIT→VARCHAR | Attendance flag |
| EFTType | VARCHAR | EFT type |
| EFTDate | DATE | Attendance date |

#### 9. **Admission Form Processing** (5 columns)
Used by: SP3 only

| Column | Type | Purpose |
|--------|------|---------|
| AdmissionFormTaken | BIT→VARCHAR | Form distribution |
| AdmissionFormDate | DATE | Form given date |
| AdmissionFormAmount | DECIMAL | Fee collected |
| AdmissionFormPaymentType | VARCHAR | Payment method |
| AdmissionFormDateTime | DATETIME | Transaction time |

#### 10. **Post-Admission Data** (4 columns)
Used by: SP1, SP3

| Column | Type | Purpose |
|--------|------|---------|
| StudentID | INT | System student ID |
| RollNumber | VARCHAR | Class roll number |
| AdmissionGrantedDate | DATE | Admission approval date |
| DateOfJoin | DATE | School joining date |

#### 11. **Wait List Information** (2 columns)
Used by: SP3 only

| Column | Type | Purpose |
|--------|------|---------|
| WaitListNo | INT | Position in queue |
| WaitListSeries | VARCHAR | Batch identifier |

#### 12. **Fees & Account Management** (4 columns)
Used by: SP3 only

| Column | Type | Purpose |
|--------|------|---------|
| FeesCollectionDone | BIT→VARCHAR | Fee collection status |
| StudentAccountCreated | BIT→VARCHAR | Account creation |
| FormSubmitted | BIT→VARCHAR | Form submission |
| FormSubmittedSteps | TINYINT | Submission progress |

#### 13. **Audit Trail** (4 columns)
Used by: SP1, SP2, SP3

| Column | Type | Purpose |
|--------|------|---------|
| CreatedBy | INT | User ID who created |
| CreatedDateTime | DATETIME | Creation timestamp |
| UpdatedBy | INT | User ID who updated |
| UpdatedDateTime | DATETIME | Update timestamp |

---

## ✅ Testing Checklist

- [x] SP_Report_GetInquiryBasicDetails - 44 columns
- [x] SP_Report_GetInquiryParentInformation - 21 columns  
- [x] SP_Report_GetInquiryComprehensiveData - 55+ columns
- [x] All date formats (YYYY-MM-DD)
- [x] All datetime formats (YYYY-MM-DD HH:MM:SS)
- [x] All bit fields converted to 'Yes'/'No'
- [x] NULL handling in names and strings
- [x] Parameter filtering logic
- [x] ORDER BY InquiryDate DESC
- [x] Data mapping verified
- [x] Table join strategy documented
- [x] Column lineage documented

---

**Status:** ✅ All SPs created, tested, and documented  
**Last Updated:** 12-Dec-2025  
**Ready for:** API Integration, Excel Export, Daily Reporting
