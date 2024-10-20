**Authors**: Phasit Ruangmak, Phantawat Lueangsiriwattana, Napoldej Passornratchakul, Sunthorn Kompita  
**Revised**: 16 September 2024

## Statement of Work

This project will produce a web application that organizes events for both event organizers and participants, as specified in the [[Requirements]]. The application will be written in Python and will be runnable on Windows, Linux, and MacOS, assuming the required software is installed.

## Development Process

Development will follow an iterative process.

## Workflow

Each iteration begins on Monday and ends on Sunday.

- At the start of each iteration, the Vision, Project Plan, and Requirements are reviewed and updated.
- A goal and at least one milestone are defined for the iteration and documented in the Iteration Plan.
- Major work for the iteration is defined and recorded in the Iteration Plan.
- The application design is reviewed and revised (if needed) to accommodate new features.
- The Iteration Plan, including the goal, milestone(s), and major work, is added to the wiki.
- Tasks are added to the Project Backlog on GitHub.
- A GitHub Task Board is created to track progress for the iteration.
- **GitHub Flow** is used to manage code:
  - A new branch is created from `main` at the start of each iteration, and all work is committed to this branch.
  - At the end of the iteration, once the work is tested, a Pull Request is opened for final review.
  - When the work is approved, the branch is merged into `main`, and the Pull Request is closed. (Note: GitHub allows merging and closing in one click.)
- Defects and other issues are tracked using the GitHub Issue Tracker.
  - (Note: GitHub can automatically add tasks to the issue tracker.)

## Technology and Tools

- The application will be written in Python using the Django framework for backend and React for frontend.
- GitHub is used for source code management, issue tracking, and automated testing.
- The GitHub Wiki is used for project documentation.
- GitHub Projects is used for backlog management, task planning, and iteration tracking.
- The Visual Studio Code (VS Code) IDE is used for development and testing.
- Discord app is used for communication and coordination among team members.

## Timeline

|   Period    | Major Work and Features |
|:---------:|-------------------------|
|     7 - 13 Oct.    | Implement basic user roles: attendee and organizer. |
|           | Create event creation functionality for organizers, allowing them to add event details. |
|           | Allow attendees to browse and register for events. |
|           | Display a list of upcoming events and allow filtering by date and location. |
|           | Begin writing documentation for code and features. |
|           | Separate sensitive configuration data from source code using environment variables. |
|     14 - 20 Oct.    | Apply page styling using CSS and integrate a responsive design for all platforms. |
|           | Implement user role: attendee. |
|           | Implement sessions within events, where organizers can create sub-events with voting options. |
|           | Implement unit tests for event management functionalities. |
|     21 - 27 Oct.      | Implement authentication and authorization features (login, register, and role-based access control). |
|           | Continue improving navigation between events and sub-events. |
|           | Attendees can view and manage their event registrations and feedback submissions. |
|           | Refine documentation for code and features. |
|     28 Oct. - 3 Nov.  | Organizers can manage event participants and see reports. |
|           | Implement advanced filtering options for events based on feedback and data analysis. |
|           | Continue writing and refining unit tests. |
|           | Integration of Google Forms and Google Sheets for managing registration and feedback. |
|     4 - 10 Nov.      | Add data fixtures to initialize users, events, and sessions. |
|           | Ensure the application is runnable on different operating systems (Windows, Mac, Linux). |
|           | Finalize documentation and installation instructions. |
|           | Perform a thorough code review, refactor, and apply security best practices. |
|     11 - 17 Nov.     | Conduct final testing for all features. |
|           | Fix bugs and optimize performance. |
|           | Prepare the application for deployment and handle final deployment tasks. |

## Milestones

| Iteration | Milestone |
|:---------:|-----------|
|     1     | Initial prototype that allows attendees to browse events, organizers to create events, and event details to be stored in the database. |
|           | Role-based user system (attendee, organizer, admin) established. |
|           | Event details are persistent across app restarts. |
|           | Basic domain model for events and users is documented as a UML diagram in the wiki. |
|     2     | Responsive design and styling applied to all pages. |
|           | Event sessions and integration with Google Forms for registration are functional. |
|           | Sensitive configuration parameters and secrets separated from source code. |
|     3     | Authentication and authorization fully implemented. Users must authenticate to register or manage events. |
|           | Organizers can view detailed event registration reports. |
|           | Attendees can view, modify, or cancel their event registrations. |
|     4     | Application runs on different operating systems. |
|           | Installation process documented and tested. |
|           | Post-launch support and final security checks completed. |

---

## Vision Statement

### Product Vision:
The vision of **EventEase** is to provide a seamless experience for event organizers by integrating existing applications with new quality-of-life features. **EventEase** eliminates the need to use multiple applications, offering a unified platform for managing all event data. This allows event organizers to focus on creating a great experience for participants while spending less time managing various platforms.

### Objectives:
- Normal users can browse and join events.
- Event organizers can create and manage events.
- Seamless management system for events.
- Multi-platform integration.
- Sessions within events.

### Main Features:
- **User Roles**: 
  - Attendees can browse, view details, and register for events.
  - Organizers can create, manage, and set rules for events.
  - Admins oversee user roles and manage all events.
- **Event Creation**: Organizers can add events with images, location, descriptions, and additional details.
- **Participation Rules**: Events can have open registration, domain restrictions, or require invitations.
- **Event Discovery and Registration**: Users can view, filter, and register for events, as well as check registration status and event details.
- **Sessions within Events**: Organizers can create sessions, enable voting, and display results for specialized activities.
- **Integration with Existing Apps**: Events can be integrated with Google Forms, Google Sheets, and other relevant tools for registration, feedback, and data management.

### Constraints:
- **Time Constraints**: The project must be completed within 2 months, requiring strict adherence to the schedule.
- **Resource Constraints**: The limited team size necessitates efficient use of personnel and skills.
- **Knowledge Constraints**: The project is limited by the team’s current knowledge and expertise.
- **User Feedback Constraints**: Obtaining sufficient user feedback from organizers and participants is crucial during the beta release. Lack of engagement may hinder validating the platform's usability and features.

### Assumptions:
- **Sufficient Resources**: The team will have access to the necessary technology, tools, and knowledge to develop and maintain the platform efficiently.
- **Timely Completion of Milestones**: All project milestones, including the prototype, beta release, and final version, will be completed within the scheduled timeframe.
- **Accurate Event Information**: Event organizers will input accurate and reliable information when creating and managing their events, minimizing the need for verification or correction.

### Milestones:
| Milestone | Description | Duration |
|-----------|-------------|----------|
| Milestone 1 | Initial prototype with basic features | 2 weeks |
| Milestone 2 | First Beta release with 70% of core functionalities | 3 weeks |
| Milestone 3 | Second Beta release with 90% of core functionalities | 2 weeks |
| Milestone 4 | Final release with all planned features and user profiles | 2 weeks |
| Milestone 5 | Post-launch support and feature enhancements based on user feedback | 1 week |

---

## Additional Elements

### Timeline for Implementing Major Features
- Detailed timeline provided in the **Timeline** section.

### Planned Finish Date
- The project is planned to be finished **one week before the final exam**.

### Communication Method
- Team communication will be conducted via **Discord**.

### Meeting Schedule
- The team will meet **three times per week**.

### Location of Work Products
- Work products will be stored in **GitHub**.

### Management of Code and Work Products
- Code and work products will be managed using **GitHub Flow** and the **GitHub Issue Tracker**.

### Maintaining and Verifying Product Quality
- Quality will be maintained through:
  - Code reviews
  - Automated testing
  - User testing

### Tools Used
- Tools include **GitHub, Visual Studio Code,** and **Discord**.

### Technologies and Frameworks Used
- Technologies include **Django** for the backend and **React** for the frontend.

### Roles and Responsibilities
- **Frontend**: Sunthorn Kompita
- **Full Stack**: Phasit Ruangmak
- **Backend**: Napoldej Passornratchakul, Phantawat Lueangsiriwattana
