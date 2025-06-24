### Table of Contents
- [Use Case Diagram](#use-case-diagram)
- [Functional Requirements](#functional-requirements)
- [User Stories](#user-stories)
- [Quality Attribute Requirements](#quality-attribute-requirements)
- [Quality Attribute Scenarios](#quality-attribute-scenarios)
- [Constraints](#constraints)

## Use Case Diagram
![image](https://github.com/user-attachments/assets/84600562-58c2-4234-b1aa-4cb8143c0803)

## Functional Requirements

- FR1: The system shall provide a web-based graphical user interface for patients.
- FR2: The system’s patient user interface shall have a navigable map view of the Gothenburg area.
- FR3: The system’s patient user interface shall allow users to reserve/book a time slot for a dentist appointment.
- FR4: The system’s patient user interface shall allow users to cancel reserved/booked time slots.
- FR5: The system shall have a notification system for users.
  - FR5.1: The system shall notify the patient on the website when suitable slots become available.
  - FR5.2: The system shall notify the user about the state of their reservation (confirmed, rejected, or canceled).
- FR6: The system shall react to simultaneous bookings by making changes in availability visible in the patient interface.
- FR7: The system shall be usable in a range of different devices such as smartphones, laptops, and tablets.
- FR8: The system shall allow dentists to manage their appointments such as seeing appointments and canceling appointments.
- FR9: The system shall allow the creation/registration of clinics and dentists in the database.

## User Stories

- US1: As a patient, I want to have a graphical user interface, so that I can interact with the system in an intuitive way. \[FR1\]
  - Acceptance Criteria
    - The user interface allows the user to navigate through 4 different sub-pages. Profile, Book Appointment, Your Appointments, and Preferences.
    - The Profile page displays the user’s upcoming appointments.
- US2: As a patient, I want to have a navigable map, so that I can select the nearest dentist clinic to me. \[FR2\]
  - Acceptance Criteria
    - The Home page displays a navigable map that shows the different dentists clinics available.
    - The map is resizable. The user can zoom in/out and maximize/minimize it.
- US3: As a patient, I want to be able to select and book time slots for my dentist appointments, so that I can book a dentist appointment. \[FR3\]
  - Acceptance Criteria
    - The Book Appointment page allows the user to select an available slot and book it.
- US4: As a patient, I want to be able cancel my reserved/booked appointments, so that I can cancel my unwanted reserved/booked appointments at will. \[FR4\]
  - Acceptance Criteria
    - The Your Appointments page allows the user to select a booked appointment and cancel it.
- US5: As a patient, I want to be able to put in a preferred time-window, so that I can be notified when a slot becomes available for booking. \[FR5.1\]
  - Acceptance Criteria
    - The Preferences page shows a selection options for days of the week and time-windows for which the user can be notified about.
    - The user can select whether or not they receive notifications.
- US6: As a patient, I want to be notified about the state of my appointment, so that I can be informed and prepare accordingly. \[FR5.2\]
  - Acceptance Criteria
    - If the next appointment has been moved or canceled, the user gets a notification with appropriate instructions.
- US7: As a patient, I want to see changes in availability of appointment time slots, so that I can see if any become available or unavailable in real time. \[FR6\]
  - Acceptance Criteria
    - If an available slot is booked while a user is looking for an appointment in the Book Appointment page, the page gets updated accordingly in real time.
    - If a user tries to book an already booked appointment, the page sends an appropriate response message.
- US8: As a user, I want to access the website on my mobile device, so that I can access it on the go. \[FR7\]
  - Acceptance Criteria
    - The main user interface is responsive for at least 2 different screen sizes.
- US9: As a dentist, I want to be able to register/cancel my slots, so that I can manage my appointments accordingly. \[FR8\]
  * Acceptance Criteria
    * The Dentist API, allows dentists to register new slots.
    * The Dentist API allows dentists to cancel registered slots.
- US10: As a clinic, I want to be able to register our institution in the system, so clients can book appointments with us. \[FR9\]
  * Acceptance Criteria:
    * The _Dentist API_, allows the creation/registration of clinics in the system.
    * The _Dentist API_ allows the creation of dentists for a given clinic in the system.

## Quality Attribute Requirements

- QAR1: The system shall appropriately handle standard errors leading to 99.99% uptime. \[availability\]
- QAR2: The system shall handle all processes efficiently such that the spare capacity/percentage of utilization of services is exactly proportional to the number of working services \[performance\]
  - “Resource-handling shall be mindful, e.g. stopped components must unsubscribe from the MQTT broker fulfilling the contract.” - from assignment description
- QAR3: The system shall have testable components and use reasonable testing strategies such as unit and integration testing with a 90% chance of finding a fault by next test. \[testability\]

## Quality Attribute Scenarios

Availability

![QAS_availability](uploads/2c2b5cf42129ebdbb53142304e2b1209/QAS_availability.jpg)

Performance

![QAS_performance](uploads/07d035cf31baa6ec71ddb7cd870b6762/QAS_performance.jpg)

Testability

![QAS_testability](uploads/e21e3360d5619c4c1a43ac27ed877ca9/QAS_testability.jpg)

## Constraints

- The system must be ready by January 9th, 2024.
- The system must use MQTT for intercommunication in the backend/server side/middleware.
- The system must consist of at least four distributed components that are unaware of the physical location of the others (distribution transparency).
- The system must run components in different processes.