MediQueue

A Hospital Appointment and Queue Management System Information System Design Lab Project

Overview

MediQueue lets patients book appointments and follow their place in the queue, reducing long waits, double bookings and lost records.

Objectives
Simplify appointment booking
Show a live queue using token numbers
Keep patient and prescription records in one place
Users and Features
User	Features
Patient	Register, book or cancel appointments, view token status
Doctor	Manage schedule, view queue, write prescriptions
Receptionist	Check in patients, issue tokens, handle billing
Admin	Manage users, doctors and departments, view reports
Appointment States

Booked → Checked in → Consulting → Completed An appointment can be cancelled before consultation starts.

Main Entities

Patient, Doctor, Department, Schedule, Appointment, Prescription, Bill

Design Deliverables
Use case diagram
Data flow diagrams (context level and level 1)
ER diagram
Class diagram
Sequence diagram (appointment booking)
State diagram (appointment)
Proposed Tech Stack
Frontend: React with Next.js
Backend: Next.js API routes (Route Handlers)
Database: PostgreSQL
Future Scope
SMS reminders
Online payment
Mobile app
