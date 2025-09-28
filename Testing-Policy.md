# Testing Policy   
---

## 1. Introduction

The purpose of this Testing Policy is to establish a standardised framework for testing activities within **Portfolio Portal**. Testing ensures that the application meets both **functional** and **non-functional** requirements, maintains high quality, and provides users with a reliable and engaging 3D portfolio experience.  

As **Portfolio Portal** transforms traditional CVs into immersive, interactive websites, the system must perform **accurately**, **consistently**, and **securely** across various environments and devices. This document defines the objectives, scope, responsibilities, standards, tools, and methodologies for testing throughout the project lifecycle.

---

## 2. Objectives of Testing

- **Verify** that the system meets all functional requirements (e.g., CV upload, text extraction, 3D template generation).
- **Validate** non-functional requirements, including **performance**, **usability**, **availability**, and **security**.
- **Detect** and **resolve defects** early to minimise risk and development costs.
- **Ensure** consistent quality across all releases.
- **Build** stakeholder confidence in the reliability of **Portfolio Portal**.

---

## 3. Scope of Testing

The following components of the system are in **scope** for testing:

- **CV upload functionality** (file formats, OCR extraction).
- **Template rendering** in 3D environments.
- **User interactions** with generated portfolio sites.
- **Compatibility** across browsers (Chrome, Firefox, Edge, Safari) and devices (desktop, mobile, tablet).
- **API integration** (resume parsing, template selection).
- **Security features** (data privacy, file upload validation).

---

## 4. Testing Strategy

### Levels of Testing

- **Unit Testing**: Validate individual functions (e.g., CV text extraction, template loader).
- **Integration Testing**: Ensure modules (e.g., CV parsing → template selection → rendering) work together.
- **System Testing**: Validate complete workflow from CV upload to portfolio generation.
- **User Acceptance Testing (UAT)**: Involve stakeholders to ensure business goals are met.

### Types of Testing

- **Functional Testing**: Confirm features behave as expected.
- **Performance Testing**: Stress/load testing of portfolio rendering.
- **Usability Testing**: Ensure intuitive navigation and accessibility.
- **Security Testing**: Protect against malicious file uploads, data breaches.
- **Regression Testing**: Ensure updates don’t break existing functionality.

---

## 5. Testing Standards & Best Practices

- Follow **IEEE 829** (Software Test Documentation Standard).
- Follow **ISTQB** guidelines for terminology and processes.
- Apply **Test-Driven Development (TDD)** where feasible.
- **Automate** repetitive tests (using Jest, Cypress, Selenium).
- Maintain traceability between **requirements**, **test cases**, and **defects**.

---

## 6. Roles and Responsibilities

Each team member is responsible for the testing of components they worked on:

- **OCR & Text Extraction**: Eric
- **Template Selection Algorithm**: Angelique
- **Social Media Integration**: Keegan
- **Profile Section and Data Storage**: Nabegh
- **3D Model and Three.js Integration**: Chris

---

## 7. Test Environment

### Hardware

- Standard desktop & mobile configurations for testing.

### Software

- **Browsers**: Latest stable versions of Chrome, Firefox, Edge, Safari.
- **Backend**: Node.js.
- **Database**: Supabase.
- **Cloud Hosting**: Railway.

### Tools

- **Unit Testing**: Jest.
- **End-to-End Testing**: Cypress.
- **Performance Testing**: JMeter/Locust.
- **Security Testing**: OWASP ZAP.

---

## 8. Defect Management

All defects to be logged in **GitHub Issues**.

### Each defect will include:

- **Unique ID**, **severity**, and **priority**.
- **Steps to reproduce**, **screenshots/logs**.
- **Assigned developer**, and **status** (open, in-progress, fixed, verified).

### Prioritization:

- **Critical**: Blocking issues (e.g., file upload crash).
- **High**: Major feature broken (e.g., 3D template not rendering).
- **Medium**: Usability or minor logic errors.
- **Low**: Cosmetic/UI issues.

---

## 9. Entry and Exit Criteria

### Entry Criteria:

- Requirements are **finalised**.
- **Development environment** stable.
- **Test cases** prepared.

### Exit Criteria:

- All **critical** and **high** defects resolved.
- **Test coverage** ≥ 80%.
- **UAT approval** obtained.

---

## 10. Risk Management

### Risks:

- **OCR inaccuracies** leading to wrong data extraction.
- **Browser incompatibility** issues.
- **High rendering load** causing performance bottlenecks.

### Mitigation Strategies:

- Run **compatibility tests** early to identify browser-specific issues.
- Use **fallback solutions** for OCR errors, such as manual corrections or alternative methods for text extraction.
- **Optimize** the 3D rendering pipeline to handle complex assets efficiently.

---

## 11. Deliverables

- **Test Plan**: The overall strategy, scope, and approach for testing.
- **Test Cases**: Detailed test scenarios, including manual and automated tests.
- **Test Reports**: Regular progress updates, defect summaries, and coverage metrics.
- **Final Test Summary**: A comprehensive release readiness document.

---

## 12. Continuous Testing & CI/CD

- Integrate **automated tests** into the **CI/CD pipeline** (GitHub Actions, GitLab CI).
- Ensure **regression tests** run on every build.
- Block **deployments** on failed critical test cases.

---