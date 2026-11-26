# ClinicFlow AI v2 – AI Front Desk Platform

An AI-powered appointment management platform built with **n8n, OpenAI and Google Workspace, designed to automate appointment administration for clinics and other appointment-based businesses.

## Overview

ClinicFlow AI v2 automates key stages of the appointment lifecycle, including new bookings, rescheduling and cancellations.

It combines AI-powered information extraction with business-rule validation and Google Workspace integrations to manage appointments, maintain booking records and communicate updates to customers and clinic staff.

The aim is to reduce manual administration, minimise scheduling errors and provide a more consistent booking experience.

## Core Features

### 1. New Appointment Booking
- Extracts appointment information from customer submissions using AI.
- Validates requested dates and times.
- Rejects appointments in the past.
- Checks business opening hours and holiday closures.
- Checks Google Calendar availability.
- Prevents double bookings.
- Creates appointments in Google Calendar.
- Stores booking information in Google Sheets.
- Sends confirmation emails to customers and clinic staff.

### 2. Appointment Rescheduling
- Locates existing appointments.
- Checks availability for the requested time.
- Updates the Google Calendar event.
- Updates the corresponding Google Sheets record.
- Updates booking status and modification timestamp.
- Sends confirmation emails to customers and clinic staff.

### 3. Appointment Cancellation
- Locates existing appointments.
- Removes the associated Google Calendar event.
- Updates the booking status in Google Sheets.
- Records the cancellation reason.
- Updates the modification timestamp.
- Sends cancellation confirmation emails.

## Error Handling and Validation

The workflow includes handling for:
- Requests outside business hours.
- Holiday closures.
- Double-booking attempts.
- Appointments requested in the past.
- Appointments that cannot be found.
- Requested appointment times that are unavailable.

## Workflow Architecture

The main booking process follows this sequence:

1. Customer submits appointment information.
2. AI processes and structures the submitted information.
3. Business rules validate the booking request.
4. Google Calendar availability is checked.
5. An appointment is created if the request passes validation.
6. Booking information is stored in Google Sheets.
7. Confirmation emails are sent to the customer and clinic.

## Technologies Used

| Technology | Purpose |

| n8n | Workflow orchestration and automation |
| OpenAI | AI-powered information extraction |
| Google Calendar API | Appointment scheduling |
| Google Sheets | Booking record management |
| Gmail | Customer and clinic email notifications |
| HTTP Requests | API communication |
| JavaScript | Workflow logic and data processing |
| AI Structured Output | Structured AI responses |

## Data Management

The platform stores relevant booking information, including:
- Customer information.
- Appointment details and treatment.
- Preferred practitioner.
- Google Calendar event ID and link.
- Booking status.
- Last modified timestamp.
- Cancellation reason.

## Business Value

ClinicFlow AI v2 is designed to:
- Reduce manual appointment administration.
- Minimise scheduling errors.
- Prevent double bookings.
- Improve customer communication.
- Keep appointment records synchronised.
- Free up time for clinic staff.

## Planned Improvements

Potential future enhancements include:
- SMS appointment reminders.
- Payment integration.
- Multi-location support.
- Practitioner-specific scheduling.
- CRM integration.
- Analytics dashboard.

## Author

**Jay Majeks**

Built using n8n, OpenAI and Google Workspace integrations.
