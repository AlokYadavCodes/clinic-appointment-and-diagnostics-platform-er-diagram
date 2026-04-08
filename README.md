# Clinic Appointment & Diagnostics Platform — ER Design

## Overview
Database design for a clinic system covering patient visits, appointments, diagnostics, and payments.

## Key Design Decisions

### `Case`: The Core of a Patient Visit
A `Case` represents a patient's ongoing medical concern (e.g., "recurring chest pain"). It is **not** the same as an appointment. A single case can span **multiple appointments** — the patient may need to come back for follow-ups, and all of those belong to the same case.

### `Appointment` vs `Consultation`
- An **Appointment** is a scheduled slot — it may get cancelled or result in a no-show.
- A **Consultation** only gets created if the appointment actually happens. One appointment → at most one consultation.

### Tests belong to `Consultation`, not `Appointment`
Diagnostic tests are prescribed by the doctor **during** the consultation. A single consultation can lead to **multiple tests**.

### `Reports` are linked to `Tests`
Each report maps to exactly one test. Reports may be generated later (async), so they are decoupled from the consultation.

### `Users` is shared between `Doctors` and `Patients`
Auth and personal info live in `Users`. Role-specific data (e.g., license number, blood group) lives in `Doctors` and `Patients` respectively.

### `Payments` are tied to `Consultation`
Payment happens after an actual visit, not at booking time.

## Entity Relationship

> See the full diagram.
