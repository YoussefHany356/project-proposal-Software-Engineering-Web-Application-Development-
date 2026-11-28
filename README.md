# project-proposal-Software-Engineering-Web-Application-Development-

🎓 OfficeHours — Automated Academic Consultation & Appointment Booking Platform

Course: Software Engineering & Web Application Development

Department: AI Department — Faculty of Computers and Information Technology

Supervisor: Dr. Ahmed Mohamed Negm

📄 Download Full Official Proposal (PDF)

👥 Project Team

#

Student Name

Student ID

1

Sarah Mohamer Ayman

24030300

2

Mennatallah Mohamed Alsayed

24030258

3

Abdelrahman Sameh Meryt

24030187

4

Youssef Hanny

25030532

📌 1. Introduction & Problem Statement

Background

Office hours are dedicated time slots when instructors and teaching assistants stay available to answer students' academic questions. In most departments, these hours are unstructured and unscheduled—students simply arrive and wait in line.

The Problem

Crowding & Wasted Time: Multiple students arrive simultaneously and wait in long queues.

Schedule Uncertainty: Students may arrive only to find the instructor unavailable or the schedule changed.

Overlapping & Lost Inquiries: Appointments overlap, and academic questions pile up in instructors' email inboxes.

Proposed Solution

OfficeHours is a streamlined web platform that organizes academic consultations. Instructors publish their weekly available time slots, while students search for instructors, pick an open slot, and book it with a brief reason for their visit. Every slot tracks a clear lifecycle status (Available, Booked, Completed, or Cancelled).

Key Objectives

Enable instructors to add, edit, and cancel their available time slots.

Allow students to search instructors by name or department and book slots with a visit reason.

Prevent Double Booking even under simultaneous concurrent requests.

Provide personalized dashboards with clear real-time status tracking for all appointments.

Deliver a responsive UI compatible with both mobile phones and laptops.

Enforce strict role-based access control (RBAC) and data ownership privacy.

Project Scope

In Scope: Dual roles (Student & Instructor), slot CRUD management, instructor search, atomic slot booking, cancellations, completion marking, and role-specific dashboards.

Out of Scope (v1.0): Live video meetings, automated email/SMS notifications, payment gateways, admin super-panel, and external calendar sync (planned for future releases).

📋 2. Requirements Analysis

2.1 System Actors

Student: Searches for instructors, views available slots, books an appointment with a reason, and manages/cancels their own bookings.

Instructor: Publishes available time slots, edits/removes unbooked slots, views student visit reasons, and marks meetings as completed.

2.2 Functional Requirements

ID

Requirement Description

Actor

FR-01

Register and log in with a specific role (Student or Instructor).

Both

FR-02

Create an available time slot with date, start time, and end time.

Instructor

FR-03

Edit an existing slot while its status is still Available.

Instructor

FR-04

Cancel or remove a slot.

Instructor

FR-05

Search instructors by department or name.

Student

FR-06

View all available time slots for a selected instructor.

Student

FR-07

Book an available slot and attach a short visit reason.

Student

FR-08

Automatically reject any booking request for an unavailable slot.

System

FR-09

Cancel an existing booking.

Student / Instructor

FR-10

Mark a booked appointment as Completed after the session.

Instructor

FR-11

Display a personal dashboard showing the user's own slots or bookings.

Both

FR-12

Display clear slot statuses (Available, Booked, Completed, Cancelled).

System

2.3 Non-Functional Requirements

ID

Category

Implementation Strategy

NFR-01

Concurrency Handling

Prevents double booking using a single database transaction and an atomic conditional UPDATE.

NFR-02

Responsive UI

Built with mobile-first responsive CSS frameworks (Bootstrap or Tailwind CSS).

NFR-03

Security & RBAC

Passwords are stored as cryptographic hashes; every API request validates authentication tokens, user roles, and resource ownership.

NFR-04

Usability

Minimal-click booking flow with clear feedback messages (e.g., 409 Conflict if a slot was just taken).

NFR-05

Data Integrity

ACID transactions ensure booking steps either fully commit or completely roll back.

🏗️ 3. System Architecture & UML Diagrams

3.1 Three-Tier Architecture

OfficeHours follows a clean Three-Tier Architecture separating the presentation interface, RESTful business logic, and relational data storage.

flowchart LR
    subgraph Presentation["Presentation Layer"]
        UI["Web Browser<br/>(HTML, CSS, JS / Bootstrap or Tailwind)<br/>Responsive UI"]
    end

    subgraph Application["Application Layer (REST API)"]
        Auth["Auth & Roles"]
        Slots["Slot Management"]
        Booking["Booking Service"]
        Dash["Dashboard Service"]
    end

    subgraph Data["Data Layer"]
        DB[("SQLite / MySQL<br/>Users | Time Slots | Appointments")]
    end

    UI <-->|"HTTP / JSON"| Application
    Application <-->|"SQL"| DB


3.2 Use Case Diagram

flowchart LR
    Student(["👤 Student"])
    Instructor(["👨‍🏫 Instructor"])

    subgraph System["OfficeHours System"]
        UC1(["Search Instructors"])
        UC2(["Browse Available Slots"])
        UC3(["Book Appointment"])
        UC4(["Register / Log in"])
        UC5(["View My Appointments"])
        UC6(["Cancel Appointment"])
        UC7(["Manage Slots (Add / Edit / Remove)"])
        UC8(["Mark Appointment Completed"])
    end

    Student --- UC1
    Student --- UC2
    Student --- UC3
    Student --- UC4
    Student --- UC5
    Student --- UC6

    UC4 --- Instructor
    UC5 --- Instructor
    UC6 --- Instructor
    UC7 --- Instructor
    UC8 --- Instructor


3.3 Class Diagram

classDiagram
    class User {
        -int id
        -String name
        -String email
        -String passwordHash
        -String role
        +register()
        +login()
        +logout()
    }

    class Student {
        -String universityId
        +searchInstructors()
        +bookAppointment(slot, reason)
        +cancelAppointment(id)
        +viewMyAppointments()
    }

    class Instructor {
        -String department
        +addSlot()
        +editSlot()
        +removeSlot()
        +completeAppointment(id)
        +viewSchedule()
    }

    class TimeSlot {
        -int id
        -Date date
        -Time startTime
        -Time endTime
        -SlotStatus status
        +isAvailable()
        +changeStatus()
    }

    class Appointment {
        -int id
        -String reason
        -DateTime createdAt
        +create()
    }

    User <|-- Student
    User <|-- Instructor
    Student "1" --> "*" Appointment : makes
    Instructor "1" --> "*" TimeSlot : offers
    Appointment "0..1" -- "1" TimeSlot : is booked as


3.4 Sequence Diagram: Booking an Appointment (Concurrency Safe)

sequenceDiagram
    actor Student
    participant UI as Web UI
    participant API as Backend API
    participant DB as Database

    Student->>UI: 1. Choose slot, enter reason, click Book
    UI->>API: 2. POST /api/appointments (slot_id, reason, token)
    API->>API: 3. Verify token & role == Student
    API->>DB: 4. BEGIN; UPDATE time_slots SET status='Booked'<br/>WHERE id=? AND status='Available'
    DB-->>API: 5. Number of rows updated

    alt 1 row updated (Slot was available)
        API->>DB: 6. INSERT INTO appointments (slot_id, student_id, reason); COMMIT
        API-->>UI: 7. 201 Created
        UI-->>Student: 8. Show booking confirmation
    else 0 rows updated (Slot already booked or cancelled)
        API->>DB: 9. ROLLBACK
        API-->>UI: 10. 409 Conflict
        UI-->>Student: 11. Show error & refresh slot list
    end


3.5 State Machine Diagram: Time Slot Lifecycle

stateDiagram-v2
    [*] --> Available : Instructor creates slot
    Available --> Booked : Student books slot
    Available --> Cancelled : Instructor removes slot
    Booked --> Completed : Instructor marks completed
    Booked --> Cancelled : Student or Instructor cancels
    Completed --> [*]
    Cancelled --> [*]


Current State

Event / Trigger

Next State

Triggered By

Available

Student books the slot

Booked

Student

Available

Instructor removes the slot

Cancelled

Instructor

Booked

Meeting takes place

Completed

Instructor

Booked

Booking is cancelled

Cancelled

Student or Instructor

🗄️ 4. Database Schema

The database consists of three normalized tables, keeping time_slots.status as the single source of truth:

users: id (PK), name, email (Unique), password_hash, role (student | instructor), department, university_id.

time_slots: id (PK), instructor_id (FK $\rightarrow$ users.id), slot_date, start_time, end_time, status (Default: Available).

appointments: id (PK), slot_id (FK $\rightarrow$ time_slots.id, UNIQUE), student_id (FK $\rightarrow$ users.id), reason, created_at.

🔌 5. REST API Endpoints

Method

Endpoint

Access

Description

POST

/api/auth/register

Public

Register a new Student or Instructor account

POST

/api/auth/login

Public

Authenticate and receive an access token

GET

/api/instructors?department=&name=

Student

Search instructors by department or name

GET

/api/instructors/{id}/slots

Student

List available slots for a specific instructor

POST

/api/slots

Instructor

Publish a new available time slot

PUT

/api/slots/{id}

Instructor (Owner)

Edit an unbooked (Available) slot

DELETE

/api/slots/{id}

Instructor (Owner)

Cancel/remove a slot

POST

/api/appointments

Student

Book an available slot with a visit reason

GET

/api/appointments/me

Student / Instructor

Retrieve the authenticated user's appointments

PATCH

/api/appointments/{id}/cancel

Owner

Cancel an existing booking

PATCH

/api/appointments/{id}/complete

Instructor (Owner)

Mark a booked session as Completed

🔒 6. Concurrency & Double-Booking Prevention

To guarantee that two students clicking Book simultaneously never reserve the same slot, the backend combines two layers of protection:

Atomic Conditional Update: The UPDATE query only modifies rows where status = 'Available'. Because the database serializes row locks, only the first request updates 1 row; the second updates 0 rows and receives an HTTP 409 Conflict.

Database-Level Unique Constraint: The slot_id column in appointments has a UNIQUE constraint as a hard safeguard against duplicate bookings.

BEGIN TRANSACTION;

UPDATE time_slots
SET status = 'Booked'
WHERE id = :slot_id
  AND status = 'Available';

-- If rows_updated == 1:
INSERT INTO appointments (slot_id, student_id, reason, created_at)
VALUES (:slot_id, :student_id, :reason, CURRENT_TIMESTAMP);
COMMIT;

-- Else (rows_updated == 0):
ROLLBACK; -- Return HTTP 409 Conflict


🛠️ 7. Proposed Technology Stack & Testing Plan

Technology Stack

Frontend: HTML5, CSS3, JavaScript with Bootstrap or Tailwind CSS

Backend: Python (Flask / FastAPI) or Node.js (Express)

Database: SQLite or MySQL

Testing: pytest (Python) or Jest (Node.js)

Key API Test Cases (T-01 – T-14)

Authentication & RBAC (T-01–T-03, T-06, T-10, T-13): Verify registration, duplicate email rejection, invalid login (401), and unauthorized cross-user actions (403).

Slot & Booking Lifecycle (T-04, T-05, T-07, T-11, T-12, T-14): Validate time ranges, booking flow (201), cancellation, completion, and instructor search filtering.

Concurrency Stress Test (T-08, T-09): Simulate simultaneous booking requests for the same slot and verify that exactly one succeeds (201) while the other fails cleanly with 409 Conflict.

🚀 8. Future Work

Automated Email / SMS booking confirmations and reminders.

Recurring weekly slot generation for instructors.

Administrator dashboard for department and user management.

Google Calendar / Outlook synchronization.

Group consultation slots and integrated video meeting links.

📚 References

I. Sommerville, Software Engineering, 10th ed. Harlow, U.K.: Pearson, 2016.

Object Management Group, OMG Unified Modeling Language (OMG UML), Version 2.5.1, 2017.

SQLite Consortium, "Transaction", SQLite Documentation.

Bootstrap, Flask, FastAPI, and Express Official Documentation.
