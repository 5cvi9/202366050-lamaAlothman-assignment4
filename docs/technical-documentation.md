# Technical Documentation — Assignment 4

## Personal Portfolio Web Application

| Project Information | Details |
|---|---|
| Course | SWE 363 — Web Engineering |
| Assignment | Assignment 4 — Personal Web Application |
| Student Name | Lama Alothman |
| Student ID | 202366050 |
| University | King Fahd University of Petroleum and Minerals (KFUPM) |
| Application Type | Client-Side Personal Portfolio Web Application |
| Core Technologies | HTML5, CSS3, Vanilla JavaScript |
| External Services | GitHub REST API, Formspree |
| Hosting Platform | GitHub Pages |
| Live Application | [Personal Portfolio](https://5cvi9.github.io/202366050-lamaAlothman-assignment4/) |
| Source Code | [GitHub Repository](https://github.com/5cvi9/202366050-lamaAlothman-assignment4) |

---

## Table of Contents

1. [Introduction](#1-introduction)
2. [Project Scope and Requirements](#2-project-scope-and-requirements)
3. [Application Evolution](#3-application-evolution)
4. [System Architecture](#4-system-architecture)
5. [Project Structure and Code Organization](#5-project-structure-and-code-organization)
6. [Application Initialization](#6-application-initialization)
7. [HTML Structure and Portfolio Content](#7-html-structure-and-portfolio-content)
8. [CSS Architecture and Theme Management](#8-css-architecture-and-theme-management)
9. [Project Search, Filtering, and Sorting](#9-project-search-filtering-and-sorting)
10. [Interactive Project Details](#10-interactive-project-details)
11. [Application State Management](#11-application-state-management)
12. [GitHub REST API Integration](#12-github-rest-api-integration)
13. [GitHub Insights Dashboard](#13-github-insights-dashboard)
14. [Contact Form Validation](#14-contact-form-validation)
15. [Formspree Integration and Asynchronous Submission](#15-formspree-integration-and-asynchronous-submission)
16. [Error Handling and Recovery](#16-error-handling-and-recovery)
17. [Responsive Design](#17-responsive-design)
18. [Accessibility](#18-accessibility)
19. [Performance Optimization](#19-performance-optimization)
20. [Search Engine Optimization](#20-search-engine-optimization)
21. [Security and Privacy](#21-security-and-privacy)
22. [Testing and Verification](#22-testing-and-verification)
23. [Deployment and Production Environment](#23-deployment-and-production-environment)
24. [Innovation and Creative Implementation](#24-innovation-and-creative-implementation)
25. [Technical Challenges and Solutions](#25-technical-challenges-and-solutions)
26. [Technical Design Decisions](#26-technical-design-decisions)
27. [Known Limitations](#27-known-limitations)
28. [Future Technical Improvements](#28-future-technical-improvements)
29. [Requirements Traceability](#29-requirements-traceability)
30. [Development Workflow and Version Control](#30-development-workflow-and-version-control)
31. [AI-Assisted Development](#31-ai-assisted-development)
32. [Conclusion](#32-conclusion)
33. [References and Supporting Documentation](#33-references-and-supporting-documentation)

---

## 1. Introduction

### 1.1 Project Background

This document describes the technical implementation of the Personal Portfolio Web Application developed as the final assignment of SWE 363 — Web Engineering.

The application was developed incrementally across four assignments, beginning with a responsive static portfolio and progressing toward a complete client-side web application with interactive functionality, persistent preferences, external API integration, dynamic data visualization, and functional contact message submission.

Assignment 4 extends the existing Assignment 3 implementation rather than replacing it. The development process focuses on preserving established functionality while introducing meaningful improvements in application completeness, usability, maintainability, accessibility, performance, and deployment.

### 1.2 Application Purpose

The portfolio provides a publicly accessible professional platform for presenting:

- Academic background and professional interests.
- Technical skills and development tools.
- Selected academic software engineering projects.
- Dynamically retrieved public GitHub repositories.
- Repository statistics and programming language distribution.
- Contact information and functional message submission.

The application also demonstrates the practical integration of web engineering concepts covered throughout the course.

### 1.3 Technical Approach

The application uses HTML5, CSS3, and vanilla JavaScript.

HTML defines the semantic structure and content, CSS controls presentation and responsive behavior, and JavaScript implements application logic, state management, dynamic rendering, validation, and asynchronous communication.

External services provide repository information and contact message processing without requiring a custom backend server.

### 1.4 Documentation Purpose

This document explains:

- The application's architecture and component responsibilities.
- The implementation of existing and newly introduced functionality.
- Data processing algorithms and application state.
- External API communication and request management.
- Responsive design and accessibility practices.
- Performance and code quality improvements.
- Technical challenges, design decisions, and limitations.
- Testing, deployment, and future development opportunities.

---

## 2. Project Scope and Requirements

### 2.1 Functional Scope

The application supports the following functional capabilities.

| ID | Functional Requirement | Implementation |
|---|---|---|
| FR-01 | Navigate between portfolio sections | Anchor-based navigation and hero action buttons |
| FR-02 | View personal and academic information | Home and About sections |
| FR-03 | Explore technical skills | Categorized responsive skill cards |
| FR-04 | View selected academic projects | Structured project cards |
| FR-05 | Search projects by keyword | Case-insensitive live search |
| FR-06 | Filter projects by category | Data attribute-based filtering |
| FR-07 | Sort projects alphabetically | JavaScript sorting with default order restoration |
| FR-08 | Receive feedback when no projects match | Empty-state message and Clear Search button |
| FR-09 | View detailed project information | Reusable native HTML dialog |
| FR-10 | Switch between visual themes | Dark and light theme toggle |
| FR-11 | Preserve interface preferences | Browser localStorage |
| FR-12 | Retrieve public GitHub repositories | GitHub REST API |
| FR-13 | View repository statistics | Dynamic GitHub Insights Dashboard |
| FR-14 | Recover from repository loading failures | Error messages and Retry button |
| FR-15 | Validate contact form input | Shared client-side validation functions |
| FR-16 | Submit contact messages | Asynchronous Formspree integration |
| FR-17 | Receive submission feedback | Loading, success, failure, and timeout states |
| FR-18 | Access the application publicly | GitHub Pages deployment |

### 2.2 Quality Requirements

The application addresses the following quality attributes.

| Quality Attribute | Implementation Approach |
|---|---|
| Usability | Clear navigation, organized content, and meaningful interaction feedback |
| Responsiveness | Adaptive layouts using CSS Grid, Flexbox, and media queries |
| Accessibility | Semantic HTML, accessible controls, keyboard focus, and ARIA attributes |
| Performance | Lightweight architecture, lazy loading, API response reuse, and efficient DOM updates |
| Maintainability | Separation of responsibilities, reusable functions, and consistent naming |
| Reliability | Input validation, request timeouts, error handling, and recovery controls |
| Compatibility | Standard web technologies and browser-based evaluation |
| Deployability | Static hosting without a custom server or build process |
| Security | HTTPS communication, safe DOM rendering, and absence of embedded private API credentials |

### 2.3 Implementation Boundaries

The current application does not include:

- User authentication or authorization.
- A custom backend server.
- A custom database.
- Server-side portfolio content management.
- A custom message administration system.
- GitHub API pagination.
- A comprehensive automated end-to-end testing suite.

These features are outside the current application scope and are not required for its primary portfolio functionality.

---

## 3. Application Evolution

### 3.1 Development Across Assignments

| Assignment | Technical Focus | Main Contributions |
|---|---|---|
| Assignment 1 | Web Development Foundation | Semantic HTML, CSS styling, responsive layouts, basic JavaScript interactions, and theme switching |
| Assignment 2 | Interactive Functionality | Project filtering, live search, real-time validation, empty-state feedback, and modular CSS |
| Assignment 3 | Advanced Functionality | GitHub API integration, sorting, persistent preferences, asynchronous requests, timeout handling, and DOM optimization |
| Assignment 4 | Complete Web Application | Interactive project details, GitHub Insights, functional contact submission, technical skills, improved accessibility, SEO, and deployment |

### 3.2 Assignment 4 Technical Enhancements

| Component | Previous Implementation | Final Implementation |
|---|---|---|
| Home Navigation | Navigation bar and social links | Additional direct navigation buttons |
| Skills Presentation | Skills referenced within project content | Dedicated categorized skills section |
| Project Information | Static project cards | Reusable dynamically populated dialog |
| GitHub Integration | Repository cards | Repository cards and aggregated statistics |
| Language Information | Individual repository language | Dynamic primary-language distribution |
| Contact Form | Validation and demonstration feedback | Actual asynchronous message submission |
| Submission State | Immediate demonstration confirmation | Loading, success, failure, and timeout handling |
| Duplicate Requests | No asynchronous submission state | Submission flag and disabled controls |
| Responsive Navigation | Existing responsive rules | Enhanced wrapping and stacked navigation |
| Accessibility | Existing semantic and ARIA support | Native dialog, improved focus, contrast, and reduced motion |
| Image Loading | Standard image loading | Lazy loading for selected project images |
| SEO | Basic document metadata | Expanded descriptive metadata |
| Deployment | Local development workflow | Public GitHub Pages hosting |

### 3.3 Incremental Development Strategy

The existing codebase was retained to reduce unnecessary implementation work and preserve previously developed functionality.

New features were introduced through independent development stages, allowing each change to be reviewed before proceeding to the next feature.

This approach supports traceability, maintainability, and regression testing.

---

## 4. System Architecture

### 4.1 Architectural Overview

The application follows a client-side architecture.

The browser is responsible for rendering the interface, processing user interactions, maintaining local preferences, and communicating with external services.

The application is hosted as static files on GitHub Pages.

GitHub REST API provides repository information, while Formspree processes contact form submissions.

No custom application server or database is required.

### 4.2 High-Level Architecture

```mermaid
flowchart TD
    U[Website Visitor] --> B[Web Browser]
    P[GitHub Pages] -->|Static Files over HTTPS| B

    subgraph Frontend[Client-Side Web Application]
        H[HTML5 Structure]
        C[CSS3 Presentation]
        J[JavaScript Application Logic]
    end

    B --> H
    H --> C
    H --> J

    J <--> L[Browser localStorage]

    J -->|HTTP GET| G[GitHub REST API]
    G -->|Repository JSON| J

    J -->|HTTP POST| F[Formspree]
    F -->|Submission Response| J
    F --> E[Configured Message Delivery]
```

### 4.3 Architectural Layers

| Layer | Technology | Responsibility |
|---|---|---|
| Structure Layer | HTML5 | Defines content, navigation, forms, project cards, and dialog markup |
| Presentation Layer | CSS3 | Controls colors, typography, themes, component appearance, and responsive layouts |
| Behavior Layer | JavaScript | Handles events, application logic, validation, state, data processing, and external requests |
| Local Persistence | localStorage | Stores selected interface preferences |
| External Data Service | GitHub REST API | Provides public repository metadata |
| External Submission Service | Formspree | Receives and processes contact messages |
| Hosting Layer | GitHub Pages | Publishes static application files |

### 4.4 Logical Application Components

The application contains the following logical components.

```mermaid
flowchart TD
    A[Portfolio Application]

    A --> N[Navigation and Content]
    A --> T[Theme Management]
    A --> P[Project Management]
    A --> G[GitHub Integration]
    A --> F[Contact Form]

    P --> S[Search]
    P --> C[Category Filtering]
    P --> O[Sorting]
    P --> D[Project Details Dialog]

    G --> R[Repository Retrieval]
    G --> I[Insights Aggregation]
    G --> E[Error Handling]

    F --> V[Input Validation]
    F --> M[Message Submission]
    F --> L[Submission State]
```

These components represent logical responsibilities within the application. They are organized primarily as sections and functions within the existing JavaScript file rather than independent services or framework components.

### 4.5 Data Sources

| Data Source | Data Type | Usage |
|---|---|---|
| HTML Content | Static | Personal information, skills, and selected project summaries |
| JavaScript Project Object | Static structured data | Detailed project information |
| GitHub REST API | Dynamic JSON | Repository cards and statistics |
| localStorage | Browser key-value data | Theme, category, and sorting preferences |
| Contact Form | User-provided data | Name, email, and message |
| Formspree Response | HTTP response | Submission success or failure handling |

### 4.6 Architectural Characteristics

The architecture provides several advantages:

- Low deployment complexity.
- No frontend framework dependency.
- Direct demonstration of browser APIs.
- Separation of content, presentation, and behavior.
- Lightweight local persistence.
- Integration with external services.
- Simple maintenance and extension.

The main architectural trade-off is dependency on external service availability for dynamic repository information and message submission.

---

## 5. Project Structure and Code Organization

### 5.1 Directory Structure

```text
202366050-lamaAlothman-assignment4/
├── README.md
├── index.html
├── css/
│   ├── styles.css
│   ├── components.css
│   └── responsive.css
├── js/
│   └── script.js
├── assets/
│   └── images/
│       ├── github.png
│       ├── Icon1-PNG.avif
│       ├── p5.jpg
│       └── p7.png
├── docs/
│   ├── technical-documentation.md
│   ├── user-guide.md
│   ├── testing-report.md
│   ├── ai-usage-report.md
│   └── screenshots/
└── presentation/
```

### 5.2 File Responsibilities

| File | Responsibility |
|---|---|
| `index.html` | Semantic structure, navigation, portfolio content, contact form, and project dialog |
| `css/styles.css` | Global design, CSS variables, theme styling, and section layouts |
| `css/components.css` | Project cards, buttons, form feedback, skill cards, dialogs, and GitHub insights |
| `css/responsive.css` | Responsive breakpoints, mobile adjustments, and reduced-motion support |
| `js/script.js` | Application logic, state management, validation, API communication, and dynamic rendering |
| `assets/images/` | Local project images and social media icons |
| `README.md` | Project overview, installation, usage, and deployment |
| `docs/` | Technical documentation, user guidance, testing, and AI usage |
| `presentation/` | Presentation materials |

### 5.3 JavaScript Organization

The JavaScript file is divided into functional sections.

| Section | Main Responsibility |
|---|---|
| Contact Form Validation | Validates individual fields and displays errors |
| Contact Form Submission | Manages asynchronous submission and request states |
| Dark and Light Mode | Applies and persists the selected theme |
| Project Filtering and Search | Determines project visibility |
| Project Sorting | Updates project card ordering |
| GitHub API Integration | Retrieves and renders repository information |
| GitHub Insights | Aggregates and visualizes repository statistics |
| Interactive Project Details | Populates and manages the reusable project dialog |

### 5.4 Main Functions

| Function | Input | Responsibility |
|---|---|---|
| `showError()` | Input element, error ID, error text | Updates field-specific validation feedback |
| `validateField()` | Input element | Validates the selected field and returns a Boolean |
| `updateThemeButton()` | Current theme state | Updates the theme icon and accessible label |
| `getSavedOption()` | Storage key, valid values, fallback | Retrieves a supported saved preference |
| `sortProjects()` | Selected sorting option | Reorders selected project cards |
| `updateProjects()` | Search text and selected category | Updates project visibility |
| `setStatus()` | Status message and retry configuration | Controls GitHub feedback |
| `createCard()` | Repository metadata | Creates a repository card |
| `renderGitHubInsights()` | Repository array | Calculates and displays repository statistics |
| `loadRepos()` | GitHub account configuration | Retrieves and processes repository data |
| `renderDetailsList()` | Element ID and array of values | Creates dialog list items |
| `openProjectDetails()` | Project identifier | Populates and opens the selected project dialog |

### 5.5 Maintainability Approach

The project retains a single JavaScript file because its functionality can be organized into clearly identified sections and reusable functions without introducing a module-loading architecture.

The three CSS files separate global styling, component styling, and responsive behavior.

This organization balances simplicity and maintainability for the current application scope.

---

## 6. Application Initialization

### 6.1 Initialization Process

The JavaScript file is loaded near the end of the HTML document.

This allows the required HTML elements to be available before JavaScript selects them.

The application performs the following initialization operations:

1. Selects contact form elements.
2. Defines validation functions.
3. Registers form submission and input event listeners.
4. Retrieves the saved theme preference.
5. Applies the theme and updates its toggle button.
6. Selects project cards and exploration controls.
7. Restores saved category and sorting preferences.
8. Registers project search, filtering, and sorting events.
9. Applies the restored project ordering and visibility.
10. Initializes GitHub API configuration and rendering functions.
11. Starts the asynchronous repository request.
12. Registers project details dialog event listeners.

The GitHub request continues asynchronously while the remaining synchronous initialization code completes.

### 6.2 Initialization Flow

```mermaid
flowchart TD
    A[Browser Loads HTML and CSS] --> B[Execute script.js]
    B --> C[Initialize Contact Form]
    C --> D[Restore Theme]
    D --> E[Restore Project Preferences]
    E --> F[Initialize Project Controls]
    F --> G[Apply Sorting and Filtering]
    G --> H[Start GitHub API Request]
    H --> I[Register Project Dialog Events]

    H --> J[Await API Response]
    J --> K{Request Successful?}
    K -->|Yes| L[Render Repositories and Insights]
    K -->|No| M[Display Error and Retry]
```

### 6.3 Event-Driven Behavior

After initialization, application behavior is primarily event-driven.

| Event | Application Response |
|---|---|
| Theme button click | Changes the visual theme |
| Category button click | Updates the selected category |
| Search input | Recalculates visible projects |
| Sorting selection change | Updates project order |
| Clear Search click | Resets search and category |
| View Details click | Opens the selected project dialog |
| Dialog close click | Closes the dialog |
| Contact field input | Performs real-time validation |
| Contact form submit | Validates and submits the form |
| GitHub Retry click | Repeats the repository request |

This approach allows the application to update relevant content without reloading the entire page.

---

## 7. HTML Structure and Portfolio Content

### 7.1 Semantic Page Structure

The application uses semantic HTML elements to organize the document.

```text
body
├── header
│   └── nav
├── main
│   ├── section#home
│   ├── section#about
│   ├── section#skills
│   ├── section#projects
│   ├── section#github-repositories
│   └── section#contact
├── footer
├── dialog#project-dialog
└── script
```

Semantic elements provide meaningful structural information to browsers and assistive technologies.

### 7.2 Navigation

The navigation bar uses anchor links associated with section identifiers.

| Navigation Item | Target |
|---|---|
| Home | `#home` |
| About | `#about` |
| Skills | `#skills` |
| Projects | `#projects` |
| GitHub | `#github-repositories` |
| Contact | `#contact` |

The navigation structure does not require a client-side routing library because the portfolio is implemented as a single-page document.

### 7.3 Hero Navigation Actions

Assignment 4 introduces direct navigation actions in the Home section.

```html
<div class="hero-actions">
    <a href="#projects" class="hero-btn hero-btn-primary">
        View My Projects
    </a>

    <a href="#contact" class="hero-btn hero-btn-secondary">
        Contact Me
    </a>
</div>
```

Anchor elements were selected because the actions navigate to existing document sections rather than execute application commands.

This provides native keyboard interaction and avoids unnecessary JavaScript event handlers.

![Home Section](screenshots/home-dark.png)

### 7.4 Technical Skills Section

The Technical Skills section presents structured information through four skill categories.

| Category | Technologies and Tools |
|---|---|
| Programming Languages | Java, JavaScript, Python |
| Web Development | HTML5, CSS3, React, Node.js, Express.js, REST APIs |
| Cloud and Databases | Docker, MongoDB, Distributed Systems |
| Tools and Practices | Git, GitHub, Visual Studio Code, Figma, Agile |

Each skill category is represented using an `article` element and an unordered list.

```html
<article class="skill-card">
    <h3>Programming Languages</h3>

    <ul class="skill-tags">
        <li>Java</li>
        <li>JavaScript</li>
        <li>Python</li>
    </ul>
</article>
```

The shared `skill-card` and `skill-tags` classes allow consistent styling across categories.

The technology tag styling is also reused within the project details dialog.

![Technical Skills](screenshots/technical-skills.png)

### 7.5 Selected Project Structure

Each selected project is represented using an `article` element.

Project cards contain:

- Project image.
- Project title.
- Project description.
- Technologies or design tools.
- Course information.
- Category metadata.
- Project details button.

The `data-category` attribute supports category filtering.

The `data-project` attribute identifies the associated detailed project information.

### 7.6 Dynamic Content Containers

The HTML document provides dedicated containers for content generated by JavaScript.

| Element ID | Purpose |
|---|---|
| `github-grid` | Dynamically generated repository cards |
| `github-status` | Loading, empty, and error feedback |
| `github-insights` | Repository statistics dashboard |
| `total-repos` | Repository count |
| `total-stars` | Total stars |
| `total-languages` | Distinct primary language count |
| `total-forks` | Total forks received |
| `language-list` | Dynamically generated language distribution |
| `project-dialog` | Reusable project details dialog |
| `dialog-features` | Selected project features |
| `dialog-technologies` | Selected project technologies |
| `form-message` | Contact form submission feedback |

This separation allows JavaScript to update specific elements without reconstructing the entire document.

---

## 8. CSS Architecture and Theme Management

### 8.1 Stylesheet Separation

The CSS implementation is divided into three files.

#### Global Styles

`styles.css` contains global visual rules, theme variables, typography, and primary section layouts.

#### Component Styles

`components.css` contains styles for reusable and interactive elements, including:

- Hero action buttons.
- Project cards.
- Search and sorting controls.
- Skill cards and technology tags.
- Project details dialog.
- GitHub statistics cards.
- Language visualization bars.
- Contact form feedback.
- Loading and disabled states.

#### Responsive Styles

`responsive.css` contains viewport-specific adjustments and reduced-motion behavior.

This separation makes the styling easier to maintain as additional components are introduced.

### 8.2 CSS Custom Properties

The application uses CSS custom properties for reusable design values.

Examples include:

| Variable | General Purpose |
|---|---|
| `--background` | Main background color |
| `--surface` | Component and card backgrounds |
| `--text` | Primary text color |
| `--muted` | Secondary text color |
| `--border` | Component borders |
| `--teal` | Accent and interactive styling |
| `--accent` | Highlight styling |
| `--dark-navy` | Dark visual contrast |

Components reference these properties rather than defining independent color palettes.

For example:

```css
.skill-card {
    padding: 28px;
    background: var(--surface);
    border: 1px solid var(--border);
    border-radius: 12px;
    text-align: left;
    transition: border-color 0.2s ease;
}
```

### 8.3 Dark and Light Themes

The application uses dark mode as its default visual theme.

Light mode is activated by adding the `light-mode` class to the document body.

CSS rules associated with this class update the relevant colors and component appearance.

This approach avoids maintaining separate HTML documents for each theme.

### 8.4 Theme Toggle Implementation

The theme button responds to a click event.

```javascript
themeToggle.addEventListener("click", function () {
    document.body.classList.toggle("light-mode");

    if (document.body.classList.contains("light-mode")) {
        localStorage.setItem("portfolio-theme", "light");
    } else {
        localStorage.setItem("portfolio-theme", "dark");
    }

    updateThemeButton();
});
```

The `updateThemeButton()` function updates the displayed icon and accessible label.

When light mode is active, the label communicates that the button switches to dark mode.

When dark mode is active, the label communicates that the button switches to light mode.

### 8.5 Theme Consistency

New components introduced in Assignment 4 reuse the existing theme variables.

This includes skill cards, dialog content, GitHub statistics cards, and language distribution bars.

![Light Theme](screenshots/home-light.png)

---

## 9. Project Search, Filtering, and Sorting

### 9.1 Overview

The Projects section preserves the advanced exploration functionality implemented in Assignments 2 and 3.

Three operations are supported:

- Keyword searching.
- Category filtering.
- Alphabetical sorting.

These operations work together without requiring a page reload.

### 9.2 Project Metadata

Project cards contain category metadata.

```html
<article class="project-card" data-category="development">
```

Category buttons contain the corresponding filter values.

```html
<button class="filter-btn"
        type="button"
        data-filter="development"
        aria-pressed="false">
    Development
</button>
```

The supported categories are:

| Display Label | Internal Value |
|---|---|
| All Projects | `all` |
| Development | `development` |
| UI/UX Design | `design` |

### 9.3 Keyword Search

The application listens for changes to the search input.

```javascript
projectSearch.addEventListener("input", updateProjects);
```

The entered keyword is normalized using:

```javascript
const searchText =
    projectSearch.value.trim().toLowerCase();
```

The project title and description are combined into searchable text.

```javascript
const title = card.querySelector("h3").textContent;
const description = card.querySelector("p").textContent;

const projectText =
    (title + " " + description).toLowerCase();
```

The `includes()` method determines whether the normalized keyword appears within the project information.

This provides case-insensitive substring matching.

The search does not currently include every technology tag or detailed dialog field.

### 9.4 Category Matching

The selected category is compared with each project's metadata.

```javascript
const matchesCategory =
    currentFilter === "all" ||
    card.dataset.category === currentFilter;
```

When All Projects is selected, every project satisfies the category condition.

Otherwise, the project's category must match the selected value.

### 9.5 Combined Visibility Algorithm

A project is displayed only when both conditions are satisfied.

```javascript
const matchesSearch =
    projectText.includes(searchText);

const shouldShow =
    matchesCategory && matchesSearch;
```

| Category Matches | Search Matches | Project Visible |
|---|---|---|
| True | True | Yes |
| True | False | No |
| False | True | No |
| False | False | No |

The application updates the `hidden` property only when the desired visibility differs from the current state.

```javascript
if (card.hidden !== !shouldShow) {
    card.hidden = !shouldShow;
}
```

This avoids unnecessary visibility updates.

### 9.6 Filtering Flow

```mermaid
flowchart TD
    A[Search Input or Category Change] --> B[Normalize Search Keyword]
    B --> C[Iterate Through Selected Projects]
    C --> D{Category Matches?}
    D -->|No| H[Hide Project]
    D -->|Yes| E{Keyword Matches?}
    E -->|No| H
    E -->|Yes| F[Show Project]
    F --> G[Increase Visible Count]
    H --> I[Process Remaining Projects]
    G --> I
    I --> J{Any Visible Projects?}
    J -->|Yes| K[Hide Empty-State Message]
    J -->|No| L[Display Empty-State Message]
```

### 9.7 Alphabetical Sorting

The original project order is preserved during initialization.

```javascript
const originalOrder = Array.from(projectCards);
```

Sorting begins with a copy of the original array.

```javascript
const sortedCards = Array.from(originalOrder);
```

Project titles are extracted using:

```javascript
const getTitle = card =>
    card.querySelector("h3").textContent.trim();
```

Ascending and descending sorting use `localeCompare()`.

```javascript
if (sortValue === "name-asc") {
    sortedCards.sort((a, b) =>
        getTitle(a).localeCompare(getTitle(b))
    );
} else if (sortValue === "name-desc") {
    sortedCards.sort((a, b) =>
        getTitle(b).localeCompare(getTitle(a))
    );
}
```

When Default Order is selected, the copied original sequence remains unchanged.

### 9.8 DOM Reordering Optimization

Before moving project cards, the application compares the desired order with the existing DOM order.

```javascript
const currentOrder =
    Array.from(projectsGrid.children);

const orderChanged = sortedCards.some(
    (card, index) => card !== currentOrder[index]
);

if (orderChanged) {
    projectsGrid.append(...sortedCards);
}
```

Existing elements are moved rather than recreated.

This preserves their associated event listeners, including the View Details interactions.

### 9.9 Empty-State Handling

The application counts the number of projects satisfying the active conditions.

```javascript
noProjects.hidden = visibleCount !== 0;
```

If no projects match, the empty-state message becomes visible.

The Clear Search button:

1. Clears the search keyword.
2. Restores the All Projects category.
3. Updates the stored category preference.
4. Updates the active filter button.
5. Recalculates project visibility.
6. Returns focus to the search field.

The sorting preference remains unchanged.

### 9.10 Algorithmic Considerations

Let `n` represent the number of selected project cards.

| Operation | Time Complexity | Explanation |
|---|---|---|
| Category Filtering | O(n) | Evaluates each project |
| Keyword Search | O(n) project evaluations | Searches the title and description of each project |
| Combined Filtering | O(n) project evaluations | Evaluates both matching conditions |
| Order Comparison | O(n) | Compares desired and existing card order |
| Alphabetical Sorting | Typically O(n log n) | Depends on the JavaScript sorting implementation |
| Default Order Restoration | O(n) | Copies and compares the original order |

Keyword matching also depends on the length of the searched text.

For the current portfolio, which contains two selected projects, these operations introduce minimal computational overhead.

### 9.11 Separation of Responsibilities

The application separates ordering and visibility into two functions:

- `sortProjects()` manages card ordering.
- `updateProjects()` manages card visibility.

This prevents repeated sorting operations during every search input event.

![Project Exploration](screenshots/projects.png)

---

## 10. Interactive Project Details

### 10.1 Feature Overview

Assignment 4 introduces an interactive project details feature.

Instead of creating a separate page or duplicated dialog for each project, the application uses one reusable native HTML dialog.

The selected project determines which content is displayed.

### 10.2 Project Data Model

Detailed project information is stored in the `projectDetails` JavaScript object.

Each project contains the following properties.

| Property | Data Type | Purpose |
|---|---|---|
| `title` | String | Project title |
| `image` | String | Local image path |
| `alt` | String | Image alternative text |
| `description` | String | Detailed project overview |
| `features` | Array of strings | Project feature list |
| `technologies` | Array of strings | Technologies and tools |
| `course` | String | Academic course and project information |

The object uses project identifiers as keys.

| Identifier | Project |
|---|---|
| `route-repair` | RouteRepair |
| `studyverse` | KFUPM StudyVerse |

### 10.3 Project Data Example

```javascript
"route-repair": {
    title: "RouteRepair",
    image: "assets/images/p5.jpg",
    alt: "RouteRepair networking game",

    description:
        "An interactive educational game that helps " +
        "students practice networking concepts through " +
        "practical troubleshooting missions.",

    features: [
        "Routing and subnetting exercises",
        "Firewall troubleshooting",
        "Network recovery missions",
        "Interactive learning experience"
    ],

    technologies: [
        "React",
        "Vite",
        "TypeScript",
        "Tailwind CSS"
    ],

    course: "ICS 343 · Group Project"
}
```

This structure allows the same rendering functions to process multiple projects.

### 10.4 Project Identification

Each View Details button contains a `data-project` attribute.

```html
<button type="button"
        class="project-details-btn"
        data-project="route-repair"
        aria-haspopup="dialog">
    View Details
</button>
```

JavaScript reads the identifier through `button.dataset.project`.

### 10.5 Event Registration

```javascript
detailsButtons.forEach((button) => {
    button.addEventListener("click", () => {
        openProjectDetails(button.dataset.project);
    });
});
```

This connects each project button to the shared rendering function.

### 10.6 Native HTML Dialog

The application uses the HTML `dialog` element.

```html
<dialog id="project-dialog"
        class="project-dialog"
        aria-labelledby="dialog-title">
```

The dialog contains dedicated elements for the title, image, description, features, technologies, and course information.

The `aria-labelledby` attribute associates the dialog with its dynamically populated title.

### 10.7 Dynamic Content Rendering

The `openProjectDetails()` function retrieves the selected project.

```javascript
const project = projectDetails[projectId];

if (!project) {
    return;
}
```

The guard condition prevents the function from continuing when an unsupported project identifier is supplied.

Text content is assigned using `textContent`.

```javascript
document.getElementById("dialog-title")
    .textContent = project.title;

document.getElementById("dialog-description")
    .textContent = project.description;

document.getElementById("dialog-course")
    .textContent = project.course;
```

The project image is updated dynamically.

```javascript
const dialogImage =
    document.getElementById("dialog-image");

dialogImage.src = project.image;
dialogImage.alt = project.alt;
```

### 10.8 Reusable List Rendering

The project features and technologies are rendered using a shared function.

```javascript
function renderDetailsList(elementId, items) {
    const list = document.getElementById(elementId);

    list.replaceChildren();

    items.forEach((item) => {
        const li = document.createElement("li");

        li.textContent = item;
        list.appendChild(li);
    });
}
```

The function:

1. Selects the target list.
2. Removes previously displayed items.
3. Iterates through the supplied values.
4. Creates a list item for each value.
5. Assigns its text safely.
6. Appends the item to the target list.

Using `replaceChildren()` prevents details from previous projects from accumulating when another project is opened.

### 10.9 Dialog Lifecycle

The dialog opens using:

```javascript
projectDialog.showModal();
```

The close button invokes:

```javascript
closeProjectDialog.addEventListener("click", () => {
    projectDialog.close();
});
```

Native modal dialog behavior provides support for:

- Modal presentation above the main page.
- Background interaction restriction.
- Keyboard focus management.
- Escape-key dismissal.
- Dialog closing behavior.

### 10.10 Interaction Sequence

```mermaid
sequenceDiagram
    actor U as Visitor
    participant B as View Details Button
    participant J as JavaScript
    participant P as Project Data
    participant D as HTML Dialog

    U->>B: Click View Details
    B->>J: Provide data-project identifier
    J->>P: Retrieve selected project
    P-->>J: Return project information
    J->>D: Update title, image and description
    J->>D: Render features and technologies
    J->>D: Call showModal()
    D-->>U: Display project details
    U->>D: Close button or Escape
    D-->>U: Return to portfolio
```

### 10.11 Extensibility

Adding another detailed project would require:

1. Creating the corresponding project card.
2. Assigning a unique project identifier.
3. Adding a matching entry to `projectDetails`.
4. Providing the associated project image and content.

The existing dialog markup and rendering functions can be reused.

If a project card is added dynamically after initialization, its button would also require event registration or a delegated event-handling approach.

### 10.12 Technical Benefits

The implementation demonstrates:

- Structured JavaScript objects.
- HTML data attributes.
- Event-driven programming.
- Dynamic DOM manipulation.
- Reusable functions.
- Native browser APIs.
- Accessible modal interaction.
- Separation of project data from dialog rendering logic.

![Interactive Project Details](screenshots/project-details.png)

---

## 11. Application State Management

### 11.1 State Management Approach

The application maintains both temporary runtime state and persistent browser preferences.

Temporary state exists while the page is open.

Persistent state is stored using the browser's `localStorage` API.

A dedicated state management library is unnecessary for the current application complexity.

### 11.2 Runtime State

| State | Purpose |
|---|---|
| `currentFilter` | Tracks the selected project category |
| `projectSort.value` | Represents the selected sorting option |
| `projectSearch.value` | Represents the current search keyword |
| `originalOrder` | Preserves the original project sequence |
| `isSubmitting` | Indicates whether a contact request is in progress |
| `githubInsights.hidden` | Controls dashboard visibility |
| `projectDialog.open` | Represents native dialog visibility |

### 11.3 Persistent State

The following preferences are stored locally.

| Storage Key | Supported Values | Default |
|---|---|---|
| `portfolio-theme` | `dark`, `light` | Dark |
| `portfolio-category` | `all`, `development`, `design` | All Projects |
| `portfolio-sort` | `default`, `name-asc`, `name-desc` | Default Order |

### 11.4 Saved Preference Validation

Category and sorting preferences are checked against supported values.

```javascript
const VALID_CATEGORIES = [
    "all",
    "development",
    "design"
];

const VALID_SORTS = [
    "default",
    "name-asc",
    "name-desc"
];
```

The shared retrieval function is:

```javascript
function getSavedOption(key, validValues, fallback) {
    const saved = localStorage.getItem(key);

    return validValues.includes(saved)
        ? saved
        : fallback;
}
```

This prevents unsupported stored values from being applied to the category and sorting controls.

### 11.5 State Restoration

When the page loads:

1. The saved theme is retrieved.
2. The corresponding theme class is applied.
3. The saved category is retrieved and validated.
4. The saved sorting option is retrieved and validated.
5. The active filter button is updated.
6. Project sorting and filtering are applied.

### 11.6 Persistence Flow

```mermaid
flowchart TD
    A[User Changes Preference] --> B[Update Application State]
    B --> C[Update Interface]
    B --> D[Save to localStorage]
    D --> E[Page Reload]
    E --> F[Retrieve Saved Value]
    F --> G{Supported Value?}
    G -->|Yes| H[Restore Preference]
    G -->|No| I[Apply Default]
    H --> J[Update Interface]
    I --> J
```

### 11.7 Storage Boundaries

The application does not persist:

- Contact message contents.
- Contact email addresses.
- Search keywords.
- Open dialog state.
- GitHub repository responses.

The stored values represent interface preferences rather than account or message data.

### 11.8 State Management Limitations

`localStorage` is specific to the browser and website origin.

Preferences saved during local development are separate from preferences saved on the deployed GitHub Pages website.

Preferences are not synchronized across devices.

The current implementation validates stored category and sorting values but does not provide a dedicated fallback for every possible browser storage access exception.

---

## 12. GitHub REST API Integration

### 12.1 Integration Purpose

The GitHub Repositories section provides dynamic information about public software development activity.

Unlike manually maintained project cards, repository information is retrieved from GitHub when the application loads.

Assignment 4 extends the existing integration by using the same repository response to generate analytical statistics.

### 12.2 API Configuration

```javascript
const GITHUB_USERNAME = "5cvi9";
const MAX_REPOS = 6;
```

The API endpoint is:

```text
https://api.github.com/users/5cvi9/repos?per_page=100&sort=updated
```

### 12.3 Request Specification

| Property | Value |
|---|---|
| Service | GitHub REST API |
| Resource | Public user repositories |
| HTTP Method | GET |
| Response Format | JSON |
| Username | `5cvi9` |
| Requested Page Size | 100 |
| Requested Sorting | Updated date |
| Authentication | Unauthenticated public request |
| Request Timeout | 10,000 milliseconds |
| Display Limit | Six repository cards |

The implementation does not embed a private GitHub authentication token.

### 12.4 Asynchronous Request

The `loadRepos()` function uses `async/await` with the Fetch API.

```javascript
const res = await fetch(
    `https://api.github.com/users/${GITHUB_USERNAME}/repos?per_page=100&sort=updated`,
    { signal: controller.signal }
);
```

Asynchronous communication allows the browser to continue processing user interactions while waiting for the response.

### 12.5 Request Initialization

Before retrieving repository data, the application:

```javascript
setStatus("Loading repositories...");
grid.replaceChildren();
githubInsights.hidden = true;
```

These operations:

- Communicate that a request is in progress.
- Remove previously displayed repository cards.
- Hide existing insights during the new request.

### 12.6 Response Validation

The application checks HTTP response status before processing the response body.

```javascript
if (res.status === 403 || res.status === 429) {
    throw new Error("RATE_LIMIT");
}

if (!res.ok) {
    throw new Error(`HTTP_${res.status}`);
}
```

HTTP 403 and 429 responses are grouped into a simplified request-limiting category.

HTTP 403 may also occur for reasons unrelated to rate limiting, so the current classification is intentionally limited.

### 12.7 Repository Data Model

The application uses the following GitHub repository properties.

| Property | Data Type | Application Usage |
|---|---|---|
| `name` | String | Repository title |
| `description` | String or null | Repository description |
| `language` | String or null | Primary repository language |
| `html_url` | String | Repository link |
| `fork` | Boolean | Excluding forked repositories |
| `updated_at` | Date-time string | Ordering by update time |
| `stargazers_count` | Number | Calculating total stars |
| `forks_count` | Number | Calculating total forks received |

### 12.8 Repository Processing

After receiving a successful response, the application:

1. Parses the JSON response.
2. Excludes forked repositories.
3. Sorts repositories by their update timestamp.
4. Calculates insights from the complete retrieved non-forked collection.
5. Selects up to six repositories for display.

```javascript
const allRepos = (await res.json())
    .filter(repo => !repo.fork)
    .sort((a, b) =>
        new Date(b.updated_at) -
        new Date(a.updated_at)
    );

renderGitHubInsights(allRepos);

const repos = allRepos.slice(0, MAX_REPOS);
```

Calculating insights before applying the display limit is important because the dashboard represents the retrieved eligible repository collection rather than only the six visible cards.

### 12.9 Repository Card Rendering

The `createCard()` function dynamically creates repository cards.

```javascript
function createCard({
    name,
    description,
    language,
    html_url
}) {
    const card = document.createElement("article");
    card.className = "project-card";

    const title = document.createElement("h3");
    title.textContent = name;

    const desc = document.createElement("p");
    desc.textContent =
        description || "No description available.";

    const lang = document.createElement("p");
    lang.className = "project-info";
    lang.textContent =
        `Language: ${language || "Not specified"}`;

    const link = Object.assign(
        document.createElement("a"),
        {
            href: html_url,
            textContent: "View on GitHub",
            target: "_blank",
            rel: "noopener noreferrer"
        }
    );

    card.append(title, desc, lang, link);

    return card;
}
```

The generated cards are inserted into the repository grid.

```javascript
grid.append(...repos.map(createCard));
```

### 12.10 Missing Data Handling

| Missing Property | Displayed Fallback |
|---|---|
| Repository description | No description available. |
| Primary language | Not specified |

These fallbacks maintain a readable interface when GitHub does not provide optional information.

### 12.11 Empty Repository Collection

If no eligible repositories remain after filtering, the application displays an empty-state message.

```javascript
if (repos.length === 0) {
    setStatus("No public repositories available yet.");
    return;
}
```

The insights calculation can still represent an empty eligible collection using zero-valued statistics and unavailable language information.

### 12.12 Request Timeout

The application uses `AbortController`.

```javascript
const controller = new AbortController();

const timeoutId = setTimeout(
    () => controller.abort(),
    10000
);
```

If the request remains pending beyond the configured timeout, the controller aborts the operation.

The timer is cleared in a `finally` block.

```javascript
finally {
    clearTimeout(timeoutId);
}
```

### 12.13 Retry Mechanism

The Retry button invokes the same repository loading function.

```javascript
retryBtn.addEventListener("click", loadRepos);
```

This allows the user to recover from temporary network or API failures without refreshing the entire page.

### 12.14 GitHub Request Sequence

```mermaid
sequenceDiagram
    actor U as Visitor
    participant A as Portfolio
    participant G as GitHub REST API
    participant I as Insights Renderer
    participant R as Repository Renderer

    U->>A: Open portfolio
    A->>A: Display loading state
    A->>G: GET public repositories

    alt Successful response
        G-->>A: Repository JSON
        A->>A: Exclude forks and sort
        A->>I: Process all eligible repositories
        I-->>A: Display statistics
        A->>R: Render up to six cards
        R-->>U: Display repository information
    else Request failure
        G-->>A: Error or unavailable response
        A-->>U: Display error and Retry
        U->>A: Select Retry
        A->>G: Repeat request
    end
```

![GitHub Repositories](screenshots/github-repositories.png)

---

## 13. GitHub Insights Dashboard

### 13.1 Feature Overview

The GitHub Insights Dashboard is a major technical enhancement introduced in Assignment 4.

The dashboard transforms repository metadata into summarized numerical statistics and visual language distribution.

It demonstrates data aggregation, frequency counting, sorting, dynamic DOM generation, and visual presentation of external API data.

### 13.2 Data Processing Scope

The dashboard operates on the public, non-forked repositories retrieved from the existing GitHub API request.

The current implementation requests up to 100 repositories in one response.

The dashboard does not represent private repositories, excluded forks, or additional repository pages that were not retrieved.

### 13.3 Dashboard Metrics

| Metric | Calculation |
|---|---|
| Repositories | Number of retrieved eligible repositories |
| Total Stars | Sum of `stargazers_count` |
| Languages | Number of distinct non-null primary languages |
| Total Forks | Sum of `forks_count` |
| Language Distribution | Percentage of repositories associated with each primary language |

### 13.4 Repository Count

The number of eligible repositories is obtained using the array length.

```javascript
document.getElementById("total-repos")
    .textContent = repos.length;
```

The count is calculated before the repository display limit is applied.

### 13.5 Total Stars

The total number of stars is calculated using `reduce()`.

```javascript
const totalStars = repos.reduce(
    (total, repo) =>
        total + (repo.stargazers_count || 0),
    0
);
```

Mathematically:

```text
Total Stars = Sum of stars across all eligible repositories
```

Missing or falsy star counts contribute zero to the total.

### 13.6 Total Forks

The same aggregation approach is used for forks.

```javascript
const totalForks = repos.reduce(
    (total, repo) =>
        total + (repo.forks_count || 0),
    0
);
```

The metric represents the total number of forks received by the included repositories.

It does not represent the number of repositories forked by the portfolio owner.

### 13.7 Primary Language Frequency Counting

A JavaScript `Map` stores language names and their frequencies.

```javascript
const languages = new Map();

repos.forEach((repo) => {
    if (repo.language) {
        languages.set(
            repo.language,
            (languages.get(repo.language) || 0) + 1
        );
    }
});
```

For each repository:

1. Check whether a primary language is available.
2. Retrieve the current frequency for that language.
3. Increment the frequency.
4. Store the updated value.

Repositories without a primary language are excluded from this frequency calculation.

### 13.8 Distinct Language Count

The number of distinct primary languages is obtained from the `Map` size.

```javascript
document.getElementById("total-languages")
    .textContent = languages.size;
```

### 13.9 Language Ordering

The language frequency entries are converted into an array and sorted by frequency.

```javascript
const sortedLanguages = [...languages.entries()]
    .sort((a, b) => b[1] - a[1]);
```

This displays the most frequently occurring primary languages first.

### 13.10 Percentage Calculation

The denominator is the total number of repositories containing primary language information.

```javascript
const totalWithLanguage = sortedLanguages.reduce(
    (total, entry) => total + entry[1],
    0
);
```

For each language:

```javascript
const percentage =
    (count / totalWithLanguage) * 100;
```

The calculation can be expressed as:

```text
Language Percentage =
    (Repositories with the selected primary language
     / Repositories with available primary language)
    × 100
```

### 13.11 Example Calculation

A recorded dashboard screenshot displayed eight eligible repositories and three distinct primary languages.

Six repositories contained primary language information.

| Primary Language | Repository Count | Calculation | Displayed Percentage |
|---|---:|---|---:|
| CSS | 4 | 4 / 6 × 100 | 66.7% |
| JavaScript | 1 | 1 / 6 × 100 | 16.7% |
| Python | 1 | 1 / 6 × 100 | 16.7% |

The remaining two repositories were included in the repository count but excluded from the language distribution denominator.

The displayed percentages total 100.1% because each value is rounded independently to one decimal place.

The underlying unrounded proportions total 100%.

These values represent the recorded development example. The live dashboard recalculates its statistics whenever repository data is retrieved.

### 13.12 Dynamic Visualization

Each language is displayed using a label and a horizontal visualization bar.

The percentage label is formatted using:

```javascript
value.textContent =
    `${percentage.toFixed(1)}%`;
```

The corresponding bar width is assigned dynamically.

```javascript
fill.style.width = `${percentage}%`;
```

The visual track is marked as decorative because the language name and percentage are already available as readable text.

```javascript
track.setAttribute("aria-hidden", "true");
```

This avoids presenting duplicate visual information to assistive technologies.

### 13.13 Missing Language Information

If no repositories contain language information, the application displays:

```javascript
if (totalWithLanguage === 0) {
    languageList.textContent =
        "No language information available.";
}
```

An empty language collection produces no percentage-bar iterations, avoiding division by zero.

### 13.14 Dashboard Rendering Flow

```mermaid
flowchart TD
    A[Eligible Repository Collection] --> B[Calculate Repository Count]
    A --> C[Aggregate Stars]
    A --> D[Aggregate Forks]
    A --> E[Count Primary Languages]

    E --> F[Create Language Frequency Map]
    F --> G[Sort Language Frequencies]
    G --> H[Calculate Language Denominator]
    H --> I{Language Data Available?}
    I -->|Yes| J[Calculate Percentages]
    I -->|No| K[Display Unavailable Message]
    J --> L[Generate Labels and Bars]

    B --> M[Render Statistics Cards]
    C --> M
    D --> M
    F --> M
    M --> N[Display Insights Dashboard]
    L --> N
    K --> N
```

### 13.15 Computational Complexity

Let:

- `n` represent the number of eligible repositories.
- `k` represent the number of distinct primary languages.

| Operation | Time Complexity |
|---|---|
| Repository Count | O(1) |
| Total Stars | O(n) |
| Total Forks | O(n) |
| Language Frequency Counting | O(n) average |
| Language Frequency Sorting | Typically O(k log k) |
| Language Percentage Calculation | O(k) |
| Language Bar Rendering | O(k) |

The overall aggregation process is approximately:

```text
O(n + k log k)
```

Additional frequency storage requires approximately O(k) space.

Repository retrieval, filtering, and repository timestamp sorting are separate operations performed before the dashboard calculation.

### 13.16 API Request Efficiency

The dashboard reuses the repository response already required by the GitHub Repositories section.

No additional GitHub API request is made solely to calculate the dashboard statistics.

This reduces network overhead and avoids consuming additional API requests.

### 13.17 Data Interpretation

The language distribution represents repositories grouped by their primary language.

It does not measure:

- Source code line counts.
- Language byte counts.
- Time spent programming.
- Developer proficiency.
- Contributions to private repositories.

This distinction ensures that the visualization is interpreted according to the available data.

![GitHub Insights Dashboard](screenshots/github-insights.png)

---

## 14. Contact Form Validation

### 14.1 Form Structure

The contact form contains three required fields.

| Field | HTML Element | Identifier |
|---|---|---|
| Name | Text input | `name` |
| Email | Email input | `email` |
| Message | Textarea | `message` |

The form uses the `novalidate` attribute to allow the application to provide consistent custom validation feedback.

### 14.2 Validation Rules

| Field | Validation Rule | Error Message |
|---|---|---|
| Name | At least two characters after trimming whitespace | Please enter at least 2 characters. |
| Email | Must match the implemented basic email pattern | Please enter a valid email address. |
| Message | Must contain non-whitespace text | Please enter a message. |

### 14.3 Email Validation Pattern

```javascript
const emailPattern = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
```

The pattern checks for a basic email structure containing:

- A non-empty part before `@`.
- An `@` character.
- A non-empty domain portion.
- A period followed by additional characters.
- No whitespace within the matched address.

The pattern provides basic format validation rather than verifying that an email account exists or can receive messages.

### 14.4 Shared Validation Function

The `validateField()` function validates an individual input.

It retrieves the field value using:

```javascript
const value = input.value.trim();
```

The validation condition depends on the selected field.

For example:

```javascript
if (input === nameInput) {
    errorId = "name-error";

    if (value.length < 2) {
        error = "Please enter at least 2 characters.";
    }
}
```

The function updates the associated error state and returns a Boolean.

```javascript
showError(input, errorId, error);

return error === "";
```

### 14.5 Error Rendering

The `showError()` function centralizes field-specific feedback.

```javascript
function showError(input, errorId, errorText) {
    const errorElement =
        document.getElementById(errorId);

    errorElement.textContent = errorText;

    input.classList.toggle(
        "input-error",
        Boolean(errorText)
    );

    input.setAttribute(
        "aria-invalid",
        String(Boolean(errorText))
    );
}
```

This function manages:

- Visible error text.
- Visual error styling.
- Accessible invalid-field state.

### 14.6 Real-Time Validation

Each contact form field has an input event listener.

```javascript
formFields.forEach(function (input) {
    input.addEventListener("input", function () {
        validateField(input);

        message.textContent = "";

        message.classList.remove(
            "success-message",
            "form-error"
        );
    });
});
```

This provides immediate feedback as users correct their input.

Previous submission feedback is cleared when the user begins editing the form again.

### 14.7 Submission Validation

All required fields are evaluated before submission.

```javascript
const results = formFields.map(validateField);

const isValid = results.every(Boolean);
```

Using `map()` ensures that every field is validated before determining whether the form is valid.

This allows all invalid fields to display feedback during the same submission attempt.

### 14.8 Focus Management

If validation fails, the application selects the first invalid field.

```javascript
const firstInvalid =
    form.querySelector(".input-error");

if (firstInvalid) {
    firstInvalid.focus();
}
```

This helps users identify where corrections are required.

### 14.9 Validation and Submission Separation

Validation determines whether the input satisfies the client-side rules.

Submission determines whether the external service accepts the request.

A valid form is therefore not automatically considered successfully submitted.

This distinction is important because network failures and service errors may occur even when every field contains valid input.

---

## 15. Formspree Integration and Asynchronous Submission

### 15.1 Integration Purpose

Previous portfolio versions provided demonstration-only contact form feedback.

Assignment 4 replaces this behavior with actual message submission through Formspree.

The integration allows the application to remain compatible with static website hosting.

### 15.2 HTML Configuration

The contact form specifies an HTTPS Formspree endpoint.

```html
<form id="contact-form"
      action="https://formspree.io/f/mwlojvyd"
      method="POST"
      novalidate>
```

The form submission button contains a dedicated identifier.

```html
<button type="submit" id="submit-message">
    Send Message
</button>
```

JavaScript uses this identifier to manage the submission state.

### 15.3 Request Specification

| Property | Value |
|---|---|
| Service | Formspree |
| HTTP Method | POST |
| Endpoint Source | HTML form action |
| Request Body | FormData |
| Accept Header | `application/json` |
| Timeout | 15,000 milliseconds |
| Submission Approach | Asynchronous Fetch API request |
| Custom Backend | Not required |

### 15.4 Submitted Data

The request contains the following user-provided values.

| Field Name | Description |
|---|---|
| `name` | Visitor name |
| `email` | Visitor email address |
| `message` | Contact message |

The values are transmitted to the configured Formspree endpoint.

They are not stored in the application's `localStorage`.

### 15.5 Submission Event Handling

The form registers an asynchronous submit event listener.

```javascript
form.addEventListener("submit", async function (event) {
    event.preventDefault();

    // Validation and asynchronous submission
});
```

`preventDefault()` prevents the browser from performing a conventional form navigation.

The asynchronous implementation allows the application to remain on the same page and display submission feedback directly.

### 15.6 Duplicate Submission Prevention

A Boolean flag tracks whether a request is already in progress.

```javascript
let isSubmitting = false;
```

The submission handler checks the flag before continuing.

```javascript
if (isSubmitting) {
    return;
}
```

After validation succeeds, the flag is set to true and the submission button is disabled.

```javascript
isSubmitting = true;
submitButton.disabled = true;
submitButton.textContent = "Sending...";
```

This reduces the possibility of multiple simultaneous requests caused by repeated user actions.

### 15.7 FormData Preparation

The form values are collected using:

```javascript
const formData = new FormData(form);
```

This operation occurs before the input controls are disabled.

The order is important because disabled form controls are generally excluded when constructing `FormData`.

Collecting the data first preserves the required submission values.

### 15.8 Loading State

While the request is in progress, the application:

- Sets the submission flag.
- Disables the submission button.
- Changes the button text to Sending.
- Disables the contact input fields.
- Sets `aria-busy` on the form.
- Displays a loading message.

```javascript
form.setAttribute("aria-busy", "true");

formFields.forEach((input) => {
    input.disabled = true;
});

message.textContent = "Sending your message...";
```

The disabled controls also prevent the user from changing the values while the existing request is being processed.

### 15.9 Request Timeout

The contact request uses an independent `AbortController`.

```javascript
const controller = new AbortController();

const timeoutId = setTimeout(() => {
    controller.abort();
}, 15000);
```

This limits how long the application waits for the request.

### 15.10 Asynchronous HTTP Request

```javascript
const response = await fetch(form.action, {
    method: "POST",
    body: formData,
    headers: {
        Accept: "application/json"
    },
    signal: controller.signal
});
```

The request body is provided directly as `FormData`.

The browser automatically constructs the appropriate multipart request encoding.

The application does not manually define a multipart `Content-Type` boundary.

### 15.11 HTTP Response Handling

The application checks the HTTP response status.

```javascript
if (!response.ok) {
    throw new Error("Submission failed");
}
```

A successful HTTP response is treated as confirmation that the external service accepted the submission request.

This does not independently verify final email delivery.

### 15.12 Successful Submission

After a successful response, the application:

1. Displays a confirmation message.
2. Applies success styling.
3. Resets the form.
4. Clears field-specific validation errors.
5. Removes previous invalid-field attributes.

```javascript
message.textContent =
    "Thank you! Your message has been sent successfully.";

message.classList.add("success-message");

form.reset();

formFields.forEach((input) => {
    showError(input, `${input.id}-error`, "");
    input.removeAttribute("aria-invalid");
});
```

![Successful Contact Submission](screenshots/contact-success.png)

### 15.13 Failed Submission

If the request fails, the application displays an error message.

The form is not reset in the failure path.

This preserves the visitor's entered information and allows the request to be retried after the problem is resolved.

### 15.14 Timeout Feedback

Timeout failures are handled separately.

```javascript
if (error.name === "AbortError") {
    message.textContent =
        "The request timed out. Delivery could not be confirmed.";
}
```

This message avoids incorrectly claiming that the external service did not receive the message.

A request can time out locally after the external service has already received or processed it.

### 15.15 General Failure Feedback

Other failures display:

```text
Unable to send your message. Please try again or contact me by email.
```

The direct email link provides an alternative communication method.

### 15.16 Cleanup and State Restoration

The `finally` block restores the form controls regardless of whether the request succeeds or fails.

```javascript
finally {
    clearTimeout(timeoutId);

    isSubmitting = false;

    submitButton.disabled = false;
    submitButton.textContent = "Send Message";

    form.removeAttribute("aria-busy");

    formFields.forEach((input) => {
        input.disabled = false;
    });
}
```

This prevents the interface from remaining permanently disabled after an unsuccessful operation.

### 15.17 Submission State Model

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Validating: Submit
    Validating --> Invalid: Validation fails
    Invalid --> Idle: Edit input
    Validating --> Sending: Validation succeeds
    Sending --> Success: Successful HTTP response
    Sending --> Failure: Network or HTTP error
    Sending --> Timeout: Request aborted
    Success --> Idle: Form reset and controls restored
    Failure --> Idle: Input preserved and controls restored
    Timeout --> Idle: Input preserved and controls restored
```

### 15.18 Submission Sequence

```mermaid
sequenceDiagram
    actor U as Visitor
    participant F as Contact Form
    participant J as JavaScript
    participant S as Formspree

    U->>F: Enter contact information
    U->>F: Select Send Message
    F->>J: Submit event
    J->>J: Validate all fields

    alt Invalid input
        J-->>U: Display validation errors
        J->>F: Focus first invalid field
    else Valid input
        J->>J: Construct FormData
        J->>F: Disable controls and show loading
        J->>S: POST form data

        alt Successful response
            S-->>J: Successful HTTP response
            J->>F: Display confirmation
            J->>F: Reset form
        else Failure or timeout
            S-->>J: Error or unavailable response
            J->>F: Display failure feedback
            J->>F: Preserve entered values
        end

        J->>F: Restore controls
    end
```

### 15.19 Technical Benefits

The Formspree integration demonstrates:

- Asynchronous JavaScript.
- HTTP POST communication.
- FormData processing.
- Client-side validation.
- Request cancellation.
- Submission state management.
- Duplicate request prevention.
- Error recovery.
- Integration of external functionality into a static application.

---

## 16. Error Handling and Recovery

### 16.1 Error Handling Strategy

The application provides feedback for validation errors, empty results, unavailable external data, and failed requests.

The objective is to prevent common failures from leaving the interface without explanation.

### 16.2 GitHub Error Handling

| Condition | Application Behavior |
|---|---|
| Request in progress | Loading message and hidden insights |
| Successful response | Repository cards and insights displayed |
| Empty eligible collection | Empty-state message |
| HTTP 403 or 429 | Request-limiting feedback and Retry |
| Other unsuccessful HTTP response | General loading error and Retry |
| Network failure | Connection feedback and Retry |
| Timeout | Timeout feedback and Retry |

The insights dashboard is hidden when repository loading fails.

### 16.3 Contact Form Error Handling

| Condition | Application Behavior |
|---|---|
| Missing name | Field-specific validation error |
| Invalid email | Email format error |
| Empty message | Required message error |
| Invalid submission | General feedback and first invalid field focus |
| Request in progress | Loading state and disabled controls |
| Failed HTTP response | Error message and preserved input |
| Network failure | Error message and preserved input |
| Timeout | Delivery uncertainty message |
| Successful response | Confirmation and form reset |

### 16.4 Project Exploration Recovery

| Condition | Recovery |
|---|---|
| No matching projects | Clear Search button |
| Unsupported saved category | Default category |
| Unsupported saved sorting value | Default sorting |
| Unknown project identifier | Dialog rendering stops without opening |

### 16.5 Timeout Configuration

| Operation | Timeout |
|---|---:|
| GitHub Repository Retrieval | 10 seconds |
| Contact Form Submission | 15 seconds |

Both asynchronous operations clear their timeout timers when processing completes.

### 16.6 Failure Isolation

GitHub loading and contact submission are independent asynchronous operations.

A GitHub request failure does not inherently prevent static portfolio content, project exploration, or contact form functionality from operating.

Similarly, a contact submission failure does not require repository data to be reloaded.

### 16.7 Error Handling Limitations

The current implementation does not provide:

- Automatic retry with exponential backoff.
- Persistent offline repository caching.
- Detailed server-side submission error parsing.
- Guaranteed duplicate prevention across separate page sessions.
- Comprehensive recovery from browser storage access exceptions.

These are potential extensions rather than current functionality.

---

## 17. Responsive Design

### 17.1 Responsive Strategy

The application uses responsive CSS rather than separate desktop and mobile versions.

CSS Grid and Flexbox allow content to adapt according to the available viewport width.

### 17.2 Main Breakpoints

| Breakpoint | Main Purpose |
|---|---|
| 800px and below | Tablet and narrower layouts |
| 550px and below | Additional mobile adjustments |

### 17.3 Navigation Responsiveness

Assignment 4 introduces an additional Skills navigation item.

Responsive navigation rules were extended to support wrapping and stacked layouts.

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

These rules are applied at narrower viewport widths.

Scroll padding is also adjusted to account for the increased navigation height.

### 17.4 Hero Actions

Hero buttons use Flexbox with wrapping support.

On smaller screens, the buttons are arranged vertically.

```css
.hero-actions {
    flex-direction: column;
    gap: 10px;
}

.hero-btn {
    width: 100%;
    max-width: 260px;
}
```

This prevents the buttons from becoming excessively narrow or extending beyond the available width.

### 17.5 Technical Skills Layout

The desktop skills layout uses a two-column grid.

```css
.skills-grid {
    display: grid;
    grid-template-columns:
        repeat(2, minmax(0, 1fr));
    gap: 24px;
}
```

At narrower viewport widths, the grid changes to one column.

```css
.skills-grid {
    grid-template-columns: 1fr;
    max-width: 600px;
    margin: auto;
}
```

### 17.6 GitHub Insights Layout

The desktop statistics grid uses four columns.

```css
.insights-grid {
    display: grid;
    grid-template-columns:
        repeat(4, minmax(0, 1fr));
    gap: 16px;
}
```

At the tablet breakpoint, the grid changes to two columns.

```css
.insights-grid {
    grid-template-columns:
        repeat(2, minmax(0, 1fr));
}
```

Additional mobile adjustments reduce card padding and numerical font sizes.

### 17.7 Project Dialog Responsiveness

The dialog width is limited according to the viewport.

```css
.project-dialog {
    width: min(680px, 92vw);
    max-height: 85vh;
    overflow-y: auto;
}
```

On smaller screens:

- Internal padding is reduced.
- Heading size is adjusted.
- Image height is reduced.
- Maximum dialog height is increased relative to the viewport.

Internal scrolling allows longer project details to remain accessible without requiring the dialog to exceed the screen height.

### 17.8 Contact Layout

The contact information and form adapt to narrower screens through the existing responsive layout rules.

Long email addresses are allowed to wrap using:

```css
.email {
    overflow-wrap: anywhere;
}
```

### 17.9 Responsive Component Summary

| Component | Desktop Behavior | Narrow-Screen Behavior |
|---|---|---|
| Navigation | Horizontal layout | Stacked and wrapped layout |
| Hero Actions | Horizontal buttons | Vertically stacked buttons |
| Skills | Two-column grid | Single-column grid |
| Projects | Multi-column layout | Single-column layout |
| GitHub Statistics | Four-column grid | Two-column grid |
| Project Dialog | Bounded desktop modal | Reduced padding and image size |
| Contact | Multi-column layout | Single-column layout |

---

## 18. Accessibility

### 18.1 Accessibility Approach

Accessibility is addressed through semantic structure, native controls, descriptive labels, visible feedback, keyboard interaction, and reduced-motion support.

### 18.2 Semantic Structure

The application uses meaningful HTML elements instead of representing every component as a generic container.

Headings organize the document into identifiable content sections.

### 18.3 Accessible Images and Links

Project images include descriptive alternative text.

Social media links include accessible labels.

External repository links open in new tabs with appropriate relationship attributes.

### 18.4 Accessible Form Labels

Each contact field is associated with a visible label.

```html
<label for="email">Email</label>

<input id="email"
       name="email"
       type="email"
       aria-describedby="email-error"
       required>
```

The `aria-describedby` attribute associates the input with its error message.

### 18.5 Accessible Validation

The application updates `aria-invalid` according to the validation result.

This communicates whether a field currently contains invalid input.

Field-specific error elements use polite live announcements.

### 18.6 Dynamic Status Messages

The contact form includes a status region.

```html
<p id="form-message"
   role="status"
   aria-live="polite"></p>
```

GitHub loading and error feedback also use a status region.

This allows dynamic feedback to be communicated without requiring the user to manually locate the updated text.

### 18.7 Category Filter State

Filter buttons communicate their active state using `aria-pressed`.

```javascript
btn.setAttribute(
    "aria-pressed",
    String(isActive)
);
```

This complements the visual active-button styling.

### 18.8 Native Dialog Accessibility

The project details dialog uses:

- A native HTML dialog element.
- An accessible title association.
- A labeled close button.
- Native modal focus behavior.
- Escape-key dismissal.

The use of `showModal()` provides browser-managed modal behavior rather than requiring a custom focus-trapping implementation.

### 18.9 Keyboard Focus

Interactive elements include visible focus indicators.

For example:

```css
.project-details-btn:focus-visible,
.dialog-close:focus-visible {
    outline: 3px solid var(--teal);
    outline-offset: 3px;
}
```

Focus styling helps keyboard users identify the currently selected control.

### 18.10 Color Contrast

The final implementation improves contrast for selected controls and secondary project information.

The dark-theme contact submission button uses a dark text color against its lighter accent background.

Theme-specific focus colors also support visibility across both themes.

### 18.11 Reduced-Motion Support

The application respects the browser's reduced-motion preference.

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

Additional rules remove selected hover transformations when reduced motion is requested.

This reduces unnecessary visual movement.

### 18.12 Accessible Data Visualization

GitHub language statistics include readable language names and numerical percentages.

The horizontal bars supplement the text rather than being the only method of communicating the values.

Decorative visualization tracks are marked with `aria-hidden`.

### 18.13 Accessibility Summary

| Accessibility Practice | Implementation |
|---|---|
| Semantic document structure | HTML sectioning and headings |
| Accessible controls | Native buttons, links, and form elements |
| Image descriptions | Alternative text |
| Form associations | Labels and `aria-describedby` |
| Validation state | `aria-invalid` |
| Filter state | `aria-pressed` |
| Dynamic announcements | `aria-live` and status roles |
| Submission state | `aria-busy` |
| Keyboard focus | Visible focus indicators |
| Modal interaction | Native HTML dialog |
| Motion preferences | `prefers-reduced-motion` |
| Data visualization | Text labels and numerical percentages |

### 18.14 Accessibility Evaluation

The recorded Lighthouse accessibility score is 100 for both desktop and mobile audits.

These scores represent the automated checks performed during the recorded evaluations.

They do not establish complete accessibility compliance or replace comprehensive manual assistive-technology testing.

---

## 19. Performance Optimization

### 19.1 Lightweight Technology Stack

The application uses native web technologies without requiring a frontend framework, charting library, or package installation.

This avoids additional framework-related runtime and download overhead.

### 19.2 Image Loading

Selected project images use lazy loading.

```html
<img src="assets/images/p5.jpg"
     alt="RouteRepair networking game"
     loading="lazy">
```

This allows the browser to defer loading selected images that are not immediately required for the initial viewport.

### 19.3 Asset Cleanup

An unused image asset was removed during the final code review and quality improvement stage.

Removing unused assets reduces unnecessary repository content and improves project organization.

### 19.4 API Response Reuse

The GitHub Insights Dashboard uses the same repository response as the GitHub repository cards.

No additional API request is required solely for dashboard calculations.

### 19.5 Repository Display Limit

Although the application requests up to 100 repositories, only six repository cards are displayed.

This limits the number of generated repository card elements while preserving the broader retrieved collection for statistics.

### 19.6 Efficient DOM Updates

The application avoids unnecessary DOM operations by:

- Updating project visibility only when required.
- Reordering project cards only when their order changes.
- Separating sorting from search and filtering.
- Reusing existing project elements.
- Reusing one project details dialog.
- Clearing dynamic containers before rebuilding their content.

### 19.7 Asynchronous Communication

GitHub and Formspree requests use asynchronous Fetch API operations.

The application does not intentionally block the main JavaScript execution thread while waiting for network responses.

### 19.8 Reusable CSS and HTML

Shared classes and CSS custom properties reduce duplicated component styling.

The reusable project dialog reduces repeated HTML markup.

### 19.9 Request Timeouts

Timeout handling improves perceived reliability by preventing indefinitely pending loading states.

Timeouts are primarily a responsiveness and recovery mechanism rather than a direct improvement to initial page-loading speed.

### 19.10 Performance Results

| Lighthouse Category | Desktop | Mobile |
|---|---:|---:|
| Performance | 100 | 100 |
| Accessibility | 100 | 100 |
| Best Practices | 96 | 96 |
| SEO | 100 | 100 |

The recorded results indicate strong performance in the evaluated local development environment.

---

## 20. Search Engine Optimization

### 20.1 Metadata

Assignment 4 expands the document metadata.

The page includes:

- A descriptive document title.
- Character encoding configuration.
- Responsive viewport configuration.
- A descriptive meta description.
- Author metadata.
- Theme color metadata.

### 20.2 Meta Description

```html
<meta name="description"
      content="Personal portfolio of Lama Alothman, a Software Engineering student at KFUPM, showcasing academic projects, technical skills, and GitHub repositories.">
```

The description summarizes the application content and purpose.

### 20.3 Semantic Content

The application uses organized headings, semantic sections, descriptive links, and alternative text.

The main portfolio content is directly present in the HTML document.

The GitHub repository information and project dialog details are populated dynamically through JavaScript.

### 20.4 Public Deployment

GitHub Pages provides a publicly accessible HTTPS address.

Public accessibility allows the portfolio to be shared directly without requiring a local development environment.

### 20.5 SEO Evaluation

The recorded Lighthouse SEO score improved from 91 in Assignment 3 to 100 in Assignment 4.

This represents the automated SEO checks included in the recorded Lighthouse evaluations rather than a guarantee of search engine ranking.

---

## 21. Security and Privacy

### 21.1 Security Scope

The portfolio is a public client-side application.

It does not include authenticated accounts, privileged user roles, or a custom database.

The main security considerations involve external requests, dynamic content rendering, user-provided contact information, and public source code.

### 21.2 Safe DOM Rendering

Repository descriptions and project information are inserted using `textContent`.

```javascript
desc.textContent =
    description || "No description available.";
```

This prevents the assigned text from being interpreted as executable HTML.

Dynamic list items are created using `document.createElement()`.

The implementation avoids using `innerHTML` to render repository descriptions or project detail list content.

### 21.3 External Links

External links use:

```html
target="_blank"
rel="noopener noreferrer"
```

These attributes reduce risks associated with newly opened browsing contexts and unnecessary referrer sharing.

### 21.4 HTTPS Communication

The deployed application uses GitHub Pages with HTTPS.

GitHub API requests and Formspree submissions also use HTTPS endpoints.

HTTPS protects data in transit but does not eliminate all application or third-party service risks.

### 21.5 Public API Credentials

The GitHub integration retrieves public repository information without embedding a private authentication token.

The Formspree endpoint is a public submission address rather than a private account credential.

No private API key is required in the submitted frontend.

### 21.6 Client-Side Validation

The application validates contact form fields before sending a request.

Client-side validation improves user experience and prevents unnecessary invalid submissions through the normal interface.

However, client-side validation can be bypassed and is not a substitute for service-side validation.

### 21.7 Contact Data Handling

Contact submissions contain the visitor's:

- Name.
- Email address.
- Message.

These values are transmitted to Formspree for processing.

The application does not persist contact message contents in `localStorage` or a custom application database.

The external service's processing and retention behavior depend on its configuration and policies.

### 21.8 Local Storage Privacy

The application stores interface preferences only.

| Stored Data | Purpose |
|---|---|
| Theme | Restores the preferred appearance |
| Category | Restores the selected project category |
| Sorting | Restores the selected project ordering |

These values are not authentication credentials.

### 21.9 Duplicate Request Protection

The submission flag and disabled controls reduce accidental repeated requests during an active submission.

They do not provide server-side idempotency or comprehensive spam protection.

### 21.10 Security Considerations Summary

| Consideration | Current Approach |
|---|---|
| Dynamic text injection | DOM methods and `textContent` |
| External tab interaction | `noopener noreferrer` |
| Data transmission | HTTPS |
| GitHub authentication secrets | No private token embedded |
| Contact validation | Client-side validation |
| Contact data persistence | No custom local message storage |
| Accidental duplicate requests | Submission flag and disabled controls |
| Spam protection | Dependent on external service configuration |

---

## 22. Testing and Verification

### 22.1 Testing Objectives

Testing focuses on verifying that the new Assignment 4 functionality integrates with the existing portfolio without introducing unnecessary regressions.

The evaluation covers:

- Functional behavior.
- Responsive presentation.
- Browser compatibility.
- External service integration.
- Accessibility.
- Performance.
- Search engine optimization.
- Deployment.

### 22.2 Functional Test Specifications

| Test ID | Feature | Test Scenario | Expected Result |
|---|---|---|---|
| FT-01 | Navigation | Select Home, About, Skills, Projects, GitHub, or Contact | Corresponding section is reached |
| FT-02 | Hero Actions | Select View My Projects | Projects section is reached |
| FT-03 | Hero Actions | Select Contact Me | Contact section is reached |
| FT-04 | Technical Skills | Open Skills section | Four skill categories are displayed |
| FT-05 | Theme | Switch between dark and light modes | Interface appearance changes |
| FT-06 | Theme Persistence | Refresh after selecting a theme | Saved theme is restored |
| FT-07 | Search | Enter RouteRepair | Matching project is displayed |
| FT-08 | Search | Enter a nonexistent keyword | Empty-state feedback appears |
| FT-09 | Filtering | Select Development | Development project is displayed |
| FT-10 | Filtering | Select UI/UX Design | StudyVerse is displayed |
| FT-11 | Combined Filtering | Select Development and search for StudyVerse | No matching project is displayed |
| FT-12 | Sorting | Select Name: A to Z | Projects are ordered alphabetically |
| FT-13 | Sorting | Select Name: Z to A | Projects are ordered in reverse |
| FT-14 | Default Sorting | Select Default Order | Original project order returns |
| FT-15 | Preference Persistence | Change category and sorting, then refresh | Saved preferences are restored |
| FT-16 | Clear Search | Select Clear Search | Search and category are reset |
| FT-17 | Project Details | Open RouteRepair details | Correct title, image, and information appear |
| FT-18 | Project Details | Open StudyVerse details | Previous dialog content is replaced |
| FT-19 | Dialog Close | Select the close button | Dialog closes |
| FT-20 | Dialog Keyboard | Press Escape | Dialog closes |
| FT-21 | GitHub API | Load the application online | Repository information is retrieved |
| FT-22 | GitHub Insights | Receive eligible repository data | Statistics are displayed |
| FT-23 | Language Distribution | Process repositories with language values | Correct percentages are generated |
| FT-24 | GitHub Failure | Interrupt repository loading | Error feedback and Retry appear |
| FT-25 | GitHub Retry | Restore connection and select Retry | Repository loading is attempted again |
| FT-26 | Name Validation | Enter a one-character name | Name validation error appears |
| FT-27 | Email Validation | Enter an invalid email format | Email validation error appears |
| FT-28 | Message Validation | Enter an empty or whitespace-only message | Message validation error appears |
| FT-29 | Invalid Submission | Submit invalid fields | Request is prevented and errors appear |
| FT-30 | Valid Submission | Submit valid contact information | Formspree request is initiated |
| FT-31 | Submission State | Submit valid information | Sending state appears while pending |
| FT-32 | Duplicate Submission | Attempt repeated submission while pending | Additional simultaneous submission is prevented |
| FT-33 | Successful Submission | Receive successful HTTP response | Confirmation appears and form resets |
| FT-34 | Failed Submission | Simulate unsuccessful request | Error appears and input is preserved |
| FT-35 | Contact Timeout | Request exceeds configured timeout | Delivery uncertainty feedback appears |
| FT-36 | Responsive Layout | Resize to narrower viewport | Content adapts to available width |
| FT-37 | Public Deployment | Open GitHub Pages URL | Published portfolio is accessible |

The test specifications describe expected application behavior.

Recorded execution results and available evidence are maintained separately in the Testing Report.

### 22.3 JavaScript Syntax Verification

The JavaScript file was reviewed during the final code review stage.

The following command is used to check JavaScript syntax:

```bash
node --check js/script.js
```

Syntax checking identifies parsing errors but does not verify browser interactions or external service behavior.

### 22.4 Git Verification

Git status and history were inspected during development.

```bash
git status --short
git log --oneline
```

The clean working-tree state was confirmed before creating the development review archive.

### 22.5 Browser-Based Evaluation

The application was evaluated using:

| Environment | Evaluation Type |
|---|---|
| Google Chrome | Development and browser-based evaluation |
| Safari | Manual compatibility testing |
| Chrome Lighthouse Desktop | Automated desktop audit |
| Chrome Lighthouse Mobile | Automated mobile simulation |

Mobile Lighthouse evaluation uses an emulated mobile environment rather than establishing compatibility with every physical mobile device.

### 22.6 Lighthouse Results

The following results were recorded using Chrome Lighthouse in the local development environment.

| Category | Assignment 3 Mobile | Assignment 4 Desktop | Assignment 4 Mobile |
|---|---:|---:|---:|
| Performance | 97 | 100 | 100 |
| Accessibility | 96 | 100 | 100 |
| Best Practices | 96 | 96 | 96 |
| SEO | 91 | 100 | 100 |

#### Desktop Lighthouse Evidence

![Desktop Lighthouse Results](screenshots/lighthouse-desktop.png)

#### Mobile Lighthouse Evidence

![Mobile Lighthouse Results](screenshots/lighthouse-mobile.png)

### 22.7 Comparative Evaluation

| Category | Recorded Mobile Score Change |
|---|---:|
| Performance | +3 |
| Accessibility | +4 |
| Best Practices | 0 |
| SEO | +9 |

The arithmetic mean of the four recorded Assignment 3 scores is 95.

The arithmetic mean of the four recorded Assignment 4 scores is 99.

These means summarize the recorded categories and are not separate official Lighthouse overall scores.

### 22.8 Development Environment Observations

An earlier Lighthouse evaluation performed while the URL contained the Contact section fragment produced a Performance score of 89.

Subsequent evaluations of the main document URL produced Performance scores of 100.

Browser console messages involving local development WebSocket connections and browser storage were also observed.

The available messages suggested possible development-environment or browser-related causes. Their complete elimination was not independently established.

These observations demonstrate the importance of considering test conditions when interpreting browser-based quality measurements.

### 22.9 Testing Limitations

Lighthouse scores may vary depending on:

- Browser configuration.
- Device capabilities.
- Network conditions.
- External API response times.
- Browser extensions.
- Audit settings.
- Initial page position.

The recorded audits represent specific development-environment measurements rather than a controlled benchmark across all environments.

Additional manual and automated testing would be required for broader production assurance.

### 22.10 Supporting Testing Documentation

Detailed test records, available screenshots, browser compatibility observations, and verification limitations are documented in:

[Testing Report](testing-report.md)

---

## 23. Deployment and Production Environment

### 23.1 Hosting Platform

The application is deployed using GitHub Pages.

GitHub Pages is appropriate because the portfolio consists of static HTML, CSS, JavaScript, and image files.

The external services provide dynamic functionality without requiring a custom server process.

### 23.2 Deployment Configuration

| Configuration | Value |
|---|---|
| Repository | `202366050-lamaAlothman-assignment4` |
| Hosting Platform | GitHub Pages |
| Deployment Source | Deploy from a branch |
| Publishing Branch | `main` |
| Publishing Directory | `/ (root)` |
| HTTPS | Enabled |
| Build Dependencies | None required by the application |
| Custom Backend | None |

### 23.3 Deployment Flow

```mermaid
flowchart LR
    A[Local Source Code] --> B[Git Commit]
    B --> C[Push to GitHub main]
    C --> D[GitHub Pages Deployment]
    D --> E[Public HTTPS Website]
    E --> F[Visitor Browser]
    F --> G[GitHub REST API]
    F --> H[Formspree]
```

### 23.4 Published Application

The portfolio is accessible at:

https://5cvi9.github.io/202366050-lamaAlothman-assignment4/

### 23.5 Relative Resource Paths

The application uses relative paths for local stylesheets, JavaScript files, and images.

Examples include:

```html
<link rel="stylesheet" href="css/styles.css">
<link rel="stylesheet" href="css/components.css">
<link rel="stylesheet" href="css/responsive.css">
<script src="js/script.js"></script>
```

Relative paths allow the application to operate within the GitHub Pages repository subdirectory.

### 23.6 Production Dependencies

The deployed application depends on:

- A modern browser.
- GitHub Pages availability.
- Internet access for external requests.
- GitHub REST API availability.
- Formspree availability and valid configuration.

Static portfolio content does not require a successful GitHub API request to be displayed.

### 23.7 Local Development

The application can be run locally using Visual Studio Code Live Server.

Alternatively, a Python HTTP server can serve the project files.

```bash
python3 -m http.server 8000
```

The local application is then accessible at:

```text
http://localhost:8000/
```

No npm installation or application build process is required.

### 23.8 Deployment Maintenance

Updates are committed and pushed to the configured publishing branch.

GitHub Pages subsequently publishes the updated files through its deployment process.

Deployment status can be inspected through the repository's Pages settings and Actions history.

---

## 24. Innovation and Creative Implementation

### 24.1 Innovation Overview

The final application extends the conventional portfolio structure through meaningful interactive and data-driven features.

Innovation is demonstrated through implementation choices rather than unnecessary architectural complexity.

### 24.2 Reusable Project Details

The project details feature uses a shared native dialog and structured JavaScript project data.

This provides:

- Dynamic project exploration.
- Reusable rendering logic.
- Reduced markup duplication.
- Native modal behavior.
- Straightforward future extension.

### 24.3 Dynamic GitHub Analytics

The GitHub Insights Dashboard transforms raw repository metadata into understandable numerical and visual information.

The implementation demonstrates:

- Numerical aggregation.
- Frequency counting.
- Percentage calculation.
- Dynamic DOM generation.
- Lightweight visualization.
- API response reuse.

No external charting library is required.

### 24.4 Functional Static-Site Communication

Formspree integration enables actual message submission without introducing a custom backend.

The feature combines:

- Existing validation logic.
- Asynchronous HTTP communication.
- Loading-state management.
- Request cancellation.
- Duplicate submission prevention.
- User-friendly failure recovery.

### 24.5 Resource Reuse

Several existing resources are reused throughout the application.

| Reused Resource | Benefit |
|---|---|
| Existing GitHub API response | Avoids additional dashboard requests |
| Existing validation functions | Reduces duplicated validation logic |
| Shared project dialog | Avoids repeated modal markup |
| Existing project card elements | Preserves interactions during sorting |
| Shared technology tag styles | Maintains component consistency |
| CSS custom properties | Supports consistent themes |
| Existing portfolio structure | Preserves working functionality |

These choices demonstrate practical problem-solving and maintainable implementation.

---

## 25. Technical Challenges and Solutions

### 25.1 Preserving Existing Functionality

**Challenge:** Adding new functionality without disrupting features developed in previous assignments.

**Solution:** The application was extended incrementally. Existing search, filtering, sorting, theme management, and validation functions were retained wherever possible.

**Status:** Implemented.

### 25.2 Reusable Project Details

**Challenge:** Displaying detailed information for multiple projects without duplicating dialog markup.

**Solution:** A JavaScript object stores project information, and a shared native HTML dialog is populated dynamically.

**Status:** Implemented.

### 25.3 HTML and JavaScript Separation

**Challenge:** During implementation, dialog HTML was temporarily placed inside the JavaScript file, resulting in an editor parsing error.

An additional integration issue involved incomplete dialog markup and duplicated document closing tags.

**Solution:** The complete dialog structure was placed in `index.html`, duplicate closing tags were removed, and `script.js` was restricted to application logic.

**Status:** Resolved.

### 25.4 Preventing Repeated Dialog Content

**Challenge:** Opening different projects could accumulate previously rendered feature and technology list items.

**Solution:** The reusable list rendering function clears existing children using `replaceChildren()` before adding the selected project's values.

**Status:** Implemented.

### 25.5 Accurate GitHub Statistics

**Challenge:** Calculating statistics only from the six displayed repository cards would provide an unnecessarily restricted summary.

**Solution:** Statistics are calculated from the complete retrieved eligible repository collection before the display limit is applied.

**Status:** Implemented.

### 25.6 Missing Primary Language Information

**Challenge:** Some repositories do not contain a primary language value.

**Solution:** These repositories remain included in the overall repository count but are excluded from the language distribution denominator.

**Status:** Implemented.

### 25.7 Additional API Request Overhead

**Challenge:** Adding repository analytics could introduce unnecessary external requests.

**Solution:** The dashboard reuses the existing repository API response.

**Status:** Implemented.

### 25.8 Actual Contact Message Submission

**Challenge:** The previous contact form provided demonstration feedback but did not send messages.

**Solution:** Formspree was integrated through asynchronous HTTP POST requests.

**Status:** Implemented.

### 25.9 FormData and Disabled Inputs

**Challenge:** Disabling inputs before constructing the request body could exclude their values from the submitted form data.

**Solution:** `FormData` is constructed before the input controls are disabled.

**Status:** Implemented.

### 25.10 Duplicate Contact Requests

**Challenge:** Repeated submission actions could initiate multiple simultaneous requests.

**Solution:** The application uses an `isSubmitting` flag and disabled form controls during the request.

**Status:** Implemented for the active page session.

### 25.11 Request Failure Recovery

**Challenge:** A failed submission could leave the form disabled or cause users to lose their entered message.

**Solution:** Input values are preserved in the failure path, while a `finally` block restores the controls.

**Status:** Implemented.

### 25.12 Timeout Delivery Uncertainty

**Challenge:** A timed-out contact request does not necessarily establish whether the external service received the message.

**Solution:** The application displays feedback explaining that delivery could not be confirmed.

**Status:** Addressed through accurate user feedback.

### 25.13 Responsive Navigation

**Challenge:** Adding another navigation item increased the horizontal space required by the navigation bar.

**Solution:** Responsive rules were extended to support wrapped navigation and stacked layouts.

**Status:** Implemented.

### 25.14 Accessibility Improvements

**Challenge:** New interactive components required consistent focus behavior, accessible feedback, and appropriate visual contrast.

**Solution:** Native dialog behavior, accessible labels, focus indicators, improved contrast, and reduced-motion support were incorporated.

**Status:** Implemented.

### 25.15 Development Environment Testing

**Challenge:** Lighthouse results varied between evaluations, and browser console messages appeared during local development.

**Solution:** The main document URL was evaluated separately from the Contact section fragment, and desktop and mobile Lighthouse results were recorded.

**Status:** Quality scores recorded; complete clean-console verification remains outside the established evidence.

### 25.16 Unresolved and Deferred Challenges

| Challenge | Current Status | Future Direction |
|---|---|---|
| GitHub pagination | Not implemented | Retrieve additional API result pages |
| Offline repository access | Not implemented | Introduce controlled caching |
| Comprehensive storage exception handling | Limited | Add storage access fallbacks |
| Automated regression testing | Not implemented | Add unit and browser automation tests |
| Comprehensive browser coverage | Limited | Expand browser and physical-device testing |
| Server-side message idempotency | Not implemented | Use service-supported request deduplication |
| Advanced contact spam protection | Dependent on external service | Review service configuration and protection options |
| Complete console verification | Not established | Repeat testing in an isolated browser environment |

---

## 26. Technical Design Decisions

### 26.1 Technology Stack

**Decision:** Retain HTML5, CSS3, and vanilla JavaScript.

**Rationale:** The application is sufficiently small to implement directly using native browser technologies.

**Trade-off:** Larger future applications may benefit from more formal component and module organization.

### 26.2 CSS Organization

**Decision:** Maintain three stylesheets.

**Rationale:** Separating global design, reusable components, and responsive behavior improves readability.

**Trade-off:** Additional stylesheets introduce more individual resource requests than a bundled stylesheet.

### 26.3 JavaScript Organization

**Decision:** Retain one logically organized JavaScript file.

**Rationale:** Existing functionality can be maintained through clear sections and reusable functions without introducing a build process.

**Trade-off:** Continued application growth may eventually justify separate JavaScript modules.

### 26.4 Native HTML Dialog

**Decision:** Use the native HTML `dialog` element.

**Rationale:** Native modal behavior reduces the need for a custom modal implementation.

**Trade-off:** Older browsers without native dialog support would require a fallback.

### 26.5 Project Data Representation

**Decision:** Store detailed project information in a JavaScript object.

**Rationale:** Structured project data can be retrieved through identifiers and rendered using shared functions.

**Trade-off:** Updating project content requires editing frontend source code.

### 26.6 Browser Storage

**Decision:** Use `localStorage` for interface preferences.

**Rationale:** Theme and project exploration preferences do not require accounts or server-side persistence.

**Trade-off:** Preferences are browser-specific and are not synchronized across devices.

### 26.7 GitHub API Integration

**Decision:** Retrieve public repository data directly from GitHub.

**Rationale:** The API provides meaningful dynamic portfolio content without maintaining a custom repository database.

**Trade-off:** The feature depends on external availability and unauthenticated API limits.

### 26.8 GitHub Insights

**Decision:** Calculate insights from the existing repository response.

**Rationale:** The required metadata is already available.

**Trade-off:** Statistics are limited to the retrieved repository collection and primary language values.

### 26.9 Native Data Visualization

**Decision:** Generate language bars using HTML, CSS, and JavaScript.

**Rationale:** The visualization is simple enough to implement without a charting library.

**Trade-off:** More complex analytical visualizations may require additional visualization components.

### 26.10 Formspree

**Decision:** Use an external form delivery service.

**Rationale:** Actual message submission can be supported without introducing a custom backend.

**Trade-off:** Submission reliability and service-side processing depend on Formspree.

### 26.11 GitHub Pages

**Decision:** Deploy using GitHub Pages.

**Rationale:** The application consists of static files and does not require server-side execution.

**Trade-off:** GitHub Pages does not provide a custom application backend or database.

### 26.12 Focused Feature Scope

**Decision:** Preserve the two existing selected academic projects instead of introducing unnecessary project categories.

**Rationale:** The final assignment prioritizes meaningful functional improvements, professional quality, documentation, and deployment.

**Trade-off:** Additional completed projects can be included in future portfolio updates.

---

## 27. Known Limitations

### 27.1 GitHub API Limitations

- The application retrieves up to 100 repositories in one response.
- Additional API result pages are not retrieved.
- Forked repositories are excluded.
- Only six repository cards are displayed.
- Unauthenticated requests are subject to GitHub API limits.
- Repository loading requires internet connectivity.
- HTTP 403 and 429 responses use simplified request-limiting classification.

### 27.2 Insights Limitations

- Statistics represent retrieved eligible repositories rather than every possible repository.
- Private repositories are not included.
- Primary language values do not measure actual source-code composition.
- Repositories without language information are excluded from language percentages.
- Independently rounded percentages may not total exactly 100%.

### 27.3 Contact Form Limitations

- Message submission depends on Formspree availability and configuration.
- A successful HTTP response does not independently verify final email delivery.
- Client-side validation can be bypassed.
- The application does not include a custom message management interface.
- Timeout failures may leave delivery status uncertain.
- Duplicate prevention applies to active submission state rather than all possible repeated requests.
- Detailed service-specific error responses are not individually rendered.

### 27.4 State Management Limitations

- Preferences are specific to the browser and website origin.
- Preferences are not synchronized between devices.
- Clearing browser storage removes saved preferences.
- Restricted browser storage may affect application initialization or persistence.
- Search keywords and open dialog state are not persisted.

### 27.5 Content Management Limitations

- Selected project content is maintained directly in the frontend.
- Project search matches titles and descriptions rather than all project metadata.
- Adding new projects requires source code updates.
- The application does not include an administrative content management interface.

### 27.6 Compatibility and Testing Limitations

- Browser evaluation is limited to the recorded environments.
- Mobile Lighthouse uses device simulation.
- Comprehensive physical-device testing is not established.
- Automated end-to-end regression tests are not included.
- Automated accessibility scores do not establish complete accessibility compliance.

### 27.7 Architectural Limitations

- No custom backend server is included.
- No custom application database is included.
- No authentication or authorization system is implemented.
- External dynamic functionality depends on third-party services.

---

## 28. Future Technical Improvements

### 28.1 Short-Term Improvements

| Improvement | Expected Benefit |
|---|---|
| Additional project case studies | Expands professional portfolio content |
| Downloadable resume | Improves access to professional information |
| Additional browser testing | Increases compatibility coverage |
| Storage exception handling | Improves resilience when browser storage is unavailable |
| Expanded contact error feedback | Provides more specific submission recovery guidance |
| Production Lighthouse evaluation | Measures the deployed application environment |

### 28.2 Medium-Term Improvements

| Improvement | Expected Benefit |
|---|---|
| GitHub API pagination | Supports larger repository collections |
| Controlled repository caching | Reduces repeated requests and improves temporary failure recovery |
| JavaScript modules | Improves organization as application complexity increases |
| Dedicated project data module | Separates content from rendering logic |
| Automated functional testing | Supports repeatable regression verification |
| Expanded accessibility testing | Evaluates additional keyboard and assistive-technology interactions |

### 28.3 Long-Term Improvements

Potential future extensions include:

- A more comprehensive professional project portfolio.
- Additional repository activity visualizations.
- Improved content management.
- Expanded contact monitoring and spam protection.
- Broader production performance monitoring.
- A custom backend if future application requirements justify it.

These improvements are not part of the current implementation.

---

## 29. Requirements Traceability

The following table connects Assignment 4 requirements with the application implementation and supporting documentation.

| Assignment Requirement | Implementation | Supporting Evidence |
|---|---|---|
| Public GitHub repository | Assignment-specific repository | Repository URL |
| Clear project structure | Organized source and documentation files | Project directory |
| Meaningful commit history | Incremental feature-specific commits | Git history |
| Complete application | Integrated portfolio sections and functional interactions | Live website |
| Professional quality | Consistent visual design and reusable components | Application screenshots |
| Responsive design | Grid, Flexbox, and media queries | CSS implementation and browser evaluation |
| Error handling | Validation, loading states, timeouts, and retry | JavaScript implementation |
| Performance optimization | Lazy loading, DOM optimization, and API reuse | Lighthouse results |
| Browser compatibility | Chrome and Safari evaluation | Testing Report |
| Creative functionality | Project details dialog and GitHub Insights | Feature screenshots |
| Public deployment | GitHub Pages with HTTPS | Published website |
| Technical documentation | Detailed architecture and implementation explanations | This document |
| User experience documentation | Application usage instructions | User Guide |
| Setup instructions | Local and public access procedures | README |
| Testing documentation | Test specifications and recorded evaluation evidence | Testing Report |
| AI integration | AI-assisted planning, implementation, debugging, and review | AI Usage Report |
| AI declaration | Required academic integrity declaration | AI Usage Report |
| AI evidence | Complete conversations and intermediate artifacts | Separate evidence submission |
| Professional presentation | Technical demonstration and visual materials | Presentation deliverables |

---

## 30. Development Workflow and Version Control

### 30.1 Incremental Workflow

The application was developed through the following stages:

1. Initialize Assignment 4 using the completed Assignment 3 portfolio.
2. Enhance the Home section.
3. Introduce the Technical Skills section.
4. Implement interactive project details.
5. Extend GitHub integration with repository insights.
6. Integrate functional contact submission.
7. Improve accessibility, responsiveness, SEO, and error handling.
8. Evaluate application quality.
9. Deploy the application.
10. Prepare documentation and presentation materials.

### 30.2 Core Implementation Commits

| Commit Hash | Description |
|---|---|
| `1dd97aa` | Initial repository commit |
| `d88d43d` | Initialize Assignment 4 from Assignment 3 |
| `26794e6` | Enhance hero section with responsive navigation buttons |
| `94e66af` | Add responsive technical skills section |
| `1a672d2` | Implement interactive project details dialog |
| `e075b0b` | Add dynamic GitHub Insights Dashboard |
| `765ed11` | Integrate functional contact form with Formspree |
| `1b5be76` | Improve accessibility, responsive layout, SEO, and error handling |

This table records the core implementation history through the final planned code quality improvements.

The repository's Git history contains the subsequent documentation and submission-related changes.

### 30.3 Commit Organization

Feature-specific commits provide:

- Traceability of implementation changes.
- Separation of development responsibilities.
- Easier code review.
- Clearer identification of introduced functionality.
- Support for incremental testing and maintenance.

### 30.4 AI Attribution

AI-assisted implementation commits include the attribution:

```text
Assisted-by: ChatGPT (GPT-6.2)
```

The Git history supports the development record but does not replace the required AI conversation and intermediate artifact evidence.

---

## 31. AI-Assisted Development

### 31.1 AI Tool

ChatGPT (GPT-6.2) was used as an AI-assisted development tool during Assignment 4.

AI assistance supported the development process rather than operating as an AI service within the deployed portfolio.

### 31.2 Technical Use Cases

AI assistance contributed to:

- Requirements analysis.
- Development planning.
- HTML and CSS implementation suggestions.
- Native dialog implementation.
- JavaScript data modeling.
- GitHub repository aggregation.
- Language percentage calculation.
- Dynamic visualization.
- Asynchronous Formspree integration.
- Error handling and request state management.
- Code review and debugging.
- Responsive design and accessibility improvements.
- Lighthouse results interpretation.
- Deployment guidance.
- Technical documentation preparation.

### 31.3 Responsible Development Decisions

Suggested functionality was evaluated against the existing application and assignment requirements.

Additional project cards and a Cloud Computing category were considered but excluded to maintain a focused development scope.

Implementation issues were reviewed and corrected during integration, including the placement and structure of the project details dialog.

The development process used incremental changes rather than replacing the entire existing application.

### 31.4 Technical Learning Areas

The development process provided practical experience with:

- Native HTML dialog functionality.
- Reusable JavaScript rendering.
- Structured project metadata.
- Data attributes.
- JavaScript `Map`.
- Numerical aggregation using `reduce()`.
- Percentage-based data visualization.
- Asynchronous HTTP requests.
- FormData construction.
- Request cancellation.
- Submission state management.
- External service integration.
- Responsive design.
- Accessibility evaluation.
- Public deployment.

### 31.5 AI Documentation and Evidence

Detailed AI use cases, benefits, challenges, learning outcomes, modifications, usage logs, and the required declaration are documented in:

[AI Usage Report](ai-usage-report.md)

Complete AI conversations and intermediate artifacts are maintained separately for the required Blackboard evidence submission.

---

## 32. Conclusion

Assignment 4 completes the incremental development of the Personal Portfolio Web Application created throughout SWE 363 — Web Engineering.

The final application combines semantic HTML, responsive CSS, event-driven JavaScript, persistent user preferences, dynamic repository retrieval, analytical data processing, accessible project interactions, and functional contact submission.

The existing portfolio foundation was preserved while introducing meaningful improvements in functionality, usability, accessibility, maintainability, and deployment.

The reusable project details dialog demonstrates structured data management and dynamic DOM rendering.

The GitHub Insights Dashboard demonstrates the transformation of external API data into understandable statistics and visual information.

The Formspree integration demonstrates asynchronous communication and functional message submission within a static website architecture.

The application achieved recorded Lighthouse scores of 100 for Performance, Accessibility, and SEO, and 96 for Best Practices in both desktop and mobile local evaluations.

The public GitHub Pages deployment makes the portfolio accessible without requiring a local development environment.

Overall, the project demonstrates the practical integration of web engineering concepts into a complete personal web application while maintaining a lightweight architecture and a foundation for future professional development.

---

## 33. References and Supporting Documentation

### 33.1 Technical References

| Resource | Purpose |
|---|---|
| [MDN — HTML](https://developer.mozilla.org/en-US/docs/Web/HTML) | Semantic HTML and native browser elements |
| [MDN — CSS](https://developer.mozilla.org/en-US/docs/Web/CSS) | Styling, responsive layouts, and CSS properties |
| [MDN — JavaScript](https://developer.mozilla.org/en-US/docs/Web/JavaScript) | JavaScript language concepts |
| [MDN — Fetch API](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API) | Asynchronous HTTP communication |
| [MDN — FormData](https://developer.mozilla.org/en-US/docs/Web/API/FormData) | Form submission data preparation |
| [MDN — AbortController](https://developer.mozilla.org/en-US/docs/Web/API/AbortController) | Request cancellation |
| [MDN — localStorage](https://developer.mozilla.org/en-US/docs/Web/API/Window/localStorage) | Browser preference persistence |
| [MDN — HTML Dialog](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/dialog) | Native modal dialog behavior |
| [GitHub REST API Documentation](https://docs.github.com/en/rest/repos/repos) | Repository API integration |
| [GitHub Pages Documentation](https://docs.github.com/en/pages) | Static website deployment |
| [Formspree Documentation](https://help.formspree.io/) | External form submission |
| [Chrome Lighthouse Documentation](https://developer.chrome.com/docs/lighthouse/) | Automated application quality evaluation |

### 33.2 Project Documentation

| Document | Description |
|---|---|
| [README](../README.md) | Project overview, setup, usage, and deployment |
| [User Guide](user-guide.md) | Visitor-oriented application instructions |
| [Testing Report](testing-report.md) | Test procedures, recorded results, and verification evidence |
| [AI Usage Report](ai-usage-report.md) | AI assistance, usage log, learning outcomes, and declaration |
| [Screenshots](screenshots/) | Application previews and Lighthouse evidence |

### 33.3 Application Resources

- [Live Portfolio](https://5cvi9.github.io/202366050-lamaAlothman-assignment4/)
- [Source Code Repository](https://github.com/5cvi9/202366050-lamaAlothman-assignment4)
- [GitHub Profile](https://github.com/5cvi9)

---

**End of Technical Documentation**

SWE 363 — Web Engineering  
Assignment 4 — Personal Web Application  
Lama Alothman — 202366050
