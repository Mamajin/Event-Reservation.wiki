# KU Polls Project Plan 

**Authors**: Phasit Ruangmak, Phantawat Lueangsiriwattana, Napoldej Passornratchakul, Sunthorn Kompita  
**Revised**: 16 September 2024

## Statement of Work

This project will produce a web application that organizes events for both event organizers and participants, as specified in the [[Requirements]]. The application will be written in Python and will be runnable on Windows, Linux, and MacOS, assuming the required software is installed.

## Development Process

Development will follow an iterative process with 4 iterations.

## Project Documents

Project and technical documents are stored in the project's GitHub wiki. Key project documents include:

- [[Project Development Plan]]
- [[Requirements]]
- [[Vision and Scope]] statement
- Additional documents to be added as needed

Tasks and work for each iteration are recorded in a GitHub Project associated with the repository. A GitHub Task Board is created for each iteration. The GitHub issue tracker is used to log defects and other issues.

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

- The application will be written in Python using the Django web framework.
- GitHub is used for source code management, issue tracking, and automated testing.
- The GitHub Wiki is used for project documentation.
- GitHub Projects is used for backlog management, task planning, and iteration tracking.
- The Visual Studio Code (VS Code) IDE is used for development and testing.
- The Line mobile app is used for communication and coordination among team members.

## Timeline

|   Week    | Major Work and Features |
|:---------:|-------------------------|
|     1     | Learn fundamentals of creating a web application using Django. |
|           | Display a list of recent poll questions. |
|           | Detail page for each poll question shows the question and available choices. |
|           | Visitors can submit a vote, which is counted toward the total. |
|           | Poll questions, responses, and vote counts are saved in a database. |
|           | Add a UML class diagram of the domain model to the project wiki. |
|     2     | Apply styling to the page using CSS. |
|           | Separate sensitive configuration data from the source code. |
|           | Each poll may have an end date for submitting a choice. |
|           | Improve navigation to allow moving between pages without voting or using the browser's "back" button. |
|           | Unit tests and code coverage are automatically run when new code is pushed to GitHub. |
|     3     | Add authentication for voting. A visitor must log in to vote. |
|           | An authenticated user can view and change their previous vote. |
|           | Unauthenticated visitors can view polls and results, but cannot vote. |
|     4     | Create data fixtures to initialize users and poll data. |
|           | Ensure the application runs on different operating systems. |
|           | Create and test installation instructions. |
|           | Review, document, and clean up all code. |

### Milestones

| Iteration | Milestone |
|:---------:|-----------|
|     1     | Application displays a list of active poll questions and detailed pages with available choices. |
|           | Visitors can submit a vote for a poll question. |
|           | Application correctly tracks and displays total votes for each poll. |
|           | Domain model is established and documented as a UML diagram in the wiki. |
|     2     | Navigation allows accessing any page without using the browser's "back" button. |
|           | Visitors can view poll results without voting. |
|           | Sensitive configuration parameters are separated from the source code. |
|     3     | Domain model includes users and votes linked to users, documented in the wiki. |
|           | Username-password authentication works. |
|           | Users are required to authenticate to vote. |
|     4     | Application runs on all required platforms. |
|           | Installation instructions include data for creating initial users and poll questions. |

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
```

This version ensures clarity, consistency, and alignment with the objectives of the project. Let me know if you need further adjustments!