# 202366050-lamaAlothman-assignment4
# Personal Portfolio Web Application — Assignment 4

**Course:** SWE 363 — Web Engineering  
**Assignment:** 4 — Personal Web Application  
**Student Name:** Lama Alothman  
**Student ID:** 202366050  
**University:** King Fahd University of Petroleum and Minerals (KFUPM)

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Live Application](#2-live-application)
3. [Project Objectives](#3-project-objectives)
4. [Project Evolution](#4-project-evolution)
5. [Application Features](#5-application-features)
6. [Innovation and Creative Implementation](#6-innovation-and-creative-implementation)
7. [Technologies Used](#7-technologies-used)
8. [System Architecture](#8-system-architecture)
9. [Project Structure](#9-project-structure)
10. [Installation and Setup](#10-installation-and-setup)
11. [Application Usage Guide](#11-application-usage-guide)
12. [Technical Implementation](#12-technical-implementation)
13. [External Services and API Integration](#13-external-services-and-api-integration)
14. [User Experience and Responsive Design](#14-user-experience-and-responsive-design)
15. [Accessibility](#15-accessibility)
16. [Performance and Code Quality](#16-performance-and-code-quality)
17. [Search Engine Optimization](#17-search-engine-optimization)
18. [Testing and Verification](#18-testing-and-verification)
19. [Deployment](#19-deployment)
20. [Technical Challenges and Solutions](#20-technical-challenges-and-solutions)
21. [Design Decisions](#21-design-decisions)
22. [Known Limitations](#22-known-limitations)
23. [Future Improvements](#23-future-improvements)
24. [AI Integration and Responsible Use](#24-ai-integration-and-responsible-use)
25. [Development Workflow and Version Control](#25-development-workflow-and-version-control)
26. [Assignment Requirements Coverage](#26-assignment-requirements-coverage)
27. [Documentation](#27-documentation)
28. [Presentation](#28-presentation)
29. [Author](#29-author)

---

## 1. Project Overview

This project represents the final stage of developing my personal portfolio web application throughout the SWE 363 Web Engineering course.

The application serves as a professional digital portfolio that introduces me as a Software Engineering student at KFUPM, presents my technical skills and selected academic projects, provides dynamically retrieved GitHub repository information, and enables visitors to contact me through a functional contact form.

The portfolio combines the foundational web development concepts introduced in Assignment 1, interactive functionality developed in Assignment 2, advanced JavaScript and external API integration implemented in Assignment 3, and the professional enhancements introduced in Assignment 4.

Assignment 4 focuses on transforming the existing portfolio into a complete, functional, accessible, responsive, and publicly deployed web application.

The final application includes interactive project details, a dynamic GitHub Insights Dashboard, persistent user preferences, real-time form validation, actual contact message submission, responsive layouts, and improved accessibility and search engine optimization.

The project is implemented using HTML5, CSS3, and vanilla JavaScript without relying on external frontend frameworks, unnecessary dependencies, or a custom backend server.

---

## 2. Live Application

The portfolio is publicly accessible through GitHub Pages.

| Resource | Link |
|---|---|
| Live Website | [Open Portfolio](https://5cvi9.github.io/202366050-lamaAlothman-assignment4/) |
| Source Code | [GitHub Repository](https://github.com/5cvi9/202366050-lamaAlothman-assignment4) |
| GitHub Profile | [5cvi9](https://github.com/5cvi9) |
| LinkedIn Profile | [Lama Alothman](https://www.linkedin.com/in/lama-alothman5) |

The live application can be accessed directly through a modern web browser without installing software or configuring a local development environment.

### 2.1 Dark Mode Preview

![Portfolio Dark Mode](docs/screenshots/home-dark.png)

### 2.2 Light Mode Preview

![Portfolio Light Mode](docs/screenshots/home-light.png)

---

## 3. Project Objectives

The main objectives of this project are to:

- Develop a complete and professional personal portfolio web application.
- Demonstrate the practical application of HTML, CSS, and JavaScript.
- Present academic projects and technical skills through an organized interface.
- Implement interactive features that improve content exploration.
- Integrate external services to provide meaningful dynamic functionality.
- Apply asynchronous programming and API response processing.
- Implement persistent application preferences using browser storage.
- Provide accessible, responsive, and user-friendly interactions.
- Handle validation errors, network failures, and unavailable external services gracefully.
- Maintain clean, readable, and extensible source code.
- Deploy the application to a publicly accessible hosting platform.
- Document the technical implementation, development decisions, testing procedures, and AI-assisted development process.

The overall goal is to deliver a portfolio that demonstrates both technical knowledge and the ability to develop a practical web application incrementally.

---

## 4. Project Evolution

The portfolio was developed across four assignments, with each assignment extending the previous implementation.

| Assignment | Development Focus | Main Features |
|---|---|---|
| Assignment 1 | Portfolio Foundation | Semantic HTML, CSS styling, responsive layouts, basic JavaScript interactions, theme switching, and contact form confirmation |
| Assignment 2 | Interactive Web Application | Category filtering, live project search, real-time validation, empty-state feedback, animations, and modular CSS organization |
| Assignment 3 | Advanced Functionality | GitHub REST API integration, alphabetical sorting, persistent preferences, asynchronous requests, request timeouts, retry functionality, and DOM optimization |
| Assignment 4 | Complete Personal Web Application | Hero navigation, technical skills, interactive project details, GitHub Insights Dashboard, functional contact submission, accessibility improvements, SEO, and public deployment |

### 4.1 Assignment 4 Enhancements

| Feature | Assignment 3 | Assignment 4 |
|---|---|---|
| Hero navigation buttons | Not implemented | Implemented |
| Technical Skills section | Not implemented | Implemented |
| Interactive project details | Static project cards | Dynamic project details dialog |
| GitHub repository integration | Repository cards | Repository cards and analytical dashboard |
| GitHub language statistics | Not implemented | Dynamically calculated |
| Contact form | Demonstration only | Actual message submission |
| Submission loading state | Not implemented | Implemented |
| Duplicate submission prevention | Not implemented | Implemented |
| Contact request timeout | Not implemented | 15-second timeout |
| Responsive navigation | Existing implementation | Enhanced |
| Reduced-motion support | Limited | Extended |
| Image loading | Standard loading | Lazy loading for selected project images |
| SEO metadata | Basic | Expanded |
| Public deployment | Local development baseline | GitHub Pages deployment |

The existing portfolio was extended rather than rebuilt from scratch. This approach preserved working functionality, maintained a consistent visual identity, and supported incremental development.

---

## 5. Application Features

### 5.1 Home Section

The Home section introduces the portfolio owner and provides an overview of academic background and professional interests.

It includes:

- Name and academic specialization.
- A brief professional introduction.
- Direct navigation buttons.
- GitHub and LinkedIn profile links.
- Responsive typography and layout.
- Consistent dark and light theme styling.

Two call-to-action buttons provide direct access to important sections:

| Button | Function |
|---|---|
| View My Projects | Navigates to the Projects section |
| Contact Me | Navigates to the Contact section |

These buttons improve navigation efficiency and allow visitors to access relevant content immediately.

### 5.2 About Section

The About section provides a concise personal introduction describing my academic background, interests, and motivation for developing practical software solutions.

The content focuses on software engineering, cloud computing, software development, and learning through academic projects.

### 5.3 Technical Skills Section

The Technical Skills section organizes technologies and development tools into four categories.

| Category | Skills and Technologies |
|---|---|
| Programming Languages | Java, JavaScript, Python |
| Web Development | HTML5, CSS3, React, Node.js, Express.js, REST APIs |
| Cloud and Databases | Docker, MongoDB, Distributed Systems |
| Tools and Practices | Git, GitHub, Visual Studio Code, Figma, Agile |

The section uses responsive skill cards and reusable technology tags to present information clearly without relying on subjective proficiency percentages.

#### Dark Mode

![Technical Skills Dark Mode](docs/screenshots/technical-skills.png)

#### Light Mode

![Technical Skills Light Mode](docs/screenshots/technical-skills-light.png)

### 5.4 Selected Academic Projects

The Projects section presents selected academic work through structured project cards.

| Project | Category | Course | Technologies and Tools |
|---|---|---|---|
| RouteRepair | Development | ICS 343 | React, Vite, TypeScript, Tailwind CSS |
| KFUPM StudyVerse | UI/UX Design | SWE 206 | Figma, UI/UX Design |

#### RouteRepair

RouteRepair is an interactive educational game designed to help students practice networking concepts through troubleshooting missions involving routing, subnetting, firewalls, and network recovery.

#### KFUPM StudyVerse

KFUPM StudyVerse is a gamified study application designed to encourage students to remain focused, complete study sessions, build a virtual campus, and track academic progress.

The selected projects demonstrate different aspects of software engineering, including application development, networking concepts, interface design, and user experience.

![Selected Projects](docs/screenshots/project-section.png)

### 5.5 Live Project Search

Visitors can search selected projects by entering a keyword into the search field.

The search functionality:

- Updates results as the user types.
- Performs case-insensitive matching.
- Removes unnecessary leading and trailing whitespace.
- Searches project titles and descriptions.
- Works together with the selected category filter.
- Updates results without reloading the page.

### 5.6 Category Filtering

The Projects section provides three category options:

- All Projects
- Development
- UI/UX Design

Project cards contain category information through HTML `data-category` attributes.

JavaScript compares the selected category with each project card and updates its visibility dynamically.

The active category is visually highlighted and communicated through the `aria-pressed` attribute.

### 5.7 Project Sorting

Visitors can organize the displayed projects using three sorting options:

| Sorting Option | Behavior |
|---|---|
| Default Order | Restores the original project sequence |
| Name: A to Z | Sorts projects alphabetically in ascending order |
| Name: Z to A | Sorts projects alphabetically in descending order |

Sorting operates independently from visibility filtering to avoid unnecessary DOM reordering.

### 5.8 Combined Search, Filtering, and Sorting

Search, category filtering, and sorting can be used together.

A project remains visible only when it satisfies both the selected category and the entered search keyword.

The sorting preference determines the order of the project cards without changing their matching conditions.

![Project Exploration Controls](docs/screenshots/projects.png)

### 5.9 Empty-State Feedback

When no projects match the current search keyword or selected category, the application displays:

> No projects found. Try another keyword or category.

A Clear Search button allows visitors to clear the keyword and restore the All Projects category.

This prevents the interface from displaying an unexplained empty project section.

### 5.10 Interactive Project Details

Each selected project includes a View Details button.

Selecting the button opens a dynamically populated dialog containing:

- Project title.
- Project image.
- Project overview.
- Key features.
- Technologies and tools.
- Course information.

The application uses a single reusable HTML `dialog` element for both projects.

JavaScript retrieves the appropriate project information and updates the dialog content before displaying it.

Visitors can close the dialog using the close button or the Escape key.

![Interactive Project Details](docs/screenshots/project-details.png)

### 5.11 Dark and Light Themes

The application supports two visual themes:

- Dark mode using a navy and teal color palette.
- Light mode using lighter backgrounds and corresponding text colors.

The theme toggle updates the document body's CSS class and stores the selected preference using `localStorage`.

The selected theme is restored when the page is refreshed.

The theme button also updates its icon and accessible label to communicate the available action.

### 5.12 Persistent User Preferences

The application stores selected preferences locally in the browser.

| Preference | Storage Key |
|---|---|
| Theme | `portfolio-theme` |
| Project Category | `portfolio-category` |
| Project Sorting | `portfolio-sort` |

Saved category and sorting preferences are validated against supported options before being restored.

Invalid or missing values are replaced with default settings.

### 5.13 Dynamic GitHub Repositories

The GitHub Repositories section retrieves public repository information directly from the GitHub REST API.

Each repository card displays:

- Repository name.
- Repository description.
- Primary programming language.
- Direct link to the repository.

The application retrieves up to 100 public repositories in a single request, excludes forked repositories, sorts the remaining repositories by their latest update, and displays up to six repository cards.

Missing descriptions and language values are replaced with readable fallback text.

![GitHub Repositories](docs/screenshots/github-repositories.png)

### 5.14 GitHub Insights Dashboard

The GitHub Insights Dashboard transforms repository metadata into dynamically calculated statistics.

| Metric | Description |
|---|---|
| Repositories | Number of retrieved public, non-forked repositories |
| Total Stars | Sum of stars received by the included repositories |
| Languages | Number of distinct primary repository languages |
| Total Forks | Sum of forks received by the included repositories |

The dashboard also displays a language distribution using dynamically generated horizontal bars.

Language percentages are calculated from repositories with available primary language information.

These percentages represent the distribution of repositories by primary language rather than the percentage of source code written in each language.

The dashboard reuses the existing GitHub API response, avoiding additional API requests.

![GitHub Insights Dashboard](docs/screenshots/github-insights.png)

### 5.15 GitHub API Error Handling

The application handles multiple API response conditions.

| Condition | Application Behavior |
|---|---|
| Request in progress | Displays a loading message |
| Successful response | Displays repository cards and insights |
| No eligible repositories | Displays an empty-state message |
| Request timeout | Displays timeout feedback and a retry button |
| HTTP 403 or 429 | Displays temporary request-limiting feedback |
| Other request failures | Displays a connection or loading error |
| Retry selected | Requests repository information again |

The insights dashboard is hidden during loading and unsuccessful requests to prevent outdated statistics from being presented as current information.

### 5.16 Functional Contact Form

The Contact section provides a functional form integrated with Formspree.

Visitors can submit their name, email address, and message directly from the website.

Unlike the demonstration-only form used in earlier assignments, the final implementation sends an actual HTTP POST request to an external form delivery service.

The contact form supports:

- Required field validation.
- Real-time validation.
- Field-specific error messages.
- Accessible validation feedback.
- Asynchronous submission.
- Loading state.
- Duplicate submission prevention.
- Request timeout handling.
- Success and failure feedback.
- Preservation of entered information after failed submissions.
- Automatic form reset after successful submission.

![Contact Section](docs/screenshots/connect-section.png)

### 5.17 Contact Form Submission Feedback

The application provides different feedback depending on the submission result.

| State | Behavior |
|---|---|
| Invalid Input | Highlights invalid fields and displays validation messages |
| Sending | Disables the form controls and displays a loading message |
| Success | Displays confirmation and clears the form |
| Failure | Displays an error and preserves entered information |
| Timeout | Explains that message delivery could not be confirmed |

![Successful Contact Form Submission](docs/screenshots/contact-success.png)

---

## 6. Innovation and Creative Implementation

Assignment 4 introduces several improvements that extend the portfolio beyond a conventional static website.

### 6.1 Reusable Interactive Project Dialog

Instead of creating a separate page or duplicating dialog markup for every project, the application uses a shared native HTML dialog.

Project information is stored in a JavaScript object and selected through custom data attributes.

This approach provides:

- Reusable implementation.
- Reduced markup duplication.
- Dynamic content rendering.
- Improved project exploration.
- Easier future extension.
- Native keyboard interaction.

### 6.2 Dynamic GitHub Data Visualization

The GitHub Insights Dashboard converts external repository metadata into meaningful visual information.

JavaScript performs data aggregation using:

- `reduce()` for numerical totals.
- `Map` for language frequency counting.
- `sort()` for ordering language statistics.
- DOM manipulation for generating visual elements.

The dashboard demonstrates how raw API responses can be transformed into understandable information without requiring a charting library.

### 6.3 Functional Communication on a Static Website

Formspree integration allows the portfolio to support real message submission while remaining compatible with static website hosting.

The implementation demonstrates asynchronous communication, validation, request management, and user feedback without introducing a custom server or database.

### 6.4 Resource-Efficient Development

The application extends existing functionality rather than introducing unnecessary dependencies.

Examples include:

- Reusing the existing GitHub API response.
- Reusing the existing contact validation functions.
- Reusing one dialog for multiple projects.
- Reusing CSS custom properties across themes.
- Preserving the existing search, filtering, and sorting logic.

These decisions improve functionality while maintaining a lightweight and understandable codebase.

---

## 7. Technologies Used

### 7.1 Core Web Technologies

| Technology | Purpose |
|---|---|
| HTML5 | Semantic page structure, forms, navigation, and native dialogs |
| CSS3 | Visual design, themes, responsive layouts, transitions, and component styling |
| Vanilla JavaScript | Event handling, application logic, validation, data processing, and dynamic rendering |

### 7.2 Browser APIs

| API | Purpose |
|---|---|
| DOM API | Selecting, creating, and updating HTML elements |
| Fetch API | Asynchronous HTTP communication |
| Web Storage API | Persistent browser preferences |
| FormData API | Preparing contact form submission data |
| AbortController | Cancelling requests that exceed configured timeouts |
| HTMLDialogElement | Opening and closing interactive project details |

### 7.3 External Services

| Service | Purpose |
|---|---|
| GitHub REST API | Retrieving public repository metadata |
| Formspree | Processing contact form submissions |
| GitHub Pages | Hosting the publicly accessible application |

### 7.4 Development and Testing Tools

| Tool | Purpose |
|---|---|
| Visual Studio Code | Source code development |
| Live Server | Local development server |
| Python HTTP Server | Alternative local development server |
| Git | Version control |
| GitHub | Source code hosting |
| Google Chrome DevTools | Debugging, network inspection, and responsive testing |
| Lighthouse | Automated quality evaluation |
| Safari | Browser compatibility testing |
| ChatGPT (GPT-6.2) | AI-assisted planning, implementation, debugging, review, and documentation |

---

## 8. System Architecture

### 8.1 Architectural Overview

The application follows a client-side architecture in which the browser is responsible for rendering the interface, handling user interactions, processing data, and communicating with external services.

The application is organized into three primary layers.

| Layer | Implementation | Responsibility |
|---|---|---|
| Structure Layer | HTML5 | Defines page content, sections, forms, and interactive elements |
| Presentation Layer | CSS3 | Controls layout, typography, themes, components, and responsive behavior |
| Behavior Layer | JavaScript | Manages application logic, state, validation, API communication, and dynamic content |

### 8.2 Architecture Diagram

```mermaid
flowchart TD
    U[Website Visitor] --> B[Web Browser]
    P[GitHub Pages] -->|Static Website Files| B

    subgraph Frontend[Client-Side Application]
        H[HTML5 Structure]
        C[CSS3 Presentation]
        J[JavaScript Application Logic]
    end

    B --> H
    H --> C
    H --> J

    J <--> L[Browser localStorage]

    J -->|HTTP GET| G[GitHub REST API]
    G -->|Repository Metadata JSON| J

    J -->|HTTP POST| F[Formspree]
    F -->|Submission Response| J
    F --> E[Email Delivery]
```

### 8.3 Architectural Responsibilities

**Browser**

- Renders HTML and CSS.
- Executes JavaScript.
- Handles user interactions.
- Stores user preferences.
- Sends requests to external services.

**GitHub Pages**

- Hosts the static application files.
- Provides a publicly accessible website URL.
- Supports HTTPS access.

**GitHub REST API**

- Provides public repository metadata.
- Supplies information used to generate repository cards and statistics.

**Formspree**

- Receives contact form submissions.
- Processes message delivery.
- Returns submission responses to the application.

**localStorage**

- Stores theme, category, and sorting preferences.
- Restores saved preferences on subsequent page loads.

### 8.4 Application Initialization

When the website loads, JavaScript performs the following operations:

1. Selects the required DOM elements.
2. Initializes contact form validation and submission handlers.
3. Restores the saved theme preference.
4. Updates the theme toggle button.
5. Retrieves saved project category and sorting preferences.
6. Restores project filtering and ordering.
7. Initializes project search and interaction handlers.
8. Requests public GitHub repository information.
9. Calculates repository statistics from the API response.
10. Dynamically renders repository cards and insights.
11. Initializes project details dialog interactions.

No custom backend server, database, or application build process is required.

---

## 9. Project Structure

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
│       ├── connect-section.png
│       ├── contact-success.png
│       ├── github-insights.png
│       ├── github-repositories.png
│       ├── home-dark.png
│       ├── home-light.png
│       ├── lighthouse-desktop.png
│       ├── lighthouse-mobile.png
│       ├── project-details.png
│       ├── project-section.png
│       ├── projects.png
│       ├── technical-skills-light.png
│       └── technical-skills.png
└── presentation/
```

### 9.1 File Responsibilities

| File or Directory | Responsibility |
|---|---|
| `index.html` | Semantic website structure, portfolio content, form markup, and dialog elements |
| `css/styles.css` | Global styling, color variables, themes, and section layouts |
| `css/components.css` | Interactive components, project cards, buttons, dialogs, form feedback, and insights styling |
| `css/responsive.css` | Media queries, responsive navigation, mobile layouts, and reduced-motion support |
| `js/script.js` | Form validation, submission, theme management, project interactions, API integration, and data visualization |
| `assets/images/` | Website images and social media icons |
| `docs/` | Technical documentation, user guidance, testing records, and AI usage documentation |
| `docs/screenshots/` | Application screenshots and Lighthouse evidence |
| `presentation/` | Presentation materials |

The separation of responsibilities improves readability, maintainability, and future extensibility.

---

## 10. Installation and Setup

### 10.1 Prerequisites

The following requirements are sufficient to run the application locally:

| Requirement | Purpose |
|---|---|
| Modern Web Browser | Running the application |
| Git | Cloning the repository |
| Internet Connection | GitHub API requests and contact form submission |
| Visual Studio Code | Recommended development environment |
| Live Server or Python 3 | Serving the application locally |

The application does not require:

- Node.js.
- npm installation.
- Package dependencies.
- A database.
- Environment variables.
- API authentication tokens.
- A frontend build process.

### 10.2 Clone the Repository

Open a terminal and execute:

```bash
git clone https://github.com/5cvi9/202366050-lamaAlothman-assignment4.git
```

Navigate to the project directory:

```bash
cd 202366050-lamaAlothman-assignment4
```

### 10.3 Method 1 — Visual Studio Code and Live Server

1. Open Visual Studio Code.
2. Select File → Open Folder.
3. Open the cloned project directory.
4. Install the Live Server extension if it is not already installed.
5. Open `index.html`.
6. Select Go Live.
7. Open the local address provided by Live Server.

The application will open in the default browser.

Live Server automatically refreshes the page when source files are saved.

### 10.4 Method 2 — Python HTTP Server

If Python 3 is installed, open a terminal inside the project directory and execute:

```bash
python3 -m http.server 8000
```

Open the following address:

```text
http://localhost:8000/
```

To stop the server, press:

```text
Ctrl + C
```

### 10.5 Method 3 — Public Deployment

The application can also be accessed directly without local installation:

https://5cvi9.github.io/202366050-lamaAlothman-assignment4/

### 10.6 External Service Configuration

The submitted application is configured to use the portfolio owner's public GitHub account and Formspree endpoint.

No additional service configuration is required to open the submitted application.

To adapt the portfolio for another owner:

1. Update the personal information in `index.html`.
2. Replace the project descriptions and images.
3. Update `GITHUB_USERNAME` in `js/script.js`.
4. Create a Formspree form associated with the new owner's email address.
5. Replace the contact form's `action` URL.
6. Update GitHub and LinkedIn profile links.
7. Deploy the updated application.

### 10.7 Troubleshooting

| Problem | Possible Cause | Solution |
|---|---|---|
| Local website does not open | Development server is not running | Start Live Server or Python HTTP Server |
| Port 8000 is unavailable | Another process is using the port | Run the server on another port, such as 8001 |
| Images or styles do not load | Incorrect relative paths or missing files | Verify the project structure and filenames |
| GitHub repositories do not load | Network failure or API restriction | Check the internet connection and select Try Again |
| GitHub Insights is unavailable | Repository request has not completed or has failed | Wait for the response or retry the request |
| Contact form does not submit | Invalid fields or unavailable external service | Correct the input and verify network connectivity |
| Changes do not appear | Unsaved files or browser caching | Save the files and refresh the browser |
| Preferences do not persist | Browser storage is restricted or cleared | Check browser storage settings |
| Deployment returns 404 | GitHub Pages deployment is incomplete or incorrectly configured | Verify the Pages source and deployment status |

---

## 11. Application Usage Guide

### 11.1 Navigate the Portfolio

Use the navigation bar to access:

- Home.
- About.
- Skills.
- Projects.
- GitHub.
- Contact.

The navigation links move directly to the corresponding page sections.

### 11.2 Change the Theme

1. Locate the theme toggle button in the navigation bar.
2. Select the button to switch between dark and light modes.
3. Refresh the page to restore the saved theme preference.

### 11.3 Explore Technical Skills

Navigate to the Skills section to view technologies and development tools organized into four categories.

### 11.4 Search for Projects

1. Open the Projects section.
2. Enter a project name or descriptive keyword.
3. Review the matching results.

Example keywords include:

- RouteRepair
- StudyVerse
- Networking
- Study

### 11.5 Filter Projects

Select one of the available category buttons.

The displayed project cards update according to the selected category.

### 11.6 Sort Projects

Use the sorting dropdown to select the default, ascending, or descending project order.

### 11.7 Reset Search Results

If no projects match the selected conditions, select Clear Search.

The search field and category filter return to their default values.

The current sorting preference remains unchanged.

### 11.8 View Project Details

1. Locate a project card.
2. Select View Details.
3. Review the project information.
4. Close the dialog using the close button or Escape key.

### 11.9 Explore GitHub Information

Navigate to the GitHub section to review:

- Repository statistics.
- Primary language distribution.
- Recently updated repository cards.

Select View on GitHub to open a repository in a new browser tab.

### 11.10 Send a Contact Message

1. Navigate to the Contact section.
2. Enter a name containing at least two characters.
3. Enter a valid email address.
4. Enter a non-empty message.
5. Select Send Message.
6. Wait for the submission response.

If submission succeeds, the application displays a confirmation message and resets the form.

If submission fails, the entered information remains available so the visitor can correct the issue or retry.

Additional instructions are available in the [User Guide](docs/user-guide.md).

---

## 12. Technical Implementation

### 12.1 Semantic HTML

The application uses semantic HTML elements, including:

- `header`
- `nav`
- `main`
- `section`
- `article`
- `form`
- `dialog`
- `footer`

These elements provide a meaningful document structure and support accessibility and maintainability.

### 12.2 CSS Organization

CSS is divided into three stylesheets according to responsibility.

Global design and theme variables are defined in `styles.css`.

Reusable components are styled in `components.css`.

Responsive behavior and media queries are maintained in `responsive.css`.

This organization avoids placing all presentation rules in a single large stylesheet.

### 12.3 JavaScript Organization

The JavaScript implementation is organized into functional sections.

| Section | Main Responsibilities |
|---|---|
| Contact Form Validation | Input validation and field-specific feedback |
| Contact Form Submission | Asynchronous submission and request management |
| Theme Management | Theme switching and persistence |
| Project Filtering and Search | Combined visibility conditions |
| Project Sorting | Alphabetical ordering and default order restoration |
| GitHub API Integration | Repository retrieval and dynamic card generation |
| GitHub Insights | Statistical aggregation and language visualization |
| Interactive Project Details | Dynamic dialog content and event handling |

### 12.4 Important JavaScript Functions

| Function | Responsibility |
|---|---|
| `showError()` | Displays or clears field-specific validation errors |
| `validateField()` | Validates an individual contact form field |
| `updateThemeButton()` | Updates the theme icon and accessibility label |
| `getSavedOption()` | Retrieves and validates saved preferences |
| `sortProjects()` | Updates the order of project cards |
| `updateProjects()` | Applies combined search and category filtering |
| `setStatus()` | Updates GitHub loading, empty, and error feedback |
| `createCard()` | Creates a repository card dynamically |
| `renderGitHubInsights()` | Calculates and displays repository statistics |
| `loadRepos()` | Retrieves and processes GitHub repository data |
| `renderDetailsList()` | Creates project detail list items safely |
| `openProjectDetails()` | Populates and opens the selected project dialog |

### 12.5 Project Filtering Logic

Project visibility is determined by combining category matching and keyword matching.

```javascript
const matchesCategory =
    currentFilter === "all" ||
    card.dataset.category === currentFilter;

const matchesSearch = projectText.includes(searchText);

const shouldShow = matchesCategory && matchesSearch;
```

The `hidden` property controls whether each project card is displayed.

### 12.6 State Management

The application uses `localStorage` for lightweight persistence.

Saved category and sorting values are validated before use.

```javascript
function getSavedOption(key, validValues, fallback) {
    const saved = localStorage.getItem(key);
    return validValues.includes(saved) ? saved : fallback;
}
```

This prevents unsupported saved values from being applied to the interface.

### 12.7 Dynamic Project Details

Project information is stored in a JavaScript object.

Each View Details button contains a `data-project` attribute identifying the associated project.

The selected identifier is passed to the dialog rendering function.

```javascript
detailsButtons.forEach((button) => {
    button.addEventListener("click", () => {
        openProjectDetails(button.dataset.project);
    });
});
```

The dialog content is updated dynamically and displayed using:

```javascript
projectDialog.showModal();
```

### 12.8 GitHub Data Aggregation

Repository statistics are calculated using the existing API response.

For example, total stars are calculated using:

```javascript
const totalStars = repos.reduce(
    (total, repo) => total + (repo.stargazers_count || 0),
    0
);
```

Primary language frequencies are stored using a JavaScript `Map`.

Language percentages are calculated using:

```javascript
const percentage =
    (count / totalWithLanguage) * 100;
```

The resulting values are used to generate percentage labels and horizontal visualization bars.

### 12.9 Contact Form Validation

The contact form applies the following validation rules:

| Field | Validation Rule |
|---|---|
| Name | At least two characters after trimming whitespace |
| Email | Must match a basic email format |
| Message | Must contain non-whitespace text |

The same validation function is reused during input events and form submission.

```javascript
const results = formFields.map(validateField);
const isValid = results.every(Boolean);
```

This ensures that every required field is evaluated before a request is sent.

### 12.10 Asynchronous Contact Submission

Valid form data is prepared using the `FormData` API.

The application sends an asynchronous POST request to the configured Formspree endpoint.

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

The submission handler uses `try/catch/finally` to manage successful responses, failures, and restoration of the form controls.

### 12.11 Request Timeout Management

The application uses `AbortController` to limit waiting time for external requests.

| External Service | Timeout |
|---|---:|
| GitHub REST API | 10 seconds |
| Formspree | 15 seconds |

Timeouts prevent the interface from remaining indefinitely in a loading state.

### 12.12 Safe DOM Rendering

Dynamic project details and repository information are inserted using DOM methods and `textContent`.

This avoids interpreting externally retrieved descriptions as executable HTML.

External repository links open in a new tab using `noopener noreferrer`.

Further implementation details are available in the [Technical Documentation](docs/technical-documentation.md).

---

## 13. External Services and API Integration

### 13.1 GitHub REST API

The application retrieves repository metadata using the following endpoint:

```text
https://api.github.com/users/5cvi9/repos?per_page=100&sort=updated
```

| Property | Value |
|---|---|
| HTTP Method | GET |
| Response Format | JSON |
| Authentication | Not required for public repository data |
| Maximum Retrieved Results | 100 per request |
| Maximum Displayed Cards | 6 |
| Request Timeout | 10 seconds |

The following repository properties are used:

| Property | Purpose |
|---|---|
| `name` | Repository title |
| `description` | Repository description |
| `language` | Primary programming language |
| `html_url` | Repository link |
| `fork` | Excluding forked repositories |
| `updated_at` | Ordering repositories |
| `stargazers_count` | Calculating total stars |
| `forks_count` | Calculating total forks received |

The application does not embed a GitHub authentication token in the frontend.

### 13.2 GitHub Data Processing Flow

```mermaid
flowchart TD
    A[Page Loads] --> B[Request GitHub Repositories]
    B --> C{Successful Response?}
    C -->|No| D[Display Error and Retry]
    C -->|Yes| E[Parse JSON]
    E --> F[Exclude Forked Repositories]
    F --> G[Sort by Updated Date]
    G --> H[Calculate GitHub Insights]
    G --> I[Select Up to Six Repositories]
    H --> J[Render Statistics and Language Bars]
    I --> K[Render Repository Cards]
```

### 13.3 Formspree Integration

The contact form communicates with Formspree through an HTTPS endpoint configured in the form's `action` attribute.

| Property | Value |
|---|---|
| Service | Formspree |
| HTTP Method | POST |
| Request Body | FormData |
| Accepted Response | JSON |
| Request Timeout | 15 seconds |
| Custom Backend | Not required |

The submitted form contains the visitor's name, email address, and message.

Formspree processes the submitted information and handles message delivery according to the configured account.

### 13.4 Contact Submission Flow

```mermaid
flowchart TD
    A[User Completes Contact Form] --> B[Submit Form]
    B --> C[Validate All Fields]
    C --> D{Valid Input?}

    D -->|No| E[Display Validation Errors]
    E --> F[Focus First Invalid Field]

    D -->|Yes| G[Prepare FormData]
    G --> H[Disable Form Controls]
    H --> I[Send POST Request to Formspree]
    I --> J{Successful Response?}

    J -->|Yes| K[Display Success Feedback]
    K --> L[Reset Form]

    J -->|No| M[Display Error Feedback]
    M --> N[Preserve User Input]

    L --> O[Restore Form Controls]
    N --> O
```

### 13.5 Data Handling and Privacy

The application stores only interface preferences in `localStorage`.

Contact messages are transmitted to Formspree rather than stored in browser storage or a custom application database.

No private API credentials are included in the frontend source code.

The application does not require visitors to create accounts or authenticate before accessing portfolio content.

---

## 14. User Experience and Responsive Design

### 14.1 Visual Design

The portfolio maintains a consistent visual identity based on a navy and teal color palette.

The interface uses:

- Clear visual hierarchy.
- Consistent typography.
- Reusable card layouts.
- Organized content sections.
- Readable spacing.
- Consistent button styling.
- Subtle interaction feedback.
- Dark and light theme support.

### 14.2 Responsive Layout

The application uses CSS Grid and Flexbox to adapt content to different viewport sizes.

| Viewport | Layout Behavior |
|---|---|
| Desktop | Multi-column content layouts and horizontal navigation |
| Tablet | Simplified content grids and wrapped navigation |
| Mobile | Single-column project and skills layouts with adjusted spacing and typography |

### 14.3 Responsive Breakpoints

| Breakpoint | Main Adjustments |
|---|---|
| 800px and below | Navigation layout, project grid, contact layout, skills cards, and insights grid |
| 550px and below | Mobile typography, hero buttons, dialog dimensions, statistics cards, and component spacing |

### 14.4 Interaction Feedback

The application communicates the result of user actions through:

- Active category indicators.
- Hover and keyboard focus states.
- Empty-state messages.
- Loading indicators.
- Validation messages.
- Successful submission confirmation.
- Network error feedback.
- Retry controls.

These features help users understand the current application state and recover from unsuccessful operations.

---

## 15. Accessibility

Accessibility considerations are integrated into the structure and interactive functionality of the application.

| Accessibility Feature | Implementation |
|---|---|
| Semantic Structure | Meaningful HTML elements and headings |
| Form Labels | Visible labels associated with input elements |
| Image Alternatives | Descriptive `alt` attributes |
| Accessible Controls | Descriptive `aria-label` attributes |
| Filter State | `aria-pressed` on category buttons |
| Validation State | `aria-invalid` on invalid fields |
| Error Association | `aria-describedby` for form error messages |
| Dynamic Feedback | `aria-live` and status roles |
| Loading State | `aria-busy` during contact submission |
| Keyboard Navigation | Focus indicators and native interactive elements |
| Dialog Accessibility | Native HTML dialog and accessible title association |
| Reduced Motion | Support for `prefers-reduced-motion` |
| Color Contrast | Improved text and button contrast |

The project details dialog uses native browser dialog behavior to support keyboard interaction and modal focus management.

The contact form moves focus to the first invalid field when validation fails.

Assignment 4 achieved an Accessibility score of 100 in both recorded desktop and mobile Lighthouse audits.

Automated accessibility scores represent the evaluated checks and do not guarantee complete accessibility compliance for every user or interaction.

---

## 16. Performance and Code Quality

### 16.1 Performance Optimization

The application includes several implementation decisions intended to reduce unnecessary browser and network work.

| Optimization | Benefit |
|---|---|
| Vanilla JavaScript | Avoids additional frontend framework dependencies |
| Lazy-loaded project images | Defers loading selected off-screen images |
| Shared GitHub API response | Avoids additional requests for dashboard statistics |
| Conditional DOM updates | Reduces unnecessary visibility changes |
| Independent sorting and filtering | Avoids repeated DOM reordering |
| Reusable project dialog | Reduces duplicated HTML markup |
| Removal of unused assets | Reduces unnecessary project files |
| Request timeouts | Prevents indefinitely pending external requests |

### 16.2 Code Maintainability

The application maintains readable and organized code through:

- Meaningful variable and function names.
- Consistent indentation and formatting.
- Comments describing important implementation sections.
- Separation of HTML, CSS, and JavaScript responsibilities.
- Reusable validation functions.
- Reusable rendering functions.
- Shared CSS custom properties.
- Independent feature-specific Git commits.

### 16.3 Error Recovery

The application provides recovery mechanisms for common failures.

GitHub requests can be retried after unsuccessful loading.

Contact form inputs are preserved after failed submissions.

Request timeouts provide feedback instead of leaving users waiting indefinitely.

Loading states are cleared after asynchronous operations complete.

---

## 17. Search Engine Optimization

Assignment 4 improves the discoverability and semantic quality of the portfolio through:

- A descriptive document title.
- A meaningful meta description.
- Author metadata.
- Theme color metadata.
- Responsive viewport configuration.
- Semantic HTML structure.
- Organized heading hierarchy.
- Descriptive image alternative text.
- Meaningful navigation and external link labels.

The final recorded Lighthouse SEO score was 100 in both desktop and mobile audits.

---

## 18. Testing and Verification

### 18.1 Testing Approach

Testing was incorporated throughout the incremental development process.

The testing approach included:

- Manual feature verification.
- Regression testing of existing functionality.
- Responsive layout inspection.
- Browser compatibility testing.
- JavaScript syntax checking during code review.
- Git history and working-tree inspection.
- Chrome DevTools inspection.
- Lighthouse quality evaluation.
- Verification of the public deployment.

### 18.2 Functional Test Scenarios

| Feature | Test Scenario | Expected Result |
|---|---|---|
| Navigation | Select a navigation link | Corresponding section is displayed |
| Hero Buttons | Select View My Projects or Contact Me | Correct section is reached |
| Theme Toggle | Switch themes | Interface colors update |
| Theme Persistence | Refresh after changing theme | Saved theme is restored |
| Project Search | Enter a matching keyword | Matching projects remain visible |
| Category Filter | Select Development or UI/UX Design | Correct category is displayed |
| Sorting | Select ascending or descending order | Projects are ordered alphabetically |
| Default Sorting | Select Default Order | Original project sequence returns |
| Combined Filtering | Apply search and category conditions | Only matching projects appear |
| Empty State | Enter an unmatched keyword | Empty-state feedback appears |
| Clear Search | Select Clear Search | Search and category reset |
| Project Details | Select View Details | Correct project information appears |
| Dialog Close | Select Close or press Escape | Dialog closes |
| GitHub API | Open the website with internet access | Repository information loads |
| GitHub Insights | Receive repository data | Statistics and language bars appear |
| API Failure | Interrupt the repository request | Error feedback and retry are available |
| Invalid Contact Form | Submit invalid or empty fields | Validation errors appear |
| Valid Contact Form | Submit valid information | Request is sent to Formspree |
| Contact Submission Failure | Simulate a failed request | Error feedback appears and input is preserved |
| Responsive Layout | Change viewport width | Content adapts to the available width |

Detailed testing records and evidence are maintained in the [Testing Report](docs/testing-report.md).

### 18.3 Lighthouse Evaluation

Google Chrome Lighthouse was used to evaluate the application in a local development environment.

The audits covered:

- Performance.
- Accessibility.
- Best Practices.
- Search Engine Optimization.

### 18.4 Final Lighthouse Results

| Audit Category | Desktop | Mobile |
|---|---:|---:|
| Performance | 100 | 100 |
| Accessibility | 100 | 100 |
| Best Practices | 96 | 96 |
| SEO | 100 | 100 |
| Average Score | 99 | 99 |

#### Desktop Audit

![Desktop Lighthouse Results](docs/screenshots/lighthouse-desktop.png)

#### Mobile Audit

![Mobile Lighthouse Results](docs/screenshots/lighthouse-mobile.png)

### 18.5 Comparison with Assignment 3

| Category | Assignment 3 Mobile | Assignment 4 Mobile | Difference |
|---|---:|---:|---:|
| Performance | 97 | 100 | +3 |
| Accessibility | 96 | 100 | +4 |
| Best Practices | 96 | 96 | 0 |
| SEO | 91 | 100 | +9 |
| Average | 95 | 99 | +4 |

The recorded results demonstrate strong performance, accessibility, and SEO in the measured development environment.

Lighthouse results may vary depending on browser configuration, network conditions, device capabilities, page position, and audit settings.

The comparison represents recorded audit scores rather than a controlled performance benchmark.

### 18.6 Browser Compatibility

| Browser or Environment | Evaluation |
|---|---|
| Google Chrome | Primary development and testing browser |
| Safari | Manual compatibility testing |
| Lighthouse Desktop | Automated desktop quality evaluation |
| Lighthouse Mobile | Automated mobile simulation and quality evaluation |

The application uses standard browser technologies to support modern browsers without requiring browser-specific frameworks.

### 18.7 Development Environment Observations

During Lighthouse testing, browser console messages related to local development WebSocket connections and browser storage were observed.

These messages were investigated separately from application functionality because local development tools and browser extensions can affect the testing environment.

The recorded Lighthouse scores do not establish that every browser console message has been eliminated.

---

## 19. Deployment

### 19.1 Hosting Platform

The application is deployed using GitHub Pages.

GitHub Pages was selected because the portfolio consists of static HTML, CSS, JavaScript, and image files.

The application does not require a continuously running custom server.

### 19.2 Deployment Configuration

| Setting | Value |
|---|---|
| Hosting Service | GitHub Pages |
| Repository | `202366050-lamaAlothman-assignment4` |
| Deployment Source | Deploy from a branch |
| Branch | `main` |
| Directory | `/ (root)` |
| Protocol | HTTPS |

### 19.3 Deployment Procedure

1. Push the application files to the GitHub repository.
2. Open the repository settings.
3. Navigate to Pages.
4. Select Deploy from a branch.
5. Select the `main` branch.
6. Select `/ (root)` as the publishing directory.
7. Save the configuration.
8. Wait for the deployment workflow to complete.
9. Open the published website URL.

### 19.4 Published Website

https://5cvi9.github.io/202366050-lamaAlothman-assignment4/

### 19.5 Updating the Deployment

Changes committed and pushed to the configured publishing branch trigger a new GitHub Pages deployment.

```bash
git add .
git commit -m "Describe the application update"
git push origin main
```

The updated website becomes available after the deployment workflow completes.

---

## 20. Technical Challenges and Solutions

### 20.1 Preserving Existing Functionality

**Challenge:** Introducing new features without disrupting search, filtering, sorting, theme management, and API integration developed in previous assignments.

**Solution:** The application was extended incrementally using separate feature-specific changes. Existing functionality was retained unless a modification was necessary.

### 20.2 Dynamic Project Details

**Challenge:** Providing detailed information for multiple projects without duplicating dialog markup.

**Solution:** A shared native HTML dialog was combined with a JavaScript project data object and reusable rendering functions.

### 20.3 HTML and JavaScript Separation

**Challenge:** During implementation, dialog markup was temporarily placed inside the JavaScript file, causing a syntax-related editor error. An additional HTML structure issue involved duplicated closing tags.

**Solution:** The dialog markup was moved into `index.html`, the duplicate closing tags were removed, and JavaScript was limited to data processing and event handling.

### 20.4 GitHub Statistics Calculation

**Challenge:** Calculating meaningful repository statistics without introducing additional network requests.

**Solution:** Repository metadata was processed before limiting the displayed cards to six results. Numerical aggregation and language frequency counting were performed using JavaScript.

### 20.5 Language Distribution Accuracy

**Challenge:** Some repositories do not contain primary language information.

**Solution:** Repositories without language values were excluded from the language distribution denominator while remaining part of the overall repository count.

### 20.6 Functional Contact Submission

**Challenge:** Enabling actual contact message delivery while retaining a static website architecture.

**Solution:** Formspree was integrated using asynchronous HTTP requests, preserving the existing client-side validation implementation.

### 20.7 Duplicate Contact Requests

**Challenge:** Repeated clicks on the submission button could initiate multiple requests.

**Solution:** An `isSubmitting` flag and disabled form controls prevent repeated submissions while a request is pending.

### 20.8 Responsive Navigation

**Challenge:** Adding a Skills navigation link increased the number of elements in the navigation bar.

**Solution:** Responsive navigation rules were extended to support wrapping and stacked layouts at narrower viewport widths.

### 20.9 Accessibility and SEO

**Challenge:** Maintaining accessible interactions and meaningful metadata as the application became more complex.

**Solution:** Native dialog behavior, keyboard focus styling, accessible status messages, improved contrast, reduced-motion support, and descriptive metadata were incorporated into the final implementation.

---

## 21. Design Decisions

| Decision | Rationale |
|---|---|
| Retain HTML, CSS, and Vanilla JavaScript | Keeps the application lightweight and demonstrates core course concepts |
| Maintain three CSS files | Separates global styling, components, and responsive rules |
| Use a shared native dialog | Reduces markup duplication and supports accessible interactions |
| Use localStorage | Provides lightweight preference persistence without accounts or databases |
| Reuse GitHub API data | Avoids unnecessary external requests |
| Use JavaScript-generated language bars | Provides meaningful visualization without a charting library |
| Integrate Formspree | Enables contact message submission on a static website |
| Preserve two selected academic projects | Maintains focused and meaningful portfolio content |
| Deploy using GitHub Pages | Provides public hosting compatible with the existing architecture |
| Develop through incremental commits | Supports traceability and independent feature verification |

The application prioritizes functionality, simplicity, maintainability, and user experience rather than introducing unnecessary architectural complexity.

---

## 22. Known Limitations

### 22.1 GitHub API Limitations

- Repository data depends on network availability and GitHub API access.
- Unauthenticated GitHub API requests are subject to rate limits.
- The application retrieves up to 100 repositories in one response.
- Pagination across additional API result pages is not implemented.
- Only six repository cards are displayed.
- Language statistics use primary repository languages rather than source-code measurements.
- HTTP 403 and 429 responses are handled through simplified request-limiting feedback.

### 22.2 Contact Form Limitations

- Message submission depends on Formspree availability and configuration.
- Client-side validation improves user feedback but does not replace service-side validation.
- The application does not provide a custom message administration interface.
- A request timeout does not necessarily establish whether the external service received the message.
- Advanced custom spam prevention is outside the current implementation.

### 22.3 Application State Limitations

- User preferences are specific to the browser and website origin.
- Preferences are not synchronized across devices.
- Clearing browser storage removes saved preferences.
- Restricted browser storage may affect preference persistence.

### 22.4 Testing Limitations

- Lighthouse provides automated evaluation rather than exhaustive manual verification.
- Mobile Lighthouse uses device simulation.
- Browser testing coverage is limited to the evaluated environments.
- A comprehensive automated end-to-end testing suite is not included.

### 22.5 Architectural Limitations

- The application does not include user authentication.
- There is no custom backend server or database.
- Selected project content is maintained directly in the frontend source code.

---

## 23. Future Improvements

The portfolio provides a foundation for future professional development.

Potential extensions include:

| Improvement | Purpose |
|---|---|
| Additional Project Case Studies | Present more completed academic and personal projects |
| Downloadable Resume | Provide a professional resume directly from the portfolio |
| GitHub API Pagination | Support accounts containing more than 100 repositories |
| Advanced GitHub Statistics | Provide additional repository activity information |
| Automated Testing | Expand regression and end-to-end testing coverage |
| Broader Browser Testing | Evaluate additional browser and device combinations |
| Enhanced Spam Protection | Improve protection against unwanted contact submissions |
| Project Data Separation | Move project metadata into a dedicated data module |
| Expanded Accessibility Testing | Include additional manual and assistive-technology evaluations |
| Additional Performance Monitoring | Evaluate performance across different network and production conditions |

These improvements are intended as future extensions rather than existing application features.

---

## 24. AI Integration and Responsible Use

### 24.1 AI Tool Used

ChatGPT (GPT-6.2) was used as an AI-assisted development tool during Assignment 4.

AI assistance supported the development process rather than functioning as an integrated AI service within the deployed application.

### 24.2 Main AI Use Cases

| Development Area | AI Assistance |
|---|---|
| Requirements Analysis | Reviewing assignment instructions and grading criteria |
| Development Planning | Organizing implementation into manageable stages |
| HTML and CSS | Suggesting responsive interface components |
| JavaScript | Supporting interactive functionality and data processing |
| Project Details | Designing reusable dialog logic |
| GitHub Insights | Explaining data aggregation and visualization |
| Contact Form | Supporting asynchronous Formspree integration |
| Debugging | Identifying implementation and file placement issues |
| Code Review | Reviewing maintainability and potential improvements |
| Accessibility | Suggesting focus, contrast, and reduced-motion improvements |
| Testing | Providing testing procedures and interpreting Lighthouse results |
| Deployment | Explaining GitHub Pages configuration |
| Documentation | Supporting technical explanations and documentation organization |

### 24.3 Responsible Use

AI-generated suggestions were considered in relation to the existing codebase, assignment requirements, and intended portfolio design.

Not every suggested feature was implemented.

For example, additional project categories and project cards were considered but excluded to avoid unnecessary expansion of the existing portfolio.

Implementation suggestions were reviewed, integrated into the relevant files, and refined when problems were identified.

### 24.4 Learning Outcomes

AI-assisted development supported learning in several areas:

- Native HTML dialog functionality.
- Reusable JavaScript rendering functions.
- Asynchronous HTTP requests.
- API response processing.
- Numerical aggregation using `reduce()`.
- Frequency counting using `Map`.
- Dynamic data visualization.
- Form submission state management.
- Request cancellation and timeout handling.
- Responsive interface development.
- Accessibility evaluation.
- GitHub Pages deployment.
- Technical documentation.

### 24.5 AI Attribution

AI-assisted development commits include attribution using:

```text
Assisted-by: ChatGPT (GPT-6.2)
```

The detailed AI usage log, benefits, challenges, modifications, learning outcomes, and declaration are documented in the [AI Usage Report](docs/ai-usage-report.md).

Complete AI conversations and intermediate artifacts are maintained separately for the required Blackboard evidence submission.

---

## 25. Development Workflow and Version Control

The application was developed incrementally using Git and GitHub.

The development workflow consisted of:

1. Initializing Assignment 4 from the completed Assignment 3 implementation.
2. Reviewing the existing application.
3. Implementing individual features.
4. Checking the behavior of each feature.
5. Committing related changes.
6. Pushing changes to GitHub.
7. Reviewing code quality and responsive behavior.
8. Evaluating the application using browser tools.
9. Deploying the application.
10. Preparing documentation and presentation materials.

### 25.1 Core Implementation History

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

The complete repository history is available through the GitHub Commits page.

Feature-specific commits provide a traceable record of the application's development and make it easier to identify changes introduced during each implementation stage.

---

## 26. Assignment Requirements Coverage

| Assignment 4 Requirement | Application Implementation or Evidence |
|---|---|
| Public GitHub Repository | Assignment-specific public repository |
| Clear Folder Structure | Organized HTML, CSS, JavaScript, assets, and documentation |
| Meaningful Commit History | Incremental feature-specific Git commits |
| Complete Web Application | Integrated portfolio sections and interactive functionality |
| Responsive Design | CSS Grid, Flexbox, and responsive media queries |
| Professional Quality | Consistent styling, reusable components, and organized source code |
| Error Handling | Validation feedback, loading states, timeouts, and retry functionality |
| Performance Optimization | Lazy loading, efficient DOM updates, and API response reuse |
| Browser Compatibility | Chrome and Safari evaluation |
| Innovation | Interactive project details and GitHub Insights Dashboard |
| Functional Communication | Formspree contact form integration |
| Public Deployment | GitHub Pages with HTTPS |
| Comprehensive README | Project overview, features, architecture, setup, and usage |
| Technical Documentation | Dedicated technical implementation document |
| User Guide | Dedicated application usage documentation |
| Testing Documentation | Test scenarios, recorded results, and Lighthouse evidence |
| AI Integration | AI-assisted development, debugging, and documentation |
| AI Usage Declaration | Included in the AI Usage Report |
| AI Evidence | Separate conversation and intermediate artifact submission |
| Professional Presentation | Presentation materials and application demonstration |

---

## 27. Documentation

The project includes supporting documentation describing the implementation, user experience, testing, and AI-assisted development process.

| Document | Description |
|---|---|
| [Technical Documentation](docs/technical-documentation.md) | Detailed architecture, implementation logic, API integration, design decisions, and technical limitations |
| [User Guide](docs/user-guide.md) | Step-by-step instructions for navigating and using the application |
| [Testing Report](docs/testing-report.md) | Functional test scenarios, verification records, compatibility evaluation, and Lighthouse results |
| [AI Usage Report](docs/ai-usage-report.md) | AI tools, use cases, benefits, challenges, learning outcomes, modifications, usage log, and declaration |
| [Screenshots](docs/screenshots/) | Visual evidence of application functionality and automated quality evaluation |

---

## 28. Presentation

The project presentation covers the development and technical implementation of the final portfolio application.

The presentation structure includes:

### Introduction

- Project overview.
- Development objectives.
- Personal motivation.
- Evolution across the four assignments.

### Technical Demonstration

- Navigation and responsive interface.
- Technical Skills section.
- Project search, filtering, and sorting.
- Interactive project details.
- GitHub repository integration.
- GitHub Insights Dashboard.
- Theme switching.
- Functional contact submission.

### Technical Deep Dive

- Application architecture.
- Innovative implementation decisions.
- External API integration.
- Technical challenges and implemented solutions.
- Current limitations.
- AI-assisted development and learning outcomes.

### Conclusion

- Project achievements.
- Final application quality.
- Future improvements.
- Public deployment.

The presentation materials are organized in the `presentation/` directory.

---

## 29. Author

**Lama Alothman**

Software Engineering Student  
King Fahd University of Petroleum and Minerals (KFUPM)

**Academic Information**

- Course: SWE 363 — Web Engineering
- Assignment: 4 — Personal Web Application
- Student ID: 202366050

**Professional Links**

- [GitHub](https://github.com/5cvi9)
- [LinkedIn](https://www.linkedin.com/in/lama-alothman5)
- [Personal Portfolio](https://5cvi9.github.io/202366050-lamaAlothman-assignment4/)

---

Developed as the final personal portfolio web application for SWE 363 — Web Engineering.

The project demonstrates the incremental application of web development concepts, interactive functionality, external service integration, responsive design, accessibility, performance optimization, version control, and professional deployment.
