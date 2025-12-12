# INQUIRY REPORT SPs - IMPLEMENTATION & TESTING GUIDE
**Version:** 1.0  
**Date:** 12-Dec-2025  
**Author:** Lavesh Paryani

---

## DEPLOYMENT CHECKLIST

### Pre-Deployment (DBA)

- [ ] Verify all three SP files exist in project
  - [ ] SP_Report_GetInquiryBasicDetails.sql
  - [ ] SP_Report_GetInquiryParentInformation.sql
  - [ ] SP_Report_GetInquiryComprehensiveData.sql

- [ ] Review SP syntax and compilation
  ```sql
  -- Run each SP individually in SSMS to verify no syntax errors
  EXEC SP_Report_GetInquiryBasicDetails
  ```

- [ ] Create recommended indexes (Performance)
  ```sql
  CREATE NONCLUSTERED INDEX IX_StudentAdmissionInquiryForm_Status_Date
    ON StudentAdmissionInquiryForm (InquiryStatus, InquiryDate)
    INCLUDE (AdmissionID, InquiryNo);
  
  CREATE NONCLUSTERED INDEX IX_StudentAdmissionInquiryForm_AcademicYear
    ON StudentAdmissionInquiryForm (AdmissionAcademicYearID)
    INCLUDE (InquiryNo, AdmissionID);
  
  CREATE NONCLUSTERED INDEX IX_StudentAdmissionInquiryForm_Grade
    ON StudentAdmissionInquiryForm (AdmissionGradeID)
    INCLUDE (InquiryNo, AdmissionID);
  
  CREATE NONCLUSTERED INDEX IX_StudentAdmissionBasicInfo_InquiryNo
    ON StudentAdmissionBasicInfo (InquiryNo)
    INCLUDE (AdmissionID, FirstName, LastName, StudentUID);
  
  CREATE NONCLUSTERED INDEX IX_StudentAdmissionParentInfo_AdmissionID
    ON StudentAdmissionParentInfo (AdmissionID)
    INCLUDE (FatherFirstName, FatherLastName, MotherFirstName, MotherLastName);
  
  CREATE NONCLUSTERED INDEX IX_StudentAdmissionSiblingDetails_AdmissionID
    ON StudentAdmissionSiblingDetails (AdmissionID)
    INCLUDE (SiblingName);
  ```

- [ ] Grant execute permissions to API service account
  ```sql
  GRANT EXECUTE ON SP_Report_GetInquiryBasicDetails 
    TO [ServiceAccount]
  
  GRANT EXECUTE ON SP_Report_GetInquiryParentInformation 
    TO [ServiceAccount]
  
  GRANT EXECUTE ON SP_Report_GetInquiryComprehensiveData 
    TO [ServiceAccount]
  ```

- [ ] Verify database connectivity from application server

---

### Deployment

- [ ] Deploy SPs to production database using Visual Studio SSDT or SSMS
- [ ] Verify SPs are registered in database
  ```sql
  SELECT name FROM sys.objects WHERE type = 'P' AND name LIKE 'SP_Report_GetInquiry%'
  ```

- [ ] Test SP execution in production environment
  ```sql
  EXEC SP_Report_GetInquiryBasicDetails
  EXEC SP_Report_GetInquiryParentInformation
  EXEC SP_Report_GetInquiryComprehensiveData
  ```

- [ ] Run performance baseline tests
- [ ] Document baseline execution times
- [ ] Set up monitoring/alerting for query performance

---

## FUNCTIONAL TESTING

### Test Case 1: Basic Details Report - No Filters

**Test:** Execute SP without any filters
```sql
EXEC SP_Report_GetInquiryBasicDetails
```

**Expected:** 
- ✓ Returns all inquiry records
- ✓ First result set contains data rows (58 columns)
- ✓ Second result set contains status message (isSuccess=1)
- ✓ Execution time < 5 seconds

---

### Test Case 2: Basic Details Report - Single Filter (AcademicYearID)

**Test:**
```sql
EXEC SP_Report_GetInquiryBasicDetails
  @AcademicYearID = 1
```

**Expected:**
- ✓ Returns only inquiries for Academic Year 1
- ✓ Count matches manual query verification
- ✓ All years shown = 2024-25 (or appropriate year)
- ✓ Execution time < 2 seconds

---

### Test Case 3: Basic Details Report - Multiple Filters

**Test:**
```sql
EXEC SP_Report_GetInquiryBasicDetails
  @AcademicYearID = 1,
  @GradeID = 3,
  @FromInquiryDate = '2024-01-01',
  @ToInquiryDate = '2024-12-31',
  @IsObservationRequired = 1
```

**Expected:**
- ✓ Returns only records matching ALL criteria
- ✓ Grade column = 'Grade 3' for all rows
- ✓ Inquiry Date between specified range
- ✓ Is Observation Required = 'Yes' for all rows
- ✓ Execution time < 3 seconds

---

### Test Case 4: Parent Information Report - Valid Data

**Test:**
```sql
EXEC SP_Report_GetInquiryParentInformation
  @AcademicYearID = 1,
  @GradeID = 1
```

**Expected:**
- ✓ Returns parent details only for records with parent info
- ✓ Father/Mother name concatenated correctly
- ✓ Employment status derived correctly (Employed/Not Employed)
- ✓ All guardian fields present (even if NULL)
- ✓ Is Parent Divorced/Adopted flags correct

---

### Test Case 5: Comprehensive Data Report - Full Integration

**Test:**
```sql
EXEC SP_Report_GetInquiryComprehensiveData
  @AcademicYearID = 1
```

**Expected:**
- ✓ Returns 110+ columns covering both basic and parent data
- ✓ Row count ≤ basic details report count
- ✓ Student name matches in both student/parent sections
- ✓ All dates in YYYY-MM-DDTHH:MM:SS format
- ✓ Boolean fields as Yes/No strings
- ✓ Execution time < 5 seconds

---

### Test Case 6: NULL Handling - Missing Parent Info

**Test:**
```sql
EXEC SP_Report_GetInquiryBasicDetails
EXEC SP_Report_GetInquiryParentInformation
```

**Expected:**
- ✓ Basic Details: Returns all inquiries regardless of parent info
- ✓ Parent Info: Returns only inquiries WITH parent info (outer WHERE clause)
- ✓ Missing fields show as empty strings, not NULL

---

### Test Case 7: Date Range Boundary Testing

**Test:**
```sql
-- Test 1: From date only
EXEC SP_Report_GetInquiryBasicDetails
  @FromInquiryDate = '2024-01-01'

-- Test 2: To date only
EXEC SP_Report_GetInquiryBasicDetails
  @ToInquiryDate = '2024-12-31'

-- Test 3: Inverted range (should return all - no validation)
EXEC SP_Report_GetInquiryBasicDetails
  @FromInquiryDate = '2024-12-31',
  @ToInquiryDate = '2024-01-01'
```

**Expected:**
- ✓ Test 1: Returns all records >= from date
- ✓ Test 2: Returns all records <= to date
- ✓ Test 3: Returns empty (no records between inverted range)

---

### Test Case 8: Character Encoding & Special Characters

**Test Data:**
- Names with Hindi/Gujarati characters
- Addresses with special characters (-, &, ', etc.)
- Email with special characters
- Description fields with line breaks

**Test:**
```sql
SELECT * FROM StudentAdmissionBasicInfo 
WHERE FirstName LIKE '%[अ-ह]%'  -- Hindi characters

EXEC SP_Report_GetInquiryBasicDetails
```

**Expected:**
- ✓ Special characters preserved correctly
- ✓ Concatenated fields handle special characters
- ✓ No truncation or corruption

---

### Test Case 9: Large Dataset Performance

**Test:**
```sql
-- Execute with large result set
EXEC SP_Report_GetInquiryComprehensiveData
-- (assuming 5000+ records match filters)
```

**Expected:**
- ✓ Execution completes within 5 seconds
- ✓ Memory usage reasonable (< 500MB)
- ✓ No query timeout errors
- ✓ No blocking of other users

---

### Test Case 10: Empty Result Set Handling

**Test:**
```sql
EXEC SP_Report_GetInquiryBasicDetails
  @AcademicYearID = 999  -- Non-existent year
```

**Expected:**
- ✓ Returns empty first result set (0 rows)
- ✓ Status message still returned: "Inquiry Basic Detail Report generated successfully."
- ✓ isSuccess = 1 (not error)

---

## DATA VALIDATION TESTING

### Column Count Verification

```sql
-- Basic Details: Should return 58 named columns (plus audit fields)
EXEC SP_Report_GetInquiryBasicDetails @GradeID = 1

-- Verify column count
sp_executesql N'SELECT COUNT(*) as ColumnCount 
  FROM information_schema.columns 
  WHERE table_catalog = DB_NAME()'
```

### Column Order Verification

**Expected Order (Basic Details):**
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
... (continue through all 58 columns)

---

### Data Type Validation

| Column Name | Expected Type | Validation |
|---|---|---|
| Year | VARCHAR(50) | Academic year format |
| Grade | VARCHAR(100) | Grade name |
| Inquiry Date | VARCHAR(10) | YYYY-MM-DD |
| Birth Date | VARCHAR(10) | YYYY-MM-DD |
| Sex | VARCHAR(10) | 'Male' or 'Female' |
| Blood Group | VARCHAR(12) | Valid blood group codes |
| Emergency Mobile No | VARCHAR(15) | 10-digit phone |
| Is Observation Required? | VARCHAR(3) | 'Yes' or 'No' |
| Observation Done DateTime | VARCHAR(19) | YYYY-MM-DDTHH:MM:SS |
| Admission Form Amount | DECIMAL(18,2) | Positive number |

---

## INTEGRATION TESTING

### API Layer Integration

```csharp
// Test API endpoint with various parameter combinations

[TestMethod]
public void TestBasicDetailsReportAPI()
{
    var client = new HttpClient();
    var response = client.GetAsync(
        "https://api.school.com/api/inquiries/reports/basic-details?academicYearId=1&gradeId=1"
    ).Result;
    
    Assert.IsTrue(response.IsSuccessStatusCode);
    Assert.AreEqual("application/json", response.Content.Headers.ContentType.MediaType);
    
    var content = response.Content.ReadAsStringAsync().Result;
    var result = JsonConvert.DeserializeObject(content);
    
    Assert.IsNotNull(result["data"]);
    Assert.IsTrue(result["success"]);
    Assert.IsTrue(result["totalRecords"] >= 0);
}
```

### Export to Excel Integration

```csharp
// Test Excel export functionality
[TestMethod]
public void TestBasicDetailsReportExcelExport()
{
    var reportData = service.GetBasicDetailsReport(academicYearId: 1);
    
    using (var workbook = new XLWorkbook())
    {
        var worksheet = workbook.Worksheets.Add("Inquiry Report");
        
        // Add headers
        var row = 1;
        foreach (var property in reportData[0].GetType().GetProperties())
        {
            worksheet.Cell(row, property.Name).Value = property.Name;
        }
        
        // Add data rows
        for (int i = 0; i < reportData.Count; i++)
        {
            row++;
            // Populate cell values
        }
        
        workbook.SaveAs("InquiryReport.xlsx");
    }
    
    Assert.IsTrue(File.Exists("InquiryReport.xlsx"));
}
```

---

## PERFORMANCE TESTING

### Execution Plan Analysis

```sql
-- Enable actual execution plan
SET STATISTICS IO ON;
SET STATISTICS TIME ON;

EXEC SP_Report_GetInquiryBasicDetails
  @AcademicYearID = 1

-- Review:
-- - Table scans vs. index seeks (should be seeks)
-- - IO statistics (logical reads)
-- - CPU time and elapsed time
```

### Stress Testing

```sql
-- Execute multiple concurrent calls
-- Expected: All complete within timeout (300 seconds)
-- Monitor: CPU usage, memory, blocking

EXEC sp_who  -- Check for blocking
EXEC sp_whoisactive  -- Extended monitoring
```

### Benchmark Baseline

Record these metrics before/after each deployment:

| Test Case | Scenario | Expected Time | Actual Time | Notes |
|---|---|---|---|---|
| 1 | No filters, full dataset | < 5 sec | ___ | All inquiries |
| 2 | AcademicYear filter only | < 2 sec | ___ | Should use index |
| 3 | Grade + AcademicYear | < 2 sec | ___ | Covering index |
| 4 | Date range 30 days | < 1 sec | ___ | Highly selective |
| 5 | All filters combined | < 3 sec | ___ | Multiple conditions |
| 6 | Parent Info report | < 3 sec | ___ | Extra JOINs |
| 7 | Comprehensive report | < 5 sec | ___ | Most complex |

---

## PRODUCTION MONITORING

### Key Metrics to Monitor

1. **Query Execution Time**
   - Alert if > 10 seconds
   - Track trends

2. **Row Count Returned**
   - Monitor for data anomalies
   - Spike detection

3. **Error Rate**
   - Track sp_executesql errors
   - Monitor timeout errors

4. **User Concurrency**
   - Max concurrent users
   - Blocking detection

### Sample Monitoring Query

```sql
-- Check long-running queries
SELECT 
    session_id,
    start_time,
    status,
    command,
    sql_text = (SELECT text FROM sys.dm_exec_sql_text(sql_handle)),
    elapsed_time_sec = DATEDIFF(SECOND, start_time, GETDATE()),
    cpu_time
FROM sys.dm_exec_requests
WHERE session_id > 50
ORDER BY elapsed_time_sec DESC
```

---

## TROUBLESHOOTING GUIDE

### Issue 1: "The statement did not return a result set"

**Cause:** API expecting result set but SP throws error

**Solution:**
```sql
-- Verify SP compiles without syntax errors
ALTER PROCEDURE ... (test compilation)

-- Check for RAISERROR statements in SP
-- Ensure all code paths return a result set
```

---

### Issue 2: Query Timeout

**Cause:** No indexes, missing statistics, large dataset

**Solution:**
```sql
-- Create missing indexes (see Pre-Deployment section)
-- Update statistics
UPDATE STATISTICS StudentAdmissionInquiryForm
UPDATE STATISTICS StudentAdmissionBasicInfo
UPDATE STATISTICS StudentAdmissionParentInfo

-- Increase command timeout in API (up to 300 seconds)
```

---

### Issue 3: Memory Pressure / Out Of Memory

**Cause:** Large result set (110+ columns × 10,000+ rows)

**Solution:**
- Implement pagination at API layer
- Use OFFSET/FETCH in future SP version
- Implement asynchronous export for large datasets

---

### Issue 4: Incorrect Column Values (Empty/NULL)

**Cause:** LEFT JOINs returning NULL, missing data in tables

**Solution:**
```sql
-- Verify source data exists
SELECT COUNT(*) FROM StudentAdmissionBasicInfo
SELECT COUNT(*) FROM StudentAdmissionParentInfo

-- Check ISNULL/COALESCE logic in SP
-- Verify JOIN relationships
```

---

### Issue 5: Character Encoding Issues

**Cause:** Unicode/special characters corrupted in output

**Solution:**
```sql
-- Ensure columns use NVARCHAR, not VARCHAR
-- Verify collation consistency:
SELECT name, collation_name 
FROM sys.databases WHERE name = 'SchoolERPAdminDB'

-- Convert responses to UTF-8 at API layer
```

---

## MAINTENANCE SCHEDULE

### Weekly
- [ ] Monitor SP execution times
- [ ] Check for blocking/performance degradation
- [ ] Review error logs

### Monthly
- [ ] Update table statistics
  ```sql
  EXEC sp_updatestats @resample = 'RESAMPLE'
  ```

- [ ] Review execution plans
- [ ] Check index fragmentation
  ```sql
  SELECT 
      OBJECT_NAME(ips.object_id) as TableName,
      i.name as IndexName,
      ips.avg_fragmentation_in_percent
  FROM sys.dm_db_index_physical_stats(
      DB_ID(), NULL, NULL, NULL, 'LIMITED') ips
  INNER JOIN sys.indexes i 
      ON ips.object_id = i.object_id 
      AND ips.index_id = i.index_id
  WHERE ips.avg_fragmentation_in_percent > 10
  ```

### Quarterly
- [ ] Review and optimize long-running queries
- [ ] Analyze stored procedure usage patterns
- [ ] Plan capacity expansion if needed
- [ ] Update API documentation with performance findings

---

## DOCUMENTATION UPDATES

After deployment, update:

- [ ] API documentation (Swagger/OpenAPI)
- [ ] Developer wiki with SP usage
- [ ] Support team runbook
- [ ] Performance baseline documentation
- [ ] Disaster recovery procedures

---

## SIGN-OFF CHECKLIST

- [ ] DBA: SPs deployed, indexes created, permissions granted
- [ ] QA: All test cases passed, performance verified
- [ ] Dev Lead: API integration complete, tested
- [ ] Product Owner: Report output meets requirements
- [ ] DevOps: Monitoring configured, alerts set