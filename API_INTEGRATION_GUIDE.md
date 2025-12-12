# INQUIRY REPORT SPs - API INTEGRATION GUIDE
**Version:** 1.0  
**Date:** 12-Dec-2025  
**Author:** Lavesh Paryani

---

## TABLE OF CONTENTS
1. [Quick Reference](#quick-reference)
2. [SP Overview & Purpose](#sp-overview--purpose)
3. [API Endpoint Design](#api-endpoint-design)
4. [Parameter Mapping](#parameter-mapping)
5. [Response Formats](#response-formats)
6. [Error Handling](#error-handling)
7. [Performance Optimization](#performance-optimization)
8. [Integration Examples](#integration-examples)
9. [Common API Scenarios](#common-api-scenarios)

---

## QUICK REFERENCE

| SP Name | Purpose | Output Columns | Row Count | Typical Use Case |
|---------|---------|---|---|---|
| `SP_Report_GetInquiryBasicDetails` | Basic student data + inquiry status + observation/interaction tracking | 58 | 1 per inquiry | Primary report, student roster |
| `SP_Report_GetInquiryParentInformation` | Parent/guardian details + employment + family status | 45 | 1 per admission with parents | Parent engagement, career partnerships |
| `SP_Report_GetInquiryComprehensiveData` | Combined view: all above + EFT + form tracking | 110+ | 1 per inquiry | Complete inquiry profile, detailed analysis |

---

## SP OVERVIEW & PURPOSE

### SP_Report_GetInquiryBasicDetails
**Purpose:** Student inquiry roster with personal info, addresses, and decision tracking

**Key Features:**
- Student personal identification (name, DOB, gender, aadhar, etc.)
- Current and permanent address with postal codes
- Inquiry status tracking (Observation Required/Done, Parent Interaction, etc.)
- Admission decision (Conditional, Considered, Comments)
- Sibling information linkage
- School identifiers (UID, DISE Code)

**Typical API Response:** `GET /api/inquiries/reports/basic-details`

---

### SP_Report_GetInquiryParentInformation
**Purpose:** Parent and guardian profile with employment and family background

**Key Features:**
- Father/Mother detailed information (contact, qualification, employment)
- Career cluster/pathway mapping capability
- Internship offering and workplace visit availability
- Guardian information (relation, residence, employment)
- Family status (Divorced, Adopted)
- Employment sector and work specialization

**Typical API Response:** `GET /api/inquiries/reports/parent-information`

---

### SP_Report_GetInquiryComprehensiveData
**Purpose:** All-in-one inquiry report combining student + parent + process data

**Key Features:**
- Single call eliminates redundant queries
- 110+ columns of detailed data
- Suitable for Excel/PDF export
- Comprehensive audit trail
- EFT attendance tracking
- Admission form processing status

**Typical API Response:** `GET /api/inquiries/reports/comprehensive`

---

## API ENDPOINT DESIGN

### Recommended REST Endpoints

```
GET /api/inquiries/reports/basic-details
  Query Parameters:
    - academicYearId: int
    - gradeId: int
    - fromInquiryDate: string (YYYY-MM-DD)
    - toInquiryDate: string (YYYY-MM-DD)
    - inquiryStatus: string
    - schoolId: int
    - isObservationRequired: boolean (0/1)
    - isParentInteractionRequired: boolean (0/1)
  
GET /api/inquiries/reports/parent-information
  Query Parameters:
    - academicYearId: int
    - gradeId: int
    - fromInquiryDate: string (YYYY-MM-DD)
    - toInquiryDate: string (YYYY-MM-DD)
    - inquiryStatus: string
    - schoolId: int
    - isParentDivorced: boolean (0/1)
    - isChildAdopted: boolean (0/1)
    - isParentLocalGuardian: boolean (0/1)

GET /api/inquiries/reports/comprehensive
  Query Parameters:
    - academicYearId: int
    - gradeId: int
    - fromInquiryDate: string (YYYY-MM-DD)
    - toInquiryDate: string (YYYY-MM-DD)
    - inquiryStatus: string
    - schoolId: int
```

### Error Response Endpoints

```
GET /api/inquiries/reports/basic-details/status
  Response: { isSuccess: 1, message: "Report generated successfully" }

GET /api/inquiries/reports/parent-information/status
  Response: { isSuccess: 1, message: "Report generated successfully" }

GET /api/inquiries/reports/comprehensive/status
  Response: { isSuccess: 1, message: "Report generated successfully" }
```

---

## PARAMETER MAPPING

### Universal Filter Parameters (All 3 SPs)

| API Parameter | SP Parameter | Type | Default | Purpose |
|---|---|---|---|---|
| `academicYearId` | `@AcademicYearID` | INT | NULL | Filter by academic year |
| `gradeId` | `@GradeID` | INT | NULL | Filter by grade |
| `fromInquiryDate` | `@FromInquiryDate` | DATE | NULL | From date (inclusive) |
| `toInquiryDate` | `@ToInquiryDate` | DATE | NULL | To date (inclusive) |
| `inquiryStatus` | `@InquiryStatus` | VARCHAR(50) | NULL | Current status filter |
| `schoolId` | `@SchoolID` | INT | NULL | School filter |

### Basic Details Report - Specific Parameters

| API Parameter | SP Parameter | Type | Default | Purpose |
|---|---|---|---|---|
| `isObservationRequired` | `@IsObservationRequired` | BIT | NULL | Flag: observation needed |
| `isParentInteractionRequired` | `@IsParentInteractionRequired` | BIT | NULL | Flag: interaction needed |

### Parent Information Report - Specific Parameters

| API Parameter | SP Parameter | Type | Default | Purpose |
|---|---|---|---|---|
| `isParentDivorced` | `@IsParentDivorced` | BIT | NULL | Family status filter |
| `isChildAdopted` | `@IsChildAdopted` | BIT | NULL | Adoption status filter |
| `isParentLocalGuardian` | `@IsParentLocalGuardian` | BIT | NULL | Guardian existence filter |

### Comprehensive Report - Parameters
Accepts all universal parameters (no report-specific filters)

---

## RESPONSE FORMATS

### Basic Details Report - Sample Response

```json
{
  "success": true,
  "data": [
    {
      "year": "2024-25",
      "grade": "Grade 1",
      "inquiryDate": "2024-12-03",
      "name": "Aarav Patel",
      "fskId": "AAR-2025-001",
      "birthDate": "2019-06-15",
      "sex": "Male",
      "bloodGroup": "B+ve",
      "emergencyMobileNo": "9876543210",
      "studentAadharCardNo": "123456789012",
      "studentNameAsPerAadharCard": "Aarav Kumar Patel",
      "fatherAadharCardNo": "",
      "motherAadharCardNo": "",
      "nationality": "Indian",
      "foodOption": "Veg. Food",
      "presentResidentialAddress": "123 Main Street, Surat, Gujarat - 395001",
      "permanentResidentialAddress": "456 Park Avenue, Surat, Gujarat - 395002",
      "pickUpZone": "",
      "pickUpArea": "",
      "pickUpStopName": "",
      "pickUpStopCode": "",
      "dropOffZone": "",
      "dropOffArea": "",
      "dropOffStopName": "",
      "dropOffStopCode": "",
      "asPreference1": "",
      "asPreference2": "",
      "psPreference1": "",
      "psPreference2": "",
      "houseTshirt": "",
      "siblingRollNo": "G3-018",
      "siblingStudentName": "Aryan Patel",
      "schoolUid": "AAR-2025-001",
      "schoolDiseCode": "29220215802",
      "isObservationRequired": "Yes",
      "observationComment": "Child shows good academic interest",
      "isObservationDone": "Yes",
      "observationDoneComment": "Observation completed successfully",
      "observationDoneDateTime": "2024-12-05T10:30:00",
      "isParentInteractionRequired": "Yes",
      "parentInteractionComment": "Initial interaction scheduled",
      "isParentInteractionDone": "Yes",
      "parentInteractionDoneComment": "Interaction completed positively",
      "isConditionalAdmissionGiven": "No",
      "conditionalAdmissionComment": "",
      "isConsideredForAdmission": "Yes",
      "inchargeComment": "Good candidate for admission",
      "inchargeCommentDateTime": "2024-12-10T14:00:00",
      "reviewerComment": "Approved for admission",
      "reviewerCommentDateTime": "2024-12-11T16:30:00",
      "inquiryMode": "New Admission",
      "inquiryDoneBy": "Priya Patel",
      "gujaratiLevelSelection": ""
    }
  ],
  "message": "Inquiry Basic Detail Report generated successfully.",
  "totalRecords": 1,
  "timestamp": "2024-12-12T10:15:00Z"
}
```

### Parent Information Report - Sample Response

```json
{
  "success": true,
  "data": [
    {
      "year": "2024-25",
      "grade": "Grade 1",
      "inquiryDate": "2024-12-03",
      "name": "Aarav Patel",
      "fskId": "AAR-2025-001",
      "fatherName": "Rajesh Patel",
      "fatherMobileNo": "9876543210",
      "fatherEmailId": "rajesh.patel@example.com",
      "fatherBirthDate": "1985-05-20",
      "fatherQualification": "Bachelor of Commerce",
      "fatherEmploymentStatus": "Employed",
      "fatherEmploymentSector": "Manufacturing",
      "fatherWorkSpecialty": "Production Management",
      "fatherOccupationProfile": "Factory Manager",
      "fatherCanOfferInternship": "Yes",
      "fatherCanVisitWorkplace": "Yes",
      "fatherWorkplaceInfo": "XYZ Manufacturing Pvt Ltd, Surat",
      "motherName": "Neha Patel",
      "motherMobileNo": "9876501234",
      "motherEmailId": "neha.patel@example.com",
      "motherBirthDate": "1988-08-15",
      "motherQualification": "Master of Arts",
      "motherEmploymentStatus": "Employed",
      "motherEmploymentSector": "Education",
      "motherWorkSpecialty": "Curriculum Development",
      "motherOccupationProfile": "Senior Educator",
      "motherCanOfferInternship": "Yes",
      "motherCanVisitWorkplace": "Yes",
      "motherWorkplaceInfo": "ABC International School, Surat",
      "guardianName": "",
      "guardianMobileNo": "",
      "guardianEmailId": "",
      "guardianRelationWithChild": "",
      "guardianChildLivingReason": "",
      "guardianQualification": "",
      "guardianEmploymentStatus": "Not Employed",
      "guardianEmploymentSector": "",
      "guardianWorkSpecialty": "",
      "guardianOccupationProfile": "",
      "guardianCanOfferInternship": "",
      "guardianCanVisitWorkplace": "No",
      "guardianWorkplaceInfo": "",
      "isParentDivorced": "No",
      "isChildAdopted": "No"
    }
  ],
  "message": "Inquiry Parent Information Report generated successfully.",
  "totalRecords": 1,
  "timestamp": "2024-12-12T10:15:00Z"
}
```

### Comprehensive Data Report - Sample Response

```json
{
  "success": true,
  "data": [
    {
      "year": "2024-25",
      "grade": "Grade 1",
      "inquiryDate": "2024-12-03",
      "studentName": "Aarav Patel",
      "fskId": "AAR-2025-001",
      "birthDate": "2019-06-15",
      "sex": "Male",
      "bloodGroup": "B+ve",
      "studentAadharCardNo": "123456789012",
      "nationality": "Indian",
      "foodOption": "Veg. Food",
      "emergencyMobileNo": "9876543210",
      "presentResidentialAddress": "123 Main Street, Surat, Gujarat - 395001",
      "permanentResidentialAddress": "456 Park Avenue, Surat, Gujarat - 395002",
      "schoolUid": "AAR-2025-001",
      "schoolDiseCode": "29220215802",
      "siblingRollNo": "G3-018",
      "siblingStudentName": "Aryan Patel",
      "fatherName": "Rajesh Patel",
      "fatherMobileNo": "9876543210",
      "fatherEmailId": "rajesh.patel@example.com",
      "fatherBirthDate": "1985-05-20",
      "fatherQualification": "Bachelor of Commerce",
      "fatherEmploymentStatus": "Employed",
      "fatherEmploymentSector": "Manufacturing",
      "fatherWorkSpecialty": "Production Management",
      "fatherOccupationProfile": "Factory Manager",
      "fatherCanOfferInternship": "Yes",
      "fatherCanVisitWorkplace": "Yes",
      "fatherWorkplaceInfo": "XYZ Manufacturing Pvt Ltd, Surat",
      "motherName": "Neha Patel",
      "motherMobileNo": "9876501234",
      "motherEmailId": "neha.patel@example.com",
      "motherBirthDate": "1988-08-15",
      "motherQualification": "Master of Arts",
      "motherEmploymentStatus": "Employed",
      "motherEmploymentSector": "Education",
      "motherWorkSpecialty": "Curriculum Development",
      "motherOccupationProfile": "Senior Educator",
      "motherCanOfferInternship": "Yes",
      "motherCanVisitWorkplace": "Yes",
      "motherWorkplaceInfo": "ABC International School, Surat",
      "guardianName": "",
      "guardianRelationWithChild": "",
      "guardianMobileNo": "",
      "guardianEmailId": "",
      "guardianQualification": "",
      "guardianEmploymentStatus": "Not Employed",
      "guardianEmploymentSector": "",
      "guardianWorkSpecialty": "",
      "guardianOccupationProfile": "",
      "guardianCanOfferInternship": "",
      "guardianCanVisitWorkplace": "No",
      "guardianWorkplaceInfo": "",
      "isParentDivorced": "No",
      "isChildAdopted": "No",
      "isObservationRequired": "Yes",
      "observationComment": "Child shows good academic interest",
      "isObservationDone": "Yes",
      "observationDoneComment": "Observation completed successfully",
      "observationDoneDateTime": "2024-12-05T10:30:00",
      "isParentInteractionRequired": "Yes",
      "parentInteractionComment": "Initial interaction scheduled",
      "isParentInteractionDone": "Yes",
      "parentInteractionDoneComment": "Interaction completed positively",
      "parentInteractionDoneDateTime": "2024-12-07T15:00:00",
      "isConditionalAdmissionGiven": "No",
      "conditionalAdmissionComment": "",
      "isConsideredForAdmission": "Yes",
      "inchargeComment": "Good candidate for admission",
      "inchargeCommentDateTime": "2024-12-10T14:00:00",
      "reviewerComment": "Approved for admission",
      "reviewerCommentDateTime": "2024-12-11T16:30:00",
      "inquiryMode": "New Admission",
      "inquiryDoneBy": "Priya Patel",
      "inquiryStatus": "Approved",
      "isEftAttended": "Yes",
      "eftType": "Onsite",
      "eftAttendanceDate": "2024-12-06",
      "isAdmissionFormTaken": "Yes",
      "admissionFormDate": "2024-12-05",
      "admissionFormAmount": 5000.00,
      "admissionFormPaymentType": "Online",
      "admissionFormGivenDateTime": "2024-12-05T11:00:00",
      "rollNo": "G1-025",
      "studentId": 10251,
      "admissionGrantedDate": "2024-12-11",
      "dateOfJoin": "2025-01-15",
      "createdBy": 1028,
      "createdDateTime": "2024-12-03T09:30:00",
      "updatedBy": 1032,
      "updatedDateTime": "2024-12-11T16:30:00"
    }
  ],
  "message": "Inquiry Comprehensive Data Report generated successfully.",
  "totalRecords": 1,
  "timestamp": "2024-12-12T10:15:00Z"
}
```

---

## ERROR HANDLING

### Status Response Format

All SPs return a status row at the end of execution:

```json
{
  "isSuccess": 1,
  "message": "Inquiry Basic Detail Report generated successfully."
}
```

OR in case of no records:

```json
{
  "isSuccess": 1,
  "message": "Inquiry Basic Detail Report generated successfully.",
  "totalRecords": 0,
  "data": []
}
```

### Common Error Scenarios & Handling

| Scenario | HTTP Status | Response |
|----------|-------------|----------|
| Invalid academic year | 400 | `{ error: "Invalid academicYearId", code: "INVALID_PARAM" }` |
| Invalid date range (from > to) | 400 | `{ error: "Invalid date range", code: "INVALID_DATE_RANGE" }` |
| Invalid enum value (inquiryStatus) | 400 | `{ error: "Invalid inquiryStatus value", code: "INVALID_ENUM" }` |
| No records found (valid filters) | 200 | `{ success: true, data: [], totalRecords: 0 }` |
| Database timeout | 500 | `{ error: "Database query timeout", code: "TIMEOUT" }` |
| Database error | 500 | `{ error: "Internal server error", code: "DB_ERROR" }` |

### Validation Rules for API

```csharp
// Pseudo-code for parameter validation

if (academicYearId != null && academicYearId < 1)
  throw new ArgumentException("academicYearId must be positive");

if (gradeId != null && gradeId < 1)
  throw new ArgumentException("gradeId must be positive");

if (fromInquiryDate != null && toInquiryDate != null && 
    fromInquiryDate > toInquiryDate)
  throw new ArgumentException("fromInquiryDate cannot be after toInquiryDate");

if (schoolId != null && schoolId < 1)
  throw new ArgumentException("schoolId must be positive");

// Boolean validation (0 or 1 only)
if (isObservationRequired != null && 
    isObservationRequired != 0 && isObservationRequired != 1)
  throw new ArgumentException("isObservationRequired must be 0 or 1");
```

---

## PERFORMANCE OPTIMIZATION

### Recommended Indexes (DBA Task)

```sql
-- Index for Inquiry Status & Date filtering
CREATE NONCLUSTERED INDEX IX_StudentAdmissionInquiryForm_Status_Date
  ON StudentAdmissionInquiryForm (InquiryStatus, InquiryDate)
  INCLUDE (AdmissionID, InquiryNo);

-- Index for Academic Year filtering
CREATE NONCLUSTERED INDEX IX_StudentAdmissionInquiryForm_AcademicYear
  ON StudentAdmissionInquiryForm (AdmissionAcademicYearID)
  INCLUDE (InquiryNo, AdmissionID);

-- Index for Grade filtering
CREATE NONCLUSTERED INDEX IX_StudentAdmissionInquiryForm_Grade
  ON StudentAdmissionInquiryForm (AdmissionGradeID)
  INCLUDE (InquiryNo, AdmissionID);

-- Index for Basic Info lookups
CREATE NONCLUSTERED INDEX IX_StudentAdmissionBasicInfo_InquiryNo
  ON StudentAdmissionBasicInfo (InquiryNo)
  INCLUDE (AdmissionID, FirstName, LastName, StudentUID);

-- Index for Parent Info lookups
CREATE NONCLUSTERED INDEX IX_StudentAdmissionParentInfo_AdmissionID
  ON StudentAdmissionParentInfo (AdmissionID)
  INCLUDE (FatherFirstName, FatherLastName, MotherFirstName, MotherLastName);

-- Index for Sibling lookups
CREATE NONCLUSTERED INDEX IX_StudentAdmissionSiblingDetails_AdmissionID
  ON StudentAdmissionSiblingDetails (AdmissionID)
  INCLUDE (SiblingName);
```

### Expected Query Execution Times

| Scenario | Expected Time | Notes |
|----------|---|---|
| Full dataset (no filters) | < 5 seconds | Typical for 10,000+ inquiries |
| Single academic year | < 2 seconds | Good index usage |
| Date range (30 days) | < 1 second | Very selective filter |
| Combined filters (4-5) | < 3 seconds | Multiple conditions |

### Query Optimization Tips for API Layer

1. **Pagination:** Implement at API layer (not SP)
   ```
   LIMIT {pageSize} OFFSET {(pageNumber-1)*pageSize}
   ```

2. **Caching Strategy:**
   - Cache static lookups (AcademicYear, Grade, Board)
   - Cache report results for 30 seconds (if not real-time)
   - Invalidate on inquiry update

3. **Asynchronous Processing:**
   - For large exports (>1000 rows), use background jobs
   - Return job ID, implement polling endpoint

---

## INTEGRATION EXAMPLES

### Example 1: C# Integration

```csharp
using System;
using System.Data;
using Microsoft.Data.SqlClient;
using System.Collections.Generic;

public class InquiryReportService
{
    private readonly string _connectionString;
    
    public InquiryReportService(string connectionString)
    {
        _connectionString = connectionString;
    }
    
    public List<InquiryBasicDetail> GetBasicDetailsReport(
        int? academicYearId = null,
        int? gradeId = null,
        DateTime? fromDate = null,
        DateTime? toDate = null,
        string inquiryStatus = null,
        int? schoolId = null,
        bool? isObservationRequired = null,
        bool? isParentInteractionRequired = null)
    {
        var results = new List<InquiryBasicDetail>();
        
        using (SqlConnection conn = new SqlConnection(_connectionString))
        {
            using (SqlCommand cmd = new SqlCommand("SP_Report_GetInquiryBasicDetails", conn))
            {
                cmd.CommandType = CommandType.StoredProcedure;
                cmd.CommandTimeout = 300; // 5 minutes
                
                // Add parameters
                cmd.Parameters.AddWithValue("@AcademicYearID", academicYearId ?? (object)DBNull.Value);
                cmd.Parameters.AddWithValue("@GradeID", gradeId ?? (object)DBNull.Value);
                cmd.Parameters.AddWithValue("@FromInquiryDate", fromDate ?? (object)DBNull.Value);
                cmd.Parameters.AddWithValue("@ToInquiryDate", toDate ?? (object)DBNull.Value);
                cmd.Parameters.AddWithValue("@InquiryStatus", inquiryStatus ?? (object)DBNull.Value);
                cmd.Parameters.AddWithValue("@SchoolID", schoolId ?? (object)DBNull.Value);
                cmd.Parameters.AddWithValue("@IsObservationRequired", isObservationRequired ?? (object)DBNull.Value);
                cmd.Parameters.AddWithValue("@IsParentInteractionRequired", isParentInteractionRequired ?? (object)DBNull.Value);
                
                conn.Open();
                
                using (SqlDataReader reader = cmd.ExecuteReader())
                {
                    // First result set: data rows
                    while (reader.Read())
                    {
                        results.Add(new InquiryBasicDetail
                        {
                            Year = reader.GetString(0),
                            Grade = reader.GetString(1),
                            InquiryDate = reader.GetString(2),
                            Name = reader.GetString(3),
                            FskId = reader.GetString(4),
                            BirthDate = reader.GetString(5),
                            Sex = reader.GetString(6),
                            BloodGroup = reader.GetString(7),
                            // ... map remaining fields
                        });
                    }
                    
                    // Second result set: status
                    if (reader.NextResult())
                    {
                        if (reader.Read())
                        {
                            int isSuccess = reader.GetInt32(0);
                            string message = reader.GetString(1);
                            
                            if (isSuccess != 1)
                                throw new Exception(message);
                        }
                    }
                }
            }
        }
        
        return results;
    }
}
```

### Example 2: Node.js/Express Integration

```javascript
const sql = require('mssql');

async function getBasicDetailsReport(filters) {
  try {
    const pool = new sql.ConnectionPool(config);
    await pool.connect();
    
    const request = pool.request();
    
    // Add parameters
    if (filters.academicYearId) 
      request.input('AcademicYearID', sql.Int, filters.academicYearId);
    if (filters.gradeId) 
      request.input('GradeID', sql.Int, filters.gradeId);
    if (filters.fromInquiryDate) 
      request.input('FromInquiryDate', sql.Date, filters.fromInquiryDate);
    if (filters.toInquiryDate) 
      request.input('ToInquiryDate', sql.Date, filters.toInquiryDate);
    if (filters.inquiryStatus) 
      request.input('InquiryStatus', sql.VarChar(50), filters.inquiryStatus);
    if (filters.schoolId) 
      request.input('SchoolID', sql.Int, filters.schoolId);
    if (filters.isObservationRequired != null) 
      request.input('IsObservationRequired', sql.Bit, filters.isObservationRequired);
    if (filters.isParentInteractionRequired != null) 
      request.input('IsParentInteractionRequired', sql.Bit, filters.isParentInteractionRequired);
    
    const result = await request.execute('SP_Report_GetInquiryBasicDetails');
    
    // First recordset: data
    const data = result.recordsets[0];
    
    // Second recordset: status
    const status = result.recordsets[1][0];
    
    if (status.IsSuccess !== 1) {
      throw new Error(status.Message);
    }
    
    return {
      success: true,
      data: data,
      totalRecords: data.length,
      message: status.Message,
      timestamp: new Date().toISOString()
    };
    
  } catch (error) {
    console.error('Error executing report SP:', error);
    throw error;
  } finally {
    pool.close();
  }
}
```

### Example 3: Python Integration

```python
import pyodbc
import pandas as pd
from datetime import datetime

class InquiryReportService:
    def __init__(self, connection_string):
        self.connection_string = connection_string
    
    def get_basic_details_report(self,
        academic_year_id=None,
        grade_id=None,
        from_inquiry_date=None,
        to_inquiry_date=None,
        inquiry_status=None,
        school_id=None,
        is_observation_required=None,
        is_parent_interaction_required=None):
        
        conn = pyodbc.connect(self.connection_string)
        cursor = conn.cursor()
        
        # Build SP call with parameters
        params = [
            academic_year_id,
            grade_id,
            from_inquiry_date,
            to_inquiry_date,
            inquiry_status,
            school_id,
            is_observation_required,
            is_parent_interaction_required
        ]
        
        cursor.execute("""
            EXEC SP_Report_GetInquiryBasicDetails
            @AcademicYearID = ?,
            @GradeID = ?,
            @FromInquiryDate = ?,
            @ToInquiryDate = ?,
            @InquiryStatus = ?,
            @SchoolID = ?,
            @IsObservationRequired = ?,
            @IsParentInteractionRequired = ?
        """, params)
        
        # Fetch data rows
        columns = [desc[0] for desc in cursor.description]
        data_rows = cursor.fetchall()
        
        # Convert to DataFrame
        df = pd.DataFrame(data_rows, columns=columns)
        
        # Fetch status row (next result set)
        cursor.nextset()
        status = cursor.fetchone()
        
        conn.close()
        
        if status[0] != 1:  # isSuccess
            raise Exception(status[1])
        
        return {
            'success': True,
            'data': df.to_dict('records'),
            'totalRecords': len(df),
            'message': status[1],
            'timestamp': datetime.now().isoformat() + 'Z'
        }
```

---

## COMMON API SCENARIOS

### Scenario 1: Get All Grade 1 Inquiries for 2024-25 Academic Year

**API Call:**
```
GET /api/inquiries/reports/basic-details?academicYearId=1&gradeId=1
```

**SP Execution:**
```sql
EXEC SP_Report_GetInquiryBasicDetails
  @AcademicYearID = 1,
  @GradeID = 1,
  @FromInquiryDate = NULL,
  @ToInquiryDate = NULL,
  @InquiryStatus = NULL,
  @SchoolID = NULL,
  @IsObservationRequired = NULL,
  @IsParentInteractionRequired = NULL
```

**Expected Response:** All Grade 1 inquiries with complete details

---

### Scenario 2: Filter Inquiries Requiring Observation

**API Call:**
```
GET /api/inquiries/reports/basic-details?academicYearId=1&isObservationRequired=1
```

**SP Execution:**
```sql
EXEC SP_Report_GetInquiryBasicDetails
  @AcademicYearID = 1,
  @IsObservationRequired = 1
```

**Expected Response:** Only inquiries marked for observation

---

### Scenario 3: Date Range Report for Admission Analysis

**API Call:**
```
GET /api/inquiries/reports/comprehensive?fromInquiryDate=2024-11-01&toInquiryDate=2024-12-31
```

**SP Execution:**
```sql
EXEC SP_Report_GetInquiryComprehensiveData
  @FromInquiryDate = '2024-11-01',
  @ToInquiryDate = '2024-12-31'
```

**Expected Response:** All inquiries in November-December for comprehensive analysis

---

### Scenario 4: Parent Career Partnership Report

**API Call:**
```
GET /api/inquiries/reports/parent-information?academicYearId=1&gradeId=1
```

**SP Execution:**
```sql
EXEC SP_Report_GetInquiryParentInformation
  @AcademicYearID = 1,
  @GradeID = 1
```

**Expected Response:** Parent details to identify internship/career partnership opportunities

---

### Scenario 5: Exported Data for Excel Report

**API Call:**
```
GET /api/inquiries/reports/comprehensive?academicYearId=1
Content-Type: application/vnd.openxmlformats-officedocument.spreadsheetml.sheet
```

**Processing:**
1. API calls comprehensive SP
2. Converts result to Excel format
3. Returns file download

**Notes:**
- 110+ columns suitable for wide Excel sheets
- Use "Freeze Panes" on header row
- Apply auto-filters for filtering in Excel
- Format date columns as DATE
- Format currency columns as CURRENCY

---

## SUMMARY

These three stored procedures provide flexible, performant reporting for the entire inquiry workflow. The design enables:

✔ Multiple consumption patterns (REST API, Reports, Direct DB Access)  
✔ Flexible filtering on key dimensions  
✔ Audit trail and change tracking  
✔ API-ready flat JSON conversion  
✔ Excel export capability  
✔ Performance-optimized queries  

All three SPs follow consistent patterns and naming conventions, making them easy to version, maintain, and extend.

