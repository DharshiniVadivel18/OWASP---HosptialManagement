# MediTwin -- Vulnerable Hospital Management System

> **Simulating Healthcare Systems. Exposing Vulnerabilities. Building
> Secure Applications.**

MediTwin is a full-stack hospital management system paired with a
deliberately vulnerable, isolated web application security training
environment. It is designed for demonstrating realistic hospital
workflows, learning web application security, and comparing vulnerable
implementations with secure remediations.

## Project status

This README describes the intended project scope and development plan.
Features should be marked as complete only after their backend,
frontend, database integration, authorization, and workflow tests have
been implemented.

## Technology stack

  -----------------------------------------------------------------------
  Layer                               Technology
  ----------------------------------- -----------------------------------
  Frontend                            React.js, JavaScript, HTML5, CSS3,
                                      Bootstrap 5

  Routing and API                     React Router DOM, Axios

  UI and charts                       Framer Motion, Lucide React,
                                      Recharts

  Backend                             Java, Spring Boot, Spring Web,
                                      Spring Data JPA, Hibernate

  Security and validation             Spring Security, Spring Validation

  Database                            MySQL

  Development and testing             IntelliJ IDEA or VS Code, MySQL
                                      Workbench, Postman, Git, GitHub

  Containerization                    Docker
  -----------------------------------------------------------------------

The technology stack above is the project's baseline. Do not replace it
without an explicit architecture decision.

## Core application areas

-   **Public hospital website:** Home, about, departments, doctors,
    services, contact, login, registration, password recovery, and error
    pages.
-   **Hospital operations:** Super Admin, Hospital Admin, Doctor, Nurse,
    Receptionist, Pharmacist, Lab Technician, Billing Staff, and Patient
    portals.
-   **Security training platform:** A separate Security Tester
    experience with challenges, hints, submissions, validation, scoring,
    reports, and lab reset.
-   **Security administration:** Challenge configuration, tester
    progress, submission review, lab lifecycle management, and security
    reporting.

## Key architecture and safety principles

1.  Enforce authorization in the Spring Boot backend; frontend route
    protection is not sufficient.
2.  Use synthetic patient data and simulated payment transactions only.
3.  Keep intentionally vulnerable services, databases, and test data
    separate from the secure application environment.
4.  Run vulnerable components only in an isolated local or private lab
    network. Do not expose vulnerable endpoints to the public internet.
5.  Verify challenge completion on the server using challenge-specific
    success conditions.
6.  Keep controllers thin, business logic in services, and persistence
    logic in repositories.
7.  Use DTOs, validation, safe error handling, password hashing, audit
    logging, and resource ownership checks.
8.  Treat medical records and account information as sensitive, even
    when using synthetic data.

## Recommended additions to the original specification

The following requirements strengthen the project and should be included
in implementation planning:

### API documentation

-   Add Springdoc OpenAPI / Swagger UI for REST API documentation.
-   Document authentication requirements, roles, request and response
    DTOs, validation errors, and HTTP status codes.
-   Keep API documentation aligned with the implemented endpoints.

### Automated testing

-   Backend: JUnit 5, Mockito, and Spring Boot Test.
-   Frontend: React Testing Library and an appropriate test runner.
-   Add integration tests for authentication, role permissions, patient
    ownership, appointments, billing, pharmacy inventory, and laboratory
    workflows.
-   Add negative authorization tests to verify that users cannot access
    another user's records.

### Containerized development

-   Add Dockerfiles for the frontend and backend.
-   Use Docker Compose for the normal application services and database.
-   Run vulnerable lab services in a separate Compose project or
    isolated network.
-   Do not share production-like credentials, database volumes, or
    secrets between vulnerable and secure environments.

### Seed data and demo accounts

-   Provide repeatable database seed scripts with synthetic users,
    doctors, departments, appointments, prescriptions, medicines, lab
    requests, and invoices.
-   Document local-only demo accounts and their roles.
-   Never commit real credentials, API keys, private keys, or production
    secrets.

### Multi-hospital data isolation

-   Define whether each hospital has its own data scope.
-   Associate hospital-owned records with a hospital identifier.
-   Enforce hospital scope in backend queries and authorization checks.
-   Add tests proving that users from one hospital cannot access another
    hospital's records.

### Audit, backup, and recovery

-   Record security-relevant events such as login attempts, record
    access, updates, role changes, and administrative actions.
-   Avoid putting passwords, tokens, or unnecessary medical details in
    logs.
-   Document database backup and restore procedures.
-   Restrict backup and maintenance operations to explicitly authorized
    administrators.

### CI/CD and code quality

-   Add GitHub Actions to run backend tests, frontend tests, and build
    checks on pull requests.
-   Add dependency and secret scanning to the repository workflow.
-   Keep environment-specific configuration outside source control.

### Definition of done

A feature is complete only when: - Its UI is implemented and
responsive. - Its backend endpoint and database persistence work. -
Input validation and error states are handled. - Backend authorization
and resource ownership are enforced. - Relevant automated tests pass. -
The complete user workflow has been tested.

------------------------------------------------------------------------

## Detailed functional specification

The following section preserves the detailed module, page, database,
security, and development requirements from the original MediTwin master
prompt.

------------------------------------------------------------------------

## 1. PROJECT OVERVIEW

Develop a complete, professional, full-stack web application named
**MediTwin -- Vulnerable Hospital Management System**.

Tagline:

"Simulating Healthcare Systems. Exposing Vulnerabilities. Building
Secure Applications."

MediTwin is a realistic Hospital Management System combined with a web
application security testing and learning platform.

The application must simulate a real-world hospital environment where
patients, doctors, nurses, receptionists, pharmacists, laboratory
technicians, billing staff, and administrators can perform their
respective activities.

Additionally, MediTwin must provide a separate security testing platform
where security testers can explore intentionally introduced
vulnerabilities in a controlled environment.

The application should have the functionality, appearance, and
navigation of a professional commercial Hospital Information System.

Do not create a generic student CRUD project.

Do not make the application look like a cybersecurity dashboard
throughout. The Hospital Management System must look like genuine
hospital software. Only the Security Testing Platform should have a
cybersecurity-oriented interface.

## 2. TECHNOLOGY STACK

Use the following technologies.

### Frontend

-   React.js
-   JavaScript
-   HTML5
-   CSS3
-   Bootstrap 5
-   React Router DOM
-   Axios
-   Framer Motion
-   Lucide React
-   Recharts

### Backend

-   Java
-   Spring Boot
-   Spring Web
-   Spring Data JPA
-   Hibernate
-   Spring Security
-   Spring Validation
-   REST APIs

### Database

-   MySQL

### Development Tools

-   VS Code or IntelliJ IDEA
-   MySQL Workbench
-   Postman
-   Git and GitHub
-   Docker

Do not replace the specified technology stack without permission.

## 3. APPLICATION USER ROLES

Implement the following roles with separate dashboards and permissions.

1.  Super Admin
2.  Hospital Admin
3.  Doctor
4.  Nurse
5.  Receptionist
6.  Pharmacist
7.  Lab Technician
8.  Billing Staff
9.  Patient
10. Security Tester

The Super Admin should manage the entire platform.

The Hospital Admin should manage hospital operations.

The Security Tester should access the security testing environment
separately from the hospital administration interface.

Implement role-based authorization on the backend. Frontend route
restrictions alone are not sufficient.

# PART A: PUBLIC WEBSITE

## 4. PUBLIC WEBSITE DESIGN

Create a professional hospital website accessible without
authentication.

### Page 1: Home

Create a visually attractive hospital landing page.

Sections:

1.  Navigation bar

    -   MediTwin logo
    -   Home
    -   About Us
    -   Departments
    -   Doctors
    -   Services
    -   Contact
    -   Login
    -   Register

2.  Hero section

    -   Large hospital-related background image
    -   Main heading: "Your Health, Our Priority."
    -   Description: "Providing trusted healthcare services through
        experienced medical professionals, advanced facilities, and
        compassionate patient care."
    -   Book Appointment button
    -   Explore Doctors button

3.  About section

    -   Hospital introduction
    -   Mission and vision
    -   Hospital image

4.  Departments section

    -   Cardiology
    -   Neurology
    -   Orthopedics
    -   Pediatrics
    -   Dermatology
    -   General Medicine
    -   Gynecology
    -   ENT

5.  Doctors section

    -   Doctor profile images
    -   Name
    -   Specialization
    -   Experience
    -   View Profile button

6.  Services section

    -   Emergency Care
    -   Laboratory Services
    -   Pharmacy
    -   Inpatient Care
    -   Outpatient Care
    -   Diagnostic Services

7.  Why Choose Us section

8.  Appointment call-to-action section

9.  Contact section

10. Footer

    -   Quick links
    -   Contact details
    -   Social media icons
    -   Copyright

### Page 2: About Us

Include: - Hospital introduction - Mission - Vision - Core values -
Hospital facilities - Medical team introduction

### Page 3: Departments

Display all hospital departments.

Each department card should include: - Department name - Description -
Department image - Available doctors - View Details button

### Page 4: Our Doctors

Display available doctors with: - Profile image - Name -
Specialization - Experience - Department - Availability - View Profile
button

Include search and specialization filters.

### Page 5: Doctor Details

Display: - Doctor profile - Qualifications - Experience -
Specialization - Department - Available appointment slots - Book
Appointment button

### Page 6: Services

Display hospital services with descriptions and images.

### Page 7: Contact Us

Include: - Hospital address - Phone number - Email - Working hours -
Contact form - Map placeholder

### Page 8: Login

Fields: - Email or username - Password - Show/hide password - Remember
me - Forgot password - Login button

After successful authentication, redirect users to their respective
dashboards.

### Page 9: Patient Registration

Fields: - Full name - Date of birth - Gender - Email - Phone number -
Address - Password - Confirm password

Generate a unique patient ID after registration.

### Page 10: Forgot Password

Allow users to request password recovery.

### Page 11: Reset Password

Allow users to set a new password using a secure recovery process.

### Page 12: Access Denied

Display a professional unauthorized-access page.

### Page 13: 404 Page

Create a custom page-not-found screen.

# PART B: HOSPITAL MANAGEMENT SYSTEM

## 5. SUPER ADMIN MODULE

Create a separate Super Admin dashboard.

### Page 1: Super Admin Dashboard

Display: - Total hospitals - Total users - Total patients - Total
doctors - Total administrators - Active accounts - Inactive accounts -
Recent activities - User statistics chart - System overview

### Page 2: User Management

Features: - View all users - Search users - Filter by role - Add users -
Edit users - Activate/deactivate accounts - View user details

### Page 3: Role Management

Features: - View roles - Create roles - Edit roles - Assign
permissions - View role permissions

### Page 4: Hospital Management

Features: - Add hospital - Edit hospital details - View hospital
information - Manage hospital status

### Page 5: System Configuration

Features: - Application settings - General configurations - Notification
settings - System preferences

### Page 6: Security Overview

Display: - Security events - Authentication activity - Failed login
attempts - Security alerts

### Page 7: Activity Logs

Display: - Username - Action - Module - Timestamp - Activity details

### Page 8: Database Management

Provide authorized administrative database maintenance information and
backup management.

### Page 9: Notifications

Display system-wide notifications.

### Page 10: Profile Settings

Allow Super Admin to update profile information and password.

## 6. HOSPITAL ADMIN MODULE

### Page 1: Hospital Admin Dashboard

Display: - Total patients - Total doctors - Total staff - Today's
appointments - Available beds - Occupied beds - Pending admissions -
Total revenue - Department statistics - Appointment statistics - Recent
activities

### Page 2: Patient Management

Features: - View patients - Add patients - Edit patient information -
Search patients - Filter patients - View patient details - View
appointment history - View admission history

### Page 3: Doctor Management

Features: - Add doctors - Edit doctors - Delete or deactivate doctors -
Assign departments - Manage availability - View doctor schedules

### Page 4: Staff Management

Features: - Add staff - Edit staff - Assign roles - Assign departments -
Manage employment status

### Page 5: Department Management

Features: - Add departments - Edit departments - View departments -
Assign doctors

### Page 6: Appointment Management

Features: - View all appointments - Approve appointments - Cancel
appointments - Reschedule appointments - Filter by date - Filter by
doctor - View appointment status

### Page 7: OPD Management

Features: - Register outpatient visits - View OPD patients - Manage
consultation queues - View visit history

### Page 8: IPD Management

Features: - Admit patients - View admitted patients - Manage admission
details - Track patient status - Initiate discharge workflow

### Page 9: Ward Management

Features: - Add wards - Edit wards - Manage ward categories - View ward
capacity

### Page 10: Bed Management

Features: - Add beds - Assign beds - View occupied beds - View available
beds - Transfer patients - Manage bed availability

### Page 11: Medical Records

Features: - View authorized medical records - Search patient records -
View diagnosis history - View consultation history

### Page 12: Pharmacy Overview

Display: - Total medicines - Available stock - Low-stock medicines -
Expired medicines

### Page 13: Laboratory Overview

Display: - Pending test requests - Tests in progress - Completed tests

### Page 14: Billing Overview

Display: - Total invoices - Paid invoices - Pending invoices - Revenue
statistics

### Page 15: Reports and Analytics

Generate: - Patient reports - Appointment reports - Doctor reports -
Department reports - Admission reports - Revenue reports

### Page 16: Notifications

Display hospital notifications.

### Page 17: Profile Settings

Manage administrator profile and password.

## 7. DOCTOR MODULE

Create a dedicated doctor dashboard.

### Page 1: Doctor Dashboard

Display: - Today's appointments - Total assigned patients - Pending
consultations - Completed consultations - Pending lab reports - Recent
patient activities - Weekly appointment chart

### Page 2: My Appointments

Display: - Patient name - Patient ID - Appointment date - Appointment
time - Department - Appointment status

Include date filters and search.

### Page 3: Appointment Details

Display: - Patient information - Appointment reason - Appointment date -
Appointment status

Allow authorized doctors to update consultation status.

### Page 4: My Patients

Display assigned patients.

Include search and filtering.

### Page 5: Patient Details

Display authorized information: - Patient profile - Age - Contact
details - Medical history - Allergies - Previous consultations

### Page 6: Patient Medical History

Display: - Previous diagnoses - Previous prescriptions - Previous lab
results - Previous consultations - Relevant medical history

### Page 7: Consultation

Allow doctors to: - Start consultation - Enter symptoms - Add clinical
observations - Enter diagnosis - Add treatment notes - Save consultation

### Page 8: Diagnosis

Features: - Add diagnosis - Edit diagnosis - View diagnosis history

### Page 9: Prescription Management

Features: - Create prescriptions - Add medicines - Specify dosage -
Specify frequency - Specify duration - Add instructions - View previous
prescriptions

### Page 10: Lab Test Requests

Allow doctors to: - Request laboratory tests - Select test categories -
Add clinical notes - View request status

### Page 11: Lab Reports

Display patient laboratory results.

### Page 12: Medical Records

Allow doctors to create and update authorized medical records.

### Page 13: My Schedule

Features: - Set availability - Manage appointment slots - View weekly
schedule - Update availability

### Page 14: Notifications

Display appointment and patient notifications.

### Page 15: Profile Settings

Manage doctor profile.

## 8. NURSE MODULE

### Page 1: Nurse Dashboard

Display: - Assigned patients - Total patients in assigned ward - Pending
vital checks - Medication schedules - Recent nursing activities

### Page 2: Assigned Patients

Display patients assigned to the nurse.

### Page 3: Patient Details

Display authorized patient information and care details.

### Page 4: Vital Signs

Record: - Blood pressure - Temperature - Heart rate - Respiratory rate -
Oxygen saturation - Weight

Maintain a timestamped history.

### Page 5: Nursing Notes

Features: - Add nursing observations - Update care notes - View previous
notes

### Page 6: Medication Schedule

Display prescribed medication schedules.

### Page 7: Medication Administration

Record medication administration according to authorized prescriptions.

### Page 8: Ward Information

Display assigned ward information.

### Page 9: Bed Information

Display patient bed allocations.

### Page 10: Notifications

Display patient-care notifications.

### Page 11: Profile Settings

Manage nurse profile.

## 9. RECEPTIONIST MODULE

### Page 1: Receptionist Dashboard

Display: - Today's appointments - Total registered patients - New
registrations - Waiting patients - Available doctors - Appointment queue

### Page 2: Patient Registration

Register new patients.

### Page 3: Patient Search

Search patients using: - Patient ID - Name - Phone number - Email

### Page 4: Patient Details

Display permitted patient information.

### Page 5: Appointment Booking

Features: - Select patient - Select department - Select doctor - Select
date - View available time slots - Confirm appointment

Prevent double booking.

### Page 6: Appointment Management

Features: - View appointments - Reschedule appointments - Cancel
appointments - Update permitted statuses

### Page 7: Doctor Availability

Display doctor schedules and available slots.

### Page 8: OPD Registration

Register outpatient visits.

### Page 9: Admission Requests

Initiate admission requests for authorized hospital workflows.

### Page 10: Appointment Queue

Display waiting patients and queue status.

### Page 11: Notifications

Display appointment notifications.

### Page 12: Profile Settings

Manage receptionist profile.

## 10. PHARMACIST MODULE

### Page 1: Pharmacist Dashboard

Display: - Total medicines - Available medicines - Low-stock medicines -
Expired medicines - Pending prescriptions - Recently dispensed medicines

### Page 2: Prescription List

Display prescriptions awaiting pharmacy processing.

### Page 3: Prescription Details

Display: - Patient information - Doctor information - Medicine list -
Dosage - Frequency - Duration - Instructions

### Page 4: Medicine Inventory

Display: - Medicine ID - Medicine name - Category - Quantity - Price -
Expiry date - Stock status

### Page 5: Add Medicine

Fields: - Medicine name - Category - Manufacturer - Batch number -
Quantity - Unit price - Expiry date

### Page 6: Update Medicine

Allow authorized stock and medicine information updates.

### Page 7: Medicine Categories

Create and manage categories.

### Page 8: Dispense Medicine

Features: - Select prescription - Verify availability - Record dispensed
quantity - Update inventory - Maintain dispensing history

### Page 9: Stock Management

Manage inventory transactions.

### Page 10: Expiry Management

Display expired and near-expiry medicines.

### Page 11: Low Stock Alerts

Display medicines below their reorder threshold.

### Page 12: Sales History

Display medicine dispensing and simulated sales history.

### Page 13: Profile Settings

Manage pharmacist profile.

## 11. LAB TECHNICIAN MODULE

### Page 1: Lab Technician Dashboard

Display: - Pending test requests - Samples collected - Tests in
progress - Completed tests - Recent laboratory activities

### Page 2: Lab Test Requests

Display test requests submitted by doctors.

### Page 3: Test Details

Display: - Patient information - Doctor information - Test category -
Request date - Clinical notes

### Page 4: Sample Collection

Record: - Sample type - Collection date - Collection status - Technician
information

### Page 5: Test Processing

Update: - Pending - Sample Collected - Processing - Completed

### Page 6: Test Results

Enter test results and relevant observations.

### Page 7: Report Management

Generate and manage laboratory reports.

### Page 8: Test Categories

Manage available test categories.

### Page 9: Completed Tests

View completed laboratory tests.

### Page 10: Notifications

Display new test requests.

### Page 11: Profile Settings

Manage technician profile.

## 12. BILLING STAFF MODULE

### Page 1: Billing Dashboard

Display: - Total revenue - Total invoices - Paid invoices - Pending
invoices - Outstanding payments - Monthly revenue chart

### Page 2: Patient Billing

Search and view patient billing information.

### Page 3: Create Invoice

Generate invoices using actual hospital service records.

Include: - Consultation charges - Laboratory charges - Pharmacy
charges - Admission charges - Bed charges - Other service charges

Calculate totals automatically.

### Page 4: Invoice Details

Display: - Invoice number - Patient details - Invoice items - Subtotal -
Taxes, where applicable - Total amount - Payment status

### Page 5: Payment Processing

Record simulated payment transactions.

Payment methods: - Cash - Card - UPI - Other simulated methods

Do not connect a real payment gateway.

### Page 6: Payment History

Display transaction history.

### Page 7: Outstanding Payments

Display unpaid and partially paid invoices.

### Page 8: Insurance Management

Manage insurance providers and patient policies.

### Page 9: Insurance Claims

Create and track insurance claims.

### Page 10: Billing Reports

Generate: - Daily revenue - Monthly revenue - Outstanding payments -
Payment method reports

### Page 11: Profile Settings

Manage billing staff profile.

## 13. PATIENT MODULE

### Page 1: Patient Dashboard

Display: - Patient ID - Upcoming appointments - Previous appointments -
Prescriptions - Recent lab reports - Outstanding bills - Recent
notifications

### Page 2: My Profile

Display and manage permitted personal information.

### Page 3: Book Appointment

Allow patients to: - Select department - Select doctor - Select date -
View available slots - Book appointment

### Page 4: My Appointments

Display upcoming appointments.

### Page 5: Appointment History

Display previous appointments and their statuses.

### Page 6: My Doctors

Display doctors associated with the patient's treatment.

### Page 7: My Medical Records

Allow patients to view their own authorized medical records.

### Page 8: My Prescriptions

Display prescriptions issued to the patient.

### Page 9: My Lab Reports

Display available laboratory reports.

### Page 10: My Bills

Display invoices and outstanding amounts.

### Page 11: Payment History

Display simulated payment history.

### Page 12: Admission Details

Display: - Admission date - Ward - Room - Bed - Admission status -
Discharge information

### Page 13: Notifications

Display: - Appointment reminders - Prescription updates - Lab report
availability - Billing notifications

### Page 14: Settings

Manage password and account preferences.

# PART C: SECURITY TESTING PLATFORM

## 14. SECURITY TESTER MODULE

This is the primary feature that differentiates MediTwin from a
conventional Hospital Management System.

Create a separate Security Tester interface.

The interface should have a modern cybersecurity training platform
appearance while remaining consistent with MediTwin branding.

### Page 1: Security Tester Dashboard

Display: - Total available challenges - Completed challenges -
In-progress challenges - Remaining challenges - Total points -
Achievement level - Recent activity - Vulnerabilities discovered by
category - Challenge completion chart

### Page 2: Challenge List

Display all available security challenges.

Categories:

1.  Authentication
2.  Authorization
3.  Injection
4.  Cross-Site Scripting
5.  API Security
6.  File Security
7.  Business Logic
8.  Security Configuration

Each challenge card should display: - Challenge title - Description -
Difficulty - Category - Points - Completion status - Start Challenge
button

### Page 3: Challenge Details

Display: - Challenge title - Scenario - Affected HMS module - Learning
objective - Difficulty - Testing environment - Expected result - Start
Testing button

Do not expose the actual vulnerability solution immediately.

### Page 4: Testing Instructions

Provide instructions for testing the assigned challenge.

Include: - Target local environment - Required testing account -
Relevant application module - Permitted testing tools - Safety
instructions

### Page 5: Hint System

Provide three progressive hints:

Hint 1: General direction.

Hint 2: Security concept.

Hint 3: More specific investigation clue.

### Page 6: Vulnerability Submission

Allow testers to submit: - Vulnerability name - Affected module -
Description - Reproduction steps - Expected behavior - Actual behavior -
Evidence or screenshots

### Page 7: Challenge Validation

The backend must verify whether the intended challenge success condition
has been demonstrated.

Do not award points merely because a user clicks a button or submits a
vulnerability name.

Use controlled validation conditions, isolated test data, and
server-side verification.

### Page 8: Completed Challenges

Display: - Completed challenge - Completion date - Points earned -
Vulnerability category

### Page 9: Vulnerability Reports

Display discovered vulnerabilities and their details.

### Page 10: Learning Resources

Provide: - Vulnerability explanations - OWASP references - Root causes -
Impact - Prevention techniques

### Page 11: Leaderboard

Display: - User ranking - Username - Challenges completed - Total
points - Achievement level

### Page 12: Testing History

Display: - Challenge attempts - Submission status - Completion status -
Date and time

### Page 13: Reset Lab

Allow authorized users to reset their isolated lab environment.

The reset operation must restore the synthetic test data and challenge
state.

### Page 14: Tester Profile

Display: - Username - Profile information - Completed challenges - Total
points - Achievements

## 15. SECURITY CHALLENGES

Initially implement the following controlled vulnerability scenarios.

  No.   Vulnerability               Affected Module
  ----- --------------------------- --------------------
  1     SQL Injection               Authentication
  2     Broken Access Control       Admin Dashboard
  3     IDOR                        Patient Management
  4     Stored XSS                  Patient Profile
  5     Reflected XSS               Search
  6     Weak Authentication         Login
  7     Unrestricted File Upload    Medical Records
  8     Business Logic Flaw         Billing
  9     BOLA                        REST APIs
  10    Security Misconfiguration   Application

For every challenge, maintain: - Vulnerability description - Root
cause - Affected component - Severity - Testing scenario - Validation
condition - Impact - Recommended remediation - Secure implementation
example

Use only synthetic patient data and simulated billing transactions.

Keep deliberately vulnerable components inside isolated local testing
environments. Do not expose vulnerable endpoints or services publicly.

## 16. SECURITY ADMIN MODULE

The Super Admin or an explicitly authorized Security Admin should manage
the security testing platform.

### Page 1: Security Admin Dashboard

Display: - Registered testers - Active testing sessions - Total
challenges - Completed challenges - Pending submissions - Recent
security activity

### Page 2: Challenge Management

Features: - Create challenges - Edit challenges - Configure difficulty -
Configure points - Activate/deactivate challenges

### Page 3: Vulnerability Management

Features: - Manage vulnerability scenarios - Configure challenge
descriptions - Manage remediation information - Assign vulnerability
categories

### Page 4: User Progress

Display tester progress and achievements.

### Page 5: Submission Review

Allow authorized administrators to review vulnerability reports.

### Page 6: Leaderboard Management

Manage ranking rules and point allocation.

### Page 7: Lab Management

Features: - View lab status - Start isolated labs - Stop isolated labs -
Reset lab instances - Monitor resource usage

### Page 8: Security Reports

Generate testing and vulnerability assessment reports.

### Page 9: Activity Monitoring

Monitor testing activities and security events.

# PART D: SHARED APPLICATION COMPONENTS

## 17. COMMON DASHBOARD LAYOUT

All authenticated hospital dashboards must follow a consistent design.

### Sidebar

Include: - MediTwin logo - Role-specific navigation - Dashboard -
Relevant module links - Settings - Logout

Requirements: - Collapsible sidebar - Active navigation indicator -
Expandable submenu - Responsive mobile drawer

### Top Navigation Bar

Include: - Page title - Breadcrumb navigation - Global search where
appropriate - Notification icon - Notification count - User profile
image - User name - Profile dropdown - Logout option

### Main Content

Use: - Statistics cards - Tables - Search bars - Filters - Forms -
Charts - Status badges - Modals - Pagination - Empty states

All dashboard statistics and records must be fetched from the backend
database.

Do not use permanent hardcoded sample statistics.

## 18. COMMON REUSABLE COMPONENTS

Create reusable React components.

1.  Sidebar
2.  TopNavbar
3.  DashboardLayout
4.  StatisticsCard
5.  DataTable
6.  SearchBar
7.  FilterDropdown
8.  Pagination
9.  StatusBadge
10. ConfirmationModal
11. FormInput
12. FormSelect
13. DatePicker
14. NotificationPanel
15. ProfileDropdown
16. LoadingSpinner
17. EmptyState
18. ErrorMessage
19. ProtectedRoute
20. RoleBasedRoute
21. Breadcrumb
22. ChartCard
23. FileUpload
24. ToastNotification

Avoid duplicating the same components across role dashboards.

# PART E: UI/UX AND ANIMATIONS

## 19. DESIGN SYSTEM

Use a professional healthcare software design.

Color palette:

-   Primary: #2563EB
-   Secondary: #0F766E
-   Sidebar: #142D4E
-   Background: #F5F8FC
-   Cards: #FFFFFF
-   Primary Text: #1E293B
-   Secondary Text: #64748B
-   Success: #16A34A
-   Warning: #F59E0B
-   Danger: #DC2626
-   Borders: #E2E8F0

Typography: - Use Inter or a similar modern sans-serif font.

Design requirements: - Clean and professional - Consistent spacing -
Rounded cards - Subtle shadows - Proper alignment - Clear visual
hierarchy - Professional tables - Consistent icons - Accessible contrast

Avoid: - Excessive gradients - Glassmorphism - Neon colors - Excessive
glowing effects - Unnecessary decorative elements - Overly flashy
animations

The hospital interface must resemble professional hospital management
software.

The security testing interface may use a darker, more technical
appearance, but should remain readable and consistent with the MediTwin
identity.

## 20. ANIMATIONS AND TRANSITIONS

Use Framer Motion as the primary animation library.

Implement:

### Page Transitions

-   Fade-in
-   Slight upward movement
-   Smooth page changes

### Sidebar Animations

-   Expand and collapse
-   Smooth submenu opening
-   Active navigation transitions

### Dashboard Animations

-   Statistics count-up
-   Card entrance animations
-   Subtle hover elevation
-   Smooth chart rendering

### Form Animations

-   Input focus transitions
-   Validation message animations
-   Button hover and click feedback
-   Smooth modal opening and closing

### Table Animations

-   Row hover effects
-   Smooth loading states
-   Pagination transitions

### Notification Animations

-   Dropdown opening
-   Notification panel transitions
-   Toast notifications

Animation guidelines: - Keep transitions around 150--300 milliseconds
where appropriate. - Avoid excessive motion. - Avoid unnecessary bounce
and spinning animations. - Support prefers-reduced-motion. - Maintain
good performance.

## 21. RESPONSIVE DESIGN

The entire application must support:

-   Desktop
-   Laptop
-   Tablet
-   Mobile

Requirements: - Responsive sidebar - Mobile navigation drawer -
Responsive tables - Proper form layouts - Responsive cards - Responsive
charts - No horizontal overflow - Touch-friendly controls

Desktop should be the primary design target, but mobile layouts must
remain usable.

# PART F: DATABASE DESIGN

## 22. DATABASE TABLES

Create a normalized MySQL database.

Initial tables should include:

### Authentication and Users

-   users
-   roles
-   permissions
-   user_roles
-   role_permissions

### Hospital Management

-   hospitals
-   departments
-   doctors
-   staff
-   patients

### Appointments and Visits

-   appointments
-   doctor_availability
-   opd_visits
-   consultations

### Inpatient Management

-   admissions
-   wards
-   rooms
-   beds
-   bed_allocations
-   discharge_summaries

### Medical Records

-   medical_records
-   diagnoses
-   patient_vitals
-   nursing_notes
-   allergies

### Prescription Management

-   prescriptions
-   prescription_items

### Pharmacy

-   medicines
-   medicine_categories
-   medicine_batches
-   inventory_transactions
-   medicine_dispensing

### Laboratory

-   lab_tests
-   lab_requests
-   lab_samples
-   lab_results

### Radiology

-   radiology_requests
-   radiology_reports

### Billing

-   bills
-   bill_items
-   payments
-   insurance_providers
-   insurance_policies
-   insurance_claims

### Notifications and Auditing

-   notifications
-   activity_logs

### Security Testing

-   security_challenges
-   vulnerability_scenarios
-   challenge_attempts
-   challenge_submissions
-   challenge_progress
-   tester_scores
-   achievements
-   lab_instances
-   security_reports

Define: - Primary keys - Foreign keys - Relationships - Unique
constraints - Indexes - Appropriate data types - Timestamps

Maintain referential integrity.

Do not store sensitive medical information unnecessarily.

Use synthetic data only.

# PART G: BACKEND ARCHITECTURE

## 23. SPRING BOOT STRUCTURE

Use layered architecture.

Suggested structure:

backend/ └── src/main/java/com/meditwin/ ├── config/ ├── controller/ ├──
service/ ├── repository/ ├── entity/ ├── dto/ ├── security/ ├──
exception/ ├── mapper/ └── MediTwinApplication.java

Implement:

-   REST APIs
-   Spring Security
-   Role-based authorization
-   Password hashing
-   JWT or another appropriate secure session mechanism
-   DTOs
-   JPA relationships
-   Validation
-   Global exception handling
-   Pagination
-   Sorting
-   Centralized API responses
-   Proper HTTP status codes
-   Audit logging

Controllers must remain thin.

Business logic belongs in services.

Database access belongs in repositories.

Never expose entity objects containing sensitive fields directly through
public APIs.

## 24. FRONTEND STRUCTURE

Suggested structure:

frontend/ └── src/ ├── assets/ ├── components/ │ ├── common/ │ ├──
layout/ │ ├── forms/ │ └── charts/ ├── pages/ │ ├── public/ │ ├── auth/
│ ├── super-admin/ │ ├── hospital-admin/ │ ├── doctor/ │ ├── nurse/ │
├── receptionist/ │ ├── pharmacist/ │ ├── lab-technician/ │ ├── billing/
│ ├── patient/ │ └── security-tester/ ├── services/ ├── hooks/ ├──
context/ ├── routes/ ├── utils/ ├── styles/ ├── App.jsx └── main.jsx

Create separate route groups for every role.

Use Axios for API integration.

Use React Router for navigation.

# PART H: FUNCTIONAL REQUIREMENTS

## 25. IMPORTANT BUSINESS WORKFLOWS

Implement complete workflows rather than isolated CRUD operations.

### Patient Workflow

Registration → Patient ID Generation → Appointment Booking → Appointment
Confirmation → Doctor Consultation → Diagnosis → Lab Test Request (if
needed) → Prescription → Pharmacy → Billing → Payment → Medical History
Update

### OPD Workflow

Patient Registration → OPD Registration → Queue Assignment → Doctor
Consultation → Diagnosis → Treatment → Billing

### IPD Workflow

Admission Request → Admission Approval → Ward Allocation → Bed
Allocation → Nursing Care → Doctor Visits → Medication → Lab Tests →
Billing → Discharge Summary → Discharge

### Pharmacy Workflow

Prescription → Pharmacist Verification → Medicine Availability Check →
Dispensing → Inventory Update → Dispensing History

### Laboratory Workflow

Doctor Test Request → Lab Technician Receives Request → Sample
Collection → Test Processing → Result Entry → Report Generation → Doctor
Reviews Result

### Billing Workflow

Service Records → Invoice Generation → Payment Recording → Payment
Status Update → Receipt Generation

All workflows must use appropriate backend validation and authorization.

# PART I: SECURITY AND SAFETY

## 26. SECURITY REQUIREMENTS

The secure version of MediTwin must implement:

-   Strong authentication
-   Secure password hashing
-   Server-side authorization
-   Resource ownership verification
-   Input validation
-   Output encoding
-   Safe file upload handling
-   API access control
-   Secure session management
-   Rate limiting
-   Audit logging
-   Secure configuration
-   Error handling without exposing sensitive information

For the deliberately vulnerable version:

-   Introduce vulnerabilities only in controlled lab components.
-   Use synthetic patient data.
-   Simulate payments.
-   Keep the vulnerable application isolated.
-   Prevent access to real hospital systems.
-   Prevent access to production databases.
-   Use separate vulnerable and secure environments.
-   Provide lab reset functionality.
-   Restrict network access to the vulnerable environment.

Never deploy the deliberately vulnerable backend as a public
internet-facing production service.

# PART J: DEVELOPMENT PROCESS

## 27. DEVELOPMENT PHASES

Do not attempt to generate the entire application in one step.

Build it incrementally.

### Phase 1

-   Project setup
-   Design system
-   Public website
-   Authentication
-   Database foundation

### Phase 2

-   Super Admin
-   Hospital Admin
-   Shared dashboard layout
-   User and role management

### Phase 3

-   Patient Management
-   Receptionist
-   Appointment Management

### Phase 4

-   Doctor
-   Nurse
-   Medical Records
-   Prescription Management

### Phase 5

-   Pharmacy
-   Laboratory
-   Radiology

### Phase 6

-   IPD
-   OPD
-   Ward and Bed Management
-   Billing
-   Insurance

### Phase 7

-   Security Tester Dashboard
-   Security Challenges
-   Hint System
-   Challenge Validation
-   Security Admin

### Phase 8

-   Introduce controlled vulnerabilities
-   Test vulnerabilities
-   Build vulnerability reports
-   Implement secure fixes

### Phase 9

-   Integration testing
-   Functional testing
-   Responsive testing
-   Performance testing
-   Security testing

### Phase 10

-   Documentation
-   GitHub README
-   Screenshots
-   Architecture diagrams
-   Deployment

# PART K: FINAL EXPECTATIONS

## 28. QUALITY REQUIREMENTS

The finished MediTwin application must satisfy these requirements:

1.  It must look like a real hospital management system.
2.  Every role must have a dedicated dashboard.
3.  Every listed page must have meaningful functionality.
4.  All major data must come from the MySQL database.
5.  Frontend and backend must be properly integrated.
6.  Forms must include validation.
7.  Tables must support search, filtering, and pagination where
    appropriate.
8.  Navigation must work correctly.
9.  Dashboard statistics must be database-driven.
10. Role permissions must be enforced on the backend.
11. Important operations must have confirmation dialogs.
12. Notifications must work.
13. The application must be responsive.
14. Animations must be smooth and professional.
15. All workflows must be connected.
16. Security testing must be separated from normal hospital operations.
17. Vulnerability challenges must have backend-verified success
    conditions.
18. All testing must use synthetic data.
19. The vulnerable environment must remain isolated.
20. The secure version must be suitable for a controlled demonstration.

## 29. IMPORTANT DEVELOPMENT INSTRUCTIONS

Follow these instructions throughout development:

-   Do not skip any listed page.
-   Do not create empty placeholder pages.
-   Do not create buttons that have no functionality.
-   Do not use hardcoded dashboard statistics.
-   Do not use static arrays as a replacement for database integration.
-   Do not duplicate common components.
-   Do not mix business logic into React components unnecessarily.
-   Do not place business logic directly in Spring Boot controllers.
-   Do not create inconsistent database relationships.
-   Do not bypass backend authorization.
-   Do not introduce real patient information.
-   Do not expose the vulnerable application publicly.

Before implementing each module:

1.  Understand its purpose.
2.  Identify its user roles.
3.  Identify its required pages.
4.  Define its database entities.
5.  Define its API endpoints.
6.  Implement backend functionality.
7.  Connect the frontend.
8.  Test the complete workflow.

When a phase is completed, provide: - Files created - Folder structure -
Database changes - APIs created - Features implemented - Testing
instructions - Remaining tasks

If a required detail is unclear, ask before making a major architectural
assumption.

## FINAL PROJECT GOAL

Build MediTwin as a complete, professional Hospital Management System
with a separate, controlled web application security testing platform.

The hospital side should simulate genuine hospital operations.

The security side should allow users to explore the application,
investigate vulnerabilities, submit findings, receive validation, earn
points, and learn how to remediate the identified weaknesses.

The final product should be suitable for: - College project
demonstrations - Full-stack development evaluation - Web application
security learning - Controlled vulnerability assessment - Future
AI-powered security enhancements

Build a polished, realistic, fully functional application---not merely a
UI prototype.

------------------------------------------------------------------------

## Additional implementation checklist

Use this checklist to track the recommended additions as they are
implemented:

-   [ ] Swagger / OpenAPI documentation
-   [ ] Backend unit and integration tests
-   [ ] Frontend component and workflow tests
-   [ ] Dockerfiles and Docker Compose configuration
-   [ ] Isolated vulnerable-lab network and database
-   [ ] Synthetic seed data and local demo accounts
-   [ ] Multi-hospital data-isolation rules and tests
-   [ ] Audit-event coverage and log redaction
-   [ ] Database backup and restore instructions
-   [ ] GitHub Actions build and test workflow
-   [ ] Dependency and secret scanning
-   [ ] Feature-level definition-of-done checks

## Repository documentation to add

As the project grows, keep supporting documentation in a `docs/`
directory:

``` text
docs/
├── architecture.md
├── database-schema.md
├── api-documentation.md
├── role-permission-matrix.md
├── security-lab-guide.md
├── vulnerability-catalog.md
├── test-plan.md
├── deployment-guide.md
└── backup-and-recovery.md
```

## Disclaimer

MediTwin is an educational and security-testing project. It is not
intended for real clinical use. Use synthetic data only. Deliberately
vulnerable components must remain isolated and must never be deployed as
public-facing production services.
