# Software Requirements Specification (SRS)
## Com-Seek: KU Computer Engineering Job Portal

**Document Version:** 1.0  
**Date:** August 27, 2025  
**Prepared by:** Phasit Ruangmak, Jiramate Kedmake, Phasin Sae-ngow  
**Organization:** Kasetsart University Computer Engineering Department  

---

## 1. Introduction

### 1.1 Purpose
This Software Requirements Specification (SRS) document describes the functional and non-functional requirements for Com-Seek, a specialized job portal platform designed exclusively for Kasetsart University Computer Engineering students and alumni. The document serves as a comprehensive guide for system development, testing, and validation.

### 1.2 Scope
Com-Seek is a web-based platform that facilitates job matching between employers and KU Computer Engineering students/alumni. The system provides:
- Exclusive job board for Computer Engineering positions
- Company registration and profile management
- Student/alumni profile creation with verification
- Application management system
- Administrative oversight and approval workflows

### 1.3 Definitions and Acronyms
- **KU:** Kasetsart University
- **CE:** Computer Engineering
- **HR:** Human Resources
- **Admin:** System administrator/KU committee member
- **CAPTCHA:** Completely Automated Public Turing test to tell Computers and Humans Apart
- **UI/UX:** User Interface/User Experience

### 1.4 References
- Project Proposal: Com-Seek (August 2025)
- KU Computer Engineering Department Guidelines
- Thai Data Protection Act B.E. 2562 (2019)

### 1.5 Overview
This document is organized into sections covering overall system description, specific functional requirements, non-functional requirements, and system interfaces. Each requirement is uniquely identified and mapped to corresponding user stories.

---

## 2. Overall Description

### 2.1 Product Perspective
Com-Seek is a standalone web application that serves as an intermediary platform between employers seeking Computer Engineering talent and KU students/alumni seeking career opportunities. The system operates independently but integrates with email services for notifications.

### 2.2 Product Functions
- User registration and authentication (Companies, Students/Alumni, Admins)
- Job posting and management
- Application submission and tracking
- Profile management for all user types
- Administrative approval workflows
- Email notification system
- Anti-bot protection mechanisms

### 2.3 User Characteristics
**Companies/Employers:**
- HR professionals and hiring managers
- Varying technical expertise levels
- Require efficient candidate screening tools

**Students/Alumni:**
- Current KU Computer Engineering students and graduates
- Tech-savvy users familiar with online platforms
- Job seekers requiring easy application processes

**Administrators:**
- KU committee members
- High technical expertise
- Responsible for platform quality assurance

### 2.4 Constraints
- Platform access restricted to verified KU Computer Engineering community
- Job postings limited to Computer Engineering-related positions
- No real-time messaging functionality
- No application status tracking beyond submission
- Payment processing handled externally

### 2.5 Assumptions and Dependencies
- Users have reliable internet access
- Email services remain operational for notifications
- KU maintains current student/alumni databases for verification
- Companies provide legitimate business information

---

## 3. Specific Requirements

### 3.1 Functional Requirements

#### 3.1.1 User Registration and Authentication

**FR-001: Company Registration**
- **Description:** Companies must register and receive admin approval before accessing platform features
- **Priority:** High
- **Source:** User Story #1, #8
- **Inputs:** Company name, business registration, contact information, company description
- **Processing:** Validate information, submit for admin approval
- **Outputs:** Registration confirmation, pending approval status
- **Acceptance Criteria:** Only verified companies can post jobs

**FR-002: Student/Alumni Registration**
- **Description:** KU Computer Engineering students and alumni can create verified accounts
- **Priority:** High  
- **Source:** User Story #2, #7
- **Inputs:** KU student ID/alumni verification, personal information, academic details
- **Processing:** Validate KU affiliation, create user profile
- **Outputs:** User account with verified status
- **Acceptance Criteria:** Only verified KU CE students/alumni can access job listings

**FR-003: Admin Authentication**
- **Description:** KU committee members have administrative access for approval workflows
- **Priority:** High
- **Source:** User Story #8
- **Inputs:** Admin credentials
- **Processing:** Authenticate against admin user database
- **Outputs:** Admin dashboard access
- **Acceptance Criteria:** Admins can manage all platform content and approvals

#### 3.1.2 Profile Management

**FR-004: Company Profile Creation**
- **Description:** Approved companies can create detailed profiles with branding
- **Priority:** Medium
- **Source:** User Story #10
- **Inputs:** Company logo, banner, description, contact details, company culture information
- **Processing:** Store profile data, make publicly viewable
- **Outputs:** Public company profile page
- **Acceptance Criteria:** Students/alumni can view complete company information

**FR-005: Student/Alumni Profile Creation**
- **Description:** Users can create comprehensive profiles showcasing their qualifications
- **Priority:** High
- **Source:** User Story #4
- **Inputs:** Resume, portfolio, skills, academic records, contact information
- **Processing:** Store profile data with privacy controls
- **Outputs:** Viewable profile for employers
- **Acceptance Criteria:** Employers can access applicant profiles during review

#### 3.1.3 Job Management

**FR-006: Job Posting**
- **Description:** Approved companies can create and publish job listings
- **Priority:** High
- **Source:** User Story #1
- **Inputs:** Job title, description, requirements, salary range, application deadline
- **Processing:** Validate job relevance to Computer Engineering, publish listing
- **Outputs:** Published job listing on platform
- **Acceptance Criteria:** Only CE-related jobs are accepted and displayed

**FR-007: Job Dashboard**
- **Description:** Companies can view and manage their job postings
- **Priority:** Medium
- **Source:** User Story #5
- **Inputs:** Company login credentials
- **Processing:** Retrieve company's job postings and application data
- **Outputs:** Dashboard showing job listings, application counts, and applicant details
- **Acceptance Criteria:** Employers can efficiently manage multiple job postings

**FR-008: Job Browsing**
- **Description:** Students/alumni can browse available job opportunities
- **Priority:** High
- **Source:** User Story #2, #9
- **Inputs:** User authentication, search/filter criteria
- **Processing:** Display relevant job listings with company information
- **Outputs:** Filtered job list with application options
- **Acceptance Criteria:** Only verified users can view job listings

#### 3.1.4 Application System

**FR-009: Job Application Submission**
- **Description:** Students/alumni can apply for jobs with document uploads
- **Priority:** High
- **Source:** User Story #9
- **Inputs:** Cover letter, resume, additional documents
- **Processing:** Validate file formats, store application data, notify employer
- **Outputs:** Application confirmation, employer notification
- **Acceptance Criteria:** Applications are successfully submitted and employers are notified

**FR-010: Application Management**
- **Description:** Employers can view submitted applications and applicant details
- **Priority:** High
- **Source:** User Story #4, #5
- **Inputs:** Employer authentication
- **Processing:** Retrieve applications for company's job postings
- **Outputs:** Application list with candidate profiles and documents
- **Acceptance Criteria:** Employers can review all application materials

#### 3.1.5 Administrative Functions

**FR-011: Company Approval Workflow**
- **Description:** Admins can approve or reject company registrations
- **Priority:** High
- **Source:** User Story #3, #8
- **Inputs:** Company registration details
- **Processing:** Review company legitimacy, approve/reject with comments
- **Outputs:** Approval status, notification to company
- **Acceptance Criteria:** Only legitimate companies gain platform access

**FR-012: Job Approval Workflow**
- **Description:** Admins can approve or reject job postings
- **Priority:** High
- **Source:** User Story #3, #8
- **Inputs:** Job posting details
- **Processing:** Verify job relevance to CE, approve/reject
- **Outputs:** Job publication status
- **Acceptance Criteria:** Only CE-relevant jobs are published

#### 3.1.6 Notification System

**FR-013: Email Notifications**
- **Description:** Employers receive email notifications for new applications
- **Priority:** Medium
- **Source:** User Story #6
- **Inputs:** New application submission
- **Processing:** Generate email notification with application summary
- **Outputs:** Email sent to employer
- **Acceptance Criteria:** Employers are promptly notified of new applications

#### 3.1.7 Security Features

**FR-014: Anti-bot Protection**
- **Description:** CAPTCHA protection prevents automated spam submissions
- **Priority:** Medium
- **Source:** User Story #3
- **Inputs:** User form submissions
- **Processing:** CAPTCHA verification before form processing
- **Outputs:** Verification success/failure
- **Acceptance Criteria:** Automated submissions are blocked

### 3.2 Non-Functional Requirements

#### 3.2.1 Performance Requirements

**NFR-001: Response Time**
- System must respond to user requests within 3 seconds under normal load
- Job search results must load within 2 seconds
- File uploads must complete within 30 seconds for files up to 10MB

**NFR-002: Capacity**
- System must support up to 1,000 concurrent users
- Database must handle up to 10,000 job postings simultaneously
- File storage must accommodate up to 100GB of user documents

#### 3.2.2 Reliability Requirements

**NFR-003: Availability**
- System must maintain 99.5% uptime during business hours (8 AM - 8 PM Thai time)
- Maximum planned downtime of 4 hours per month for maintenance
- Automated backup systems must run daily

**NFR-004: Data Integrity**
- All user data must be backed up with 99.9% data integrity
- Application submissions must not be lost during system failures
- Database transactions must maintain ACID properties

#### 3.2.3 Security Requirements

**NFR-005: Authentication**
- User passwords must meet complexity requirements (8+ characters, mixed case, numbers)
- Session timeout after 30 minutes of inactivity
- Multi-factor authentication for admin accounts

**NFR-006: Data Protection**
- All sensitive data must be encrypted at rest and in transit
- Compliance with Thai Personal Data Protection Act
- Regular security vulnerability assessments

**NFR-007: Access Control**
- Role-based access control for different user types
- Principle of least privilege implementation
- Audit logging for all administrative actions

#### 3.2.4 Usability Requirements

**NFR-008: User Interface**
- Interface must be responsive and mobile-friendly
- Support for Thai and English languages
- Intuitive navigation requiring minimal training

**NFR-009: Accessibility**
- Compliance with WCAG 2.1 AA standards
- Screen reader compatibility
- Keyboard navigation support

#### 3.2.5 Compatibility Requirements

**NFR-010: Browser Support**
- Support for Chrome 90+, Firefox 88+, Safari 14+, Edge 90+
- Mobile browser compatibility for iOS Safari and Android Chrome
- JavaScript must be enabled for full functionality

**NFR-011: Platform Independence**
- Web-based application accessible from any operating system
- No client-side software installation required

---

## 4. System Interfaces

### 4.1 User Interfaces
- Web-based responsive interface accessible via modern browsers
- Mobile-optimized layouts for smartphone and tablet access
- Dashboard interfaces customized for each user type (Student/Alumni, Company, Admin)

### 4.2 Hardware Interfaces
- Standard web server hardware requirements
- Cloud hosting infrastructure compatibility
- Mobile device compatibility for application access

### 4.3 Software Interfaces
- Email service integration (SMTP) for notifications
- File storage system for document uploads
- Database management system (MySQL/PostgreSQL)
- Web server (Apache/Nginx)

### 4.4 Communication Interfaces
- HTTPS protocol for secure web communication
- Email protocols (SMTP, IMAP) for notification system
- RESTful API architecture for system components

---

## 5. Other Requirements

### 5.1 Legal Requirements
- Compliance with Thai Personal Data Protection Act B.E. 2562
- Adherence to labor law regulations regarding job postings
- Terms of service and privacy policy implementation

### 5.2 Quality Attributes
- Code must follow established software engineering practices
- Comprehensive testing coverage (unit, integration, system testing)
- Documentation must be maintained for all system components

### 5.3 Project Constraints
- Development budget: 1,000,000 THB
- Timeline: 5-phase delivery schedule
- Team size: 3 developers
- Must integrate with existing KU authentication systems where possible

---

## 6. Appendices

### 6.1 Glossary
- **Verification:** Process of confirming user identity and eligibility
- **Dashboard:** Centralized interface showing relevant information and actions
- **Workflow:** Sequence of administrative steps for approval processes

### 6.2 User Story Traceability Matrix

| Requirement ID | User Story ID | Description |
|----------------|---------------|-------------|
| FR-001, FR-011 | 1, 8 | Company registration and approval |
| FR-002, FR-008 | 2 | Student access to CE-specific jobs |
| FR-011, FR-012, FR-014 | 3 | Job legitimacy and security |
| FR-005, FR-010 | 4 | Applicant profile viewing |
| FR-007 | 5 | Employer job management |
| FR-013 | 6 | Application notifications |
| FR-002 | 7 | Alumni verification |
| FR-011, FR-012 | 8 | Admin approval system |
| FR-009 | 9 | Job application functionality |
| FR-004 | 10 | Company profile information |