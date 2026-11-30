# Database Schema Design – Smart Clinic Management System

## 1. Overview

The Smart Clinic Management System uses two databases, MySQL and MongoDB, to manage and store application data.

- **MySQL:** Stores relational data, including patients, doctors, appointments, and admin accounts.
- **MongoDB:** Stores prescription records using a flexible document-based structure.

MySQL is integrated using Spring Data JPA and Hibernate, while MongoDB uses Spring Data MongoDB for document persistence.

### Database Technologies

| Database | Purpose | Integration |
|---|---|---|
| MySQL | Patients, doctors, appointments, admin | Spring Data JPA / Hibernate |
| MongoDB | Prescriptions | Spring Data MongoDB |

---

# Part A: MySQL Database Schema

## 2. MySQL Tables

The MySQL database consists of four primary tables:

1. `patients`
2. `doctors`
3. `appointments`
4. `admin`

### 2.1 Patients Table

Stores patient registration details and account information.

| Column | Data Type | Constraints |
|---|---|---|
| patient_id | BIGINT | PRIMARY KEY, AUTO_INCREMENT |
| name | VARCHAR(100) | NOT NULL |
| email | VARCHAR(150) | NOT NULL, UNIQUE |
| password | VARCHAR(255) | NOT NULL |
| phone | VARCHAR(15) | NOT NULL, UNIQUE |
| gender | VARCHAR(10) | NULL |
| date_of_birth | DATE | NULL |
| address | TEXT | NULL |
| created_at | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP |

**Purpose:**
- Stores patient personal and login information.
- Maintains unique email addresses and phone numbers.
- Connects patients with their appointments through `patient_id`.

### 2.2 Doctors Table

Stores doctor profiles, specialization, and availability information.

| Column | Data Type | Constraints |
|---|---|---|
| doctor_id | BIGINT | PRIMARY KEY, AUTO_INCREMENT |
| name | VARCHAR(100) | NOT NULL |
| email | VARCHAR(150) | NOT NULL, UNIQUE |
| password | VARCHAR(255) | NOT NULL |
| phone | VARCHAR(15) | NOT NULL, UNIQUE |
| specialization | VARCHAR(100) | NOT NULL |
| qualification | VARCHAR(150) | NULL |
| experience | INT | NULL |
| availability_status | BOOLEAN | DEFAULT TRUE |
| created_at | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP |

**Purpose:**
- Stores doctor profile and authentication information.
- Maintains specialization and professional details.
- Tracks doctor availability.

### 2.3 Appointments Table

Stores appointment bookings between patients and doctors.

| Column | Data Type | Constraints |
|---|---|---|
| appointment_id | BIGINT | PRIMARY KEY, AUTO_INCREMENT |
| patient_id | BIGINT | FOREIGN KEY, NOT NULL |
| doctor_id | BIGINT | FOREIGN KEY, NOT NULL |
| appointment_date | DATE | NOT NULL |
| start_time | TIME | NOT NULL |
| end_time | TIME | NOT NULL |
| status | VARCHAR(20) | NOT NULL, DEFAULT 'PENDING' |
| reason | TEXT | NULL |
| created_at | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP |

**Foreign Keys:**
- `patient_id` references `patients(patient_id)`.
- `doctor_id` references `doctors(doctor_id)`.

**Purpose:**
- Maintains patient appointment bookings.
- Associates appointments with patients and doctors.
- Tracks appointment dates, timings, and statuses.

### 2.4 Admin Table

Stores administrator login credentials and account information.

| Column | Data Type | Constraints |
|---|---|---|
| admin_id | BIGINT | PRIMARY KEY, AUTO_INCREMENT |
| username | VARCHAR(50) | NOT NULL, UNIQUE |
| email | VARCHAR(150) | NOT NULL, UNIQUE |
| password | VARCHAR(255) | NOT NULL |
| created_at | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP |

**Purpose:**
- Stores administrator authentication details.
- Provides access to the admin dashboard.
- Allows administrators to manage doctors, patients, and appointments.

---

## 3. MySQL Database Relationships

| Relationship | Type | Description |
|---|---|---|
| Patients → Appointments | One-to-Many | One patient can book multiple appointments. |
| Doctors → Appointments | One-to-Many | One doctor can have multiple appointments. |
| Admin → Other Tables | Management Relationship | Admin manages system records through application services. |

### Relationship Rules

- Each appointment belongs to exactly one patient.
- Each appointment is assigned to exactly one doctor.
- A patient can have multiple appointments.
- A doctor can have multiple appointments, provided their time slots do not overlap.
- Admin accounts manage the system but do not require direct foreign key relationships with other tables.

---

## 4. MySQL Constraints and Data Integrity

| Constraint | Implementation |
|---|---|
| PRIMARY KEY | Unique identifier for every record. |
| FOREIGN KEY | Maintains relationships between patients, doctors, and appointments. |
| NOT NULL | Ensures mandatory fields contain values. |
| UNIQUE | Prevents duplicate emails, usernames, and phone numbers. |
| AUTO_INCREMENT | Automatically generates primary key values. |
| DEFAULT | Assigns default values to fields such as appointment status and creation timestamp. |

### Additional Validation

- Email addresses must follow a valid email format.
- Phone numbers must contain valid digits and follow the expected format.
- Passwords must be securely hashed before storage.
- Appointment end time must be later than start time.
- Appointment status must belong to predefined values such as `PENDING`, `CONFIRMED`, `COMPLETED`, or `CANCELLED`.

Format validation and business rules should additionally be enforced in the Spring Boot application.

---

## 5. Referential Integrity and Business Rules

### 5.1 Patient Deletion

- Deleting a patient should not automatically delete their appointment history.
- Use `ON DELETE RESTRICT` for the patient foreign key.
- Prefer soft deletion or account deactivation to preserve historical records.

### 5.2 Doctor Deletion

- Doctors with existing appointments should not be permanently deleted.
- Use account deactivation or an inactive status instead.
- Preserve historical appointment records.

### 5.3 Appointment Overlapping

- A doctor must not have two appointments scheduled during overlapping time periods.
- The application must check existing appointments before confirming a new booking.
- Perform the availability check and booking operation transactionally to prevent simultaneous booking conflicts.

### 5.4 Appointment Duration

- Each appointment should have a fixed duration of one hour.
- The end time should be calculated automatically from the selected start time.

---

# Part B: MongoDB Database Schema

## 6. MongoDB Collection

The Smart Clinic Management System uses MongoDB to store prescription records separately from the MySQL relational database.

**Database:** MongoDB

**Collection:** `prescriptions`

A prescription contains medical information, medicine details, dosage instructions, medical notes, and additional metadata.

MongoDB is suitable for this collection because it supports flexible document structures, nested objects, and arrays.

### 6.1 Prescriptions Collection Structure

| Field | Data Type | Description |
|---|---|---|
| _id | ObjectId | Unique prescription identifier |
| patient_id | Long | References patient ID in MySQL |
| doctor_id | Long | References doctor ID in MySQL |
| appointment_id | Long | References appointment ID in MySQL |
| diagnosis | String | Patient's diagnosis |
| medicines | Array of Objects | List of prescribed medicines |
| notes | String | Additional medical instructions |
| tags | Array of Strings | Medical categories or keywords |
| follow_up_date | Date | Recommended follow-up date |
| metadata | Object | Additional prescription information |
| created_at | Date | Prescription creation timestamp |
| updated_at | Date | Last modification timestamp |

**Note:** `patient_id`, `doctor_id`, and `appointment_id` reference records in MySQL. MongoDB does not enforce foreign key constraints across databases.

### 6.2 Example MongoDB Document

```json
{
  "_id": {
    "$oid": "674a9f12b8c4d6e7f1234567"
  },
  "patient_id": 101,
  "doctor_id": 205,
  "appointment_id": 501,
  "diagnosis": "Seasonal Flu",
  "medicines": [
    {
      "name": "Paracetamol",
      "dosage": "500mg",
      "frequency": "Twice a day",
      "duration": "5 days",
      "instructions": "Take after meals"
    },
    {
      "name": "Cetirizine",
      "dosage": "10mg",
      "frequency": "Once a day",
      "duration": "3 days",
      "instructions": "Take before bedtime"
    }
  ],
  "notes": "Drink plenty of fluids and take adequate rest.",
  "tags": [
    "General Medicine",
    "Fever",
    "Seasonal Flu"
  ],
  "follow_up_date": {
    "$date": "2026-12-08T00:00:00Z"
  },
  "metadata": {
    "consultation_type": "In-person",
    "prescription_status": "Active",
    "version": 1
  },
  "created_at": {
    "$date": "2026-12-01T10:30:00Z"
  },
  "updated_at": {
    "$date": "2026-12-01T10:30:00Z"
  }
}
```

### 6.3 Embedded Medicines Array

The `medicines` field contains an array of embedded documents.

Each medicine includes:

- `name`: Name of the prescribed medicine.
- `dosage`: Required medicine dosage.
- `frequency`: How frequently the medicine should be taken.
- `duration`: Total medication duration.
- `instructions`: Additional usage instructions.

This structure allows multiple medicines to be stored within a single prescription document.

### 6.4 Tags Array

The `tags` field stores keywords related to the prescription, such as:

- General Medicine
- Fever
- Seasonal Flu
- Allergy

These tags help categorize and filter prescription records.

### 6.5 Metadata Object

The `metadata` field stores additional information about the prescription, including:

- Consultation type.
- Prescription status.
- Document version.

Using an embedded object allows additional metadata fields to be introduced without changing a fixed relational table structure.

---

## 7. MongoDB Relationships with MySQL

The MongoDB `prescriptions` collection maintains logical references to the MySQL tables.

| MongoDB Field | MySQL Table | Referenced Column |
|---|---|---|
| patient_id | patients | patient_id |
| doctor_id | doctors | doctor_id |
| appointment_id | appointments | appointment_id |

### Relationship Rules

1. Each prescription belongs to one patient.
2. Each prescription is created by one doctor.
3. Each prescription is associated with an appointment.
4. One patient can have multiple prescriptions.
5. One doctor can create multiple prescriptions.
6. An appointment can have one or more prescription records if the application allows revisions or multiple prescriptions.

---

## 8. MongoDB Design Considerations

- MongoDB automatically generates a unique `_id` for every document.
- Embedded documents are used for medicine details and metadata.
- Patient, doctor, and appointment IDs are stored as references to MySQL records.
- Indexes can be created on `patient_id`, `doctor_id`, and `appointment_id` for faster queries.
- Prescription documents should preserve historical medical information.
- Access to prescription records must be restricted to authorized doctors and the relevant patient.

---

# Part C: Overall Database Architecture

## 9. Database Distribution

The application uses both databases for different types of data storage.

| Module | Database | Storage Structure |
|---|---|---|
| Patient Management | MySQL | Patients table |
| Doctor Management | MySQL | Doctors table |
| Appointment Management | MySQL | Appointments table |
| Admin Management | MySQL | Admin table |
| Prescription Management | MongoDB | Prescriptions collection |

### Data Flow

1. Controllers receive requests from the application.
2. The Service Layer processes business logic.
3. MySQL repositories manage patient, doctor, appointment, and admin data.
4. MongoDB repositories manage prescription documents.
5. Retrieved data is mapped into JPA entities or MongoDB document models.
6. The application returns the appropriate response through MVC or REST controllers.

---

## 10. Summary

The Smart Clinic Management System uses a dual-database architecture consisting of MySQL and MongoDB.

MySQL manages four primary relational tables: `patients`, `doctors`, `appointments`, and `admin`. Primary keys, foreign keys, and database constraints maintain data integrity and consistency.

MongoDB manages the `prescriptions` collection using flexible document structures, embedded medicine arrays, tags, and nested metadata.

This architecture combines the reliability of relational database management with the flexibility of document-based storage, providing a structured foundation for the Smart Clinic Management System.