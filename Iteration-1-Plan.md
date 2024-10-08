## Goals
The primary goal of Iteration 1 is to establish the foundational structure of the Event Reservation System. This includes setting up the backend with Django, the frontend with React, implementing basic user roles (Organizer and Attendee), and allowing organizers to create events. Additionally, the project aims to provide login and registration functionality for users, along with a simple home page.

## Features
1. Create Domain Model
2. Set Up the Installation of Django and React Frameworks
4. Login and Register page
5. Create user roles for organizers and attendee
6. Basic user authentication will be implemented using Django's authentication system, with React handling the frontend logic for login and registration
7. Organizers can create new events, specifying details such as event name, description, location, date, time, and maximum number of attendees
8. A home page will be created to provide a simple navigation interface for all users.

## Milestones
1. Set Up Django and React
2. Create Login and Registration Pages
3. Create User Home Page
4. Event Creation by Organizers

## Acceptance criteria
- Django backend and React frontend are installed and set up to communicate through REST APIs.
- The project is running successfully in a local environment, with CORS properly configured.
- Users can register, log in, and log out.
- Users can be assigned a role (Organizer or Attendee) upon registration.
- Organizers can create events, while Attendees can view the event list.
- Attendees see a list of upcoming events.
- Organizers can navigate to the event creation page from the home page.