## Initial domain model
![image](https://github.com/user-attachments/assets/762a3a82-7a26-4fd8-a3f2-9d29fc93a5d1)
**Key Relationships**

- User → Organizer/Attendee: A User can either be an Organizer or an Attendee, based on their role.
- Organizer → Event: An Organizer can create and organize multiple Events, but each event is managed by only one Organizer.
- Attendee → Event (through Ticket): An Attendee can register for multiple Events through the Ticket entity. This also captures the registration details such as the event, the attendee, and the status of their registration.