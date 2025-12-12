# Stored Procedure Update Summary
## Inquiry Report Module - Required Updates

**Author:** Lavesh Paryani  
**Date:** 12-Dec-2025  
**Version:** 1.0

---

## OVERVIEW

The stored procedures for Inquiry Reports are already well-structured and production-ready. However, one minor enhancement is recommended to improve the "Gujarati Level Selection" field derivation.

---

## REQUIRED UPDATES

### 1. SP_Report_GetInquiryBasicDetails

**Update Required:** Add LEFT JOIN to `StudentAdmissionLanguageDtl` table and derive Gujarati Level Selection from language preference fields.

**Current Implementation:**
```sql
-- ===== LANGUAGE PREFERENCE (Placeholder - from StudentAdmissionLanguageDtl) =====
'' AS [Gujarati Level Selection],
```

**Recommended Update:**
```sql
-- ===== LANGUAGE PREFERENCE (Derived from StudentAdmissionLanguageDtl) =====
CASE 
    WHEN SALD.LangPreferanceWithSchool IS NOT NULL AND SALD.LangPreferanceWithSchool LIKE '%Gujarati%' 
    THEN SALD.LangPreferanceWithSchool
    WHEN SALD.ChildStudyLangPreferance IS NOT NULL AND SALD.ChildStudyLangPreferance LIKE '%Gujarati%'
    THEN SALD.ChildStudyLangPreferance
    ELSE ''
END AS [Gujarati Level Selection],
```

**Additional Change Required:**
Add LEFT JOIN in the FROM clause:
```sql
LEFT JOIN StudentAdmissionLanguageDtl SALD
    ON SABI.AdmissionID = SALD.AdmissionID
```

**Location in SP:**
- Line 147-148: Update the SELECT field
- Line 161-166: Add the LEFT JOIN after `StudentAdmissionSiblingDetails` join

---

## SQL UPDATE SCRIPT

```sql
-- =============================================
-- Update SP_Report_GetInquiryBasicDetails
-- Add LanguageDtl join and derive Gujarati Level Selection
-- =============================================

ALTER PROCEDURE [dbo].[SP_Report_GetInquiryBasicDetails]
    @AcademicYearID INT = NULL,
    @GradeID INT = NULL,
    @FromInquiryDate DATE = NULL,
    @ToInquiryDate DATE = NULL,
    @InquiryStatus VARCHAR(50) = NULL,
    @SchoolID INT = NULL,
    @IsObservationRequired BIT = NULL,
    @IsParentInteractionRequired BIT = NULL
AS
BEGIN
    SET NOCOUNT ON;

    -- Set default dates if not provided
    DECLARE @StartDate DATE = ISNULL(@FromInquiryDate, '1900-01-01');
    DECLARE @EndDate DATE = ISNULL(@ToInquiryDate, '2999-12-31');

    -- Main query with optimized JOINs and CTEs
    ;WITH InquiryData AS
    (
        SELECT
            -- ===== YEAR & GRADE SECTION =====
            AY.AcademicYear AS [Year],
            G.GradeName AS [Grade],
            
            -- ===== INQUIRY & INQUIRY DATE =====
            CONVERT(VARCHAR(10), SAIF.InquiryDate, 120) AS [Inquiry Date],
            
            -- ===== STUDENT IDENTIFYING INFORMATION =====
            CASE 
                WHEN SABI.FirstName IS NOT NULL 
                THEN ISNULL(SABI.FirstName, '') + ' ' + 
                     ISNULL(SABI.LastName, '')
                ELSE ISNULL(SAIF.FirstName, '') + ' ' + 
                     ISNULL(SAIF.LastName, '')
            END AS [Name],
            
            ISNULL(SABI.StudentUID, '') AS [FSK ID],
            CONVERT(VARCHAR(10), SABI.BirthDate, 120) AS [Birth Date],
            CASE WHEN SABI.Gender = 1 THEN 'Male' WHEN SABI.Gender = 0 THEN 'Female' ELSE '' END AS [Sex],
            ISNULL(SABI.BloodGroup, '') AS [Blood Group],
            
            -- ===== CONTACT INFORMATION =====
            ISNULL(SABI.EmergencyMobileNo, '') AS [Emergency Mobile No],
            
            -- ===== AADHAR CARDS =====
            ISNULL(SABI.AadharCardNo, '') AS [Student Aadhar Card No],
            CASE 
                WHEN SABI.FirstName IS NOT NULL 
                THEN ISNULL(SABI.FirstName, '') + ' ' + ISNULL(SABI.LastName, '')
                ELSE ISNULL(SAIF.FirstName, '') + ' ' + ISNULL(SAIF.LastName, '')
            END AS [Student Name As Per Aadhar Card],
            
            -- Father/Mother Aadhar - NOTE: Not in provided schema, placeholder for API layer
            '' AS [Father Aadhar Card No],
            '' AS [Mother Aadhar Card No],
            
            -- ===== DEMOGRAPHIC INFORMATION =====
            ISNULL(SABI.Nationality, '') AS [Nationality],
            ISNULL(SABI.FoodOption, '') AS [Food Option],
            
            -- ===== PRESENT RESIDENTIAL ADDRESS =====
            ISNULL(SABI.CurrentAddress1, '') + 
            CASE WHEN SABI.CurrentAddress2 IS NOT NULL THEN ', ' + SABI.CurrentAddress2 ELSE '' END +
            CASE WHEN SABI.CurrentCity IS NOT NULL THEN ', ' + SABI.CurrentCity ELSE '' END +
            CASE WHEN SABI.CurrentState IS NOT NULL THEN ', ' + SABI.CurrentState ELSE '' END +
            CASE WHEN SABI.CurrentPinCode IS NOT NULL THEN ' - ' + SABI.CurrentPinCode ELSE '' END 
            AS [Present Residential Address],
            
            -- ===== PERMANENT RESIDENTIAL ADDRESS =====
            ISNULL(SABI.PermanentAddress1, '') + 
            CASE WHEN SABI.PermanentAddress2 IS NOT NULL THEN ', ' + SABI.PermanentAddress2 ELSE '' END +
            CASE WHEN SABI.PermanentCity IS NOT NULL THEN ', ' + SABI.PermanentCity ELSE '' END +
            CASE WHEN SABI.PermanentState IS NOT NULL THEN ', ' + SABI.PermanentState ELSE '' END +
            CASE WHEN SABI.PermanentPinCode IS NOT NULL THEN ' - ' + SABI.PermanentPinCode ELSE '' END 
            AS [Permanent Residential Address],
            
            -- ===== TRANSPORT INFORMATION (Placeholders - not in schema) =====
            '' AS [Pick Up Zone],
            '' AS [Pick Up Area],
            '' AS [Pick Up Stop Name],
            '' AS [Pick Up Stop Code],
            '' AS [Drop Off Zone],
            '' AS [Drop Off Area],
            '' AS [Drop Off Stop Name],
            '' AS [Drop Off Stop Code],
            
            -- ===== SCHOOL PREFERENCES (Placeholders - not in schema) =====
            '' AS [AS Preference1],
            '' AS [AS Preference2],
            '' AS [PS Preference1],
            '' AS [PS Preference2],
            
            -- ===== CLOTHING & SIBLING INFO =====
            '' AS [House T-shirt],
            ISNULL(SAIF.SiblingRollNo, '') AS [Sibling RollNo],
            ISNULL(SASD.SiblingName, '') AS [Sibling Student Name],
            
            -- ===== SCHOOL IDENTIFIERS =====
            ISNULL(SABI.StudentUID, '') AS [School UID],
            ISNULL(SABI.SchoolDISECode, '') AS [School DISE Code],
            
            -- ===== OBSERVATION SECTION =====
            CASE WHEN SAIF.IsObservationRequire = 1 THEN 'Yes' ELSE 'No' END AS [Is Observation Required?],
            ISNULL(SAIF.ObservationComment, '') AS [Observation Comment],
            CASE WHEN SAIF.IsObservationDone = 1 THEN 'Yes' ELSE 'No' END AS [Is Observation Done?],
            ISNULL(SAIF.ObservationDoneComment, '') AS [Observation Done Comment],
            CONVERT(VARCHAR(19), SAIF.ObservationDoneDate, 120) AS [ObservationDoneDateTime],
            
            -- ===== PARENT INTERACTION SECTION =====
            CASE WHEN SAIF.IsParentInteractionRequire = 1 THEN 'Yes' ELSE 'No' END AS [Is Parent Interaction Required?],
            ISNULL(SAIF.ParentInteractionComment, '') AS [Parent Interaction Comment],
            CASE WHEN SAIF.IsParentInteractionDone = 1 THEN 'Yes' ELSE 'No' END AS [Is Parent Interaction Done?],
            ISNULL(SAIF.ParentInteractionDoneComment, '') AS [Parent Interaction Done Comment],
            
            -- ===== ADMISSION DECISION SECTION =====
            CASE WHEN SAIF.IsConditionalAdmission = 1 THEN 'Yes' ELSE 'No' END AS [Is Conditional Admission Given?],
            ISNULL(SAIF.ConditionalAdmissionComment, '') AS [Conditional Admission Comment],
            CASE WHEN SAIF.IsConsideredForAdmission = 1 THEN 'Yes' ELSE 'No' END AS [Is Considered For Admission?],
            ISNULL(SAIF.InchargeComment, '') AS [Incharge Comment],
            CONVERT(VARCHAR(19), SAIF.CreatedDateTime, 120) AS [Incharge Comment DateTime],
            ISNULL(SAIF.ReviewComment, '') AS [Reviewer Comment],
            CONVERT(VARCHAR(19), SAIF.Updateddatetime, 120) AS [Reviewer Comment DateTime],
            
            -- ===== INQUIRY MODE & STAFF SECTION =====
            ISNULL(SAIF.InquiryType, '') AS [Inquiry Mode],
            ISNULL(SAIF.StaffNameWorkingAtFS, '') AS [Inquiry Done By],
            
            -- ===== LANGUAGE PREFERENCE (Derived from StudentAdmissionLanguageDtl) =====
            CASE 
                WHEN SALD.LangPreferanceWithSchool IS NOT NULL AND SALD.LangPreferanceWithSchool LIKE '%Gujarati%' 
                THEN SALD.LangPreferanceWithSchool
                WHEN SALD.ChildStudyLangPreferance IS NOT NULL AND SALD.ChildStudyLangPreferance LIKE '%Gujarati%'
                THEN SALD.ChildStudyLangPreferance
                ELSE ''
            END AS [Gujarati Level Selection],
            
            -- ===== AUDIT FIELDS =====
            SAIF.CreatedBy,
            SAIF.Createddatetime,
            SAIF.Updatedby,
            SAIF.Updateddatetime,
            SAIF.InquiryNo,
            SABI.AdmissionID
        
        FROM StudentAdmissionInquiryForm SAIF
        LEFT JOIN StudentAdmissionBasicInfo SABI
            ON SAIF.InquiryNo = SABI.InquiryNo
        LEFT JOIN StudentAdmissionSiblingDetails SASD
            ON SABI.AdmissionID = SASD.AdmissionID
        LEFT JOIN StudentAdmissionLanguageDtl SALD
            ON SABI.AdmissionID = SALD.AdmissionID
        LEFT JOIN dbo.AcademicYear AY
            ON SAIF.AdmissionAcademicYearID = AY.AcademicYearID
        LEFT JOIN dbo.Grade G
            ON SAIF.AdmissionGradeID = G.GradeID
        
        WHERE 1 = 1
            AND (@AcademicYearID IS NULL OR SAIF.AdmissionAcademicYearID = @AcademicYearID)
            AND (@GradeID IS NULL OR SAIF.AdmissionGradeID = @GradeID)
            AND (@FromInquiryDate IS NULL OR SAIF.InquiryDate >= @StartDate)
            AND (@ToInquiryDate IS NULL OR SAIF.InquiryDate <= @EndDate)
            AND (@InquiryStatus IS NULL OR SAIF.InquiryStatus = @InquiryStatus)
            AND (@SchoolID IS NULL OR SAIF.SchoolID = @SchoolID)
            AND (@IsObservationRequired IS NULL OR SAIF.IsObservationRequire = @IsObservationRequired)
            AND (@IsParentInteractionRequired IS NULL OR SAIF.IsParentInteractionRequire = @IsParentInteractionRequired)
    )
    SELECT
        [Year],
        [Grade],
        [Inquiry Date],
        [Name],
        [FSK ID],
        [Birth Date],
        [Sex],
        [Blood Group],
        [Emergency Mobile No],
        [Student Aadhar Card No],
        [Student Name As Per Aadhar Card],
        [Father Aadhar Card No],
        [Mother Aadhar Card No],
        [Nationality],
        [Food Option],
        [Present Residential Address],
        [Permanent Residential Address],
        [Pick Up Zone],
        [Pick Up Area],
        [Pick Up Stop Name],
        [Pick Up Stop Code],
        [Drop Off Zone],
        [Drop Off Area],
        [Drop Off Stop Name],
        [Drop Off Stop Code],
        [AS Preference1],
        [AS Preference2],
        [PS Preference1],
        [PS Preference2],
        [House T-shirt],
        [Sibling RollNo],
        [Sibling Student Name],
        [School UID],
        [School DISE Code],
        [Is Observation Required?],
        [Observation Comment],
        [Is Observation Done?],
        [Observation Done Comment],
        [ObservationDoneDateTime],
        [Is Parent Interaction Required?],
        [Parent Interaction Comment],
        [Is Parent Interaction Done?],
        [Parent Interaction Done Comment],
        [Is Conditional Admission Given?],
        [Conditional Admission Comment],
        [Is Considered For Admission?],
        [Incharge Comment],
        [Incharge Comment DateTime],
        [Reviewer Comment],
        [Reviewer Comment DateTime],
        [Inquiry Mode],
        [Inquiry Done By],
        [Gujarati Level Selection]
    FROM InquiryData
    ORDER BY [Year] DESC, [Grade] ASC, [Inquiry Date] DESC;

    -- Return execution status
    SELECT 1 AS IsSuccess, 'Inquiry Basic Detail Report generated successfully.' AS Message;

END;
GO
```

---

## VERIFICATION

After applying the update, verify the SP works correctly:

```sql
-- Test the updated SP
EXEC SP_Report_GetInquiryBasicDetails 
    @AcademicYearID = 1, 
    @GradeID = NULL, 
    @FromInquiryDate = '2024-01-01', 
    @ToInquiryDate = '2024-12-31',
    @InquiryStatus = NULL,
    @SchoolID = 1,
    @IsObservationRequired = NULL,
    @IsParentInteractionRequired = NULL;

-- Verify Gujarati Level Selection is populated where language data exists
SELECT 
    [Name],
    [Gujarati Level Selection]
FROM (
    EXEC SP_Report_GetInquiryBasicDetails 
        @AcademicYearID = 1, 
        @GradeID = NULL, 
        @FromInquiryDate = NULL, 
        @ToInquiryDate = NULL,
        @InquiryStatus = NULL,
        @SchoolID = 1,
        @IsObservationRequired = NULL,
        @IsParentInteractionRequired = NULL
) AS ReportData
WHERE [Gujarati Level Selection] <> '';
```

---

## STATUS OF OTHER SPs

### ✅ SP_Report_GetInquiryParentInformation
**Status:** No updates required. SP is production-ready and matches all requirements.

### ✅ SP_Report_GetInquiryComprehensiveData
**Status:** No updates required. SP is production-ready and matches all requirements.

---

## SUMMARY

1. **SP_Report_GetInquiryBasicDetails:** Minor update recommended for Gujarati Level Selection derivation
2. **SP_Report_GetInquiryParentInformation:** No changes needed
3. **SP_Report_GetInquiryComprehensiveData:** No changes needed

All SPs are well-structured, use proper JOINs, handle NULLs gracefully, and return data in the correct column order. The only enhancement is to derive Gujarati Level Selection from the LanguageDtl table instead of returning an empty string.

---

**Document Version:** 1.0  
**Last Updated:** 12-Dec-2025  
**Author:** Lavesh Paryani

