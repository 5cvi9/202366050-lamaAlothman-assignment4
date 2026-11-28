# AI Usage Report - Assignment 4

## Personal Portfolio Web Application

| Information | Details |
|---|---|
| Course | SWE 363 - Web Engineering |
| Assignment | 4 - Personal Web Application |
| Student Name | Lama Alothman |
| Student ID | 202366050 |
| University | King Fahd University of Petroleum and Minerals (KFUPM) |
| AI Tool | ChatGPT |
| AI Model | GPT-6.2 |
| Development Date | November 28, 2026 |
| AI Conversation Title | Assignment4-SWE343 |
| Development Environment | Visual Studio Code |
| Source Code | [GitHub Repository](https://github.com/5cvi9/202366050-lamaAlothman-assignment4) |
| Live Application | [Personal Portfolio](https://5cvi9.github.io/202366050-lamaAlothman-assignment4/) |

---

## Table of Contents

1. [AI Usage Overview](#1-ai-usage-overview)
2. [AI Tools Used and Development Approach](#2-ai-tools-used-and-development-approach)
3. [AI Usage Log](#3-ai-usage-log)
4. [Detailed AI Use Cases](#4-detailed-ai-use-cases)
5. [Git Commit History and AI Attribution](#5-git-commit-history-and-ai-attribution)
6. [Benefits of AI Assistance](#6-benefits-of-ai-assistance)
7. [Challenges and Limitations of AI Assistance](#7-challenges-and-limitations-of-ai-assistance)
8. [Responsible Use and Modifications](#8-responsible-use-and-modifications)
9. [Verification of AI-Assisted Work](#9-verification-of-ai-assisted-work)
10. [Learning Outcomes](#10-learning-outcomes)
11. [Student Contributions and Responsibilities](#11-student-contributions-and-responsibilities)
12. [Evolution of AI Usage Across Assignments](#12-evolution-of-ai-usage-across-assignments)
13. [AI Evidence and Intermediate Artifacts](#13-ai-evidence-and-intermediate-artifacts)
14. [Critical Reflection](#14-critical-reflection)
15. [Conclusion](#15-conclusion)
16. [AI Usage Declaration](#16-ai-usage-declaration)

---

## 1. AI Usage Overview

I used ChatGPT (GPT-6.2) as an AI-assisted development tool throughout Assignment 4 to support the completion of my Personal Portfolio Web Application.

Assignment 4 builds on the portfolio developed in Assignments 1, 2, and 3. Therefore, the main objective was not to generate an entirely new website, but to extend the existing implementation with meaningful functionality, improve application quality, and prepare the final application for public deployment and academic submission.

AI assistance was used extensively during the development process, including requirements analysis, implementation planning, code generation, technical explanations, debugging, code review, testing guidance, deployment guidance, and documentation preparation.

ChatGPT generated implementation suggestions and code snippets for several major features, including the interactive project details dialog, GitHub Insights Dashboard, and functional contact form.

I manually integrated the suggested changes into the existing project using Visual Studio Code, reviewed their relationship with the previous implementation, tested application behavior, and managed the Git repository.

The deployed portfolio does not contain an integrated AI chatbot, AI model, or AI-powered runtime service. AI was used during development rather than as part of the application's operational architecture.

---

## 2. AI Tools Used and Development Approach

### 2.1 AI Tool Identification

| Property | Details |
|---|---|
| Tool | ChatGPT |
| Model | GPT-6.2 |
| Provider | OpenAI |
| Usage Type | Conversational AI-assisted development |
| Primary Conversation | Assignment4-SWE343 |
| Development Date | November 28, 2026 |
| Application Integration | No runtime AI integration |

ChatGPT was the AI tool used for the documented Assignment 4 development workflow.

Although other AI-assisted development environments were considered, I decided to continue using Visual Studio Code and ChatGPT rather than using Cursor.

### 2.2 Development Tools

The following tools supported the development and verification process.

| Tool | Purpose |
|---|---|
| ChatGPT | Planning, code suggestions, explanations, debugging, review, and documentation |
| Visual Studio Code | Manual source code editing and project organization |
| Live Server | Local application execution |
| Git | Version control and development history |
| GitHub | Repository hosting and commit tracking |
| GitHub Pages | Public application deployment |
| Chrome DevTools | Browser inspection and debugging |
| Lighthouse | Automated application quality evaluation |
| Safari | Additional browser compatibility testing |
| Formspree | Contact form submission processing |

GitHub, Lighthouse, Formspree, and the browser development tools were used for their respective development and application purposes rather than as generative AI tools.

### 2.3 AI-Assisted Development Workflow

The development process followed an incremental workflow.

```mermaid
flowchart TD
    A[Review Assignment Requirements] --> B[Discuss Existing Implementation with ChatGPT]
    B --> C[Receive Implementation Suggestions]
    C --> D[Review Suggested Changes]
    D --> E[Manually Integrate Code in VS Code]
    E --> F[Test Application Behavior]
    F --> G{Issue Identified?}
    G -->|Yes| H[Review and Debug]
    H --> C
    G -->|No| I[Commit Changes with AI Attribution]
    I --> J[Push to GitHub]
    J --> K[Continue to Next Development Stage]
```

Rather than replacing the complete application with a newly generated implementation, the existing portfolio was extended through individual feature-specific changes.

This approach allowed the relationship between the previous implementation and the new functionality to remain understandable.

### 2.4 Development Principles

The following principles guided the use of AI:

- Preserve existing functionality whenever possible.
- Introduce features that provide meaningful value.
- Avoid unnecessary frameworks and dependencies.
- Review suggested changes before integration.
- Understand the purpose of each implementation.
- Test application behavior during development.
- Correct implementation problems when identified.
- Maintain meaningful Git commits.
- Explicitly disclose AI assistance.
- Preserve original AI conversations and intermediate outputs.
- Distinguish implemented features from proposed improvements.
- Avoid reporting unverified testing outcomes as successful results.

---

## 3. AI Usage Log

The following log summarizes the documented use of ChatGPT during Assignment 4.

All entries refer to ChatGPT (GPT-6.2). The primary development and documentation activities recorded below took place on November 28, 2026.

The identifiers represent logical AI-assisted activities rather than individual conversation messages.

| ID | Tool (model) | Date | Purpose | Files affected | What you changed and how you verified it |
|---|---|---|---|---|---|
| C01 | ChatGPT (GPT-6.2) | 2026-11-28 | Assignment4-SWE343 conversation | Application, documentation and presentation | Integrated suggestions manually, supplied screenshots and commit history, and completed the recorded demonstration. |
| A01 | ChatGPT (GPT-6.2) | 2026-11-28 | Requirements analysis and development planning | Assignment instructions and project planning | Reviewed the existing portfolio and organized the remaining work into development, testing, deployment, documentation, and presentation stages. |
| A02 | ChatGPT (GPT-6.2) | 2026-11-28 | Repository initialization | Assignment 4 repository and inherited source files | Transferred the Assignment 3 implementation into the Assignment 4 repository and committed the initial project foundation. |
| A03 | ChatGPT (GPT-6.2) | 2026-11-28 | Hero section enhancement | `index.html`, CSS files | Integrated direct navigation buttons while preserving the original portfolio design. |
| A04 | ChatGPT (GPT-6.2) | 2026-11-28 | Technical Skills section | `index.html`, CSS files | Added categorized technical skills and responsive card styling. |
| A05 | ChatGPT (GPT-6.2) | 2026-11-28 | Feature selection and scope review | Project planning | Evaluated additional project categories and decided not to introduce an unnecessary Cloud Computing filter. |
| A06 | ChatGPT (GPT-6.2) | 2026-11-28 | Interactive project details implementation | `index.html`, `css/components.css`, `css/responsive.css`, `js/script.js` | Integrated a reusable native HTML dialog and structured JavaScript project information. |
| A07 | ChatGPT (GPT-6.2) | 2026-11-28 | Project dialog debugging | `index.html`, `js/script.js` | Corrected the placement of dialog markup after an editor parsing error appeared. |
| A08 | ChatGPT (GPT-6.2) | 2026-11-28 | GitHub Insights markup | `index.html` | Added containers for repository statistics and language distribution. |
| A09 | ChatGPT (GPT-6.2) | 2026-11-28 | GitHub Insights styling | `css/components.css`, `css/responsive.css` | Integrated statistics cards, responsive grids, and language visualization bars. |
| A10 | ChatGPT (GPT-6.2) | 2026-11-28 | GitHub data aggregation | `js/script.js` | Added numerical aggregation, language frequency counting, percentage calculation, and dynamic rendering. Dashboard output was observed in the browser. |
| A11 | ChatGPT (GPT-6.2) | 2026-11-28 | Formspree configuration | `index.html`, Formspree account | Created a Formspree form and integrated the configured submission endpoint. |
| A12 | ChatGPT (GPT-6.2) | 2026-11-28 | Asynchronous contact submission | `js/script.js` | Replaced demonstration-only submission behavior with an asynchronous HTTP POST request while retaining validation. |
| A13 | ChatGPT (GPT-6.2) | 2026-11-28 | Contact submission styling | `css/components.css` | Added disabled-control and loading-state styling. |
| A14 | ChatGPT (GPT-6.2) | 2026-11-28 | Final source code review | HTML, CSS, JavaScript, and image assets | Reviewed implementation organization and identified potential quality improvements. |
| A15 | ChatGPT (GPT-6.2) | 2026-11-28 | SEO and performance improvements | `index.html`, image assets | Added descriptive metadata and lazy loading for selected project images and removed an unused image asset. |
| A16 | ChatGPT (GPT-6.2) | 2026-11-28 | Accessibility and responsive improvements | `css/components.css`, `css/responsive.css` | Improved contrast, keyboard focus styling, responsive navigation, and reduced-motion support. |
| A17 | ChatGPT (GPT-6.2) | 2026-11-28 | GitHub error-handling refinement | `js/script.js` | Added explicit dashboard hiding when repository processing fails. |
| A18 | ChatGPT (GPT-6.2) | 2026-11-28 | Lighthouse testing guidance | Chrome DevTools and Lighthouse | Performed desktop and mobile audits and recorded the resulting scores. |
| A19 | ChatGPT (GPT-6.2) | 2026-11-28 | Browser console investigation | Chrome DevTools | Reviewed browser storage and Live Server WebSocket messages and discussed methods for isolating development-environment issues. |
| A20 | ChatGPT (GPT-6.2) | 2026-11-28 | Browser compatibility guidance | Google Chrome and Safari | Performed additional manual browser evaluation using Safari. |
| A21 | ChatGPT (GPT-6.2) | 2026-11-28 | GitHub Pages deployment guidance | Repository settings | Configured deployment from the main branch and confirmed public website access. |
| A22 | ChatGPT (GPT-6.2) | 2026-11-28 | Screenshot and evidence organization | `docs/screenshots/` | Captured application screenshots and organized visual evidence using descriptive filenames. |
| A23 | ChatGPT (GPT-6.2) | 2026-11-28 | Comprehensive README generation | `README.md` | Used AI-generated documentation covering application features, architecture, setup, usage, testing, deployment, and limitations. |
| A24 | ChatGPT (GPT-6.2) | 2026-11-28 | Technical documentation generation | `docs/technical-documentation.md` | Used AI-generated technical explanations, code examples, architecture diagrams, data flows, and design decisions. |
| A25 | ChatGPT (GPT-6.2) | 2026-11-28 | User Guide generation | `docs/user-guide.md` | Used AI-generated visitor instructions, feature walkthroughs, examples, accessibility guidance, and troubleshooting information. |
| A26 | ChatGPT (GPT-6.2) | 2026-11-28 | Testing Report generation | `docs/testing-report.md` | Used AI-generated testing documentation based on recorded Lighthouse results, development observations, source code behavior, and defined test scenarios. |
| A27 | ChatGPT (GPT-6.2) | 2026-11-28 | AI Usage Report generation | `docs/ai-usage-report.md` | Used AI assistance to organize the usage log, commit history, development reflection, evidence requirements, and academic integrity declaration. |
| A28 | ChatGPT (GPT-6.2) | 2026-11-28 | Presentation slide generation | `presentation/slides.pdf`, original PowerPoint | Reviewed the slides and requested removal of visible browser tabs. |
| A29 | ChatGPT (GPT-6.2) | 2026-11-28 | Presentation visual revision | `slides-clean.pdf`, `slides-clean.pptx` | Requested a cleaner website image without browser tabs; revised files were generated. |
| A30 | ChatGPT (GPT-6.2) | 2026-11-28 | Presentation script and revisions | Demonstration script, `presentation/demo-video.mp4` | Requested simpler wording, coverage of all four assignments and a shorter script after rehearsal exceeded six minutes. Video completion was confirmed by the student. |
| A31 | ChatGPT (GPT-6.2) | 2026-11-28 | Recording and responsive demonstration guidance | Presentation workflow | Received Chrome responsive-view and timing guidance; requested a shorter alternative. |
| A32 | ChatGPT (GPT-6.2) | 2026-11-28 | Final evidence organization and report revision | AI evidence ZIP, `docs/ai-usage-report.md` | Preserved existing original artifacts and added available presentation outputs; Updated conversation export was supplied and checked for presentation and evidence-preparation turns. |

### 3.1 Git Workflow Assistance

Throughout the development stages, ChatGPT also provided Git commands and suggested commit messages.

This assistance included:

- Selecting relevant files for commits.
- Creating feature-specific commit messages.
- Adding explicit AI attribution.
- Pushing changes to GitHub.
- Inspecting the working tree.
- Reviewing commit history.
- Creating repository review archives.
- Organizing documentation commits.

These activities occurred throughout the development workflow rather than as a single isolated task.

### 3.2 Documentation Assistance

The README, Technical Documentation, User Guide, Testing Report, and AI Usage Report were substantially drafted with ChatGPT assistance.

Previous assignment documentation was supplied as a reference to maintain continuity in terminology, organization, and technical explanations.

The documentation assistance included generating complete Markdown content, not only proofreading or correcting grammar.

---

## 4. Detailed AI Use Cases

### 4.1 Requirements Analysis and Development Planning

At the beginning of Assignment 4, I used ChatGPT to review the assignment requirements and determine how the existing Assignment 3 portfolio could be extended.

The development plan was organized into the following stages:

1. Repository initialization.
2. Feature development.
3. Code review and quality improvements.
4. Testing and verification.
5. Public deployment.
6. Documentation.
7. Presentation preparation.

AI assistance helped organize the work into manageable tasks and identify dependencies between development activities.

The existing portfolio was retained as the implementation foundation.

### 4.2 Repository Initialization

ChatGPT provided guidance on transferring the existing Assignment 3 implementation into the new Assignment 4 repository.

The existing HTML, CSS, JavaScript, and image assets were preserved.

This prevented unnecessary redevelopment of features that had already been implemented in previous assignments.

The initial Assignment 4 implementation was committed separately to establish a clear development baseline.

### 4.3 Hero Section Enhancement

ChatGPT suggested improving the Home section by adding two direct navigation actions:

- View My Projects.
- Contact Me.

The implementation uses anchor links to navigate to existing page sections.

This approach was appropriate because the application is a single-page portfolio and does not require a routing library.

AI assistance included HTML structure, CSS styling, responsive behavior, and integration guidance.

The existing navy and teal visual identity was preserved.

![Enhanced Home Section](screenshots/home-dark.png)

### 4.4 Technical Skills Section

ChatGPT assisted with designing a dedicated Technical Skills section.

The implementation organizes technologies into four categories using responsive cards and reusable technology tags.

The suggested approach avoided subjective numerical skill ratings.

This was appropriate for a student portfolio because technology tags communicate academic experience without implying unsupported proficiency measurements.

AI assistance included:

- Section organization.
- HTML structure.
- Reusable CSS classes.
- Responsive grid styling.
- Navigation integration.
- Theme consistency.

![Technical Skills Section](screenshots/technical-skills.png)

### 4.5 Feature Selection and Scope Management

During planning, additional project categories and portfolio content were considered.

One suggestion was introducing a Cloud Computing filter.

I questioned whether the additional category was necessary for the current portfolio.

Because the selected projects were already organized into meaningful categories, I decided not to introduce the extra filter.

This decision helped preserve a focused interface and avoided implementing functionality without corresponding project content.

The existing Development and UI/UX Design categories were retained.

### 4.6 Interactive Project Details

ChatGPT generated suggestions for implementing a reusable project details dialog.

The feature was designed to provide more information about selected projects without navigating away from the portfolio.

The implementation uses:

- A native HTML `dialog` element.
- A JavaScript object containing detailed project information.
- HTML `data-project` attributes.
- Event listeners.
- Dynamic DOM updates.
- Reusable list rendering.

The following suggested event-handling approach was integrated:

```javascript
detailsButtons.forEach((button) => {
    button.addEventListener("click", () => {
        openProjectDetails(button.dataset.project);
    });
});
```

The selected project identifier determines which information is displayed.

A shared rendering function updates feature and technology lists.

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

The dialog is displayed using the browser's native modal API:

```javascript
projectDialog.showModal();
```

This implementation demonstrates reusable rendering rather than duplicated project-specific dialog structures.

![Interactive Project Details](screenshots/project-details.png)

### 4.7 Project Dialog Debugging

During implementation, I encountered an editor error indicating that an `img` element did not have a corresponding closing tag.

The error appeared because HTML dialog markup had been placed inside the JavaScript file.

The issue was not simply an incorrect image closing tag. It involved placing markup in the wrong source file.

I shared the editor screenshot with ChatGPT and received guidance on correcting the integration.

The dialog markup was placed in `index.html`, while JavaScript functions and event listeners remained in `js/script.js`.

This experience reinforced the importance of understanding the responsibilities of HTML and JavaScript files.

### 4.8 GitHub Insights Dashboard

ChatGPT assisted with extending the existing GitHub REST API integration.

Instead of introducing an unrelated API, the application reuses repository metadata already retrieved by the portfolio.

The dashboard displays:

- Repository count.
- Total stars.
- Distinct primary language count.
- Total forks received.
- Primary language distribution.

AI assistance included HTML markup, CSS visualization, JavaScript aggregation, percentage calculations, and error-handling guidance.

#### Numerical Aggregation

The suggested implementation uses `reduce()` to calculate total repository stars.

```javascript
const totalStars = repos.reduce(
    (total, repo) => total + (repo.stargazers_count || 0),
    0
);
```

The same approach is used for total forks.

#### Language Frequency Counting

A JavaScript `Map` stores the number of repositories associated with each primary language.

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

#### Percentage Calculation

Language percentages are calculated using:

```javascript
const percentage =
    (count / totalWithLanguage) * 100;
```

Repositories without language information are excluded from the percentage denominator.

#### API Response Reuse

The existing repository retrieval function was modified to calculate insights before limiting the number of displayed repository cards.

```javascript
const allRepos = (await res.json())
    .filter(repo => !repo.fork)
    .sort((a, b) =>
        new Date(b.updated_at) - new Date(a.updated_at)
    );

renderGitHubInsights(allRepos);

const repos = allRepos.slice(0, MAX_REPOS);
```

This allows the dashboard to represent the complete retrieved eligible collection rather than only the six displayed repository cards.

No additional API request is required solely for the dashboard.

#### Observed Dashboard Output

During development, the dashboard displayed eight eligible repositories, three distinct primary languages, zero stars, and zero forks.

The language distribution displayed CSS, JavaScript, and Python.

These values were dynamically retrieved and calculated rather than manually assigned.

![GitHub Insights Dashboard](screenshots/github-insights.png)

### 4.9 Functional Contact Form

The contact form in earlier assignments provided demonstration-only feedback.

For Assignment 4, ChatGPT suggested integrating Formspree to support actual contact message submission while retaining static website hosting.

I created the Formspree form and provided the generated endpoint for integration.

The existing client-side validation functions were preserved.

The previous submission handler was replaced with an asynchronous implementation.

AI-generated suggestions included:

- FormData construction.
- Asynchronous Fetch API requests.
- HTTP response validation.
- Loading feedback.
- Duplicate submission prevention.
- Request cancellation.
- Success and error messages.
- Input preservation after failure.
- Restoration of disabled controls.

The request uses:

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

The implementation checks the HTTP response before displaying success feedback.

```javascript
if (!response.ok) {
    throw new Error("Submission failed");
}
```

This separates valid user input from successful external submission.

The form also uses a Boolean submission flag:

```javascript
let isSubmitting = false;
```

The flag prevents additional simultaneous submissions through the normal interface while a request is pending.

A 15-second timeout is implemented using `AbortController`.

```javascript
const controller = new AbortController();

const timeoutId = setTimeout(() => {
    controller.abort();
}, 15000);
```

The form controls are restored in a `finally` block regardless of the request outcome.

The successful submission feature was tested during development.

![Successful Contact Submission](screenshots/contact-success.png)

### 4.10 Final Code Review

ChatGPT assisted with reviewing the implementation after the major features were completed.

The review considered:

- HTML structure.
- JavaScript syntax.
- CSS organization.
- Existing functionality.
- Responsive behavior.
- Accessibility.
- Relative image paths.
- External request handling.
- Unused assets.
- Search engine optimization.

The review produced a focused set of quality improvements rather than recommending another complete redesign.

The existing three-stylesheet organization and single JavaScript file were retained.

### 4.11 Accessibility Improvements

ChatGPT suggested improving accessibility through:

- Visible keyboard focus indicators.
- Improved button contrast.
- Native dialog functionality.
- Responsive navigation.
- Reduced-motion support.
- Accessible submission states.
- Text-based language percentage labels.

The existing accessibility attributes were preserved where applicable.

The reduced-motion implementation was expanded to cover additional animations and transitions.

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

These changes contributed to the final quality-focused implementation.

### 4.12 Performance and SEO Improvements

AI assistance supported several performance and SEO improvements.

These included:

- Lazy loading for selected project images.
- Removal of an unused image asset.
- Reuse of the existing GitHub API response.
- Preservation of efficient project sorting and filtering.
- Addition of descriptive metadata.
- Avoidance of unnecessary frontend dependencies.

The implementation retained vanilla JavaScript rather than introducing a frontend framework or charting library.

### 4.13 Lighthouse Testing and Interpretation

ChatGPT provided instructions for running Lighthouse audits in Chrome DevTools.

I performed separate desktop and mobile evaluations and supplied screenshots of the results.

An earlier evaluation produced a Performance score of 89 while the page URL included the Contact section fragment.

A subsequent evaluation of the main document URL produced a Performance score of 100.

The final recorded results were:

| Category | Desktop | Mobile |
|---|---:|---:|
| Performance | 100 | 100 |
| Accessibility | 100 | 100 |
| Best Practices | 96 | 96 |
| SEO | 100 | 100 |

ChatGPT assisted with interpreting the results and comparing them with Assignment 3.

The scores were produced by Lighthouse rather than generated or estimated by ChatGPT.

![Desktop Lighthouse Results](screenshots/lighthouse-desktop.png)

![Mobile Lighthouse Results](screenshots/lighthouse-mobile.png)

### 4.14 Browser Console Investigation

During browser evaluation, several console messages appeared.

These included browser storage-related errors and a local development WebSocket connection message.

I supplied screenshots of the console for review.

ChatGPT suggested that some messages could be associated with browser extensions, browser storage, or Live Server behavior.

It also suggested using a private browsing session and a Python HTTP server to isolate development-environment factors.

These explanations were treated as possible causes rather than definitive diagnoses.

Complete elimination of all console messages was not independently established.

### 4.15 Browser Compatibility

ChatGPT provided a checklist for evaluating the website in Safari in addition to Chrome.

The suggested checklist covered:

- Page rendering.
- Navigation.
- Theme switching.
- Project exploration.
- Project details.
- GitHub information.
- Contact form behavior.
- Responsive presentation.

I performed additional manual Safari evaluation during development.

Firefox and Edge were not reported as successfully tested because separate execution evidence was not recorded.

### 4.16 GitHub Pages Deployment

ChatGPT provided step-by-step deployment instructions.

I configured GitHub Pages using:

| Setting | Value |
|---|---|
| Source | Deploy from a branch |
| Branch | `main` |
| Directory | `/ (root)` |
| HTTPS | Enabled |

I saved the repository configuration and confirmed that the public website became accessible.

The deployment was performed through my GitHub repository rather than by an autonomous AI agent.

### 4.17 Documentation Generation

ChatGPT substantially assisted with preparing the final documentation.

The generated documentation includes:

| Document | AI Assistance |
|---|---|
| `README.md` | Comprehensive application overview, setup, features, architecture, deployment, and limitations |
| `technical-documentation.md` | Detailed implementation explanations, algorithms, architecture diagrams, API specifications, and technical decisions |
| `user-guide.md` | Visitor instructions, feature walkthroughs, examples, and troubleshooting |
| `testing-report.md` | Test specifications, recorded results, verification classifications, and testing limitations |
| `ai-usage-report.md` | AI usage disclosure, commit history, learning outcomes, and development reflection |

The documentation was prepared using the development conversation, previous assignment documentation, recorded screenshots, Git history, and available implementation information.

AI assistance included complete Markdown drafts and technical diagrams.

Documentation claims must remain consistent with the submitted source code and available evidence.

---

### 4.18 Presentation and Video Preparation

ChatGPT generated the original presentation slides in PDF and PowerPoint formats and revised the images after I requested that visible browser tabs be removed. Both versions are retained as AI-generated artifacts. ChatGPT also drafted and revised the English presentation script, including the live demonstration, architecture overview, AI integration, technical challenges, innovative solutions, lessons learned, and future work. I requested that the script cover the complete portfolio across all four assignments rather than only Assignment 4. After a rehearsal exceeded six minutes, I requested a shorter version. I completed the video recording. AI assistance also included guidance on Chrome responsive mode and recording timing. The documented AI contribution includes slide and script generation; no AI-generated voice-over or AI video editing is established by the available conversation.

## 5. Git Commit History and AI Attribution

### 5.1 Attribution Approach

AI-assisted commits include the following attribution:

```text
Assisted-by: ChatGPT (GPT-6.2)
```

The attribution was included in commit messages to identify changes developed with AI assistance.

Git history provides a traceable record of the development process.

It does not replace the original conversation or intermediate AI-generated artifacts.

### 5.2 Recorded Commit History

The following table records the repository history through the completion of the Testing Report.

All listed commits were recorded on November 28, 2026.

| ID | Date | Commit Hash | Git Commit Message | AI Tool | AI Assistance |
|---|---|---|---|---|---|
| G01 | 2026-11-28 | `1dd97aa` | Initial commit | Not attributed | Initial repository creation |
| G02 | 2026-11-28 | `d88d43d` | chore: initialize assignment 4 from assignment 3 Assisted-by: ChatGPT (GPT-6.2) | ChatGPT (GPT-6.2) | Repository initialization and development guidance |
| G03 | 2026-11-28 | `26794e6` | feat: enhance hero section with responsive navigation buttons Assisted-by: ChatGPT (GPT-6.2) | ChatGPT (GPT-6.2) | Hero markup, styling, and responsive navigation actions |
| G04 | 2026-11-28 | `94e66af` | feat: add responsive technical skills section Assisted-by: ChatGPT (GPT-6.2) | ChatGPT (GPT-6.2) | Skills section structure, reusable cards, and responsive styling |
| G05 | 2026-11-28 | `1a672d2` | feat: implement interactive project details dialog Assisted-by: ChatGPT (GPT-6.2) | ChatGPT (GPT-6.2) | Dialog markup, structured project data, dynamic rendering, and debugging |
| G06 | 2026-11-28 | `e075b0b` | feat: add dynamic GitHub insights dashboard Assisted-by: ChatGPT (GPT-6.2) | ChatGPT (GPT-6.2) | Repository aggregation, language visualization, and API response reuse |
| G07 | 2026-11-28 | `765ed11` | feat: integrate functional contact form with Formspree Assisted-by: ChatGPT (GPT-6.2) | ChatGPT (GPT-6.2) | Formspree integration, asynchronous submission, loading states, and error handling |
| G08 | 2026-11-28 | `1b5be76` | fix: improve accessibility, responsive layout, SEO and error handling Assisted-by: ChatGPT (GPT-6.2) | ChatGPT (GPT-6.2) | Final code review and quality improvement suggestions |
| G09 | 2026-11-28 | `658fbfa` | docs: add portfolio screenshots and Lighthouse testing evidence Assisted-by: ChatGPT (GPT-6.2) | ChatGPT (GPT-6.2) | Evidence selection, screenshot organization, naming, and Git guidance |
| G10 | 2026-11-28 | `8a151d9` | docs: add comprehensive assignment 4 README with architecture, features, setup, testing and deployment Assisted-by: ChatGPT (GPT-6.2) | ChatGPT (GPT-6.2) | Comprehensive README generation |
| G11 | 2026-11-28 | `780f9eb` | docs: add comprehensive technical documentation covering architecture, implementation, API integration and quality evaluation Assisted-by: ChatGPT (GPT-6.2) | ChatGPT (GPT-6.2) | Technical documentation, implementation explanations, and diagrams |
| G12 | 2026-11-28 | `be2353d` | docs: add comprehensive user guide with feature walkthroughs, accessibility and troubleshooting Assisted-by: ChatGPT (GPT-6.2) | ChatGPT (GPT-6.2) | User Guide generation |
| G13 | 2026-11-28 | `fd6b7d3` | docs: add comprehensive testing and quality assurance report with functional test cases and Lighthouse evidence Assisted-by: ChatGPT (GPT-6.2) | ChatGPT (GPT-6.2) | Testing Report generation and interpretation of available evidence |

### 5.3 Commit Summary

| Commit Category | Count |
|---|---:|
| Initial Repository Commit | 1 |
| Project Foundation Commit | 1 |
| Feature Implementation Commits | 5 |
| Quality Improvement Commits | 1 |
| Documentation and Evidence Commits | 5 |
| Total Recorded Commits | 13 |
| Commits with Explicit AI Attribution | 12 |

These counts describe the recorded repository snapshot through commit `fd6b7d3`.

Subsequent AI report, presentation, and submission-related commits are available in the complete repository history once created.

### 5.4 Repository History

The complete commit history is available at:

[Assignment 4 Commit History](https://github.com/5cvi9/202366050-lamaAlothman-assignment4/commits/main/)

The history can also be inspected locally using:

```bash
git log --oneline
```

For a more detailed history including commit dates:

```bash
git log --pretty=format:"%h | %ad | %s" --date=short
```

### 5.5 Interpretation of AI Attribution

The AI attribution indicates that ChatGPT contributed to the associated development activity.

It does not imply that ChatGPT independently accessed the repository, executed the Git commands, configured external accounts, or performed the manual browser interactions.

The implementation, repository operations, account configuration, and submission decisions were carried out through my development environment.

---

## 6. Benefits of AI Assistance

### 6.1 Structured Development Planning

One of the main benefits of using ChatGPT was organizing Assignment 4 into manageable implementation stages.

The final assignment required development, quality evaluation, deployment, documentation, and presentation preparation.

Dividing these activities into smaller tasks helped maintain a clear development sequence.

### 6.2 Understanding Existing Code

Because Assignment 4 builds on previous assignments, maintaining compatibility with the existing implementation was important.

ChatGPT helped identify where new functionality could reuse existing functions rather than replace them.

Examples include:

- Reusing contact form validation.
- Reusing GitHub repository retrieval.
- Preserving project search and filtering.
- Retaining persistent preferences.
- Reusing CSS theme variables.
- Preserving the existing project structure.

This supported incremental development and reduced unnecessary code duplication.

### 6.3 Learning Through Implementation Examples

AI-generated code examples helped explain how different web technologies interact.

For example, the project details feature combines HTML data attributes, JavaScript objects, DOM manipulation, CSS styling, and native dialog functionality.

The GitHub Insights feature combines asynchronous data retrieval, array processing, frequency counting, and dynamic visualization.

These examples provided practical applications of JavaScript concepts.

### 6.4 Efficient External Service Integration

ChatGPT helped explain how Formspree could be integrated without introducing a custom backend.

This was useful because the portfolio was intended for static hosting through GitHub Pages.

The suggested implementation preserved existing validation while adding asynchronous submission and request management.

### 6.5 Debugging Support

ChatGPT assisted with interpreting editor errors, reviewing screenshots, and identifying possible integration problems.

The dialog markup issue was a useful example of distinguishing between a syntax error and incorrect source file placement.

AI assistance also supported investigation of browser console messages without immediately changing unrelated application code.

### 6.6 Quality Improvement

AI assistance helped identify opportunities to improve:

- Responsive navigation.
- Color contrast.
- Keyboard focus.
- Reduced-motion behavior.
- Image loading.
- SEO metadata.
- Error-state consistency.

These suggestions supported the final quality improvement stage.

### 6.7 Testing Guidance

ChatGPT provided structured testing checklists and instructions for using Lighthouse.

It also helped distinguish between automated quality scores, manual testing, source code verification, and unexecuted test scenarios.

This improved the organization of testing evidence.

### 6.8 Documentation Efficiency

The final assignment required substantial documentation.

ChatGPT assisted with organizing technical explanations, architecture diagrams, feature descriptions, testing tables, and user instructions.

This reduced the effort required to structure the documents and supported consistency across the different deliverables.

However, the generated documentation still requires verification against the final implementation.

---

## 7. Challenges and Limitations of AI Assistance

### 7.1 Integration with an Existing Codebase

AI-generated suggestions must match the actual project structure.

A suggested function or component may be technically reasonable in isolation but incompatible with existing variable names, selectors, or file organization.

During Assignment 4, the implementation was introduced incrementally to reduce this risk.

### 7.2 Incorrect File Placement

The project details implementation initially resulted in HTML markup being placed inside a JavaScript file.

This caused an editor parsing error.

The issue demonstrated that understanding where code belongs is as important as understanding what the code does.

### 7.3 Unnecessary Feature Suggestions

AI can suggest additional functionality that is not necessary for the current application.

For example, a Cloud Computing project filter was considered.

I decided not to include it because the existing selected projects did not require an additional category.

This helped maintain a focused application scope.

### 7.4 Context and Implementation Accuracy

ChatGPT generated technical explanations and documentation based on the available code, screenshots, previous assignment documents, and development conversation.

However, a generated description may contain assumptions if the latest implementation is not available for direct inspection.

Exact identifiers, function signatures, file paths, and implementation details require comparison with the final source code.

### 7.5 Browser Error Interpretation

AI assistance helped identify possible causes of browser console messages.

However, the screenshots alone could not establish the exact cause of every error.

The suggested browser-extension and local-development explanations were therefore treated as hypotheses.

This reinforced the importance of separating probable explanations from confirmed findings.

### 7.6 Testing Limitations

AI-generated test cases do not automatically represent executed tests.

ChatGPT provided expected results for many scenarios, including API failures, request timeouts, invalid inputs, and browser compatibility.

The existence of these test specifications does not prove that every scenario was executed successfully.

The Testing Report distinguishes between observed results, user-confirmed behavior, code-supported expectations, and scenarios without separate execution records.

### 7.7 External Service Dependencies

ChatGPT could provide Formspree integration code and explain its expected behavior.

However, actual submission processing depends on the external service, account configuration, and network conditions.

Similarly, GitHub repository retrieval depends on external API availability.

AI-generated implementation guidance cannot guarantee third-party service availability.

### 7.8 Documentation Length and Repetition

AI-generated documentation can become extensive and may repeat information across multiple files.

For Assignment 4, the documentation was separated according to purpose:

- README for project overview and setup.
- Technical Documentation for implementation details.
- User Guide for visitor instructions.
- Testing Report for verification and evidence.
- AI Usage Report for disclosure and reflection.

Maintaining distinct document responsibilities helps reduce unnecessary duplication.

### 7.9 Academic Responsibility

Using AI does not transfer responsibility for the submitted work to the AI tool.

I remain responsible for the accuracy of the implementation, documentation, testing claims, and academic integrity declaration.

AI-generated suggestions must be understood and verified before submission.

---

## 8. Responsible Use and Modifications

### 8.1 Preserving the Existing Portfolio

I chose to extend the Assignment 3 implementation instead of replacing the entire website.

The original design, selected academic projects, theme functionality, search, filtering, sorting, and repository integration were retained.

This decision maintained continuity across the four assignments.

### 8.2 Choosing the Development Environment

Although Cursor was considered during planning, I decided not to use it for the documented development workflow.

I continued using Visual Studio Code and manually integrated suggestions provided through ChatGPT.

This allowed me to control which files were modified and observe the implementation process.

### 8.3 Rejecting an Unnecessary Project Filter

An additional Cloud Computing category was suggested.

I questioned whether it was necessary and decided not to implement it.

The existing Development and UI/UX Design categories were sufficient for the selected projects.

This was an example of evaluating an AI suggestion against actual application requirements rather than automatically accepting it.

### 8.4 Correcting Project Dialog Integration

When the project dialog markup was placed in the JavaScript file, the editor reported a parsing error.

I shared the error and reviewed the correction.

The HTML markup was moved into the HTML document, while the JavaScript rendering logic remained in `script.js`.

This modification restored the separation between document structure and application behavior.

### 8.5 Reusing the Existing GitHub API

The GitHub Insights Dashboard was implemented using repository metadata already retrieved by the application.

Rather than introducing a second request solely for analytics, the existing response was reused.

This approach reduces unnecessary network requests.

### 8.6 Correct Interpretation of GitHub Statistics

The dashboard's language percentages represent the distribution of repositories by primary language.

They do not represent the percentage of source code written in each language or the portfolio owner's proficiency.

The implementation excludes repositories without primary language information from the percentage denominator.

This distinction was preserved in the documentation.

### 8.7 Preserving Contact Validation

The Formspree integration replaced the previous demonstration-only submission handler.

The existing validation functions were retained.

This avoided duplicating validation logic or weakening the established input requirements.

### 8.8 Managing External Account Configuration

I created and configured the Formspree form and supplied the generated endpoint for integration.

Private account credentials were not required for the frontend implementation.

The application uses a public submission endpoint rather than embedding private authentication secrets.

### 8.9 Maintaining Accurate Failure Feedback

The contact form timeout message states:

> The request timed out. Delivery could not be confirmed.

This wording is more accurate than claiming that the message was definitely not delivered.

An external service may receive a request even if the browser does not receive confirmation before the timeout.

### 8.10 Evaluating Quality Improvements

The final code review produced suggestions related to accessibility, responsive navigation, SEO, lazy loading, and error handling.

The implementation retained the existing lightweight architecture.

A frontend framework, charting library, custom backend, and additional database were not introduced because they were unnecessary for the current application scope.

### 8.11 Using Actual Testing Evidence

The Lighthouse results were obtained through browser execution.

Application screenshots were captured from the actual portfolio interface.

The AI tool assisted with interpretation and organization rather than generating fabricated Lighthouse results or replacement application screenshots.

### 8.12 Maintaining Accurate Documentation

The documentation distinguishes between:

- Existing functionality.
- Newly implemented functionality.
- Recorded test results.
- Expected test behavior.
- Source code verification.
- Known limitations.
- Future improvements.

Features that were considered but not implemented are not presented as completed functionality.

### 8.13 Disclosing AI-Generated Documentation

The final documentation was substantially generated with ChatGPT assistance.

This contribution is explicitly disclosed rather than described only as proofreading or formatting support.

The documentation files must be reviewed against the submitted application before the academic integrity declaration is finalized.

---

## 9. Verification of AI-Assisted Work

### 9.1 Verification Approach

AI-assisted work was evaluated using a combination of:

- Manual source code integration.
- Editor inspection.
- Browser interaction.
- Application screenshots.
- Git history.
- Lighthouse audits.
- Deployment configuration review.

Different verification methods provide different levels of assurance.

### 9.2 Feature Verification

| AI-Assisted Feature | Verification Method | Recorded Outcome |
|---|---|---|
| Repository Initialization | Git status and commit history | Foundation committed |
| Hero Navigation | Browser rendering and screenshot | Enhanced Home section observed |
| Technical Skills | Browser review and screenshots | Skills section implemented |
| Project Details | Editor debugging and application review | Dialog feature implemented |
| GitHub Insights | Live API response and browser screenshot | Statistics and language bars observed |
| Formspree Integration | Contact submission evaluation | Successful submission behavior confirmed during development |
| Accessibility Improvements | CSS review and Lighthouse | Accessibility score of 100 in both recorded modes |
| Performance Improvements | Lighthouse | Performance score of 100 in both final recorded modes |
| SEO Improvements | Metadata review and Lighthouse | SEO score of 100 in both recorded modes |
| Browser Compatibility | Chrome and Safari evaluation | Manual evaluation completed |
| Deployment | GitHub Pages configuration and public access | Public deployment confirmed |
| Documentation | Markdown files and Git history | Documentation files committed through the Testing Report |

### 9.3 Lighthouse Results

| Category | Assignment 3 Mobile | Assignment 4 Desktop | Assignment 4 Mobile |
|---|---:|---:|---:|
| Performance | 97 | 100 | 100 |
| Accessibility | 96 | 100 | 100 |
| Best Practices | 96 | 96 | 96 |
| SEO | 91 | 100 | 100 |

The recorded results demonstrate strong automated quality measurements in the evaluated local development environment.

The comparison is based on recorded audit results rather than a controlled experiment with identical conditions.

### 9.4 Git Verification

Git commands were used to inspect the repository state and development history.

```bash
git status --short
git log --oneline
```

A repository archive was also created for implementation review.

```bash
git archive --format=zip --output=../assignment4-review.zip HEAD
```

These commands supported traceability and review of committed source files.

### 9.5 Verification Boundaries

The following activities are not presented as comprehensively verified:

- Every possible GitHub HTTP failure.
- Every Formspree failure and timeout condition.
- Comprehensive automated regression testing.
- Physical-device testing across all screen sizes.
- Firefox and Edge compatibility.
- Formal security penetration testing.
- Complete screen reader evaluation.
- Complete elimination of browser console messages.
- Production-specific Lighthouse measurements.

These limitations are documented to avoid overstating the available testing evidence.

---

## 10. Learning Outcomes

### 10.1 Incremental Software Development

Assignment 4 reinforced the importance of extending an existing application without unnecessarily replacing working functionality.

I gained practical experience identifying which components could be reused and which required modification.

The development process also demonstrated how feature-specific commits support traceability.

### 10.2 Native HTML Dialogs

The interactive project details feature introduced the native HTML `dialog` element.

I learned how:

- A shared dialog can display information for multiple projects.
- `showModal()` opens a modal dialog.
- `close()` dismisses the dialog.
- Native modal behavior supports keyboard interaction.
- Dynamic content can be inserted before the dialog opens.

### 10.3 Structured JavaScript Data

The project details implementation uses a JavaScript object containing multiple project entries.

Each entry contains properties such as title, image, description, features, technologies, and course information.

This helped demonstrate how structured data can be separated from rendering logic.

### 10.4 HTML Data Attributes

The project details buttons use `data-project` attributes.

JavaScript accesses these identifiers through the `dataset` property.

This provides a direct connection between HTML controls and the corresponding JavaScript data.

### 10.5 Reusable DOM Rendering

The shared list rendering function demonstrated how to:

- Select a target element.
- Remove previous content.
- Iterate through an array.
- Create HTML elements.
- Assign text safely.
- Append generated elements.

The same function can render different project lists without duplicating implementation logic.

### 10.6 Numerical Aggregation with `reduce()`

The GitHub Insights Dashboard uses `reduce()` to calculate total stars and forks.

This demonstrates how an array of objects can be transformed into a single numerical result.

It also illustrates the importance of handling missing values when processing external data.

### 10.7 Frequency Counting with `Map`

The dashboard uses a JavaScript `Map` to count repositories by primary language.

This provided practical experience with key-value collections and frequency aggregation.

I also learned how to convert map entries into an array for sorting and further processing.

### 10.8 Percentage Calculation and Data Interpretation

The language distribution feature demonstrated the importance of selecting an appropriate denominator.

Repositories without language information are excluded from the percentage calculation.

I also learned that independently rounded percentages may not total exactly 100%.

The visualization represents repository distribution rather than source-code composition or programming proficiency.

### 10.9 API Response Reuse

The dashboard calculates statistics from the existing GitHub API response.

This demonstrates that additional functionality does not always require additional network requests.

Processing available data efficiently can improve functionality while preserving a lightweight architecture.

### 10.10 Asynchronous JavaScript

The Formspree integration strengthened my understanding of asynchronous programming using:

- `async`
- `await`
- `fetch()`
- `try`
- `catch`
- `finally`

I learned how asynchronous requests allow the application to remain responsive while waiting for external services.

### 10.11 HTTP Request Methods

The portfolio uses two main HTTP request methods.

| Method | Application Use |
|---|---|
| GET | Retrieves public GitHub repository information |
| POST | Sends contact form information to Formspree |

This provided a practical distinction between retrieving information and submitting user-provided data.

### 10.12 FormData

The contact submission implementation uses `FormData` to collect form values.

I learned that disabled form controls are generally excluded from form data construction.

Therefore, the form data must be collected before disabling the controls during submission.

### 10.13 Submission State Management

The functional contact form introduced several application states:

- Idle.
- Validating.
- Invalid.
- Sending.
- Success.
- Failure.
- Timeout.

Managing these states helps provide understandable feedback and prevents inappropriate repeated interactions.

### 10.14 Request Cancellation

The application uses `AbortController` to limit the waiting period for external requests.

The GitHub request uses a 10-second timeout, while the contact submission uses a 15-second timeout.

This demonstrated how request cancellation can improve failure recovery.

### 10.15 Error Handling and Cleanup

The asynchronous contact implementation uses a `finally` block to restore form controls.

This reinforced the importance of cleanup operations that must occur regardless of success or failure.

The failure path also preserves entered information rather than unnecessarily resetting the form.

### 10.16 Responsive Design

The new components required responsive styling.

I gained additional experience with:

- CSS Grid.
- Flexbox.
- Responsive column counts.
- Viewport-relative dimensions.
- Media queries.
- Wrapped navigation.
- Scrollable dialog content.

### 10.17 Accessibility

The final quality improvement stage reinforced several accessibility concepts:

- Semantic HTML.
- Visible keyboard focus.
- Accessible form feedback.
- Native modal behavior.
- Reduced-motion preferences.
- Color contrast.
- Text alternatives for visual information.

I also learned that a Lighthouse accessibility score does not guarantee complete accessibility compliance.

### 10.18 Performance Evaluation

Lighthouse provided practical experience evaluating website quality.

The variation between the earlier Performance score of 89 and subsequent score of 100 demonstrated that performance measurements depend on testing conditions.

This reinforced the importance of interpreting audit results rather than treating a single score as an absolute measurement.

### 10.19 Deployment

GitHub Pages deployment demonstrated how a static website can be published without maintaining a custom application server.

I gained experience configuring:

- Deployment source.
- Publishing branch.
- Publishing directory.
- Public HTTPS access.

### 10.20 Version Control

The development process reinforced the importance of meaningful Git commits.

Separate commits were used for repository initialization, feature implementation, quality improvements, and documentation.

AI attribution was included in the relevant commit messages.

### 10.21 Technical Documentation

Preparing the final documentation provided experience describing:

- Application architecture.
- Component responsibilities.
- Data processing.
- External APIs.
- Implementation decisions.
- Testing evidence.
- Known limitations.
- Future improvements.

The documentation process also demonstrated the importance of distinguishing expected behavior from recorded execution results.

---

## 11. Student Contributions and Responsibilities

### 11.1 Contribution Breakdown

The following table distinguishes the AI assistance from my role in the development process.

| Activity | AI Contribution | Student Contribution |
|---|---|---|
| Requirements Analysis | Suggested development plan and feature priorities | Supplied assignment context and made scope decisions |
| Repository Initialization | Provided Git commands and workflow guidance | Created and operated the Assignment 4 repository |
| Hero Enhancement | Generated markup and styling suggestions | Integrated the changes and reviewed browser output |
| Technical Skills | Generated component structure and responsive styling | Integrated the section into the existing portfolio |
| Project Details | Generated dialog structure and rendering logic | Integrated the code and addressed file placement issues |
| GitHub Insights | Generated aggregation and visualization code | Applied the changes and observed live dashboard output |
| Formspree | Suggested service integration and asynchronous request code | Created the form, supplied the endpoint, and tested submission |
| Code Review | Identified potential improvements | Applied the selected changes to the project |
| Lighthouse | Provided audit instructions and interpretation | Ran the audits and captured the results |
| Browser Testing | Provided verification scenarios | Performed browser interactions and compatibility evaluation |
| Deployment | Provided configuration instructions | Configured GitHub Pages and confirmed public access |
| Screenshot Evidence | Suggested evidence organization | Captured and organized application screenshots |
| Documentation | Generated substantial Markdown drafts | Integrated the documents and retained responsibility for their accuracy |
| Git History | Suggested commit commands and messages | Executed commits and pushed changes to GitHub |
| Feature Scope | Suggested possible additional functionality | Decided which features were appropriate for the application |

### 11.2 Development Ownership

The project contains substantial AI-assisted implementation and documentation.

My role involved directing the development process, providing project context, selecting appropriate functionality, integrating suggested changes, interacting with the development tools, reviewing application behavior, and managing the repository.

I do not claim that all implementation code or documentation was independently written without AI assistance.

### 11.3 Final Responsibility

I remain responsible for:

- Understanding the submitted source code.
- Explaining the implemented functionality.
- Reviewing the final documentation.
- Verifying the accuracy of testing claims.
- Maintaining the repository.
- Disclosing AI assistance.
- Providing the required evidence.
- Ensuring compliance with academic integrity requirements.

---

## 12. Evolution of AI Usage Across Assignments

### 12.1 Assignment 1

AI assistance primarily supported foundational web development.

The main areas included:

- HTML structure.
- CSS styling.
- Responsive design.
- Basic JavaScript interactions.
- Theme switching.
- Code organization.
- Documentation.

### 12.2 Assignment 2

AI assistance expanded to support interactive functionality.

The main areas included:

- Project category filtering.
- Live search.
- Real-time form validation.
- Empty-state feedback.
- CSS animations.
- Modular stylesheet organization.
- Debugging.

### 12.3 Assignment 3

AI assistance supported more advanced functionality.

The main areas included:

- GitHub REST API integration.
- Asynchronous requests.
- Alphabetical sorting.
- Persistent preferences.
- Request timeouts.
- Error handling.
- DOM optimization.
- Technical documentation.

### 12.4 Assignment 4

AI assistance supported the completion of the final application.

The main areas included:

- Reusable interactive project details.
- Structured JavaScript project data.
- GitHub data aggregation.
- Dynamic language visualization.
- Functional Formspree submission.
- Asynchronous submission states.
- Accessibility and performance improvements.
- SEO.
- Deployment.
- Comprehensive documentation.

### 12.5 Comparative Summary

| Assignment | Primary AI-Assisted Development Focus |
|---|---|
| Assignment 1 | Foundational web development |
| Assignment 2 | Interactive functionality and user feedback |
| Assignment 3 | Advanced JavaScript and external API integration |
| Assignment 4 | Complete application development, quality assurance, deployment, and documentation |

The progression reflects the increasing technical complexity of the portfolio across the course.

---

## 13. AI Evidence and Intermediate Artifacts

### 13.1 Primary AI Conversation

| Property | Details |
|---|---|
| Conversation Title | Assignment4-SWE343 |
| AI Tool | ChatGPT |
| Model | GPT-6.2 |
| Primary Development Date | November 28, 2026 |
| Conversation Scope | Planning, implementation, debugging, testing, deployment, and documentation |

The conversation title is preserved exactly as used in ChatGPT.

The course associated with this assignment is SWE 363 - Web Engineering.

### 13.2 Conversation Evidence

The primary conversation contains evidence of AI-assisted development activities, including:

- Assignment planning.
- Feature suggestions.
- Implementation instructions.
- Generated code snippets.
- Debugging discussions.
- Screenshots supplied during development.
- User decisions regarding feature scope.
- Testing instructions.
- Lighthouse results interpretation.
- Deployment guidance.
- Documentation drafts.
- Git workflow guidance.

The original conversation is the primary evidence of the interaction between the student and the AI tool.

### 13.3 Intermediate Artifact Requirements

Intermediate artifacts represent AI-generated outputs before subsequent student integration or modification.

Examples include:

- Original HTML suggestions.
- Original CSS suggestions.
- Original JavaScript suggestions.
- Proposed implementation alternatives.
- Initial debugging suggestions.
- Original documentation drafts.
- Generated technical diagrams.
- Testing checklists.

Intermediate artifacts should preserve the original AI output rather than being reconstructed from the final submitted source code.

### 13.4 Intermediate Artifact Index

The following index identifies relevant original outputs from the development conversation.

| Artifact Reference | AI Usage ID | Original Output |
|---|---|---|
| A01 | A01 | Assignment development plan |
| A02 | A02 | Repository initialization and Git instructions |
| A03 | A03 | Hero enhancement implementation suggestions |
| A04 | A04 | Technical Skills implementation suggestions |
| A05 | A05 | Additional feature and category suggestions |
| A06 | A06 | Interactive project dialog implementation |
| A07 | A07 | Project dialog debugging and integration corrections |
| A08-github-insights.html | A08 | Original GitHub Insights HTML markup |
| A09-github-insights.css | A09 | Original GitHub Insights CSS styling |
| A10-github-insights.js | A10 | Original GitHub Insights JavaScript logic |
| A11-contact-form.html | A11 | Original Formspree form markup suggestions |
| A12-contact-submission.js | A12 | Original asynchronous contact submission handler |
| A13-contact-form.css | A13 | Original contact loading-state styling |
| A14 | A14 | Final code review recommendations |
| A15 | A15 | SEO, lazy loading, and asset cleanup suggestions |
| A16 | A16 | Accessibility and responsive design suggestions |
| A17 | A17 | GitHub error-handling refinement |
| A18 | A18 | Lighthouse evaluation instructions |
| A19 | A19 | Browser console investigation guidance |
| A20 | A20 | Browser compatibility testing checklist |
| A21 | A21 | GitHub Pages deployment instructions |
| A22 | A22 | Screenshot organization and evidence guidance |
| A23 | A23 | Original comprehensive README draft |
| A24 | A24 | Original Technical Documentation draft |
| A25 | A25 | Original User Guide draft |
| A26 | A26 | Original Testing Report draft |
| A27 | A27 | Original AI Usage Report draft |

The evidence index in the ZIP maps the original responses and extracted snippets to these activities. Presentation artifacts A28–A32 are also included.

### 13.5 Evidence Organization

The AI evidence submission should preserve the complete original conversations and relevant intermediate artifacts.

The evidence can be organized into the following structure:

```text
AI-Evidence/
├── conversations/
│   └── Assignment4-SWE343
├── artifacts/
│   ├── planning/
│   ├── implementation/
│   ├── debugging/
│   ├── testing/
│   ├── deployment/
│   └── documentation/
└── evidence-index.md
```

The original conversation export retains its actual exported file format.

### 13.6 Application Screenshot Evidence

Application screenshots are maintained separately in the project repository.

| Evidence File | Description |
|---|---|
| `home-dark.png` | Enhanced Home section in dark mode |
| `home-light.png` | Home section in light mode |
| `technical-skills.png` | Technical Skills section |
| `technical-skills-light.png` | Technical Skills section in light mode |
| `project-section.png` | Selected academic projects |
| `projects.png` | Project exploration controls |
| `project-details.png` | Interactive project details |
| `github-repositories.png` | Dynamic repository information |
| `github-insights.png` | GitHub Insights Dashboard |
| `connect-section.png` | Contact section |
| `contact-success.png` | Successful submission feedback |
| `lighthouse-desktop.png` | Desktop Lighthouse results |
| `lighthouse-mobile.png` | Mobile Lighthouse results |

These screenshots provide visual evidence of the actual application and recorded testing results.

They are not substitutes for the original AI conversation.

### 13.7 Evidence Submission

The complete AI evidence package is prepared separately from the public repository for the required Blackboard submission.

The repository contains the AI Usage Report, source code, documentation, screenshots, and Git attribution.

The separate evidence package contains the original conversation and intermediate AI outputs.

Presentation assistance is disclosed in Section 4.18 and entries A28–A32. The original and revised slides are included in the updated evidence archive. The supplied updated conversation export includes presentation preparation, script revisions, recording guidance, and the request confirming video completion. Original responses and script versions are preserved in the evidence archive. The export contains image and attachment references rather than embedded attachment bytes; available original slide files are included separately.

### 13.8 Evidence Integrity

The following principles apply to the evidence submission:

- Preserve original conversations.
- Do not selectively remove relevant AI interactions.
- Preserve original intermediate outputs.
- Do not fabricate intermediate artifacts.
- Distinguish original AI output from final integrated source code.
- Preserve actual Git commit identifiers.
- Do not report unexecuted tests as successful.
- Include subsequent AI-assisted work before final submission.

---

## 14. Critical Reflection

### 14.1 AI as a Development Support Tool

Using ChatGPT throughout Assignment 4 demonstrated that AI can support multiple stages of software development.

It can generate implementation suggestions, explain unfamiliar concepts, assist with debugging, organize testing procedures, and prepare documentation.

However, AI assistance does not eliminate the need to understand the application.

The developer must still evaluate whether generated suggestions are appropriate for the actual project.

### 14.2 Importance of Context

The quality of AI assistance depends partly on the information supplied.

Providing the existing implementation, screenshots, error messages, previous documentation, and Git history helped make the suggestions more relevant.

Without sufficient context, generated code may assume different identifiers, structures, or implementation details.

This experience reinforced the importance of supplying accurate project information and checking suggestions against the existing codebase.

### 14.3 Importance of Independent Decisions

Not every proposed improvement was necessary.

The decision to reject an additional Cloud Computing filter demonstrates that feature selection should be based on application needs rather than the number of suggested features.

Similarly, retaining vanilla JavaScript and avoiding a custom backend helped preserve the application's simplicity.

### 14.4 Importance of Verification

The project dialog integration issue demonstrated that generated code can produce errors when placed incorrectly.

The browser console investigation also demonstrated that AI explanations may identify possible causes without establishing a definitive diagnosis.

These experiences reinforced the importance of inspecting actual application behavior and verifying technical assumptions.

### 14.5 Importance of Accurate Evidence

Lighthouse scores, application screenshots, and Git commits provide concrete development evidence.

However, each evidence type has limitations.

A screenshot demonstrates a recorded visual state.

A Git commit demonstrates that changes were recorded.

A Lighthouse report demonstrates the result of a specific automated evaluation.

None of these individually establishes that every application behavior has been exhaustively tested.

### 14.6 Importance of Transparent AI Disclosure

AI contributed substantially to both the implementation and documentation of Assignment 4.

Transparent disclosure is therefore necessary.

The usage log, Git attribution, original conversation, intermediate artifacts, and reflection provide complementary records of AI-assisted development.

### 14.7 Overall Reflection

The most important lesson from using AI during this assignment is that effective AI-assisted development requires active participation.

The developer must understand the existing application, evaluate suggested changes, identify unnecessary complexity, integrate code carefully, review actual behavior, and document the work accurately.

AI can accelerate implementation and provide useful explanations, but responsibility for the final application remains with the student.

---

## 15. Conclusion

ChatGPT (GPT-6.2) was used extensively throughout Assignment 4 to support planning, implementation, debugging, quality improvement, testing guidance, deployment, and documentation.

The AI-assisted development process contributed to several meaningful application enhancements:

- Improved Home navigation.
- Dedicated Technical Skills section.
- Reusable interactive project details.
- Dynamic GitHub Insights Dashboard.
- Functional Formspree contact submission.
- Improved accessibility.
- Responsive navigation.
- Expanded SEO metadata.
- Public GitHub Pages deployment.

The development process also provided practical learning opportunities involving structured JavaScript data, DOM manipulation, data aggregation, asynchronous HTTP communication, request cancellation, submission state management, responsive design, accessibility, and version control.

The recorded Lighthouse evaluations achieved scores of 100 for Performance, Accessibility, and SEO, and 96 for Best Practices in both desktop and mobile local evaluations.

The repository history explicitly identifies AI-assisted changes through commit attribution.

Overall, AI was used as a substantial development and learning resource while the implementation decisions, manual integration, external account configuration, browser interactions, repository management, and final submission responsibilities remained with the student.

---

## 16. AI Usage Declaration

I declare that this report and the attached evidence document all of my AI use in this assignment, with complete and unedited conversations, and that I understand and can explain all the code I submitted. I understand that undeclared AI use or a false declaration will be treated as plagiarism according to KFUPM regulations.

**Name:** Lama Alothman

**Student ID:** 202366050

**Course:** SWE 363 - Web Engineering

**Assignment:** 4 - Personal Web Application

**AI Tool:** ChatGPT (GPT-6.2)

**Primary AI Conversation:** Assignment4-SWE343

**Date:** November 28, 2026



---

## Supporting Documentation

| Document | Description |
|---|---|
| [README](../README.md) | Project overview, setup, features, and deployment |
| [Technical Documentation](technical-documentation.md) | Architecture, implementation, algorithms, and technical decisions |
| [User Guide](user-guide.md) | Visitor instructions and application walkthroughs |
| [Testing Report](testing-report.md) | Testing procedures, recorded results, and verification limitations |
| [Application Screenshots](screenshots/) | Visual application and testing evidence |
| [Git Commit History](https://github.com/5cvi9/202366050-lamaAlothman-assignment4/commits/main/) | Development history and AI attribution |
| [Live Application](https://5cvi9.github.io/202366050-lamaAlothman-assignment4/) | Publicly deployed portfolio |

---

**End of AI Usage Report**

SWE 363 - Web Engineering  
Assignment 4 - Personal Web Application  
Lama Alothman - 202366050
