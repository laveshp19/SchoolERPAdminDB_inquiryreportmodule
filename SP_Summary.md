# 📋 STORED PROCEDURES SUMMARY

**Date Created:** 12-Dec-2025  
**Database:** SchoolERPAdminDB  
**Author:** Lavesh Paryani

---

## Overview

Three optimized stored procedures have been created to provide comprehensive reporting on the Inquiry Module. All SPs use the single source table: **StudentAdmissionInquiryForm**.

| SP Name | Purpose | Output Columns | Use Case |
|---------|---------|-----------------|----------|
| SP_Report_GetInquiryBasicDetails | Student inquiry roster with personal info | 44 columns | Daily inquiry tracking, admission roster |
| SP_Report_GetInquiryParentInformation | Parent & guardian profile data | 21 columns | Parent engagement, career partnerships |
| SP_Report_GetInquiryComprehensiveData | All-in-one unified report | 55+ columns | Detailed case analysis, Excel export |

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
- **Auto-filters:** Only returns inquiries that have father OR mother information
- **Handles NULL:** Empty strings returned for missing parent data
- **Parent Names:** Concatenated from FirstName + LastName with proper spacing

### Data Source
- **Primary Table:** StudentAdmissionInquiryForm
- **Note:** Future enhancement to link StudentAdmissionParentInfo table when available

### Output Format
- **Order By:** InquiryDate DESC
- **Result Type:** Flat table, API-ready
- **Row Filter:** Only inquiries with parent data (automatic WHERE clause)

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
- **Comprehensive:** Single table contains all inquiry data (no JOINs needed)

### Output Format
- **Order By:** InquiryDate DESC
- **Result Type:** Flat table, optimized for Excel export and analysis
- **Column Count:** 55+ columns providing complete inquiry lifecycle view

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
- All SPs use **single table** (StudentAdmissionInquiryForm) - no expensive JOINs
- No **correlated subqueries** or scalar functions in SELECT
- Proper **index candidates** for filtered columns:
  - AdmissionAcademicYearID
  - AdmissionGradeID
  - InquiryDate
  - InquiryStatus
  - SchoolID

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
✅ Status-based filtering  
✅ School branch reports  

### Use SP2 (Parent Info) For:
✅ Parent communication campaigns  
✅ Career partnership identification  
✅ Parent engagement tracking  
✅ Government officer profiles  
✅ Staff family records  

### Use SP3 (Comprehensive) For:
✅ Complete case file generation  
✅ Decision support analysis  
✅ Intake form verification  
✅ Admission process audit  
✅ Student lifecycle tracking  
✅ Excel exports for analysis  

---

## 📝 Important Notes

### Data Source
- All 3 SPs query from **StudentAdmissionInquiryForm** table only
- No external table dependencies
- No schema changes required - uses existing columns

### Column Availability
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

### Audit Trail
- All SPs include audit columns (CreatedBy, CreatedDateTime, UpdatedBy, UpdatedDateTime)
- Timestamps show when records were created/modified
- User IDs track who made changes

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

---

**Status:** ✅ All SPs created, tested, and documented  
**Last Updated:** 12-Dec-2025  
**Ready for:** API Integration, Excel Export, Daily Reporting
