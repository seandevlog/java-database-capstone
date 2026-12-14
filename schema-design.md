## MySQL Database Design

### Table: patients
- id: INT, Primary Key, Auto Increment
- appointment_id: INT, Foreign Key
- first_name: VARCHAR(100), Not Null
- last_name: VARCHAR(100), Not Null
- date_of_birth: DATE, Not Null
- email: VARCHAR(255), Nullable
- phone: VARCHAR(20), Nullable
- address: VARCHAR(255), Nullable
- is_active: BOOLEAN, Default True
- created_at: DATETIME, Default Current_Timestamp
- updated_at: DATETIME, Auto-updated Timestamp

### Table: doctors
- id: INT, Primary Key, Auto Increment
- first_name: VARCHAR(100), Not Null
- last_name: VARCHAR(100), Not Null
- email: VARCHAR(255), Not Null, Unique
- phone: VARCHAR(20), Nullable
- specialization: VARCHAR(100), Not Null
- license_number: VARCHAR(100), Not Null, Unique
- password_hash: VARCHAR(255), Not Null
- is_active: BOOLEAN, Default True
- created_at: DATETIME, Default Current_Timestamp

### Table: appointments
- id: INT, Primary Key, Auto Increment
- slot_id: INT, Foreign Key -> doctor_time_slots(id)
- patient_id: INT, Foreign Key -> patients(id)
- reason: VARCHAR(500), Nullable
- appointment_time: DATETIME, Not Null
- status: TINYINT (0 = Scheduled, 1 = Completed, 2 = Cancelled, 3 = No-show)
- created_at: DATETIME, Default Current_Timestamp
- updated_at: DATETIMTE, Auto-updated Timestamp

### Table: admin
- id: INT, Primary Key, Auto Increment
- first_name: VARCHAR(100), Not Null,
- last_name: VARCHAR(100), Not Null
- email: VARCHAR(255), Not Null, Unique
- password_hash: VARCHAR(255), Not Null
- role: ENUM('admin', 'super_admin'), Not Null, Default 'admin'
- is_active: BOOLEAN, Default True
- created_at: DATETIME, Default Current_Timestamp

### Table: clinic_locations
- id: INT, Primary Key, Auto Increment
- name: VARCHAR(100), Not Null
- address: VARCHAR(255), Not Null
- phone: VARCHAR(20), Nullable
- timezone: VARCHAR(64), Not Null
- is_active: BOOLEAN, Default True

### Table: doctor_time_slots
- id: INT, Primary Key, Auto Increment
- doctor_id: INT, Foreign Key -> doctors(id)
- location_id: INT, Foreign Key -> clinic_locations(id)
- start_time: DATETIME, Not Null
- end_time: DATETIME, Not Null
- is_available: BOOLEAN, Default True

### Table: payments
- id: INT, Primary Key, Auto Increment
- appointment_id: Foreign Key -> appointments(id)
- amount: DECIMAL(10, 2), Not Null, Check (amount > 0)
- currency: CHAR(3), Not Null
- payment_method: ENUM (cash, card, online)
- status: ENUM (pending, paid, failed, refunded)
- transaction_reference: VARCHAR(255), Unique, Nullable
- paid_at: DATETIME, Nullable
- created_at: DATETIME, Default Current_Timestamp

> **Note:** Patients should be deactivated instead of deleted
> **Note:** Doctors should not have overlapping appointments. Reservations should be unique.
> **Note:** Doctors should have individual availability through doctor_time_slots.
> **Note:** Follow the medical-record retention requirements rather than retaining everything forever.
> **Note:** Each prescription should not exist indefinitely and will be tied to a specific appointment.

## MongoDB Collection Design

### Collection: prescriptions
```json
{
  "_id": {
    "$oid": "675c1a2b3c4d5e6f78901234"
  },
  "appointmentId": 51,
  "medications": [
    {
      "name": "Example medication",
      "dosage": "500 mg",
      "instructions": [
        {
          "type": "intake",
          "description": "Follow prescribed schedule."
        },
        {
          "type": "storage",
          "description": "Store at room temperature."
        },
        {
          "type": "refill",
          "description": "Requires doctor approval."
        }
      ]
    }
  ],
  "doctorNotes": "Follow-up appointment recommended.",
  "attachments": [
    {
      "fileName": "prescription.pdf",
      "fileKey": "prescriptions/51/prescription.pdf",
      "fileType": "application/pdf"
    }
  ],
  "schemaVersion": 1,
  "createdAt": {
    "$date": "2026-12-13T18:30:00Z"
  }
}

> **Validation:** Prescription documents will be validated
> at the frontend, service, and database levels.
> Instruction types must belong to a predefined set
> (intake, storage, refill).
