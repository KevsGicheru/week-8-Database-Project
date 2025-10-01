 Clinic Booking System – Relational Schema
   ------------------------------------------------- */

/* 1️⃣ Create the database */
CREATE DATABASE IF NOT EXISTS ClinicBooking;
USE ClinicBooking;

/* -------------------------------------------------
   2️⃣ Core entities
   ------------------------------------------------- */

/* Patients – one‑to‑many with Appointments, one‑to‑one with PatientInsurance */
CREATE TABLE Patients (
    PatientID      INT AUTO_INCREMENT PRIMARY KEY,
    FirstName      VARCHAR(50)  NOT NULL,
    LastName       VARCHAR(50)  NOT NULL,
    DOB            DATE         NOT NULL,
    Gender         ENUM('M','F','O') NULL,
    Email          VARCHAR(100) NOT NULL UNIQUE,
    Phone          VARCHAR(20)  NULL,
    AddressLine1   VARCHAR(100) NULL,
    AddressLine2   VARCHAR(100) NULL,
    City           VARCHAR(50)  NULL,
    State          VARCHAR(50)  NULL,
    ZipCode        VARCHAR(10)  NULL,
    CreatedAt      TIMESTAMP    DEFAULT CURRENT_TIMESTAMP
);

/* Doctors – one‑to‑many with Appointments, many‑to‑many with Specializations */
CREATE TABLE Doctors (
    DoctorID       INT AUTO_INCREMENT PRIMARY KEY,
    FirstName      VARCHAR(50)  NOT NULL,
    LastName       VARCHAR(50)  NOT NULL,
    LicenseNumber  VARCHAR(30)  NOT NULL UNIQUE,
    Email          VARCHAR(100) NOT NULL UNIQUE,
    Phone          VARCHAR(20)  NULL,
    CreatedAt      TIMESTAMP    DEFAULT CURRENT_TIMESTAMP
);

/* Clinics (physical locations) */
CREATE TABLE Clinics (
    ClinicID       INT AUTO_INCREMENT PRIMARY KEY,
    Name           VARCHAR(100) NOT NULL,
    AddressLine1   VARCHAR(100) NOT NULL,
    City           VARCHAR(50)  NOT NULL,
    State          VARCHAR(50)  NOT NULL,
    ZipCode        VARCHAR(10)  NOT NULL,
    Phone          VARCHAR(20)  NULL
);

/* Rooms – each belongs to a Clinic (one‑to‑many) */
CREATE TABLE Rooms (
    RoomID         INT AUTO_INCREMENT PRIMARY KEY,
    ClinicID       INT NOT NULL,
    RoomNumber     VARCHAR(10) NOT NULL,
    UNIQUE (ClinicID, RoomNumber),
    FOREIGN KEY (ClinicID) REFERENCES Clinics(ClinicID)
        ON DELETE CASCADE
);

/* Services offered by the clinic */
CREATE TABLE Services (
    ServiceID      INT AUTO_INCREMENT PRIMARY KEY,
    Name           VARCHAR(100) NOT NULL UNIQUE,
    DurationMins   INT          NOT NULL,   -- duration in minutes
    Price          DECIMAL(10,2) NOT NULL
);

/* -------------------------------------------------
   3️⃣ Many‑to‑many relationship tables
   ------------------------------------------------- */

/* Doctors ↔ Specializations */
CREATE TABLE Specializations (
    SpecializationID INT AUTO_INCREMENT PRIMARY KEY,
    Name             VARCHAR(100) NOT NULL UNIQUE
);

CREATE TABLE DoctorSpecializations (
    DoctorID        INT NOT NULL,
    SpecializationID INT NOT NULL,
    PRIMARY KEY (DoctorID, SpecializationID),
    FOREIGN KEY (DoctorID) REFERENCES Doctors(DoctorID)
        ON DELETE CASCADE,
    FOREIGN KEY (SpecializationID) REFERENCES Specializations(SpecializationID)
        ON DELETE RESTRICT
);

/* Appointments ↔ Services (an appointment may include several services) */
CREATE TABLE Appointments (
    AppointmentID   INT AUTO_INCREMENT PRIMARY KEY,
    PatientID       INT NOT NULL,
    DoctorID        INT NOT NULL,
    ClinicID        INT NOT NULL,
    RoomID          INT NULL,
    AppointmentDate DATE NOT NULL,
    StartTime       TIME NOT NULL,
    Status          ENUM('Scheduled','Completed','Cancelled')
                     DEFAULT 'Scheduled',
    CreatedAt       TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (PatientID) REFERENCES Patients(PatientID)
        ON DELETE RESTRICT,
    FOREIGN KEY (DoctorID)  REFERENCES Doctors(DoctorID)
        ON DELETE RESTRICT,
    FOREIGN KEY (ClinicID)  REFERENCES Clinics(ClinicID)
        ON DELETE RESTRICT,
    FOREIGN KEY (RoomID)    REFERENCES Rooms(RoomID)
        ON DELETE SET NULL
);

CREATE TABLE AppointmentServices (
    AppointmentID INT NOT NULL,
    ServiceID     INT NOT NULL,
    PRIMARY KEY (AppointmentID, ServiceID),
    FOREIGN KEY (AppointmentID) REFERENCES Appointments(AppointmentID)
        ON DELETE CASCADE,
    FOREIGN KEY (ServiceID) REFERENCES Services(ServiceID)
        ON DELETE RESTRICT
);

/* -------------------------------------------------
   4️⃣ One‑to‑one relationship (Patient ↔ Insurance)
   ------------------------------------------------- */
CREATE TABLE PatientInsurance (
    PatientID      INT PRIMARY KEY,
    ProviderName   VARCHAR(100) NOT NULL,
    PolicyNumber   VARCHAR(50)  NOT NULL UNIQUE,
    ExpirationDate DATE         NOT NULL,
    FOREIGN KEY (PatientID) REFERENCES Patients(PatientID)
        ON DELETE CASCADE
);
