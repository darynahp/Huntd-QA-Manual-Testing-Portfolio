# Requirements Traceability Matrix (RTM) - Huntd

This document maps business requirements to their corresponding Test Case IDs.

## Part 1: WEB Application

| Module | Requirement Description | Test Case ID(s) |
| :--- | :--- | :--- |
| **Main Page (Companies)** | The page must display a section that explains the product specifically for recruiters. | C38, C47, C43 |
| | Content must include key product features relevant to recruiters. | C43 |
| | Must include a visible and clickable button or link that navigates recruiters to the candidate list. | C39, C45, C48 |
| | Must include a visible and clickable button or link for registration/sign-up. | C41, C42 |
| | Must contain a comparison between the product and at least one other similar resource. | C44 |
| | Must display at least one quote from the CEO. | C40 |
| | Must display logos of at least three partners. | C46 |
| **Main Page (Engineers)** | The page must display a registration form for new users. | C57 |
| | Form must support registration via: Email/password, Google, LinkedIn, GitHub. | C58, C64-C66 |
| | If the user is logged in/authorized, the registration form must be replaced with a banner advertising the mobile app. | C214-C216 |
| | Page must include clickable links to the Web3 companies page. | C71, C72 |
| | Page must include clickable links to the Jobs page. | C69, C70 |
| | The bottom of the page must display at least 10 feedbacks from real users. | C73 |
| **Candidates List** | The candidates list must display each candidate as a card. | C220 |
| | Each card must show basic information about the candidate (e.g., name, role, key skills). | C221 |
| | Authorized users must be able to apply such filters to the candidate list: Role, Technologies, Desired base salary, English level, Candidate location. | C201-C203, C205-C208, C210 |
| | Hovering over the filters section should prompt an unauthorised user to sign in or sign up. | C76 |
| **Candidates Page** | Each candidate card must display a short description of the candidate’s skills and achievements. |  |
| | Each candidate card must have a “Show experience” button. | C222 |
| | Recruiters must have the ability to start a chat with a candidate from the candidate card or profile. | C224 |
| | If the recruiter does not have a recruiter profile, attempting to start a chat must show a warning. | C225 |
| **Candidate Profile** | Clicking on a candidate card must open the candidate’s full profile in a new browser tab. | C223 |
| | The candidate profile must display all candidate information (bio, experience, skills, etc.). | C226 |
| | Candidate contact information must remain hidden until a chat is initiated and accepted by the candidate. | C227 |
| | Candidate experiences must be displayed in chronological order, from oldest to newest. | C228 |
| **Sign Up** | After entering email and password, users must choose whether to continue registration as a recruiter or as a candidate. | C181, C121 |
| | Users must be able to register using external accounts via: Google, LinkedIn, GitHub. | C17, C18, C19 |
| **Sign Up (Recruiter)** | Registration form must allow entering: Position, Company name, Contact information. | C182-C186 |
| | Recruiter must be able to fill in details about candidates: Role, Tech, Salary, Experience, English, Location. |  |
| | After completing registration, recruiter must be redirected automatically to the candidates list. | C199 |
| **Sign Up (Candidate)** | Role Stage: enter desired position, 5-15 technology skills. | C123-C130 |
| | Expectations Stage: enter experience, salary, English level, location (Country/City or Timezone). | C122, C132-C137, C140-C142, C144, C145 |
| | Experience Stage: enter detailed work experience. Option to import from LinkedIn. | C138, C139, C146-C155, C204 |
| | Bio Stage: provide short bio, achievements, and expectations. | C160 |
| | Contact Stage: Avatar, Full name, CV upload, Social links. | C164-C176, C179, C180, C187 |
| **Sign In** | The page must include a visible “Sign up” link. | C95 |
| | Clicking the link must redirect the user to the Sign-Up page. | C102 |
| | The page must include a visible “Forgot the password” link. | C94 |
| | Clicking the link must redirect the user to the Forgot Password page. | C101 |
| **Chats** | Recruiters must be able to initiate a chat with a candidate from the list or profile. | C224, C229 |
| | Recruiters must not be able to see candidate contact information before the candidate opens it. |  |
| | Recruiters must be able to: send an offer, mark chat as rejected. | C229 |
| | Candidates and recruiters must be able to archive chats. | C236, C238, C305 |
| | Candidates and recruiters must be able to mark chats as Favourite. | C278, C306 |
| | Candidates must be able to: open their contacts, decline request. | C321, C322 |
| **Profile** | Users must be able to have both candidate and recruiter accounts simultaneously. | C281, C302, C303 |
| | After registration, users must be able to create either a recruiter or candidate profile. | C225, C280, C319 |
| | Users must be able to switch between their recruiter and candidate profiles. | C302, C303 |
| | Users must be able to edit their profile information. | C287, C291-C293 |
| | Users must be able to connect their profile with LinkedIn, GitHub, and Google. | C295, C296 |
| | Users must be able to change their account password. | C297-C300 |
| | Users must be able to activate or deactivate their candidate profile. | C288-C290, C304 |
| **Footer** | Footer must include a section titled “TOP 100 WEB3 COMPANIES” with preview of top 5. | C54 |
| | Footer must display 3 columns of Web3 developer vacancies. | C52 |
| | Footer must contain links to social networks: LinkedIn, Twitter, Telegram, Signal, Instagram, Facebook. | C55 |
| | Footer must contain links to: Documents, Pricing, FAQ, About Us. | C56 |
| **Web3 & Jobs** | Page must display a table of 100 Web3 companies split into groups of 10. | C211 |
| | Each company must have a clickable logo and name. | C212 |
| | Clicking a company must open a new tab with a list of that company’s vacancies. | C213 |
| | Authorized users must be able to post new jobs manually. | C260-C265 |
| | Authorized users must be able to import jobs from an ATS. | C266-C277 |
| | Authorized users must be able to apply to jobs with one click. | C320 |
| | Users must have filters for skills to filter available vacancies. | C83, C84 |
| | Unauthorized users can view only some vacancies; clicking View More prompts sign-in. | C89 |
| | At the bottom, users must be able to subscribe (Desired roles, Experience, Email). | C93 |

---

## Part 2: MOBILE Application

| Module | Requirement Description | Test Case ID(s) |
| :--- | :--- | :--- |
| **Sign In Page** | Page must include Email, Password, Forgot Password, Sign Up, Log in with Google/Apple, Sign In button. | C411 |
| | Email and Password fields must accept only valid email formats/not empty. | C385-C387 |
| | Password field must be masked. | C394 |
| | Tapping [Sign In] with valid credentials must navigate to Chats page. | C384 |
| | Page must allow users to Sign In with Google and Apple accounts. | C392 |
| | Forgot Password link must open a modal to request password reset. | C388, C389 |
| | Sign Up link must navigate to the Sign Up page. | C393 |
| **Sign Up Page** | Must include mandatory fields: Email, Password, Repeat Password. | C412 |
| | Email field must validate format and display error if invalid. | C396-C399, C402, C403 |
| | Password and Repeat Password must match. | C404, C405 |
| | Successful account creation must redirect to My Chats page. | C395 |
| | Must include Sign Up with Apple and Google options. | C400, C401 |
| **Onboarding** | Profile must allow switching between Candidate and Recruiter setup flows. | C432, C435, C464 |
| | Candidate setup must include forms for Role, Expectations, and Experience. | C462 |
| | Recruiter setup must include a form for Role, Company Details and a Profile Preview. | C463 |
| | All required input fields must enforce mandatory entry and display error. | C440-C442, C451-C453, C459, C460 |
| | Input fields must accept valid alphabetic, numeric, and special characters. | C433, C454, C456, C457 |
| | Candidate Role form: desired position, specialization, strong tech skills. | C465 |
| | Candidate Expectations form: salary, experience, English, location/remote. | C466 |
| | Candidate Experience form: details of professional experience. | C444 |
| | Recruiter Company Details: My Role and My Company. | C467 |
| | Clicking [Activate profile] must set account status to active. | C461 |
| | Clicking [Save and continue] must transfer user to next step. | C439, C450, C455, C458 |
| **My Chats** | Display default empty state or ordered list of chat cards. | C351, C352, C355 |
| | Chat card must hide contact info by default unless shared. | C353, C354 |
| | Must include two tabs: All and Archive. Switching filters list. | C356, C357 |
| | Search function (case-sensitive) must update list dynamically. | C350, C358-C361 |
| | Tapping a chat card must navigate to expanded chat view. | C362, C363 |
| **Chat Page** | Header must show Role, timestamp, and (if shared) Name/Avatar. | C354, C365 |
| | Tapping header must open Profile Preview page. | C366 |
| | Display messages with timestamps and system status messages. | C368-C370 |
| | User must be able to type and send messages; appear in thread. | C371-C373 |
| | Handle offline/error states appropriately. | C375, C377, C378 |
| | User must not be able to send empty or invalid messages. | C376 |
| | Candidate can respond with [interested] and [not interested] buttons. | C429-C431 |
| **Preview Profile** | Header showing name, status, and (if shared) email/avatar. | C406, C407 |
| | Display all details (position, tech, salary, experience, etc.). | C408 |
| | Empty fields must display placeholder/remain empty without breaking layout. | C409 |
| | Handle network errors without breaking layout. | C410 |
| **Profile Page** | Switcher between Candidate and Recruiter profiles. | C413-C416 |
| | Profile preview must display all main details. | C417 |
| | [Deactivate]/[Activate] actions must update status; block messaging if inactive. | C418, C419 |
| | [Edit] action allows editing Role, Experience, etc. Saving applies changes. | C420, C421 |
| | Contacts page must allow updating name and URL fields. | C422, C423 |
| | Preferences page: Notifications and Privacy Policy link. | C424, C425 |
| | [Sign Out] action must log user out and redirect. | C427 |
| **Device Behavior** | Function under 3G, 4G, Wi-Fi, and offline. | C471-C473 |
| | Handle network switching without data loss. | C475, C476 |
| | Recover correctly when connectivity restored. | C477, C478 |
| | Sync correctly across devices. | C479 |
| | Function in portrait and landscape; adapt to orientation. | C480-C482 |
| | Maintain state when backgrounded or interrupted (calls/alarms). | C483-C487 |
| | Notifications delivery; Function under low battery/memory. | C425, C488, C489 |
