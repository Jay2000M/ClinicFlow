# ClinicFlow AI v2 — AI Front Desk Platform

**Status:** Active development...
The demo video shows the customer booking experience and appointment workflows. Further improvements are planned.

An AI-powered appointment management workflow built with **n8n, OpenAI, and Google Workspace**. ClinicFlow helps automate appointment administration for clinics and other appointment-based businesses.

## Overview

ClinicFlow AI v2 supports appointment booking, rescheduling, and cancellation. It uses AI to extract appointment details from customer submissions, then applies business rules and Google Workspace integrations to check availability, update booking records, and send notifications.

## Demo

- Booking : https://drive.google.com/file/d/1AEM6T3JWmjrSL3pFMybJMUeKen5UO2Eg/view?usp=sharing
- Rescheduling : https://drive.google.com/file/d/1xp-aUQqrLYqRYf5YP0JP9Qm-ShxPqXk_/view?usp=sharing
- Cancellation : https://drive.google.com/file/d/1Jp3zF6KHFKP0w_speJg1pt1k-0nGUgvp/view?usp=sharing

## Screenshots

### Front desk interface

https://github.com/TheJayMArc/ClinicFlow/blob/main/screenshots/ai-front-desk-interface.png

### Appointment workflow

https://github.com/TheJayMArc/ClinicFlow/blob/main/screenshots/appointment-booking-workflow.png

## Core features

### Appointment booking

- Extracts appointment information from customer submissions using AI.
- Validates dates and times, including past dates, opening hours, and holiday closures.
- Checks Google Calendar availability before creating appointments.
- Creates appointments in Google Calendar and records them in Google Sheets.
- Sends confirmation emails to customers and clinic staff.

### Rescheduling

- Finds the existing appointment and checks availability for the requested time.
- Updates the Google Calendar event and matching Google Sheets record.
- Updates the booking status and modification timestamp.
- Sends confirmation emails to customers and clinic staff.

### Cancellation

- Finds the appointment and removes its Google Calendar event.
- Updates the booking status in Google Sheets and records the cancellation reason.
- Updates the modification timestamp and sends cancellation emails.

## Workflow

1. A customer submits appointment information.
2. OpenAI extracts and structures the details.
3. The workflow checks the request against business rules.
4. Google Calendar availability is checked.
5. If the request is valid and the time is available, the appointment is created.
6. The booking is recorded in Google Sheets.
7. Confirmation emails are sent.

## Validation and error handling

The workflow handles requests that are outside business hours, fall on holiday closures, are in the past, would create a double booking, or refer to an unavailable or unrecognised appointment.

## Technologies

| Technology | Purpose |
|---|---|
| n8n | Workflow orchestration and automation |
| OpenAI | Appointment information extraction |
| Google Calendar API | Availability checks and appointment scheduling |
| Google Sheets | Booking records |
| Gmail | Customer and clinic notifications |
| JavaScript | Workflow logic and data processing |

## Booking data

ClinicFlow stores, manage and updates appointments in Google sheets:

- Customer contact details
- Appointment date, time, and treatment
- Preferred practitioner
- Booking status
- Google Calendar Events
- Last updated
- Cancellation 


## Planned improvements

- SMS appointment reminders
- Payment and CRM integrations
- Multi-location and practitioner-specific scheduling
- Analytics dashboard

## Author

**Jay Majeks**

Built using n8n, OpenAI and Google Workspace integrations.
