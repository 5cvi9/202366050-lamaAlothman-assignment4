# Testing and Quality Assurance Report — Assignment 4

## Personal Portfolio Web Application

| Project Information | Details |
|---|---|
| Course | SWE 363 — Web Engineering |
| Assignment | 4 — Personal Web Application |
| Student Name | Lama Alothman |
| Student ID | 202366050 |
| University | King Fahd University of Petroleum and Minerals (KFUPM) |
| Testing Approach | Manual Testing, Static Code Review, and Automated Lighthouse Evaluation |
| Primary Browser | Google Chrome |
| Additional Browser | Safari |
| Live Application | [Personal Portfolio](https://5cvi9.github.io/202366050-lamaAlothman-assignment4/) |
| Source Code | [GitHub Repository](https://github.com/5cvi9/202366050-lamaAlothman-assignment4) |

---

## Table of Contents

1. [Introduction](#1-introduction)
2. [Testing Objectives](#2-testing-objectives)
3. [Testing Scope](#3-testing-scope)
4. [Testing Environment](#4-testing-environment)
5. [Testing Methodology](#5-testing-methodology)
6. [Functional Testing](#6-functional-testing)
7. [Regression Testing](#7-regression-testing)
8. [External API and Service Testing](#8-external-api-and-service-testing)
9. [Contact Form Testing](#9-contact-form-testing)
10. [State Management Testing](#10-state-management-testing)
11. [Responsive Design Testing](#11-responsive-design-testing)
12. [Browser Compatibility Testing](#12-browser-compatibility-testing)
13. [Accessibility Testing](#13-accessibility-testing)
14. [Performance Testing](#14-performance-testing)
15. [SEO and Best Practices Evaluation](#15-seo-and-best-practices-evaluation)
16. [Lighthouse Results](#16-lighthouse-results)
17. [Comparison with Previous Assignments](#17-comparison-with-previous-assignments)
18. [Code Quality Verification](#18-code-quality-verification)
19. [Security and Data Handling Verification](#19-security-and-data-handling-verification)
20. [Defects and Resolved Issues](#20-defects-and-resolved-issues)
21. [Deployment Testing](#21-deployment-testing)
22. [Requirements Traceability](#22-requirements-traceability)
23. [Testing Evidence](#23-testing-evidence)
24. [Testing Limitations](#24-testing-limitations)
25. [Future Testing Improvements](#25-future-testing-improvements)
26. [Final Quality Assessment](#26-final-quality-assessment)
27. [Conclusion](#27-conclusion)

---

## 1. Introduction

This report documents the testing and quality assurance activities associated with the final Personal Portfolio Web Application developed for SWE 363 — Web Engineering.

Assignment 4 extends the portfolio developed in Assignments 1, 2, and 3 by introducing additional functionality, improving application quality, and deploying the website publicly.

Testing focuses on evaluating the newly introduced functionality while preserving the behavior of existing features.

The evaluation includes manual browser testing, source code review, functional test specifications, responsive design inspection, browser compatibility evaluation, automated Lighthouse audits, and deployment verification.

The report distinguishes between recorded results, implementation-level verification, and test scenarios that require further execution.

---

## 2. Testing Objectives

The main testing objectives are to:

- Verify that the application loads and displays its main content correctly.
- Evaluate the functionality introduced in Assignment 4.
- Preserve existing features through regression testing.
- Verify project searching, filtering, sorting, and detailed project exploration.
- Evaluate GitHub repository retrieval and statistical aggregation.
- Verify contact form validation and actual submission functionality.
- Review loading, success, failure, and timeout behavior.
- Evaluate persistent browser preferences.
- Inspect responsive layouts and visual theme consistency.
- Evaluate compatibility with modern web browsers.
- Assess accessibility, performance, best practices, and SEO.
- Identify implementation defects and document their resolutions.
- Verify the publicly deployed application.
- Maintain traceable testing evidence for the final submission.

---

## 3. Testing Scope

### 3.1 Existing Functionality

The following functionality was carried forward from previous assignments:

- Portfolio navigation.
- Home and About content.
- Selected academic projects.
- Dark and light themes.
- Project category filtering.
- Live keyword search.
- Alphabetical project sorting.
- Empty-state feedback.
- Persistent user preferences.
- GitHub REST API integration.
- Contact form validation.
- Responsive layouts.

### 3.2 New Assignment 4 Functionality

The following additions are included in the final evaluation:

- Hero navigation buttons.
- Technical Skills section.
- Interactive project details dialog.
- GitHub Insights Dashboard.
- Dynamic language distribution.
- Formspree contact form integration.
- Asynchronous submission feedback.
- Duplicate submission prevention.
- Contact request timeout handling.
- Improved responsive navigation.
- Extended reduced-motion support.
- Improved color contrast.
- Lazy loading for selected project images.
- Expanded SEO metadata.
- Public GitHub Pages deployment.

### 3.3 Quality Attributes

| Quality Attribute | Evaluation Approach |
|---|---|
| Functionality | Manual feature testing and implementation review |
| Usability | Interface inspection and user interaction scenarios |
| Reliability | Error handling and recovery review |
| Responsiveness | Responsive CSS inspection and browser evaluation |
| Accessibility | Lighthouse audits and accessibility implementation review |
| Performance | Lighthouse audits and optimization review |
| Compatibility | Chrome and Safari evaluation |
| Maintainability | Source code and directory structure review |
| Security | Client-side data handling and external communication review |
| Deployability | GitHub Pages configuration and public website access |

### 3.4 Out-of-Scope Testing

The current testing scope does not include:

- Authentication or authorization testing.
- Custom database testing.
- Custom backend server testing.
- Large-scale load testing.
- Formal penetration testing.
- Comprehensive automated end-to-end testing.
- Exhaustive physical-device compatibility testing.

The application does not implement a custom backend, database, or authentication system.

---

## 4. Testing Environment

### 4.1 Development Environment

| Component | Environment |
|---|---|
| Operating System | macOS |
| Development Environment | Visual Studio Code |
| Local Hosting | Live Server |
| Alternative Local Hosting | Python HTTP Server |
| Version Control | Git |
| Repository Hosting | GitHub |
| Production Hosting | GitHub Pages |

### 4.2 Browser Environment

| Browser or Tool | Purpose |
|---|---|
| Google Chrome | Primary development and browser-based testing |
| Safari | Additional manual compatibility testing |
| Chrome DevTools | Console inspection, debugging, and responsive evaluation |
| Chrome Lighthouse | Automated quality evaluation |
| Lighthouse Mobile Simulation | Mobile-oriented automated evaluation |

### 4.3 External Services

| Service | Testing Responsibility |
|---|---|
| GitHub REST API | Repository retrieval and dashboard data |
| Formspree | Contact message submission |
| GitHub Pages | Public application hosting |
| localStorage | Persistent browser preferences |

### 4.4 Test Environments

The application can be evaluated in two main environments.

**Local Development Environment**

Used for incremental implementation, debugging, browser testing, and the recorded Lighthouse evaluations.

**Production Environment**

The publicly deployed GitHub Pages website provides the final accessible version of the application.

Production URL:

https://5cvi9.github.io/202366050-lamaAlothman-assignment4/

The recorded Lighthouse scores in this report were obtained in the local development environment.

---

## 5. Testing Methodology

### 5.1 Incremental Testing

The application was developed through feature-specific stages.

Each stage introduced a related group of changes before proceeding to the next implementation task.

The main stages were:

1. Initialize Assignment 4 from Assignment 3.
2. Enhance the Home section.
3. Introduce the Technical Skills section.
4. Implement interactive project details.
5. Extend GitHub repository integration.
6. Implement functional contact submission.
7. Improve accessibility, responsiveness, SEO, and error handling.
8. Evaluate application quality.
9. Deploy the application.
10. Prepare supporting documentation.

### 5.2 Black-Box Testing

Black-box testing evaluates the application from a visitor's perspective.

Examples include:

- Selecting navigation links.
- Searching for projects.
- Changing category filters.
- Switching themes.
- Opening project details.
- Reviewing GitHub statistics.
- Submitting contact messages.

The focus is on observable application behavior rather than internal implementation details.

### 5.3 White-Box and Static Review

Source code review evaluates the implementation of:

- Conditional logic.
- Event listeners.
- Validation functions.
- Data aggregation.
- DOM manipulation.
- Asynchronous requests.
- Error handling.
- Request timeouts.
- State management.
- CSS organization.

Static review supports verification of implemented logic but does not replace runtime testing.

### 5.4 Regression Testing

Regression testing focuses on functionality inherited from previous assignments.

Its purpose is to identify whether new Assignment 4 changes interfere with established application behavior.

### 5.5 Boundary Value Testing

Boundary values are particularly relevant to contact form validation.

Examples include:

- A name containing one character.
- A name containing exactly two characters.
- An empty message.
- A whitespace-only message.
- Valid and invalid email formats.

### 5.6 Negative Testing

Negative test scenarios evaluate behavior when inputs or external conditions are invalid.

Examples include:

- Searching for a nonexistent project.
- Selecting incompatible search and category conditions.
- Submitting invalid contact information.
- Experiencing an unavailable GitHub API.
- Receiving an unsuccessful Formspree response.
- Exceeding a request timeout.

### 5.7 Automated Quality Evaluation

Chrome Lighthouse was used to evaluate four quality categories:

- Performance.
- Accessibility.
- Best Practices.
- Search Engine Optimization.

Separate desktop and mobile evaluations were recorded.

### 5.8 Result Classification

The following classifications are used throughout this report.

| Classification | Meaning |
|---|---|
| Observed | Supported by recorded application behavior or screenshots |
| User-Confirmed | Completion or successful operation was confirmed during development |
| Code-Verified | The expected behavior is supported by source code inspection |
| Not Independently Recorded | A test scenario is defined, but a separate execution result is unavailable |
| Resolved | An identified implementation issue was corrected |
| Deferred | Additional testing or functionality is outside the completed scope |

A code-verified result does not automatically establish that the corresponding runtime test passed.

---

## 6. Functional Testing

### 6.1 Navigation and Portfolio Content

| Test ID | Test Scenario | Expected Result | Verification |
|---|---|---|---|
| FT-01 | Open the portfolio | Main website content loads | Observed |
| FT-02 | Select Home | Home section is reached | Code-Verified |
| FT-03 | Select About | About section is reached | Code-Verified |
| FT-04 | Select Skills | Technical Skills section is reached | Code-Verified |
| FT-05 | Select Projects | Projects section is reached | Code-Verified |
| FT-06 | Select GitHub | GitHub section is reached | Code-Verified |
| FT-07 | Select Contact | Contact section is reached | Code-Verified |
| FT-08 | Select View My Projects | Projects section is reached | Code-Verified |
| FT-09 | Select Contact Me | Contact section is reached | Code-Verified |
| FT-10 | Open the Technical Skills section | Four categorized skill cards are displayed | User-Confirmed |

### 6.2 Home Section Evidence

![Home Section — Dark Mode](screenshots/home-dark.png)

The Home section includes the personal introduction, navigation controls, professional links, and the newly introduced hero action buttons.

### 6.3 Technical Skills Evidence

![Technical Skills — Dark Mode](screenshots/technical-skills.png)

![Technical Skills — Light Mode](screenshots/technical-skills-light.png)

The skills section presents four categories using reusable cards and technology tags.

### 6.4 Project Search Testing

| Test ID | Search Input | Expected Result |
|---|---|---|
| FT-11 | RouteRepair | RouteRepair remains visible |
| FT-12 | StudyVerse | KFUPM StudyVerse remains visible |
| FT-13 | networking | Matching networking project remains visible |
| FT-14 | ROUTE | Case-insensitive matching is applied |
| FT-15 | Leading and trailing spaces around a valid keyword | Whitespace is removed before matching |
| FT-16 | xyz123 | Empty-state feedback appears |
| FT-17 | Empty search | All projects matching the active category are displayed |

The search implementation was reviewed and supports case-insensitive matching against project titles and descriptions.

Individual execution records for every search input are not maintained separately.

### 6.5 Category Filtering Testing

| Test ID | Selected Category | Expected Result |
|---|---|---|
| FT-18 | All Projects | Both selected projects are displayed when no search is active |
| FT-19 | Development | RouteRepair is displayed |
| FT-20 | UI/UX Design | KFUPM StudyVerse is displayed |
| FT-21 | Change category | Active category styling and accessible state update |

The implementation uses `data-category`, `data-filter`, and `aria-pressed` to support category selection.

### 6.6 Project Sorting Testing

| Test ID | Sorting Option | Expected Project Order |
|---|---|---|
| FT-22 | Default Order | RouteRepair, KFUPM StudyVerse |
| FT-23 | Name: A to Z | KFUPM StudyVerse, RouteRepair |
| FT-24 | Name: Z to A | RouteRepair, KFUPM StudyVerse |
| FT-25 | Restore Default Order | Original project sequence is restored |

Source code review confirms that the original project order is preserved and that alphabetical sorting uses `localeCompare()`.

### 6.7 Combined Search and Filtering

| Test ID | Category | Search Keyword | Expected Result |
|---|---|---|---|
| FT-26 | All Projects | RouteRepair | RouteRepair |
| FT-27 | Development | Route | RouteRepair |
| FT-28 | UI/UX Design | Study | KFUPM StudyVerse |
| FT-29 | Development | StudyVerse | No matching projects |
| FT-30 | UI/UX Design | RouteRepair | No matching projects |
| FT-31 | All Projects | Empty | Both projects |

The combined matching condition is:

```javascript
const shouldShow = matchesCategory && matchesSearch;
```

The project must satisfy both conditions before being displayed.

### 6.8 Empty-State and Reset Testing

| Test ID | Test Scenario | Expected Result |
|---|---|---|
| FT-32 | Search for an unmatched keyword | Empty-state message appears |
| FT-33 | Select Clear Search | Search keyword is removed |
| FT-34 | Select Clear Search | Category returns to All Projects |
| FT-35 | Clear Search while sorting is active | Sorting preference remains unchanged |
| FT-36 | Clear Search | Focus returns to the search field |

The expected reset behavior is supported by the implementation of the Clear Search event listener.

### 6.9 Project Showcase Evidence

![Selected Projects](screenshots/project-section.png)

![Project Search, Filtering, and Sorting](screenshots/projects.png)

### 6.10 Interactive Project Details Testing

| Test ID | Test Scenario | Expected Result | Verification |
|---|---|---|---|
| FT-37 | Select RouteRepair View Details | RouteRepair information appears | Code-Verified |
| FT-38 | Select StudyVerse View Details | StudyVerse information appears | Code-Verified |
| FT-39 | Open the project details feature | Native dialog displays project information | User-Confirmed |
| FT-40 | Open another project after closing the first | Previous content is replaced | Code-Verified |
| FT-41 | Select the close button | Dialog closes | Code-Verified |
| FT-42 | Press Escape | Native modal dialog closes | Code-Verified |
| FT-43 | Open details after sorting projects | Correct project identifier is used | Code-Verified |
| FT-44 | Supply an unsupported project identifier | Rendering stops without opening the dialog | Code-Verified |

### 6.11 Interactive Dialog Evidence

![Interactive Project Details](screenshots/project-details.png)

The dialog uses a reusable HTML structure and dynamically selected project information.

The rendering function clears existing feature and technology lists before inserting new values, preventing previously displayed content from accumulating.

---

## 7. Regression Testing

### 7.1 Regression Testing Purpose

Assignment 4 introduces new functionality into an existing application.

Regression testing therefore focuses on ensuring that established features remain available after the final enhancements.

### 7.2 Regression Test Matrix

| Regression ID | Existing Feature | Potential Regression | Verification Approach |
|---|---|---|---|
| RT-01 | Navigation | New Skills link affects existing navigation | Browser interaction and markup review |
| RT-02 | Dark and Light Themes | New components use inconsistent colors | Theme screenshots and CSS review |
| RT-03 | Project Search | New details buttons interfere with search | JavaScript review and functional scenarios |
| RT-04 | Category Filtering | New project interactions affect visibility | Category matching review |
| RT-05 | Project Sorting | Reordering removes project event listeners | DOM reordering review |
| RT-06 | Default Ordering | Original project sequence is lost | Original-order array review |
| RT-07 | Saved Preferences | New functionality overwrites existing storage | localStorage key review |
| RT-08 | GitHub Repository Cards | Insights processing prevents card rendering | API processing review and screenshots |
| RT-09 | GitHub Retry | Dashboard introduces inconsistent error states | Error-handling review |
| RT-10 | Contact Validation | Formspree integration bypasses existing validation | Submission handler review |
| RT-11 | Responsive Layout | New components introduce horizontal overflow | Responsive CSS and mobile evaluation |
| RT-12 | Accessibility | New interactive elements lack labels or focus states | Source review and Lighthouse evaluation |

### 7.3 Regression Review Findings

The final implementation retains the existing search, filtering, sorting, theme management, preference persistence, and GitHub repository retrieval logic.

The contact form continues to use the existing validation functions before initiating the new asynchronous submission.

Project sorting moves existing DOM elements rather than recreating them, allowing associated project details event listeners to remain attached.

The GitHub Insights Dashboard processes repository data before the six-card display limit is applied.

The source code review supports preservation of these established features. A separate automated regression suite was not implemented.

---

## 8. External API and Service Testing

### 8.1 GitHub API Request Configuration

| Property | Value |
|---|---|
| HTTP Method | GET |
| Response Format | JSON |
| Requested Repository Limit | 100 |
| Displayed Repository Limit | 6 |
| Authentication | Public unauthenticated request |
| Timeout | 10 seconds |

API endpoint:

```text
https://api.github.com/users/5cvi9/repos?per_page=100&sort=updated
```

### 8.2 GitHub Repository Retrieval

| Test ID | Test Scenario | Expected Result | Verification |
|---|---|---|---|
| API-01 | Open the website with internet access | Repository data is retrieved | Observed |
| API-02 | Receive a successful JSON response | Repository information is processed | Observed |
| API-03 | Response contains forked repositories | Forked repositories are excluded | Code-Verified |
| API-04 | Response contains more than six eligible repositories | At most six repository cards appear | Code-Verified |
| API-05 | Repository description is missing | Fallback description appears | Code-Verified |
| API-06 | Repository language is missing | Not specified is displayed | Code-Verified |
| API-07 | Select View on GitHub | Repository opens in a new tab | Code-Verified |
| API-08 | No eligible repositories are returned | Empty-state feedback appears | Code-Verified |

### 8.3 GitHub Repository Evidence

![Dynamic GitHub Repositories](screenshots/github-repositories.png)

The repository section demonstrates successful retrieval and rendering of public repository metadata.

### 8.4 GitHub Insights Testing

| Test ID | Test Scenario | Expected Result | Verification |
|---|---|---|---|
| API-09 | Process eligible repository collection | Repository count is displayed | Observed |
| API-10 | Aggregate repository stars | Total stars are displayed | Observed |
| API-11 | Aggregate repository forks | Total forks are displayed | Observed |
| API-12 | Count distinct primary languages | Language count is displayed | Observed |
| API-13 | Calculate language frequencies | Percentage labels and bars appear | Observed |
| API-14 | Repository has no primary language | Repository is excluded from language denominator | Code-Verified |
| API-15 | All repositories lack language information | Unavailable-language message appears | Code-Verified |
| API-16 | More than six repositories are retrieved | Insights use the full eligible retrieved collection | Code-Verified |
| API-17 | Dashboard is rendered | No separate dashboard API request is required | Code-Verified |

### 8.5 Recorded GitHub Insights Evidence

![GitHub Insights Dashboard](screenshots/github-insights.png)

A recorded development example displayed:

| Metric | Recorded Value |
|---|---:|
| Eligible Repositories | 8 |
| Distinct Primary Languages | 3 |
| Total Stars | 0 |
| Total Forks | 0 |

These values represent a recorded repository snapshot rather than permanent application values.

The dashboard recalculates its statistics whenever repository information is retrieved.

### 8.6 Language Distribution Verification

The implemented calculation is:

```javascript
const percentage =
    (count / totalWithLanguage) * 100;
```

The denominator includes only repositories containing primary language information.

For example, a synthetic collection containing six repositories with available language information can be used to verify the calculation.

| Language | Repository Count | Expected Percentage |
|---|---:|---:|
| Language A | 4 | 66.7% |
| Language B | 1 | 16.7% |
| Language C | 1 | 16.7% |

The displayed percentages total 100.1% because each percentage is rounded independently.

The unrounded proportions total 100%.

This example illustrates the calculation and does not represent a separately executed automated unit test.

### 8.7 GitHub Failure and Recovery Scenarios

| Test ID | Failure Scenario | Expected Behavior | Verification |
|---|---|---|---|
| API-18 | Internet connection is unavailable | Connection error and Retry button appear | Code-Verified |
| API-19 | HTTP 403 response | Request-limiting feedback appears | Code-Verified |
| API-20 | HTTP 429 response | Request-limiting feedback appears | Code-Verified |
| API-21 | Other unsuccessful HTTP response | General loading error appears | Code-Verified |
| API-22 | Request exceeds 10 seconds | Request is aborted and timeout feedback appears | Code-Verified |
| API-23 | Request fails after dashboard rendering begins | Insights dashboard is hidden | Code-Verified |
| API-24 | Select Retry after connectivity is restored | Repository loading is attempted again | Code-Verified |

These scenarios are supported by the application's error-handling implementation.

Separate controlled failure-injection execution records are not available for every HTTP response and timeout condition.

---

## 9. Contact Form Testing

### 9.1 Contact Form Testing Purpose

The contact form was significantly enhanced in Assignment 4.

Previous versions demonstrated validation and confirmation feedback without transmitting messages.

The final implementation uses Formspree to process actual contact submissions.

Testing therefore addresses both client-side validation and external request behavior.

### 9.2 Validation Rules

| Field | Requirement |
|---|---|
| Name | At least two characters after trimming whitespace |
| Email | Must match the implemented basic email pattern |
| Message | Must contain non-whitespace text |

### 9.3 Name Boundary Testing

| Test ID | Input | Expected Result |
|---|---|---|
| CF-01 | Empty value | Invalid |
| CF-02 | Whitespace only | Invalid |
| CF-03 | A | Invalid |
| CF-04 | AB | Valid |
| CF-05 | Alex Smith | Valid |
| CF-06 | Leading and trailing spaces around a valid name | Valid after trimming |

The minimum name length is verified through the condition:

```javascript
if (value.length < 2) {
    error = "Please enter at least 2 characters.";
}
```

### 9.4 Email Format Testing

| Test ID | Input | Expected Result |
|---|---|---|
| CF-07 | Empty value | Invalid |
| CF-08 | alex | Invalid |
| CF-09 | alex@ | Invalid |
| CF-10 | alex@example | Invalid |
| CF-11 | alex@example.com | Valid |
| CF-12 | alex smith@example.com | Invalid |
| CF-13 | alex.smith@example.org | Valid |

The implementation uses:

```javascript
const emailPattern = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
```

The regular expression verifies basic email structure rather than mailbox existence.

### 9.5 Message Validation Testing

| Test ID | Input | Expected Result |
|---|---|---|
| CF-14 | Empty message | Invalid |
| CF-15 | Whitespace-only message | Invalid |
| CF-16 | Hello | Valid |
| CF-17 | A meaningful inquiry | Valid |

### 9.6 Real-Time Validation

| Test ID | Test Scenario | Expected Result |
|---|---|---|
| CF-18 | Enter invalid information | Field-specific error appears |
| CF-19 | Correct an invalid field | Corresponding error is cleared |
| CF-20 | Submit multiple invalid fields | All invalid fields are evaluated |
| CF-21 | Submit invalid information | Focus moves to the first invalid field |
| CF-22 | Edit a field after submission feedback | Previous general feedback is cleared |

These behaviors are supported by the shared validation functions and input event listeners.

### 9.7 Contact Form Submission Configuration

| Property | Value |
|---|---|
| External Service | Formspree |
| HTTP Method | POST |
| Request Body | FormData |
| Accepted Response Format | JSON |
| Timeout | 15 seconds |
| Custom Backend | Not required |

### 9.8 Submission Testing

| Test ID | Test Scenario | Expected Result | Verification |
|---|---|---|---|
| CF-23 | Submit invalid information | External request is prevented | Code-Verified |
| CF-24 | Submit valid information | Formspree POST request is initiated | User-Confirmed |
| CF-25 | Request is pending | Sending feedback appears | Code-Verified |
| CF-26 | Request is pending | Submit button and fields are disabled | Code-Verified |
| CF-27 | Attempt another submission while pending | Additional simultaneous request is prevented | Code-Verified |
| CF-28 | Successful HTTP response | Confirmation message appears | User-Confirmed |
| CF-29 | Successful HTTP response | Form fields are reset | Code-Verified |
| CF-30 | Failed HTTP response | Error feedback appears | Code-Verified |
| CF-31 | Network failure | Entered information is preserved | Code-Verified |
| CF-32 | Request exceeds 15 seconds | Delivery uncertainty message appears | Code-Verified |
| CF-33 | Request completes or fails | Form controls are restored | Code-Verified |

### 9.9 Successful Submission Evidence

![Contact Section](screenshots/connect-section.png)

![Successful Contact Submission](screenshots/contact-success.png)

The successful submission state displays:

> Thank you! Your message has been sent successfully.

The application displays this message after receiving a successful HTTP response from Formspree.

This confirms the application's success-response behavior. Final email delivery is a separate external-service outcome.

### 9.10 Submission State Verification

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Validating: Submit
    Validating --> Invalid: Invalid fields
    Invalid --> Idle: Correct input
    Validating --> Sending: Valid fields
    Sending --> Success: Successful response
    Sending --> Failure: Network or HTTP error
    Sending --> Timeout: Request aborted
    Success --> Idle: Reset and restore controls
    Failure --> Idle: Preserve input and restore controls
    Timeout --> Idle: Preserve input and restore controls
```

### 9.11 Duplicate Submission Prevention

The application uses an `isSubmitting` flag and disabled controls.

```javascript
if (isSubmitting) {
    return;
}
```

This prevents additional submissions through the normal application interface while the current request is pending.

The mechanism does not provide server-side idempotency across separate page sessions.

### 9.12 Contact Form Recovery

The failure path does not reset the form.

The `finally` block restores the disabled controls and clears the timeout timer.

This supports recovery without requiring the visitor to re-enter the entire message.

### 9.13 Contact Testing Boundaries

The recorded development workflow confirms the functional submission feature.

The following conditions require additional controlled runtime testing for comprehensive assurance:

- Simulated HTTP service failures.
- Deterministic request timeouts.
- Multiple simultaneous submission attempts.
- External email delivery under different service conditions.
- Service-specific spam protection behavior.

---

## 10. State Management Testing

### 10.1 Stored Preferences

The application uses browser `localStorage` to preserve selected interface preferences.

| Storage Key | Supported Values |
|---|---|
| `portfolio-theme` | `dark`, `light` |
| `portfolio-category` | `all`, `development`, `design` |
| `portfolio-sort` | `default`, `name-asc`, `name-desc` |

### 10.2 Theme Testing

| Test ID | Test Scenario | Expected Result | Verification |
|---|---|---|---|
| ST-01 | Open the website without a saved theme | Default dark theme appears | Code-Verified |
| ST-02 | Switch to Light Mode | Light appearance is displayed | Observed |
| ST-03 | Switch to Dark Mode | Dark appearance is displayed | Observed |
| ST-04 | Refresh after changing theme | Saved theme is restored | Code-Verified |
| ST-05 | Change theme | Theme icon and accessible label update | Code-Verified |

### 10.3 Theme Evidence

![Dark Mode](screenshots/home-dark.png)

![Light Mode](screenshots/home-light.png)

### 10.4 Category and Sorting Persistence

| Test ID | Test Scenario | Expected Result |
|---|---|---|
| ST-06 | Select Development and refresh | Development remains selected |
| ST-07 | Select UI/UX Design and refresh | UI/UX Design remains selected |
| ST-08 | Select Name: A to Z and refresh | Ascending sorting is restored |
| ST-09 | Select Name: Z to A and refresh | Descending sorting is restored |
| ST-10 | Store an unsupported category value | All Projects is used |
| ST-11 | Store an unsupported sorting value | Default Order is used |
| ST-12 | Select Clear Search | Stored category returns to All Projects |

The expected behavior is supported by the existing preference storage and restoration functions.

### 10.5 Saved Value Validation

```javascript
function getSavedOption(key, validValues, fallback) {
    const saved = localStorage.getItem(key);
    return validValues.includes(saved) ? saved : fallback;
}
```

This prevents unsupported category and sorting values from being applied.

### 10.6 Non-Persistent Information

The application does not intentionally store:

- Contact form messages.
- Contact email addresses.
- Search keywords.
- Open project dialog state.
- GitHub repository responses.

Source code review confirms that the implemented storage operations are associated with interface preferences.

---

## 11. Responsive Design Testing

### 11.1 Responsive Testing Objectives

Responsive evaluation focuses on maintaining readable content and usable controls across different viewport widths.

The main areas of interest are:

- Navigation.
- Hero buttons.
- Technical Skills cards.
- Project cards.
- Project exploration controls.
- Project details dialog.
- GitHub statistics cards.
- Language distribution bars.
- Contact form.
- Contact information.

### 11.2 Responsive Breakpoints

| Breakpoint | Main Layout Adjustments |
|---|---|
| Above 800px | Larger-screen multi-column layouts |
| 800px and below | Tablet and narrower-screen layout adjustments |
| 550px and below | Additional mobile-specific adjustments |

### 11.3 Viewport Test Matrix

The following viewport widths provide representative responsive test scenarios.

| Test ID | Viewport Width | Target Environment | Expected Behavior |
|---|---:|---|---|
| RS-01 | 375px | Small mobile | Content fits the available width |
| RS-02 | 390px | Mobile | Navigation and controls remain usable |
| RS-03 | 550px | Mobile breakpoint | Mobile-specific rules apply |
| RS-04 | 768px | Tablet | Narrow-screen grid adjustments apply |
| RS-05 | 800px | Tablet breakpoint | Responsive navigation and content rules apply |
| RS-06 | 1280px | Laptop | Larger-screen layouts are displayed |
| RS-07 | 1440px | Desktop | Multi-column layouts remain organized |

These widths define the responsive evaluation matrix. Individual screenshots and execution records are not available for every listed width.

### 11.4 Component-Level Responsive Expectations

| Component | Desktop | Tablet and Mobile |
|---|---|---|
| Navigation | Horizontal | Wrapped and stacked |
| Hero Actions | Horizontal | Vertically stacked at the mobile breakpoint |
| Skills Grid | Two columns | One column |
| Projects Grid | Multi-column | Single column |
| GitHub Insights | Four columns | Two columns |
| Project Dialog | Bounded desktop modal | Reduced padding and internal scrolling |
| Contact Layout | Multi-column | Single column |

### 11.5 Responsive Navigation Review

The final responsive navigation rules include:

```css
nav {
    flex-direction: column;
    gap: 10px;
}

nav ul {
    flex-wrap: wrap;
    justify-content: center;
}
```

These adjustments address the additional horizontal space required by the Skills navigation item.

### 11.6 Mobile Dialog Review

The dialog uses a viewport-relative width and maximum height.

```css
.project-dialog {
    width: min(680px, 92vw);
    max-height: 85vh;
    overflow-y: auto;
}
```

Additional mobile rules adjust padding, heading size, and image height.

### 11.7 Mobile Evaluation Evidence

![Mobile Lighthouse Evaluation](screenshots/lighthouse-mobile.png)

The mobile Lighthouse audit provides recorded evidence of automated evaluation under a simulated mobile environment.

This evaluation does not replace manual testing on every physical device.

---

## 12. Browser Compatibility Testing

### 12.1 Compatibility Approach

The application uses standard browser technologies rather than browser-specific frameworks.

The main compatibility considerations include:

- CSS Grid and Flexbox.
- CSS custom properties.
- JavaScript event listeners.
- Fetch API.
- FormData.
- AbortController.
- localStorage.
- Native HTML dialog functionality.

### 12.2 Recorded Browser Evaluation

| Browser or Environment | Evaluation | Result |
|---|---|---|
| Google Chrome | Development and manual feature evaluation | Used successfully during development |
| Safari | Additional manual compatibility evaluation | User-Confirmed |
| Chrome Lighthouse Desktop | Automated desktop audit | Completed |
| Chrome Lighthouse Mobile | Automated mobile simulation | Completed |
| Mozilla Firefox | Additional compatibility evaluation | Not Independently Recorded |
| Microsoft Edge | Additional compatibility evaluation | Not Independently Recorded |
| Physical mobile browsers | Device-specific compatibility testing | Not Independently Recorded |

### 12.3 Compatibility Test Scenarios

The following features form the browser compatibility evaluation checklist.

| Feature | Expected Cross-Browser Behavior |
|---|---|
| Page Rendering | Content and styles load correctly |
| Navigation | Section links operate normally |
| Theme Toggle | Dark and light appearances update |
| Technical Skills | Cards display consistently |
| Project Search | Results update as the visitor types |
| Filtering | Correct categories remain visible |
| Sorting | Project order changes correctly |
| Project Details | Native dialog opens and closes |
| GitHub Repositories | Public repository data loads |
| GitHub Insights | Statistics and language bars appear |
| Contact Form | Validation and submission operate normally |
| Responsive Layout | Content adapts to the viewport |

### 12.4 Compatibility Limitations

The application is intended for modern browsers.

Older browser versions without native dialog support or other required browser APIs may not provide the complete interactive experience.

The recorded evaluation does not establish universal compatibility across all browser versions and operating systems.

---

## 13. Accessibility Testing

### 13.1 Accessibility Objectives

Accessibility evaluation focuses on supporting understandable content, keyboard interaction, visible feedback, and meaningful information for assistive technologies.

### 13.2 Accessibility Implementation Review

| Accessibility ID | Feature | Verification |
|---|---|---|
| AC-01 | Semantic HTML elements | Code-Verified |
| AC-02 | Organized heading structure | Code-Verified |
| AC-03 | Descriptive image alternative text | Code-Verified |
| AC-04 | Associated form labels | Code-Verified |
| AC-05 | Accessible theme toggle label | Code-Verified |
| AC-06 | Accessible social media controls | Code-Verified |
| AC-07 | Visible keyboard focus styling | Code-Verified |
| AC-08 | Category filter `aria-pressed` | Code-Verified |
| AC-09 | Form field `aria-invalid` | Code-Verified |
| AC-10 | Form error associations | Code-Verified |
| AC-11 | Dynamic status messages | Code-Verified |
| AC-12 | Form submission `aria-busy` | Code-Verified |
| AC-13 | Native modal dialog | Code-Verified |
| AC-14 | Accessible dialog title and close button | Code-Verified |
| AC-15 | Reduced-motion support | Code-Verified |
| AC-16 | Text labels for language statistics | Code-Verified |
| AC-17 | Improved contrast for selected controls | Code-Verified |

### 13.3 Keyboard Interaction Scenarios

| Test Scenario | Expected Behavior |
|---|---|
| Press Tab | Focus moves to the next available interactive element |
| Press Shift + Tab | Focus moves to the previous interactive element |
| Activate a focused navigation link | Corresponding section is reached |
| Activate View Details | Selected project dialog opens |
| Press Escape while dialog is open | Dialog closes |
| Submit invalid contact information | First invalid field receives focus |
| Navigate interactive controls | Focus indicators remain visible |

These scenarios describe expected keyboard behavior supported by the implemented controls and native browser functionality.

Comprehensive manual assistive-technology execution records are not included.

### 13.4 Accessible Data Visualization

GitHub language distribution includes:

- Language names.
- Numerical percentage values.
- Decorative horizontal bars.

The visual bars are marked as decorative because their information is also presented through text.

This reduces reliance on color and visual bar length.

### 13.5 Reduced-Motion Verification

The final implementation includes:

```css
@media (prefers-reduced-motion: reduce) {

    html {
        scroll-behavior: auto;
    }

    *,
    *::before,
    *::after {
        animation: none !important;
        transition: none !important;
    }
}
```

This provides implementation-level support for reduced-motion preferences.

### 13.6 Automated Accessibility Results

| Environment | Lighthouse Accessibility Score |
|---|---:|
| Desktop | 100 |
| Mobile | 100 |

The recorded audits achieved the maximum score for the accessibility checks included in those evaluations.

A Lighthouse accessibility score of 100 does not guarantee complete WCAG compliance or accessibility for every user.

---

## 14. Performance Testing

### 14.1 Performance Objectives

Performance evaluation focuses on:

- Efficient initial page loading.
- Lightweight frontend implementation.
- Reduced unnecessary network requests.
- Efficient DOM operations.
- Responsive user interactions.
- Controlled external request waiting periods.

### 14.2 Performance Optimization Review

| Optimization | Expected Benefit | Verification |
|---|---|---|
| Vanilla JavaScript | Avoids additional frontend framework overhead | Code-Verified |
| Lazy-loaded project images | Defers selected off-screen image loading | Code-Verified |
| Reusable project dialog | Reduces duplicated HTML markup | Code-Verified |
| Shared GitHub API response | Avoids additional dashboard requests | Code-Verified |
| Conditional visibility updates | Reduces unnecessary DOM changes | Code-Verified |
| Independent sorting and filtering | Avoids repeated sorting during search | Code-Verified |
| Conditional DOM reordering | Avoids unnecessary card movement | Code-Verified |
| Repository display limit | Limits dynamically generated repository cards | Code-Verified |
| Unused asset removal | Improves repository organization | User-Confirmed |
| Asynchronous requests | Allows other browser interactions while waiting | Code-Verified |

### 14.3 Request Timeout Configuration

| Operation | Configured Timeout |
|---|---:|
| GitHub REST API | 10 seconds |
| Formspree Submission | 15 seconds |

Timeouts primarily support responsiveness and failure recovery rather than directly improving initial page-loading performance.

### 14.4 GitHub Request Efficiency

The dashboard calculates statistics from the same API response used to display repository cards.

The application does not initiate an additional API request solely to generate the GitHub Insights Dashboard.

### 14.5 Performance Results

| Environment | Lighthouse Performance Score |
|---|---:|
| Desktop | 100 |
| Mobile | 100 |

These results represent the recorded local Lighthouse evaluations.

They do not establish identical performance under all network conditions, devices, or production environments.

---

## 15. SEO and Best Practices Evaluation

### 15.1 SEO Improvements

Assignment 4 introduces expanded document metadata and maintains semantic page organization.

| SEO Feature | Implementation |
|---|---|
| Document Title | Descriptive portfolio title |
| Meta Description | Summary of the portfolio content |
| Author Metadata | Portfolio author information |
| Viewport Metadata | Responsive viewport configuration |
| Semantic HTML | Meaningful document structure |
| Heading Hierarchy | Organized section headings |
| Image Alternative Text | Descriptive image information |
| Public Hosting | Public HTTPS website |

### 15.2 SEO Results

| Environment | Lighthouse SEO Score |
|---|---:|
| Desktop | 100 |
| Mobile | 100 |

The recorded results indicate that the application satisfies the SEO checks included in the evaluated Lighthouse audits.

The score does not guarantee a particular search engine ranking.

### 15.3 Best Practices Review

The application incorporates several standard web development practices:

- HTTPS deployment.
- Safe dynamic text rendering.
- External links using `noopener noreferrer`.
- No embedded private GitHub authentication token.
- Standard browser APIs.
- Responsive design.
- Structured source code.
- Error handling for external requests.

### 15.4 Best Practices Results

| Environment | Lighthouse Best Practices Score |
|---|---:|
| Desktop | 96 |
| Mobile | 96 |

The remaining deduction was not attributed to a confirmed application defect.

Additional inspection of the complete Lighthouse audit details would be required to establish its exact cause.

---

## 16. Lighthouse Results

### 16.1 Lighthouse Evaluation Overview

Chrome Lighthouse was used to evaluate the application in both desktop and mobile modes.

The four recorded categories are:

- Performance.
- Accessibility.
- Best Practices.
- SEO.

### 16.2 Desktop Results

| Audit Category | Score |
|---|---:|
| Performance | 100 |
| Accessibility | 100 |
| Best Practices | 96 |
| SEO | 100 |

![Desktop Lighthouse Results](screenshots/lighthouse-desktop.png)

### 16.3 Mobile Results

| Audit Category | Score |
|---|---:|
| Performance | 100 |
| Accessibility | 100 |
| Best Practices | 96 |
| SEO | 100 |

![Mobile Lighthouse Results](screenshots/lighthouse-mobile.png)

### 16.4 Combined Results

| Category | Desktop | Mobile |
|---|---:|---:|
| Performance | 100 | 100 |
| Accessibility | 100 | 100 |
| Best Practices | 96 | 96 |
| SEO | 100 | 100 |
| Arithmetic Mean | 99 | 99 |

The arithmetic mean is calculated as:

```text
(100 + 100 + 96 + 100) / 4 = 99
```

This value summarizes the four recorded categories. It is not a separate official Lighthouse overall score.

### 16.5 Quality Target Evaluation

A development target of at least 90 in each Lighthouse category was used as a practical quality objective.

| Category | Target | Desktop | Mobile | Result |
|---|---:|---:|---:|---|
| Performance | 90 | 100 | 100 | Target Met |
| Accessibility | 90 | 100 | 100 | Target Met |
| Best Practices | 90 | 96 | 96 | Target Met |
| SEO | 90 | 100 | 100 | Target Met |

All four recorded categories exceed the selected development target in both evaluation modes.

### 16.6 Earlier Lighthouse Evaluation

An earlier local evaluation performed while the page URL included the Contact section fragment recorded:

| Category | Earlier Score |
|---|---:|
| Performance | 89 |
| Accessibility | 100 |
| Best Practices | 96 |
| SEO | 100 |

Subsequent evaluations of the main document URL recorded a Performance score of 100.

The difference demonstrates that Lighthouse measurements may vary with testing conditions.

It does not establish that the URL fragment alone caused the earlier performance result.

### 16.7 Lighthouse Interpretation

The recorded results indicate strong automated quality measurements.

However, Lighthouse scores can be affected by:

- Browser configuration.
- Browser extensions.
- Device capabilities.
- Network conditions.
- External service response times.
- Local development tools.
- Audit settings.
- Page-loading conditions.

The recorded results should therefore be interpreted as measurements of the evaluated environments.

---

## 17. Comparison with Previous Assignments

### 17.1 Assignment 3 Baseline

The Assignment 3 technical documentation recorded the following mobile Lighthouse results:

| Category | Assignment 3 Mobile |
|---|---:|
| Performance | 97 |
| Accessibility | 96 |
| Best Practices | 96 |
| SEO | 91 |

### 17.2 Assignment 4 Comparison

| Category | Assignment 3 Mobile | Assignment 4 Mobile | Recorded Difference |
|---|---:|---:|---:|
| Performance | 97 | 100 | +3 |
| Accessibility | 96 | 100 | +4 |
| Best Practices | 96 | 96 | 0 |
| SEO | 91 | 100 | +9 |
| Arithmetic Mean | 95 | 99 | +4 |

### 17.3 Interpretation

The recorded Assignment 4 mobile evaluation demonstrates:

- Higher Performance score.
- Higher Accessibility score.
- Unchanged Best Practices score.
- Higher SEO score.

SEO recorded the largest numerical increase.

These improvements are consistent with the additional quality-focused changes introduced in Assignment 4.

The comparison represents recorded audit results rather than a controlled experiment with identical testing conditions.

### 17.4 Functional Quality Comparison

| Feature | Assignment 3 | Assignment 4 |
|---|---|---|
| Project Details | Static cards | Interactive native dialog |
| GitHub Data | Repository cards | Repository cards and analytical dashboard |
| Contact Form | Demonstration only | Actual asynchronous submission |
| Contact Loading State | Not implemented | Implemented |
| Duplicate Submission Prevention | Not implemented | Implemented |
| Contact Timeout | Not implemented | 15 seconds |
| Technical Skills | No dedicated section | Categorized skills section |
| Reduced-Motion Support | Limited | Extended |
| SEO Metadata | Basic | Expanded |
| Public Access | Local development baseline | GitHub Pages deployment |

The final application provides additional functionality while maintaining the lightweight architecture established in previous assignments.

---

## 18. Code Quality Verification

### 18.1 Source Code Review

The final implementation was reviewed with attention to:

- JavaScript syntax.
- HTML structure.
- CSS organization.
- Naming conventions.
- Reusable functions.
- Event listener placement.
- Dynamic DOM rendering.
- External request handling.
- Relative asset paths.
- Unused resources.
- Accessibility implementation.

### 18.2 JavaScript Syntax Check

During the code review stage, JavaScript syntax was checked using:

```bash
node --check js/script.js
```

The reviewed implementation passed the syntax check.

Syntax verification identifies parsing errors but does not establish that every runtime interaction works correctly.

### 18.3 Git Working-Tree Verification

The repository state was inspected using:

```bash
git status --short
```

The working tree was clean when the implementation review archive was created.

### 18.4 Git History Verification

The development history was inspected using:

```bash
git log --oneline
```

The core implementation commits were:

| Commit | Description |
|---|---|
| `1dd97aa` | Initial repository commit |
| `d88d43d` | Initialize Assignment 4 from Assignment 3 |
| `26794e6` | Enhance hero section with responsive navigation buttons |
| `94e66af` | Add responsive technical skills section |
| `1a672d2` | Implement interactive project details dialog |
| `e075b0b` | Add dynamic GitHub Insights Dashboard |
| `765ed11` | Integrate functional contact form with Formspree |
| `1b5be76` | Improve accessibility, responsive layout, SEO, and error handling |

Subsequent documentation and presentation changes are recorded in the repository's complete Git history.

### 18.5 Maintainability Review

| Quality Criterion | Implementation |
|---|---|
| Separation of Responsibilities | HTML, CSS, and JavaScript files |
| CSS Organization | Global, component, and responsive stylesheets |
| Reusable Validation | Shared field validation functions |
| Reusable Rendering | Shared project dialog and list rendering |
| State Organization | Named localStorage keys |
| Error Handling | Structured asynchronous request handling |
| Code Readability | Descriptive names and implementation comments |
| Traceability | Feature-specific Git commits |

### 18.6 Console Observations

During local browser evaluation, console messages involving browser storage and local development WebSocket connections were observed.

The messages did not establish a confirmed defect in the application's JavaScript file.

Their complete elimination was not independently recorded.

An isolated browser environment and a development server without automatic WebSocket reload behavior would support further investigation.

---

## 19. Security and Data Handling Verification

### 19.1 Security Testing Scope

The application is a public client-side portfolio.

The security review focuses on implemented data handling and browser communication rather than formal penetration testing.

### 19.2 Security Review Matrix

| Test ID | Security Consideration | Implemented Approach |
|---|---|---|
| SEC-01 | External repository text | Rendered using `textContent` |
| SEC-02 | Dynamic project details | DOM element creation and text assignment |
| SEC-03 | External links | `noopener noreferrer` |
| SEC-04 | Public website access | HTTPS deployment |
| SEC-05 | GitHub authentication credentials | No private token embedded |
| SEC-06 | Contact form communication | HTTPS Formspree endpoint |
| SEC-07 | Contact input validation | Client-side validation before submission |
| SEC-08 | Local persistence | Interface preferences only |
| SEC-09 | Duplicate submission | Runtime submission flag and disabled controls |
| SEC-10 | Request cancellation | AbortController |

### 19.3 Dynamic Content Review

The application uses `textContent` when inserting repository descriptions.

```javascript
desc.textContent =
    description || "No description available.";
```

This avoids interpreting the assigned repository description as executable HTML.

### 19.4 Contact Information Review

The contact form transmits:

- Visitor name.
- Visitor email address.
- Visitor message.

The application does not intentionally persist this information in `localStorage`.

Formspree handles the submitted data according to its service configuration.

### 19.5 Security Limitations

The current implementation does not establish:

- Comprehensive resistance to all web security vulnerabilities.
- Server-side validation controlled by the portfolio application.
- Custom rate limiting.
- Server-side request deduplication.
- Formal penetration testing results.
- Independent verification of external service data retention.

These limitations are consistent with the application's client-side architecture.

---

## 20. Defects and Resolved Issues

### 20.1 Defect Tracking Approach

Implementation issues identified during development were reviewed before continuing with subsequent features.

The following records distinguish observed defects from preventive quality improvements.

### 20.2 Observed Implementation Issues

| Issue ID | Description | Resolution | Status |
|---|---|---|---|
| BUG-01 | Initial hero changes did not immediately appear in the browser | Saved files and refreshed the development environment | Resolved |
| BUG-02 | Project dialog HTML was temporarily placed in the JavaScript file | Moved dialog markup into `index.html` | Resolved |
| BUG-03 | Dialog structure was incomplete during integration | Replaced incomplete markup with the complete dialog structure | Resolved |
| BUG-04 | Duplicate document closing tags appeared during dialog integration | Removed duplicated closing tags and corrected document structure | Resolved |

### 20.3 Preventive Quality Improvements

| Improvement ID | Potential Issue | Implemented Improvement |
|---|---|---|
| QI-01 | Additional navigation item increases layout pressure | Extended responsive navigation rules |
| QI-02 | Selected controls may have insufficient visual contrast | Improved contrast-related CSS |
| QI-03 | Motion effects may affect visitors with reduced-motion preferences | Extended reduced-motion rules |
| QI-04 | GitHub insights could remain visible after a later processing failure | Explicitly hide insights in the failure path |
| QI-05 | Off-screen images may load unnecessarily during initial rendering | Added lazy loading |
| QI-06 | Unused image asset increases repository content | Removed unused asset |
| QI-07 | Limited document metadata | Added descriptive SEO metadata |
| QI-08 | Repeated contact submissions | Added submission flag and disabled controls |
| QI-09 | Failed submission may cause loss of entered information | Preserved input in the failure path |

These improvements address identified risks and quality opportunities. They are not all classified as previously reproduced runtime defects.

### 20.4 Environment Observations

| Observation ID | Description | Current Status |
|---|---|---|
| ENV-01 | Earlier Lighthouse Performance score of 89 | Subsequent score of 100 recorded |
| ENV-02 | Browser storage-related console messages | Exact cause not independently established |
| ENV-03 | Local development WebSocket connection messages | Associated with the development environment; complete elimination not recorded |
| ENV-04 | Best Practices score of 96 | Recorded in both final local audits; exact deduction not established |

### 20.5 Defect Resolution Summary

The observed project integration issues were corrected during development.

The final planned implementation changes were committed before public deployment.

Remaining environment observations and unexecuted test scenarios are documented separately rather than being classified as confirmed resolved defects.

---

## 21. Deployment Testing

### 21.1 Deployment Configuration

| Property | Value |
|---|---|
| Hosting Platform | GitHub Pages |
| Deployment Source | Deploy from a branch |
| Publishing Branch | `main` |
| Publishing Directory | `/ (root)` |
| HTTPS | Enabled |
| Application Type | Static client-side web application |

### 21.2 Public Website

The deployed application is available at:

https://5cvi9.github.io/202366050-lamaAlothman-assignment4/

Successful public access was confirmed during the deployment stage.

### 21.3 Production Verification Matrix

| Test ID | Test Scenario | Expected Result | Verification |
|---|---|---|---|
| DP-01 | Open the public website URL | Portfolio is accessible | User-Confirmed |
| DP-02 | Inspect deployment configuration | Correct branch and root directory are selected | Observed |
| DP-03 | Access website through HTTPS | Secure website URL is used | Configuration-Verified |
| DP-04 | Load CSS resources | Website styling is applied | Production scenario |
| DP-05 | Load local images | Project images and icons appear | Production scenario |
| DP-06 | Execute JavaScript | Interactive functionality initializes | Production scenario |
| DP-07 | Open project details | Selected project dialog appears | Production scenario |
| DP-08 | Retrieve GitHub repositories | Repository cards appear | Production scenario |
| DP-09 | Calculate GitHub insights | Statistics and language bars appear | Production scenario |
| DP-10 | Submit contact information | Formspree processes the request | Production scenario |
| DP-11 | Open website on a narrow viewport | Responsive layout is applied | Production scenario |
| DP-12 | Refresh after changing preferences | Preferences are restored for the production origin | Production scenario |

The public deployment was confirmed. Separate production execution records are not available for every individual feature listed above.

### 21.4 Deployment Flow

```mermaid
flowchart LR
    A[Local Application Files] --> B[Git Commit]
    B --> C[Push to main]
    C --> D[GitHub Pages Deployment]
    D --> E[Public HTTPS Website]
    E --> F[Browser Evaluation]
```

### 21.5 Production Testing Boundaries

The Lighthouse results included in this report were recorded locally.

A separate production Lighthouse audit would provide additional evidence of the publicly hosted application's performance.

---

## 22. Requirements Traceability

### 22.1 Functional Requirements Traceability

The following matrix connects the functional requirements defined in the Technical Documentation with the corresponding testing scenarios.

| Requirement ID | Requirement | Related Tests |
|---|---|---|
| FR-01 | Navigate between portfolio sections | FT-02–FT-09 |
| FR-02 | View personal and academic information | FT-01–FT-03 |
| FR-03 | Explore technical skills | FT-04, FT-10 |
| FR-04 | View selected academic projects | FT-05, FT-18 |
| FR-05 | Search projects by keyword | FT-11–FT-17 |
| FR-06 | Filter projects by category | FT-18–FT-21 |
| FR-07 | Sort projects alphabetically | FT-22–FT-25 |
| FR-08 | Receive empty-state feedback | FT-29–FT-36 |
| FR-09 | View detailed project information | FT-37–FT-44 |
| FR-10 | Switch visual themes | ST-01–ST-05 |
| FR-11 | Preserve interface preferences | ST-04, ST-06–ST-12 |
| FR-12 | Retrieve public GitHub repositories | API-01–API-08 |
| FR-13 | View repository statistics | API-09–API-17 |
| FR-14 | Recover from repository loading failures | API-18–API-24 |
| FR-15 | Validate contact form input | CF-01–CF-23 |
| FR-16 | Submit contact messages | CF-24–CF-33 |
| FR-17 | Receive submission feedback | CF-25–CF-33 |
| FR-18 | Access the application publicly | DP-01–DP-12 |

### 22.2 Quality Requirements Traceability

| Quality Attribute | Supporting Evaluation |
|---|---|
| Functionality | Functional testing and feature evidence |
| Usability | Navigation, project exploration, and feedback scenarios |
| Responsiveness | Responsive CSS review and mobile evaluation |
| Accessibility | Accessibility implementation review and Lighthouse scores |
| Performance | Optimization review and Lighthouse scores |
| Reliability | API and contact failure-handling scenarios |
| Compatibility | Chrome and Safari evaluation |
| Maintainability | Source code and Git history review |
| Security | Client-side security and data handling review |
| Deployability | GitHub Pages configuration and public access |

### 22.3 Assignment Rubric Traceability

| Assessment Area | Supporting Evidence |
|---|---|
| Functionality | Functional test scenarios and observed feature behavior |
| Code Quality | Source organization, syntax verification, and Git history |
| Performance | Desktop and mobile Lighthouse results |
| Compatibility | Chrome and Safari evaluation |
| README Quality | Comprehensive project README |
| Setup Instructions | Local and production access instructions |
| Technical Details | Technical Documentation |
| User Experience Documentation | User Guide and application screenshots |
| AI Integration | AI Usage Report and development evidence |
| Technical Demonstration | Presentation and application demonstration materials |

---

## 23. Testing Evidence

### 23.1 Screenshot Evidence Index

| Evidence ID | File | Description |
|---|---|---|
| EV-01 | `home-dark.png` | Home section in dark mode |
| EV-02 | `home-light.png` | Home section in light mode |
| EV-03 | `technical-skills.png` | Technical Skills section in dark mode |
| EV-04 | `technical-skills-light.png` | Technical Skills section in light mode |
| EV-05 | `project-section.png` | Selected project presentation |
| EV-06 | `projects.png` | Project exploration interface |
| EV-07 | `project-details.png` | Interactive project details dialog |
| EV-08 | `github-repositories.png` | Dynamic repository cards |
| EV-09 | `github-insights.png` | GitHub Insights Dashboard |
| EV-10 | `connect-section.png` | Contact section |
| EV-11 | `contact-success.png` | Successful contact submission feedback |
| EV-12 | `lighthouse-desktop.png` | Recorded desktop Lighthouse evaluation |
| EV-13 | `lighthouse-mobile.png` | Recorded mobile Lighthouse evaluation |

All screenshot evidence is organized in the `docs/screenshots/` directory.

### 23.2 Source Code Evidence

| File | Verification Responsibility |
|---|---|
| `index.html` | Semantic structure, navigation, form, and dialog markup |
| `css/styles.css` | Global styling and themes |
| `css/components.css` | Interactive components and feedback |
| `css/responsive.css` | Responsive layouts and reduced-motion support |
| `js/script.js` | Application logic, validation, API integration, and state management |

### 23.3 Version Control Evidence

Git commits provide a traceable record of feature implementation and quality improvements.

The repository history supports identification of changes introduced during each development stage.

### 23.4 Evidence Interpretation

Screenshots demonstrate recorded visual application states.

Source code supports implementation-level verification.

Lighthouse reports provide automated quality measurements.

Git history provides development traceability.

None of these evidence types individually replaces comprehensive runtime testing.

---

## 24. Testing Limitations

### 24.1 Manual Testing Coverage

The development workflow included manual browser evaluation and feature verification.

Individual execution records are not maintained for every test input and negative scenario listed in this report.

### 24.2 Automated Testing Coverage

The project does not include a dedicated automated unit testing or end-to-end testing suite.

The primary automated evaluation tool is Chrome Lighthouse.

### 24.3 Browser Coverage

Recorded browser evaluation includes Chrome and Safari.

Firefox, Edge, and additional browser versions are not independently recorded.

### 24.4 Device Coverage

Mobile Lighthouse evaluation uses a simulated mobile environment.

Comprehensive physical-device testing is outside the established evidence.

### 24.5 External Service Coverage

GitHub and Formspree depend on external service availability.

Controlled testing of every HTTP error, timeout, service restriction, and delivery condition is not independently recorded.

### 24.6 Accessibility Coverage

Automated accessibility scores are available.

Comprehensive screen reader testing and formal WCAG compliance evaluation are not included.

### 24.7 Performance Coverage

The recorded Lighthouse evaluations were performed locally.

The report does not include a controlled multi-run performance benchmark or separate production Lighthouse results.

### 24.8 Console Verification

Local browser console messages were observed during development.

Complete elimination of all environment-related console messages was not established.

### 24.9 Security Coverage

The security evaluation is limited to source code and implementation review.

Formal penetration testing and external service security assessments are outside the current scope.

---

## 25. Future Testing Improvements

The following improvements would increase testing coverage and repeatability.

| Improvement | Expected Benefit |
|---|---|
| Automated JavaScript Unit Tests | Verify validation and aggregation functions independently |
| Automated Browser Testing | Repeat navigation and interaction scenarios consistently |
| GitHub API Mocking | Evaluate successful, empty, and failed API responses |
| Formspree Request Mocking | Test submission states without sending real messages |
| Deterministic Timeout Testing | Verify request cancellation behavior |
| Automated Preference Tests | Verify storage restoration and invalid-value handling |
| Expanded Browser Testing | Increase compatibility coverage |
| Physical Mobile Device Testing | Evaluate touch interaction and device-specific layouts |
| Production Lighthouse Audits | Evaluate the publicly hosted application |
| Repeated Performance Measurements | Improve measurement reliability |
| Screen Reader Testing | Expand accessibility evaluation |
| Automated Link Checking | Detect broken internal and external links |
| Continuous Integration Checks | Verify code quality during future repository updates |
| Isolated Console Evaluation | Distinguish application errors from development-environment messages |

These improvements are proposed for future development rather than presented as completed testing activities.

---

## 26. Final Quality Assessment

### 26.1 Application Quality Summary

| Evaluation Area | Assessment |
|---|---|
| Core Portfolio Content | Implemented and visually documented |
| New Assignment 4 Features | Implemented and reviewed |
| Existing Functionality | Preserved in the final source code |
| GitHub Integration | Successful rendering observed |
| GitHub Insights | Successful dashboard rendering observed |
| Contact Form | Functional submission implemented and confirmed during development |
| Responsive Design | Implemented with mobile automated evaluation |
| Browser Compatibility | Chrome and Safari evaluated |
| Accessibility | Lighthouse score of 100 in both recorded modes |
| Performance | Lighthouse score of 100 in both recorded modes |
| Best Practices | Lighthouse score of 96 in both recorded modes |
| SEO | Lighthouse score of 100 in both recorded modes |
| Code Organization | Reviewed |
| Public Deployment | Confirmed |
| Automated Regression Coverage | Not implemented |
| Comprehensive Clean-Console Verification | Not independently established |

### 26.2 Final Lighthouse Summary

| Category | Desktop | Mobile |
|---|---:|---:|
| Performance | 100 | 100 |
| Accessibility | 100 | 100 |
| Best Practices | 96 | 96 |
| SEO | 100 | 100 |

### 26.3 Quality Assessment Outcome

The recorded evidence supports the successful implementation of the main Assignment 4 enhancements.

The application provides a publicly accessible portfolio with interactive project exploration, dynamic repository information, analytical statistics, persistent preferences, and functional contact submission.

The automated quality evaluations demonstrate strong performance, accessibility, best practices, and SEO results in the recorded local testing environment.

The remaining testing limitations concern broader assurance, controlled failure testing, additional browser and device coverage, and production-specific measurements.

---

## 27. Conclusion

The testing and quality assurance process evaluated the final Personal Portfolio Web Application through manual browser evaluation, source code review, functional test specifications, Lighthouse audits, visual evidence, and deployment verification.

Assignment 4 successfully extends the previous portfolio implementation through reusable interactive project details, a dynamic GitHub Insights Dashboard, a functional contact form, improved responsive behavior, expanded accessibility support, and enhanced SEO metadata.

The recorded desktop and mobile Lighthouse evaluations achieved scores of 100 for Performance, Accessibility, and SEO, and 96 for Best Practices.

The application is publicly deployed through GitHub Pages and maintains a lightweight client-side architecture without requiring a custom backend server or database.

The report documents observed results, implementation-level verification, resolved integration issues, and remaining testing limitations to provide an accurate and traceable assessment of application quality.

---

## Supporting Documentation

| Document | Description |
|---|---|
| [README](../README.md) | Project overview, setup, features, and deployment |
| [Technical Documentation](technical-documentation.md) | Architecture, implementation logic, and technical decisions |
| [User Guide](user-guide.md) | Visitor-oriented application instructions |
| [AI Usage Report](ai-usage-report.md) | AI assistance, learning outcomes, usage log, and declaration |
| [Screenshots](screenshots/) | Visual application and testing evidence |

---

**End of Testing and Quality Assurance Report**

SWE 363 — Web Engineering  
Assignment 4 — Personal Web Application  
Lama Alothman — 202366050
