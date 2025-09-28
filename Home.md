# Portfolio Portal  

**Team:** CtrlFreaks  
**Client:** EPI-USE Africa  
**Course:** COS301 – Software Engineering (University of Pretoria, 2025)  

---

## 📌 Project Purpose  

**Portfolio Portal** is an immersive 3D portfolio website generator.  
It allows users to upload their CVs and instantly generate interactive, dynamic, and visually engaging portfolio websites.  

A **template selection algorithm** analyzes the CV to recommend the most suitable 3D portfolio environment. The generated website runs locally, and users can export/share the generated code.  

---

## 👥 Meet the Team

| Name                 | Role         | Student Number | Description                                                                                                                                                                                                                                                                                                                                                                           | LinkedIn                                                                           | Profile |
| -------------------- | ------------ | -------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ------- |
| **Angelique Breedt** | Group Leader + Developer | u23542838      | I am a BSc Computer Science student working as group leader for CTRL Freaks on the PortfolioPortal system. I am responsible for ensuring the group is on track and that tasks are accurately delegated. I am also responsible for communication with the client and AL mentor. My focus is on the backend development.                                                                | [LinkedIn](https://www.linkedin.com/in/angelique-breedt/)                          | [GitHub](https://github.com/angiexbreedt) |
| **Eric Booyens**     | Developer    | u05127824      | I am in my third year of studying BSc Computer Science with statistics electives at the University of Pretoria. My strengths include my strong work ethic, my willingness and ability to learn, my problem solving skills, and my charming looks. My focus is on the backend development.                                                                                             | [LinkedIn](https://www.linkedin.com/in/eric-booyens-60a736353/)                    | [GitHub](https://github.com/Eric-Booyens) |
| **Keegan Walker**    | Developer    | u22693760      | I am in my last year of study as a motivated BSC Information and Knowledge Systems student. I am an experienced full-stack developer with a broad programming knowledge in Angular, Ionic, JavaScript and Python. My specialty is database systems, such as PostgreSQL and I am eager to create technology that enriches the user experiences.                                        | [LinkedIn](https://www.linkedin.com/in/keegan-walker-2144a0324/)                   | [GitHub](https://github.com/K33gan123) |
| **Nabegh Muhra**     | Developer    | u23661268      | I’m a third-year Information and Knowledge Systems student with strong full-stack development experience. I’ve built clean, responsive front ends using React and handled everything from routing to authentication and database integration on the back end with Node.js, Express, Vue and MongoDB. I’m comfortable working with Git, Docker, and deploying real-world applications. | [LinkedIn](https://www.linkedin.com/in/nabegh-muhra-222446252/)                    | [GitHub](https://github.com/Nmuhra) |
| **Christopher Yoko** | Developer    | u22857941      | I am a BSc Information and Knowledge Systems student with a strong background in design and frontend development. I currently work part-time as a web designer, where I focus on creating intuitive and visually engaging user interfaces.                                                                                                                                            | [LinkedIn](https://www.linkedin.com/in/chris-yoko-73a79a257/?originalSubdomain=za) | [GitHub](https://github.com/PawnParser) |

---

👉 See also:  
- [Features](./Features.md)  
- [Setup & Installation](./Setup.md)  
- [Usage Examples](./Usage.md)  
- [Contributing](./Contributing.md)  
- [Credits](./Credits.md)  

## Testing Policy
---

### 1. Introduction

The purpose of this Testing Policy is to establish a standardised framework for testing activities within **Portfolio Portal**. Testing ensures that the application meets both **functional** and **non-functional** requirements, maintains high quality, and provides users with a reliable and engaging 3D portfolio experience.  

As the **Portfolio Portal** transforms traditional CVs into immersive, interactive websites, the system must perform accurately, consistently, and securely across various environments and devices. This document defines the objectives, scope, responsibilities, standards, tools, and methodologies for testing throughout the project lifecycle.

---

### 2. Objectives of Testing

- **Verify** that the system meets all functional requirements (e.g., CV upload, text extraction, 3D template generation).
- **Validate** non-functional requirements, including **performance**, **usability**, **availability**, and **security**.
- **Detect** and **resolve defects** early to minimise risk and development costs.
- **Ensure** consistent quality across all releases.
- **Build** stakeholder confidence in the reliability of **Portfolio Portal**.

---

### 3. Scope of Testing

The following components of the system are in **scope** for testing:

- **CV upload functionality** (file formats, OCR extraction).
- **Template rendering** in 3D environments.
- **User interactions** with generated portfolio sites.
- **Compatibility** across browsers (Chrome, Firefox, Edge, Safari) and devices (desktop, mobile, tablet).
- **API integration** (resume parsing, template selection).
- **Security features** (data privacy, file upload validation).

---

### 4. Testing Strategy

#### Levels of Testing

- **Unit Testing**: Validate individual functions (e.g., CV text extraction, template loader).
- **Integration Testing**: Ensure modules (e.g., CV parsing → template selection → rendering) work together.
- **System Testing**: Validate complete workflow from CV upload to portfolio generation.
- **User Acceptance Testing (UAT)**: Involve stakeholders to ensure business goals are met.

#### Types of Testing

- **Functional Testing**: Confirm features behave as expected.
- **Performance Testing**: Stress/load testing of portfolio rendering.
- **Usability Testing**: Ensure intuitive navigation and accessibility.
- **Security Testing**: Protect against malicious file uploads, data breaches.
- **Regression Testing**: Ensure updates don’t break existing functionality.

---

### 5. Testing Standards & Best Practices

- Follow **IEEE 829** (Software Test Documentation Standard).
- Follow **ISTQB** guidelines for terminology and processes.
- Apply **Test-Driven Development (TDD)** where feasible.
- **Automate** repetitive tests (using Jest, Cypress, Selenium).
- Maintain traceability between **requirements**, **test cases**, and **defects**.

---

### 6. Roles and Responsibilities

Each team member is responsible for the testing of components they worked on:

- **OCR & Text Extraction**: Eric
- **Template Selection Algorithm**: Angelique
- **Social Media Integration**: Keegan
- **Profile Section and Data Storage**: Nabegh
- **3D Model and Three.js Integration**: Chris

---

### 7. Test Environment

#### Hardware

- Standard desktop & mobile configurations for testing.

#### Software

- **Browsers**: Latest stable versions of Chrome, Firefox, Edge, Safari.
- **Backend**: Node.js.
- **Database**: Supabase.
- **Cloud Hosting**: Railway.

#### Tools

- **Unit Testing**: Jest.
- **End-to-End Testing**: Cypress.
- **Performance Testing**: JMeter/Locust.
- **Security Testing**: OWASP ZAP.

---

### 8. Defect Management

All defects to be logged in **GitHub Issues**.

#### Each defect will include:

- **Unique ID**, **severity**, and **priority**.
- **Steps to reproduce**, **screenshots/logs**.
- **Assigned developer**, and **status** (open, in-progress, fixed, verified).

#### Prioritization:

- **Critical**: Blocking issues (e.g., file upload crash).
- **High**: Major feature broken (e.g., 3D template not rendering).
- **Medium**: Usability or minor logic errors.
- **Low**: Cosmetic/UI issues.

---

### 9. Entry and Exit Criteria

#### Entry Criteria:

- Requirements are **finalised**.
- **Development environment** stable.
- **Test cases** prepared.

#### Exit Criteria:

- All **critical** and **high** defects resolved.
- **Test coverage** ≥ 80%.
- **UAT approval** obtained.

---

### 10. Risk Management

#### Risks:

- **OCR inaccuracies** leading to wrong data extraction.
- **Browser incompatibility** issues.
- **High rendering load** causing performance bottlenecks.

#### Mitigation Strategies:

- Run **compatibility tests** early to identify browser-specific issues.
- Use **fallback solutions** for OCR errors, such as manual corrections or alternative methods for text extraction.
- **Optimize** the 3D rendering pipeline to handle complex assets efficiently.

---

### 11. Deliverables

- **Test Plan**: The overall strategy, scope, and approach for testing.
- **Test Cases**: Detailed test scenarios, including manual and automated tests.
- **Test Reports**: Regular progress updates, defect summaries, and coverage metrics.
- **Final Test Summary**: A comprehensive release readiness document.

---

### 12. Continuous Testing & CI/CD

- Integrate **automated tests** into the **CI/CD pipeline** (GitHub Actions, GitLab CI).
- Ensure **regression tests** run on every build.
- Block **deployments** on failed critical test cases.

---