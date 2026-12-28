# Acceptance Criteria

## US-1: Student Registration
- **Given:** The student is on the registration page.
- **When:** The student enters valid details and clicks Register.
- **Then:** The system should create a new student account.

## US-2: Student Login
- **Given:** The student has a registered account.
- **When:** The student enters valid login credentials.
- **Then:** The system should allow the student to log in.

## US-3: View Events
- **Given:** The student is logged into the system.
- **When:** The student opens the Events page.
- **Then:** The system should display upcoming college events.

## US-4: Event Registration
- **Given:** The student is logged into the system and an event is available.
- **When:** The student clicks Register for an event.
- **Then:** The system should record the student's participation.

## US-5: Add New Events
- **Given:** The admin is logged into the system.
- **When:** The admin enters event details and clicks Add Event.
- **Then:** The system should save and display the new event.

## US-6: Approve Participation
- **Given:** A student has submitted an event registration.
- **When:** The admin approves the registration.
- **Then:** The system should update the participation status to Approved.

## US-7: View Participation Reports
- **Given:** The faculty coordinator is logged into the system.
- **When:** The coordinator opens the Reports section.
- **Then:** The system should display student participation reports.
