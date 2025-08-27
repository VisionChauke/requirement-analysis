## What is Requirement Analysis?

Requirement Analysis is the process of identifying, gathering, and documenting the needs and expectations of stakeholders for a software system. It serves as the foundation of the Software Development Lifecycle (SDLC), ensuring that the project team clearly understands **what the system should do** before moving into design and implementation.

During this phase, developers, analysts, and stakeholders collaborate to define the functional and non-functional requirements of the system. These requirements are then analyzed for feasibility, completeness, consistency, and clarity, and are documented in a Software Requirements Specification (SRS).

### Importance of Requirement Analysis in SDLC:
1. **Clear Understanding of Goals** – It ensures all stakeholders have a shared vision of the system’s objectives.
2. **Minimizes Errors** – Identifying requirements early reduces misunderstandings and costly changes later in the development process.
3. **Effective Resource Allocation** – Helps in prioritizing features, which leads to efficient use of time, budget, and manpower.
4. **Foundation for Design and Development** – Acts as a blueprint for the design, coding, and testing phases.
5. **Enhances Quality** – Well-defined requirements lead to software that meets user expectations and performs reliably.

In summary, Requirement Analysis is a critical step in the SDLC as it bridges the gap between stakeholder needs and the technical solution, ensuring that the final product delivers real value.
# Requirement Analysis

## What is Requirement Analysis?
Requirement Analysis is the process of identifying, gathering, and documenting the needs and expectations of stakeholders for a software system. It serves as the foundation of the Software Development Lifecycle (SDLC), ensuring that the project team clearly understands **what the system should do** before moving into design and implementation.

During this phase, developers, analysts, and stakeholders collaborate to define the functional and non-functional requirements of the system. These requirements are then analyzed for feasibility, completeness, consistency, and clarity, and are documented in a Software Requirements Specification (SRS).

---

## Why is Requirement Analysis Important?
Requirement Analysis is critical in the SDLC because it ensures alignment between business needs and the final product. Here are three key reasons why it is important:

1. **Reduces Development Errors**  
   Clearly defined requirements prevent misunderstandings and minimize costly rework during later stages of development.

2. **Improves Resource Management**  
   By prioritizing features, teams can allocate time, budget, and effort effectively.

3. **Ensures Stakeholder Satisfaction**  
   Proper analysis guarantees that the system meets user expectations and solves the intended problems.

---

## Key Activities in Requirement Analysis
The Requirement Analysis process involves several key activities:

- **Requirement Gathering**  
  Collecting information from stakeholders, clients, and end-users about their needs and expectations.

- **Requirement Elicitation**  
  Using techniques such as interviews, surveys, brainstorming, or workshops to extract detailed requirements.

- **Requirement Documentation**  
  Recording requirements formally, often in the form of a Software Requirements Specification (SRS).

- **Requirement Analysis and Modeling**  
  Evaluating requirements for feasibility, consistency, and clarity, and creating models such as diagrams to visualize the system.

- **Requirement Validation**  
  Confirming with stakeholders that documented requirements accurately reflect their needs before development begins.

---

## Types of Requirements
In Requirement Analysis, requirements are generally divided into **Functional** and **Non-functional** requirements.

### Functional Requirements
These define **what the system should do** (the specific behaviors or functions).  
**Example for Booking Management System**:
- The system must allow users to create, modify, and cancel bookings.  
- The system should send email confirmations after a booking is made.  
- The system must enable users to view available rooms before booking.  

### Non-functional Requirements
These define **how the system performs** its functions, focusing on quality attributes.  
**Example for Booking Management System**:
- The system should handle up to 500 concurrent bookings without crashing.  
- Page load times should not exceed 2 seconds under normal load.  
- The system must comply with data privacy regulations (e.g., GDPR).  

---

## Use Case Diagrams
Use Case Diagrams are visual representations of the interactions between users (actors) and the system. They help in understanding system functionality and the roles of different actors.

**Benefits of Use Case Diagrams:**
- Simplifies communication between stakeholders and developers.  
- Provides a clear overview of system scope and interactions.  
- Serves as a foundation for creating detailed requirements and test cases.  

Below is the Use Case Diagram for the Booking Management System:

alx-booking-uc.png
---

## Acceptance Criteria
Acceptance Criteria are predefined conditions that a feature must satisfy to be accepted by stakeholders. They help ensure that the delivered system meets business requirements and is testable.

**Importance of Acceptance Criteria:**
- Provides measurable conditions for validating features.  
- Ensures that stakeholders and developers share the same understanding of success.  
- Reduces ambiguity in requirements.  

**Example (Checkout Feature in Booking Management System):**
- The system should allow users to review their booking summary before payment.  
- The system must accept valid credit/debit card payments.  
- The user should receive a confirmation email within 5 minutes of completing the payment.  
- The system must prevent booking confirmation if payment fails.  
