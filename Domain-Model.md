## Initial domain model
![image](https://github.com/user-attachments/assets/a184cdbe-90ab-476b-95a5-004c8c38e93c)

**Key Relationships**

- User → Organizer/Attendee: A User can either be an Organizer or an Attendee, based on their role.
- Organizer → Event: An Organizer can create and organize multiple Events, but each event is managed by only one Organizer.
- Attendee → Event (through Ticket): An Attendee can register for multiple Events through the Ticket entity. This also captures the registration details such as the event, the attendee, and the status of their registration.

## Iteration 2 domain model
![image](https://github.com/user-attachments/assets/7bb16b23-e4ea-4965-9698-d09bf15a2540)

**Key Relationships**

- AttendeeUser -> Organizer: An AttendeeUser can be the same or organizer, based on their role.
- Organizer → Event: An Organizer can create and organize multiple Events, but only one Organizer manages each event.
- AttendeeUser -> Event: An AttendeeUser An Attendee can register for multiple Events through the Ticket entity. This also captures the registration details such as the event, the attendee, and their registration status.



## Iteration 3 domain model
![image](https://github.com/user-attachments/assets/1c24a056-bbff-48a6-847e-fc4623ea7e40)

**Key Relationships**
- AttendeeUser -> Organizer: An AttendeeUser can be the same or organizer, based on their role.
- Organizer → Event: An Organizer can create and organize multiple Events, but only one Organizer manages each event.
- AttendeeUser -> Event: An AttendeeUser An Attendee can register for multiple Events through the Ticket entity. This also captures the registration details such as the event, the attendee, and their registration status.
- Event -> Session: An Event has only one session.
- Session -> Comment/... : A Session has many session types, but each has only one action.

## Iteration 3 Class diagram

![image](https://github.com/user-attachments/assets/e4a9302e-f84f-4b2b-ba32-5ed2d4755e4b)

