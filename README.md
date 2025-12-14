# Huntd - Manual Testing Portfolio

**Project:** Huntd  
**Type:** Web & Mobile Application (iOS)  
**Domain:** Job Search & Application Tracking

**Prepared by:** Daryna Hopanchuk  
**Date:** December 2025

## 📌 Project Overview
Huntd is a comprehensive ecosystem designed to streamline the job search process for candidates and hiring workflow for recruiters. This repository contains the **Quality Assurance (QA) and Manual Testing artifacts** generated during the testing lifecycle of the Huntd platform.

The testing scope covers:
*   **Web Application**: Full feature set including Registration, Candidate/Recruiter Dashboards, and Job Management.
*   **Mobile Application**: MVP version focusing on Communication and Identity Access Management (IAM).

## � Testing Statistics

| Metric | Count |
| :--- | :--- |
| **Total Test Cases** | 411 |
| **Web Test Cases** | 281 |
| **Mobile Test Cases** | 130 |
| **Test Runs Executed** | 25 |
| **Bugs Reported** | 30 |

## �📂 Repository Structure

The repository is organized into the following sections:

| File / Directory | Description |
| :--- | :--- |
| [**Test_Plan.md**](Test_Plan.md) | Comprehensive strategy, scope, environment, and defect management workflow. |
| [**RTM.md**](RTM.md) | Requirements Traceability Matrix mapping features to test coverage. |
| [**Permission_Testing_Table.md**](Permission_Testing_Table.md) | Matrix defining access control (RBAC) user roles (Guest, Candidate, Recruiter). |
| [Huntd_Test_Cases_Web.xml](https://github.com/darynahp/Huntd-QA-Manual-Testing-Portfolio/blob/main/Huntd_Test_Cases_Web.xml) | Exported TestRail test cases for the Web application. |
| [Huntd_Test_Cases_Mobile.xml](https://github.com/darynahp/Huntd-QA-Manual-Testing-Portfolio/blob/main/Huntd_Test_Cases_Mobile.xml) | Exported TestRail test cases for the Mobile application. |
| [Jira_Bugs](https://github.com/darynahp/Huntd-QA-Manual-Testing-Portfolio/tree/main/Jira_Bugs) | Directory containing documented defects and bug reports. |
| [TestRail_TestRuns_Web](https://github.com/darynahp/Huntd-QA-Manual-Testing-Portfolio/tree/main/TestRail_TestRuns_Web) | Logs and reports from manual test execution on Web. |
| [TestRail_TestRuns_Mobile](https://github.com/darynahp/Huntd-QA-Manual-Testing-Portfolio/tree/main/TestRail_TestRuns_Mobile) | Logs and reports from manual test execution on Mobile. |

## 🛠 Tools & Technologies Used
*   **Test Management**: TestRail
*   **Bug Tracking**: Jira
*   **Platforms**: 
    *   **Web**: Chrome
    *   **Mobile**: iOS

## ✅ Key Features Tested

### Web Application
*   **Authentication**: Sign Up/In flows for Recruiters and Candidates (Email, Socials).
*   **Candidate Ecosystem**: Profile creation, Experience timeline, Skill tagging.
*   **Recruiter Ecosystem**: Job posting (Manual/ATS), Candidate search & filtering.
*   **Interactions**: Chat initiation, Contact unlocking logic.
*   **Jobs**: Web3 Company listings, 1-Click Apply.

### Mobile Application (MVP)
*   **IAM**: Secure Login and Registration.
*   **Messaging**: Real-time chat functionality.
*   **Profile**: Basic settings and management.
