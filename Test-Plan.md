# Backend Unit Test Plan

## Test Scenarios

### Overview
1. Authentication: registration, login, and logout
2. Authentication: Token Generation and Validation (JWT handling)
3. Company Profile Management: retrieval and updates
4. Student Profile Management: retrieval and updates
5. Job Post Retrieval and Filtering
6. Job Post Creation, Update, and Deletion
7. Job Application Creation, Update, and Deletion
8. Admin User Verification and Job Post Review
9. Access Control

### 1. Authentication: registration, login, and logout

- Positive: 
  - UT-AUTH-001: TestCreateStudentAccount_ValidData_ReturnsStudent  
  - UT-AUTH-002: TestCreateCompanyAccount_ValidData_ReturnsCompany

- Negative:  
  - UT-AUTH-003: TestCreateCompanyAccount_MissingRequiredFields_ReturnsError
  - UT-AUTH-004: TestCreateAccount_DuplicateEmail_ReturnsError   

### 2. Authentication: Token Generation and Validation (JWT handling)  

- Positive:  
  - UT-AUTH-008: TestGenerateJWT_ValidUser_ReturnsToken  
  - UT-MW-001: TestAuthMiddleware_ValidToken_AllowsAccess  

- Negative:  
  - UT-MW-002: TestAuthMiddleware_MissingToken_Returns401  
  - UT-MW-003: TestAuthMiddleware_InvalidToken_Returns401  
  - UT-MW-004: TestAuthMiddleware_ExpiredToken_Returns401  

### 3. Company Profile Management: retrieval and updates

- Positive:  
  - UT-COM-001: TestGetCompanyByID_ExistingCompany_ReturnsCompany  
  - UT-COM-003: TestUpdateCompanyProfile_ValidData_UpdatesSuccessfully  

- Negative:  
  - UT-COM-002: TestGetCompanyByID_NonExistentCompany_ReturnsError  
  - UT-COM-004: TestUpdateCompanyProfile_InvalidData_ReturnsError  

### 4. Student Profile Management: retrieval and updates  

- Positive:  
  - UT-STU-001: TestGetStudentByID_ExistingStudent_ReturnsStudent  
  - UT-STU-003: TestUpdateStudentProfile_ValidData_UpdatesSuccessfully  
  - UT-STU-004: TestUpdateStudentProfile_PartialUpdate_UpdatesOnlySpecifiedFields  

- Negative:  
  - UT-STU-002: TestGetStudentByID_NonExistentStudent_ReturnsError  
  - UT-STU-005: TestUpdateStudentProfile_InvalidData_ReturnsError  

### 5. Job Post Retrieval and Filtering  

- Positive:  
  - UT-JOB-003: TestGetJobByID_ExistingJob_ReturnsJob  
  - UT-JOB-005: TestGetJobByID_WithApplicants_IncludesApplicantsList  
  - UT-JOB-006: TestGetJobs_WithFilter_ReturnsFilteredJob  

- Negative:  
  - UT-JOB-004: TestGetJobByID_NonExistentJob_ReturnsError  

### 6. Job Post Creation, Update, and Deletion  

- Positive:  
  - UT-JOB-001: TestCreateJob_ValidData_ReturnsJob  
  - UT-JOB-007: TestUpdateJob_ValidData_UpdatesSuccessfully  
  - UT-JOB-009: TestDeleteJob_ExistingJob_DeletesSuccessfully  
  - UT-JOB-011: TestDeleteJob_WithApplications_DeletesCascade  

- Negative:  
  - UT-JOB-002: TestCreateJob_InvalidData_ReturnsError  
  - UT-JOB-008: TestUpdateJob_InvalidData_ReturnsError  
  - UT-JOB-010: TestDeleteJob_NonExistentJob_ReturnsError  

### 7. Job Application Creation, Update, and Deletion  

- Positive:  
  - UT-JOB-013: TestCreateApplication_ValidData_ReturnsApplication  
  - UT-JOB-018: TestDeleteApplication_ValidApplication_DeletesSuccessfully  

- Negative:  
  - UT-JOB-014: TestCreateApplication_DuplicateApplication_ReturnsError  
  - UT-JOB-017: TestCreateApplication_NonExistentJob_ReturnsError  
  - UT-JOB-019: TestDeleteApplication_NonExistentApplication_ReturnsError  

### 8. Admin User Verification and Job Post Review

- Positive:  
  - UT-ADM-002: TestReviewCompany_Approve_UpdatesStatus  
  - UT-ADM-003: TestReviewCompany_Reject_UpdatesStatus  
  - UT-ADM-005: TestReviewStudent_Approve_UpdatesStatus  
  - UT-ADM-006: TestReviewStudent_Reject_UpdatesStatus  
  - UT-ADM-007: TestReviewJob_Approve_UpdatesStatus  
  - UT-ADM-008: TestReviewJob_Reject_UpdatesStatus  
  - UT-ADM-010: TestGetPendingCompanies_ReturnsPendingList  
  - UT-ADM-011: TestGetPendingCompanies_EmptyList_ReturnsEmptyArray  
  - UT-ADM-012: TestGetPendingStudents_ReturnsPendingList  
  - UT-ADM-013: TestGetPendingJobs_ReturnsPendingList  

- Negative:  
  - UT-ADM-004: TestReviewUser_NonExistentUser_ReturnsError  
  - UT-ADM-009: TestReviewJob_AlreadyReviewed_ReturnsError  

### 9. Access Control

- Negative:  
  - UT-COM-007: TestGetCompanyJobs_NotCompany_ReturnsError  
  - UT-ADM-001: TestGetPendingObjects_NotAdmin_ReturnsError  
  - UT-JOB-012: TestDeleteJob_Unauthorize_ReturnsError  
  - UT-JOB-015: TestCreateApplication_NotStudent_ReturnsError  
  - UT-JOB-016: TestCreateApplication_NotApprovedStudent_ReturnsError  
  - UT-JOB-020: TestDeleteApplication_Unauthorize_ReturnsError

## Test Cases

### Test Naming Convention

```TestFunctionName_Scenario_ExpectedBehavior``` or

```TestFunctionName_ExpectedBehavior```

### Authentication Module

#### Registration Logic

**UT-AUTH-001: TestCreateStudentAccount_ValidData_ReturnsStudent**  
- **Description**: Test student account creation with all required fields. Mock repository to verify correct data is passed  
- **Endpoint**: POST /auth/register  
- **Response**: 201 Created with student object containing ID and profile data  
- **Priority**: Critical  

**UT-AUTH-002: TestCreateCompanyAccount_ValidData_ReturnsCompany**  
- **Description**: Test company account creation with all required company fields  
- **Endpoint**: POST /auth/register  
- **Response**: 201 Created with company object containing ID and profile data  
- **Priority**: Critical  

**UT-AUTH-003: TestCreateCompanyAccount_MissingRequiredFields_ReturnsError**  
- **Description**: Test validation when required company fields (name, location, contact_email, contact_number) are missing  
- **Endpoint**: POST /auth/register  
- **Response**: 400 Bad Request with validation error details  
- **Priority**: High  

**UT-AUTH-004: TestCreateAccount_DuplicateEmail_ReturnsError**  
- **Description**: Test that attempting to register with an already existing email is properly rejected  
- **Endpoint**: POST /auth/register  
- **Response**: 400 
- **Priority**: High  

**UT-AUTH-005: TestLogin_CorrectInput_ReturnsSuccess**  
- **Description**: Correct login  
- **Endpoint**: POST /auth/login  
- **Response**: 200  
- **Priority**: High

**UT-AUTH-006: TestLogin_IncorrectInput_ReturnsError**  
- **Description**: Incorrect username or password  
- **Endpoint**: POST /auth/login  
- **Response**: 400 Bad Request with validation error details  
- **Priority**: High  

**UT-AUTH-007: TestLogout_ReturnsSuccess**  
- **Description**: Logout  
- **Endpoint**: POST /auth/logout  
- **Response**: 200  
- **Priority**: Low  

#### Token Generation

**UT-AUTH-008: TestGenerateJWT_ValidUser_ReturnsToken**  
- **Description**: Verify that a valid JWT token is generated for an authenticated user  
- **Endpoint**: POST /auth/login  
- **Response**: 200 OK  
- **Priority**: Critical  

***

### Student Module

#### Business Logic

**UT-STU-001: TestGetStudentByID_ExistingStudent_ReturnsStudent**  
- **Description**: Mock repository to return a student object. Verify correct student data is returned  
- **Endpoint**: GET /student/:id  
- **Response**: 200 OK with student profile object  
- **Priority**: High  

**UT-STU-002: TestGetStudentByID_NonExistentStudent_ReturnsError**  
- **Description**: Test retrieval attempt for a student ID that doesn't exist in the database  
- **Endpoint**: GET /student/:id  
- **Response**: 404 Not Found
- **Priority**: High  

**UT-STU-003: TestUpdateStudentProfile_ValidData_UpdatesSuccessfully**  
- **Description**: Mock repository update call. Verify all provided fields are updated correctly in the database  
- **Endpoint**: PATCH /student  
- **Response**: 200 OK with updated student profile object  
- **Priority**: High  

**UT-STU-004: TestUpdateStudentProfile_PartialUpdate_UpdatesOnlySpecifiedFields**  
- **Description**: Test updating only selected fields (e.g., first_name and description). Verify other fields remain unchanged  
- **Endpoint**: PATCH /student  
- **Response**: 200 OK with partially updated student profile  
- **Priority**: High  

**UT-STU-005: TestUpdateStudentProfile_InvalidData_ReturnsError**  
- **Description**: Test update with invalid data such as description exceeding character limits  
- **Endpoint**: PATCH /student  
- **Response**: 400 Bad Request with validation error details  
- **Priority**: High  

***

### Company Module

#### Business Logic

**UT-COM-001: TestGetCompanyByID_ExistingCompany_ReturnsCompany**  
- **Description**: Mock repository to return a company object. Verify correct company data is returned  
- **Endpoint**: GET /company/:id  
- **Response**: 200 OK with company profile object  
- **Priority**: High  

**UT-COM-002: TestGetCompanyByID_NonExistentCompany_ReturnsError**  
- **Description**: Test retrieval attempt for a company ID that doesn't exist in the database  
- **Endpoint**: GET /company/:id  
- **Response**: 404 Not Found  
- **Priority**: High  

**UT-COM-003: TestUpdateCompanyProfile_ValidData_UpdatesSuccessfully**  
- **Description**: Mock repository update call. Verify all provided fields are updated correctly  
- **Endpoint**: PATCH /company  
- **Response**: 200 OK with updated company profile object  
- **Priority**: High  

**UT-COM-004: TestUpdateCompanyProfile_InvalidData_ReturnsError**  
- **Description**: Test update with invalid data such as fields exceeding character limits  
- **Endpoint**: PATCH /company  
- **Response**: 400 Bad Request with validation error details  
- **Priority**: High  

**UT-COM-005: TestGetCompanyJobs_ReturnsJobsList**  
- **Description**: Mock job repository to return list of jobs for a specific company. Verify correct jobs are returned  
- **Endpoint**: GET /company/jobs  
- **Response**: 200 OK with array of job objects belonging to the company  
- **Priority**: High  

**UT-COM-006: TestGetCompanyJobs_NoJobs_ReturnsEmptyList**  
- **Description**: Test retrieval when company has not posted any jobs yet  
- **Endpoint**: GET /company/jobs  
- **Response**: 200 OK with empty array []  
- **Priority**: Medium  

**UT-COM-007: TestGetCompanyJobs_NotCompany_ReturnsError**  
- **Description**: Only Company account can retrieve jobs  
- **Endpoint**: GET /company/jobs  
- **Response**: 403 
- **Priority**: Medium  

***

### Job Module

#### Business Logic

**UT-JOB-001: TestCreateJob_ValidData_ReturnsJob**  
- **Description**: Mock repository create call. Verify job is created with correct data and returned  
- **Endpoint**: POST /job  
- **Response**: 201 Created with new job object including generated ID  
- **Priority**: Critical  

**UT-JOB-002: TestCreateJob_InvalidData_ReturnsError**  
- **Description**: Test job creation with invalid data (e.g., invalid job_type, min > max salary)  
- **Endpoint**: POST /job  
- **Response**: 400 Bad Request with validation error details  
- **Priority**: High  

**UT-JOB-003: TestGetJobByID_ExistingJob_ReturnsJob**  
- **Description**: Mock repository to return a job object. Verify correct job data is returned  
- **Endpoint**: GET /job/:id  
- **Response**: 200 OK with job posting object  
- **Priority**: High  

**UT-JOB-004: TestGetJobByID_NonExistentJob_ReturnsError**  
- **Description**: Test retrieval attempt for a job ID that doesn't exist in the database  
- **Endpoint**: GET /job/:id  
- **Response**: 404 Not Found  
- **Priority**: High  

**UT-JOB-005: TestGetJobByID_WithApplicants_IncludesApplicantsList**  
- **Description**: Test that when job owner requests their job, applicants list is included in response  
- **Endpoint**: GET /job/:id  
- **Response**: 200 OK with job object including applicants array  
- **Priority**: High  

**UT-JOB-006: TestGetJobs_WithFilter_ReturnsFilteredJob**  
- **Description**: Job with filter  
- **Endpoint**: GET /job/:id  
- **Response**: 200 OK 
- **Priority**: High  

**UT-JOB-007: TestUpdateJob_ValidData_UpdatesSuccessfully**  
- **Description**: Mock repository update call. Verify job fields are updated correctly  
- **Endpoint**: PATCH /job/:id  
- **Response**: 200 OK with updated job object  
- **Priority**: High  

**UT-JOB-008: TestUpdateJob_InvalidData_ReturnsError**  
- **Description**: Test update with invalid data such as fields exceeding limits  
- **Endpoint**: PATCH /job/:id  
- **Response**: 400 Bad Request with validation error details  
- **Priority**: High  

**UT-JOB-009: TestDeleteJob_ExistingJob_DeletesSuccessfully**  
- **Description**: Mock repository delete call. Verify job is properly deleted from database  
- **Endpoint**: DELETE /job/:id  
- **Response**: 200 with success message or no content  
- **Priority**: High  

**UT-JOB-010: TestDeleteJob_NonExistentJob_ReturnsError**  
- **Description**: Test deletion attempt for a job ID that doesn't exist  
- **Endpoint**: DELETE /job/:id  
- **Response**: 400  
- **Priority**: Medium  

**UT-JOB-011: TestDeleteJob_WithApplications_DeletesCascade**  
- **Description**: Verify that deleting a job also deletes all associated applications (cascade delete)  
- **Endpoint**: DELETE /job/:id  
- **Response**: 200 OK, job and all applications deleted  
- **Priority**: High  

**UT-JOB-012: TestDeleteJob_Unauthorize_ReturnsError**  
- **Description**: Cannot delete others' job posts  
- **Endpoint**: DELETE /job/:id  
- **Response**: 403  
- **Priority**: High  

#### Application Logic

**UT-JOB-013: TestCreateApplication_ValidData_ReturnsApplication**  
- **Description**: Mock repository create call. Verify application is created correctly with job_id and student_id  
- **Endpoint**: POST /job/apply  
- **Response**: 201 Created with new application object including ID  
- **Priority**: High  

**UT-JOB-014: TestCreateApplication_DuplicateApplication_ReturnsError**  
- **Description**: Test that a student cannot apply twice to the same job  
- **Endpoint**: POST /job/apply  
- **Response**: 409 Conflict with message "job application already exists"  
- **Priority**: High  

**UT-JOB-015: TestCreateApplication_NotStudent_ReturnsError**  
- **Description**: User is not student  
- **Endpoint**: POST /job/apply  
- **Response**: 403  
- **Priority**: High  

**UT-JOB-016: TestCreateApplication_NotApprovedStudent_ReturnsError**  
- **Description**: User is a student, but not approved  
- **Endpoint**: POST /job/apply  
- **Response**: 403  
- **Priority**: High  

**UT-JOB-017: TestCreateApplication_NonExistentJob_ReturnsError**  
- **Description**: Test application submission to a job ID that doesn't exist  
- **Endpoint**: POST /job/apply  
- **Response**: 404 Not Found  
- **Priority**: High  

**UT-JOB-018: TestDeleteApplication_ValidApplication_DeletesSuccessfully**  
- **Description**: Mock repository delete call. Verify application is properly deleted  
- **Endpoint**: DELETE /job/application/:id  
- **Response**: 200/204 OK with success message or no content  
- **Priority**: High  

**UT-JOB-019: TestDeleteApplication_NonExistentApplication_ReturnsError**  
- **Description**: Test deletion attempt for an application ID that doesn't exist  
- **Endpoint**: DELETE /job/application/:id  
- **Response**: 404 Not Found
- **Priority**: Medium  

**UT-JOB-020: TestDeleteApplication_Unauthorize_ReturnsError**  
- **Description**: Cannot delete others' job application data  
- **Endpoint**: DELETE /job/application/:id  
- **Response**: 403  
- **Priority**: High  

***

### Admin Module

**UT-ADM-001: TestGetPendingObjects_NotAdmin_ReturnsError**  
- **Description**: For Admin  
- **Endpoint**: EVERY admin endpoint  
- **Response**: 403  
- **Priority**: High  

#### Review Logic

**UT-ADM-002: TestReviewCompany_Approve_UpdatesStatus**  
- **Description**: Mock repository update call. Verify company approval status is updated to true  
- **Endpoint**: PATCH /admin/review-company/:id  
- **Response**: 200 OK  
- **Priority**: High  

**UT-ADM-003: TestReviewCompany_Reject_UpdatesStatus**  
- **Description**: Mock repository update call. Verify company approval status is updated to false  
- **Endpoint**: PATCH /admin/review-company/:id  
- **Response**: 200 OK with user gone  
- **Priority**: High  

**UT-ADM-004: TestReviewUser_NonExistentUser_ReturnsError**  
- **Description**: Test reviewing a User ID that doesn't exist in the database  
- **Endpoint**: PATCH /admin/review-anything/:id  
- **Response**: 404 Not Found
- **Priority**: Medium  

**UT-ADM-005: TestReviewStudent_Approve_UpdatesStatus**  
- **Description**: Verify student approval status is successfully updated to true  
- **Endpoint**: PATCH /admin/review-student/:id  
- **Response**: 200 OK with message "Student approved"  
- **Priority**: High  

**UT-ADM-006: TestReviewStudent_Reject_UpdatesStatus**  
- **Description**: Verify student approval status is successfully updated to false  
- **Endpoint**: PATCH /admin/review-student/:id  
- **Response**: 200 OK with message "Student's user deleted"  
- **Priority**: High  

**UT-ADM-007: TestReviewJob_Approve_UpdatesStatus**  
- **Description**: Verify job approval status is successfully updated to true  
- **Endpoint**: PATCH /admin/review-job/:id  
- **Response**: 200 OK with message "Job reviewed"  
- **Priority**: High  

**UT-ADM-008: TestReviewJob_Reject_UpdatesStatus**  
- **Description**: Verify job approval status is successfully updated to false  
- **Endpoint**: PATCH /admin/review-job/:id  
- **Response**: 200 OK with message "Job reviewed"  
- **Priority**: High  

**UT-ADM-009: TestReviewJob_AlreadyReviewed_ReturnsError**  
- **Description**: Test attempting to review a job that has already been approved or rejected  
- **Endpoint**: PATCH /admin/review-job/:id  
- **Response**: 304 with message "Job already reviewed"  
- **Priority**: Medium  

#### Retrieval Logic

**UT-ADM-010: TestGetPendingCompanies_ReturnsPendingList**  
- **Description**: Mock repository to return list of companies with pending approval status. Verify only pending companies are included  
- **Endpoint**: GET /admin/companies  
- **Response**: 200 OK with array of pending company objects  
- **Priority**: High  

**UT-ADM-011: TestGetPendingCompanies_EmptyList_ReturnsEmptyArray**  
- **Description**: Test retrieval when no companies are pending approval  
- **Endpoint**: GET /admin/companies  
- **Response**: 200 OK with empty array []  
- **Priority**: Medium  

**UT-ADM-012: TestGetPendingStudents_ReturnsPendingList**  
- **Description**: Mock repository to return list of students with pending approval status. Verify only pending students are included  
- **Endpoint**: GET /admin/students  
- **Response**: 200 OK with array of pending student objects  
- **Priority**: High  

**UT-ADM-013: TestGetPendingJobs_ReturnsPendingList**  
- **Description**: Mock repository to return list of jobs with pending approval status. Verify only pending jobs are included  
- **Endpoint**: GET /admin/jobs  
- **Response**: 200 OK with array of pending job objects  
- **Priority**: High  

***

### Middleware Functions

#### Authentication Middleware

**UT-MW-001: TestAuthMiddleware_ValidToken_AllowsAccess**  
- **Description**: Test that requests with valid JWT token in Authorization header are allowed to proceed to the handler  
- **Endpoint**: N/A (Middleware applies to protected routes)  
- **Response**: Request proceeds to next handler, user context is set  
- **Priority**: Critical  

**UT-MW-002: TestAuthMiddleware_MissingToken_Returns401**  
- **Description**: Test that requests without Authorization header are rejected  
- **Endpoint**: N/A (Middleware applies to protected routes)  
- **Response**: 401 Unauthorized
- **Priority**: Critical  

**UT-MW-003: TestAuthMiddleware_InvalidToken_Returns401**  
- **Description**: Test that requests with malformed or corrupted JWT tokens are rejected  
- **Endpoint**: N/A (Middleware applies to protected routes)  
- **Response**: 401 Unauthorized with message "Invalid token claims"  
- **Priority**: Critical  

**UT-MW-004: TestAuthMiddleware_ExpiredToken_Returns401**  
- **Description**: Test that requests with expired JWT tokens are rejected  
- **Endpoint**: N/A (Middleware applies to protected routes)  
- **Response**: 401 Unauthorized with message "Token expired"  
- **Priority**: High

# User Acceptance Test (UAT)
Based on the [[SRS]]