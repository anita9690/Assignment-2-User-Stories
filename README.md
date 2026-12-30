# Assignment-2-User-Stories

Student Activity Management System

US01-	As a student, I want to register on the System so that I can Participate in activities.

US02-	As a student, I want to log in securely so that my data remains protected.

US03-	As a student, I want to view upcoming events so that I can choose events of interest.

US04-	As a student, I want to register for an event so that my participation is recorded.

US05-	As an admin, I want to add new events so that students can participate.

US06-	As an admin, I want to approve student participation so that events are properly.

US07-	As a faculty coordinator, I want to view participation reports so that I can track student involvement.

# Acceptance Criteria (Given-When-Then)

US-1: Student Registration
  - Given the student is on the registration page
  - When valid details are entered
  - Then the system should create a new student account
    
US-2: Student Login
  - Given the student has a registered account
  - When correct credentials are entered
  - Then the student should be logged in successfully
    
US-3: View Events
  - Given the student is logged in
  - When the events page is opened
  - Then a list of upcoming events should be displayed
    
US-4: Event Registration
  - Given the student is logged in
  - When the student clicks on register for an event
  - Then the participation should be confirmed
    
US-5: Add Event
  - Given the admin is logged in
  - When event details are submitted
  - Then the event should be added to the system
    
US-6: Approve Participation
  - Given a student has registered for an event
  - When the admin approves the request
  - Then the student status should change to approved
