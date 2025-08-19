# 1. Architectural structural design & requirements

# 1.1. Architectural Design Strategy

### **Chosen Strategy**: Design Based on Quality Requirements

#### Justification:

Given the innovative and performance-sensitive nature of our system (which includes real-time 3D rendering, OCR processing, and user-generated content), we prioritized non-functional quality requirements that are most critical for a smooth and secure user experience. Key among these are:

- **Availability** (the system should be reliably accessible)
- **Performance** (responsive OCR and 3D rendering)
- **Usability** (clean, intuitive UI)
- **Maintainability** (modular code that supports easy updates like adding new templates)
- **Security** (protecting user data through authentication and safe file handling)

Instead of beginning with functional decomposition or testing strategies, this strategy ensures we focus on building an architecture that can grow, adapt, and remain stable throughout development and user interaction, aligning with our long-term project goals and constraints.

This strategy allows us to build a system that is resilient, performant, and user-friendly, which is crucial for a portfolio generator meant to impress employers.

---

# 1.2. Architectural Styles & Architectural Design

## Primary Architectural Styles:

Portfolio Portal employs a hybrid architectural approach to effectively separate concerns, facilitate maintainability, and promote scalability. The primary styles are:

## 1.2.1. Client-Server Architecture

This is the foundational pattern. The React frontend (client) runs in the user's browser and communicates over HTTP with a centralised Node.js/Express backend (server). This clear separation allows for independent development, deployment, and scaling of the frontend and backend tiers.

## 1.2.2. Service-Oriented Architecture (SOA)

Our system is decomposed into several clearly defined and independently manageable modules:

- **Authentication and User Management Service** - handles user sign-up, login, and session management via Supabase Auth
- **File Upload and Storage Service** - manages the secure reception and temporary storage of user-uploaded CVs
- **CV Analysis Service** - encapsulates the OCR processing and template selection algorithm
- **Portfolio Generation and 3D Rendering Service** - handles logic for instantiating the chosen 3D template with the user's extracted data
- **Deployment Service** - manages the build process and deployment of the generated portfolio React app to a hosting platform

**Justification:** SOA allows us to develop, update, and scale these capabilities independently. For example, we could swap the OCR provider or change the template selection algorithm, without affecting the file upload or authentication logic. This modularity directly supports maintainability and performance, by allowing potential future scaling of individual services.

Each of these services communicates via well-defined APIs, making SOA an ideal choice. This architecture allows:

- **Separation of concerns** (e.g., OCR is decoupled from frontend logic)

- **Independent testing and development**

Moreover, our backend is built using Node.js + Express.js, which naturally supports REST APIs, aligning well with SOA principles. Enables modular development where different team members can work on OCR processing, template selection algorithms, and 3D rendering independently.

## 1.2.3. Model-View-Controller (MVC)

- **Models** (`server/app/models`): Define the data structure and interact with the Supabase database (e.g., User, Template, Portfolio)
- **Controllers** (`server/app/controllers`): Handle the application logic for specific routes. They process HTTP/REST Model Services, and send responses (e.g., `authController.js`, `portfolioController.js`)
- **Views:** In an API-driven backend, the "View" is the JSON response sent to the client. The React frontend acts as the consumer and presenter of this data.

**Justification:** MVC provides a clean separation of concerns between data management, user interface, and business logic, essential for maintaining the complex 3D rendering and CV processing workflows. This makes the codebase highly organised, testable, and maintainable. It allows multiple developers to work on business logic, data access, and API endpoints simultaneously, without conflict. We chose the MVC pattern because it aligns closely with the structure of our web application and addresses multiple architectural constraints and quality requirements:

- **Separation of concerns** ensures the frontend, backend logic, and data are independently maintainable.

- **Supports modularity and testability**, especially important for a year-long project with evolving features (e.g., adding new 3D templates).

- **Enables our team to work in parallel** — frontend developers focus on the view, while backend developers handle API logic.

- **Enhances security** by centralizing access control logic in the controller layer and enforcing RLS at the model layer.

- **Supports performance and availability** by offloading computation-heavy tasks (like OCR) to the backend, while keeping rendering on the client-side.

- **Fits naturally with our tech stack:** React/Three.js for the View, Node.js/Express for the Controller, and Supabase for the Model.

## Justification for this Hybrid Approach:

The combination of Client-Server, MVC, and SOA is ideal for this project. Client-Server provides the macro-structure, MVC organises the separation of the data and business logic for that data (model), the UI/frontend (view), and the middleman between the model and the view. SOA defines the modular, logical components within the backend. This hybrid directly addresses some of our quality goals:

- **Performance:** Intensive tasks (like OCR) are offloaded to dedicated services on the backend
- **Maintainability:** Changes are isolated to specific services or MVC components
- **Security:** A clear API boundary allows for centralised security middleware (e.g. input validation, authentication checks) in the controllers.

---