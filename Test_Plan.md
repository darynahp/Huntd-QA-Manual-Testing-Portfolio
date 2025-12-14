# Test Plan - Huntd Application

## 1. Introduction
**Huntd** is a comprehensive job search and application tracking app designed to connect job seekers with opportunities and assist recruiters in finding top talent. This document outlines the test strategy, scope, and methodology for the manual testing of the Huntd web and mobile applications.

*   **Website**: https://huntd.tech/
*   **Mobile App (iOS)**: https://apps.apple.com/dk/app/huntd-app/id1560379716

### 1.1 Objectives
*   Verify the functionality of the Huntd Web and Mobile applications against requirements.
*   Ensure a seamless user experience for both Candidates and Recruiters.
*   Identify, document, and report defects using Jira.
*   Validate the MVP features of the mobile application.

## 2. Scope of Testing

### 2.1 In-Scope Features (Web Application)
*   **Main Page**: Landing page logic for Guests, Recruiters, and Engineers.
*   **Registration/Authentication (IAM)**:
    *   Sign Up/In via Email, Google, LinkedIn, GitHub.
    *   Recruiter Flow: Company info, position details.
    *   Candidate Flow: Role, expectations, experience, bio.
*   **Candidates List**: Filtering (Role, Tech, Salary, Location), Candidate Cards.
*   **Candidate Profile**: Experience visualization, hidden contacts logic.
*   **Recruiter Features**: Posting jobs (Manual/ATS), searching candidates.
*   **Chats**: Initiation (Recruiter only initially), Accept/Reject logic, Archiving.
*   **Jobs & Web3 Companies**: Listing, Filtering, Applications (1-click for authorized).
*   **Profile Management**: Edit profile, Switch roles, Connected accounts.
*   **Footer**: Links and "Top 100" preview.

### 2.2 In-Scope Features (Mobile Application - MVP)
*   **IAM**: Sign In, Sign Up.
*   **Chats**: Messaging functionality.
*   **Profile Settings**: Basic profile management.
*   *Note: Mobile app is an MVP; only implemented features are tested.*

## 3. Test Strategy

### 3.1 Test Levels
*   **Functional Testing**: Verifying that features work as described in the requirements.
*   **UI/UX Testing**: Ensures interface matches design principles and is user-friendly.
*   **Regression Testing**: Ensuring new changes do not break existing functionality.
*   **Smoke Testing**: Critical path testing before full regression.

### 3.2 Tools
*   **Test Management**: TestRail (Test cases, Test runs).
*   **Bug Tracking**: Jira (Defect reporting and management).
*   **Documentation**: RTM, Permission Tables.

## 4. Test Environment

### 4.1 Web
*   **Browsers**: Google Chrome v143.0.7499.41.
*   **OS**: macOS Sequoia v15.7.1.

### 4.2 Mobile
*   **iOS**: iPhone 15 Pro Max, iOS 26.1.

## 5. Defect Management (Jira Workflow)
Defects will be tracked in Jira with the following workflow:
1.  **To Do**: Task/Bug created.
2.  **In Progress**: Working on reproduction/description.
3.  **On Review**: Test case/Bug report review.
4.  **Testing**: verification in progress.
5.  **Done**: Verified and closed.

**Bug Report Requirements**:
*   Summary
*   Description (Steps to Reproduce)
*   Actual Result vs Expected Result
*   Severity/Priority
*   Environment
*   Attachments (Screenshots/Logs)

## 6. Deliverables
*   Test Plan (This document)
*   Test Cases (TestRail)
*   Bug Reports (Jira)
*   Requirements Traceability Matrix (RTM)
*   Test Summary Report (at the end of the engagement)
