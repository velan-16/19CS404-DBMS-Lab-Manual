# ER Diagram Workshop – Submission Template

## Objective
To understand and apply ER modeling concepts by creating ER diagrams for real-world applications.

## Purpose
Gain hands-on experience in designing ER diagrams that represent database structure including entities, relationships, attributes, and constraints.

---

# Scenario A: City Fitness Club Management

**Business Context:**  
FlexiFit Gym wants a database to manage its members, trainers, and fitness programs.

**Requirements:**  
- Members register with name, membership type, and start date.  
- Each member can join multiple programs (Yoga, Zumba, Weight Training).  
- Trainers assigned to programs; a program may have multiple trainers.  
- Members may book personal training sessions with trainers.  
- Attendance recorded for each session.  
- Payments tracked for memberships and sessions.

### ER Diagram:
<img width="1100" height="662" alt="647747704-ad036d12-250e-4c40-b316-fa57b11b3b67" src="https://github.com/user-attachments/assets/fd933ce2-e7da-4111-8977-a28d753a6df1" />


### Entities and Attributes

<img width="1105" height="372" alt="647747861-dfef9204-a1df-4e2e-8595-9ef0267fbd40" src="https://github.com/user-attachments/assets/1a7cdb09-c217-4536-add0-d482c5e5465f" />


### Relationships and Constraints

<img width="1107" height="377" alt="647748041-11acf043-099e-4749-8380-2b5bcedc4688" src="https://github.com/user-attachments/assets/4f4122b0-3af0-4b30-8b1a-98889ad901bf" />


### Assumptions
- Each session involves exactly one trainer and one member.
- Programs are predefined (Yoga, Zumba, Weight Training, etc.).
- Payments are only for membership or session bookings.

---

# Scenario B: City Library Event & Book Lending System

**Business Context:**  
The Central Library wants to manage book lending and cultural events.

**Requirements:**  
- Members borrow books, with loan and return dates tracked.  
- Each book has title, author, and category.  
- Library organizes events; members can register.  
- Each event has one or more speakers/authors.  
- Rooms are booked for events and study.  
- Overdue fines apply for late returns.

### ER Diagram:
<img width="1056" height="702" alt="647748617-9c52a6aa-7b3c-4e1e-b903-34d9902ab5fb" src="https://github.com/user-attachments/assets/ef0d3772-b18f-487d-8594-bde2510ff51d" />


### Entities and Attributes

<img width="928" height="305" alt="647748789-366707a3-bb27-4414-999b-055eeac30c81" src="https://github.com/user-attachments/assets/aba40bc1-e323-46fe-8d1b-38a149750531" />


### Relationships and Constraints

<img width="762" height="175" alt="647748899-b4d65aec-95bb-4064-83db-6c94cfd0c302" src="https://github.com/user-attachments/assets/7d6a8eef-7526-47ea-8474-b9456bfaff42" />


### Assumptions
- Books can be borrowed multiple times by different Members.
- Each Event happens in one Room at a specific time.
- A Speaker can participate in multiple Events.

---

# Scenario C: Restaurant Table Reservation & Ordering

**Business Context:**  
A popular restaurant wants to manage reservations, orders, and billing.

**Requirements:**  
- Customers can reserve tables or walk in.  
- Each reservation includes date, time, and number of guests.  
- Customers place food orders linked to reservations.  
- Each order contains multiple dishes; dishes belong to categories (starter, main, dessert).  
- Bills generated per reservation, including food and service charges.  
- Waiters assigned to serve reservations.

### ER Diagram:
<img width="1102" height="545" alt="647749054-1003fdb5-07d7-4e1e-a4d1-ee7cec2bd3b4" src="https://github.com/user-attachments/assets/54dd15fb-1a63-4073-913d-4dfa48035e3a" />


### Entities and Attributes

<img width="927" height="266" alt="647749206-3e791302-b11e-484d-9dcc-5696cf47969c" src="https://github.com/user-attachments/assets/68fbd84f-991b-4dcf-85c5-3779d2d575b5" />


### Relationships and Constraints

<img width="802" height="205" alt="647749389-b23b7c81-7b33-4352-b82d-066bcac40051" src="https://github.com/user-attachments/assets/ca9613fc-c6fe-4238-9615-a30056599634" />

### Assumptions
- One reservation uses one table and one waiter.
- Bill is generated automatically after service.
- Customer details stored for every reservation.

---

## Instructions for Students

1. Complete **all three scenarios** (A, B, C).  
2. Identify entities, relationships, and attributes for each.  
3. Draw ER diagrams using **draw.io / diagrams.net** or hand-drawn & scanned.  
4. Fill in all tables and assumptions for each scenario.  
5. Export the completed Markdown (with diagrams) as **a single PDF**
