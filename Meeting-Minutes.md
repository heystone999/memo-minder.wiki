## 24/01/18 Project Selection
User Story:

1. As project team members, we all want to collaboratively review potential project themes including Google Docs/Notion, IMDb, Gamified Task Management System, UberEats-like Order Management System, and Rate My Professor with enhanced features, to identify the most suitable and compelling project idea for our team.

2. As project participants, we all want to contribute to the decision-making process by providing insights and preferences on the potential project themes, ensuring that the chosen theme aligns with our interests, skills, and objectives.

3. As a team, we unanimously decide to pursue the development of a Gamified Task Management System as our project theme, acknowledging its potential to enhance productivity, engagement, and collaboration within our team.
As project participants, we all want to use Github for future group cooperation

## 24/01/24 Work Distribution
User Story:

1. As a team member, I want to ensure that all attendees are present in the Engineering 7 lobby during the specified time frame (18:10-19:10 on 24/01/24) to facilitate effective communication and collaboration.
2. As a frontend developer (Yuchen, Zhiliu, Yue), I want to utilize VS Code and React framework to develop the sign-in/sign-up page's frontend functionality, ensuring a smooth and intuitive user experience.
3. As a backend developer (Yu, Jie, Yue), I want to use VS Code and Python to implement the necessary backend logic for the sign-in/sign-up page, ensuring secure and efficient user authentication and registration processes.
As a project participant(All), I want to prioritize the development tasks for the next week, focusing on completing the sign-in/sign-up page's frontend and backend functionalities to meet project milestones and deadlines.

## 24/01/31 Design
User Stroy:

1. As a frontend developer (Yu & Jie), I want to establish a connection between the sign-in/sign-up page and the backend system, ensuring seamless user authentication and registration processes.

2. As UI/UX designers (Yuchen, Zhiliu, Yue), we aim to collaboratively design the home page layout and interface, focusing on creating an engaging and visually appealing user experience that aligns with project requirements and user expectations.

3. As a development team (ALL), we endeavor to define and implement the basic game logic, ensuring that the gamified task management system operates effectively and provides users with meaningful interactions and incentives to enhance productivity and engagement.

## 24/02/07 Iterations
User Story:

1. As a frontend developer (Yuchen), I want to design and implement the navigation bar for the home page, ensuring intuitive and seamless navigation throughout the application.
2. As a frontend developer (Yuchen), I aim to create and integrate the user profile section into the home page, allowing users to access and manage their personal information efficiently.
3. As a frontend developer (Yue), I aim to implement the "Add Task" button on the home page, enabling users to easily add new tasks to their task lists.
4. As a frontend developer (Zhiliu), I will work on developing the task area, including the to-do list, habit tracking, and daily tasks sections, ensuring a cohesive and user-friendly layout for efficient task management.
5. As backend developers (Yu & Jie), we will collaborate to develop the backend functionality for the task area, ensuring seamless communication between the frontend and backend systems and enabling data storage and retrieval for tasks and user activities.

## 24/02/15 Iterations
User Story:

1. As a team member, I will participate in peer reviews to provide feedback and suggestions on the work of my colleagues, ensuring code quality and consistency across the project.
2. As a team, we will collectively add new functionalities to user stories, refining and expanding the project's features to meet user needs and project requirements.
3. As a frontend developer (Yuchen), I aim to implement the blood and level bar reactions, enhancing the visual feedback for users and improving the overall user experience.
4. As a frontend developer (Zhiliu), I will focus on implementing the weak/strong habit indicator, providing users with clear feedback on their progress and encouraging continued engagement.
5. As backend developers (Yu & Jie), we will continue the development of backend functionalities, ensuring the smooth operation and integration of backend systems with the frontend components.
6. As a team member(Yue), I will conduct unit tests to verify the functionality and reliability of the implemented features, identifying and resolving any potential issues or bugs.
7. As a team, we will update the Trello board with meeting minutes and newly defined user stories, ensuring transparency and alignment with project progress and goals.

## 24/02/15 Midterm review
User Story:

1. As a team member, I want to review the requirements and identify any bugs to ensure the quality of the software.
2. As a team, we want to establish a unified GitHub commit template to improve consistency and clarity in our commit messages.
3. As a team, we need to identify any remaining issues and assign tasks accordingly.
> Frontend:
* As a front-end developer (Yuchen), I want to ensure that the health value does not go below zero, so I will implement a feature to display a warning when it reaches or falls below zero. I will ensure that users are redirected to the task page after logging in.
* As a frontend developer (Zhiliu), I need to address the issue where task IDs are generated using the current timestamp, causing tasks to disappear when other page attributes trigger a layout refresh. I will hide the positive and negative buttons for non-habit tasks. Also, I will address the interaction between non-habit tasks and experiences.
* As a frontend developer (Yue), I need to fix the issue where adding a task does not refresh the task area, which involves unifying the logic between the taskDialog and taskAreaDialog components.
> Backend:
* As a backend developer (Yu, Jie), I will supplement the test cases to improve test coverage and ensure the robustness of the backend.
> Demo:
* As presenters, we will assign specific tasks for preparing and presenting the PowerPoint slides.

## 24/03/04 Midterm Feedback Analysis & Project Iterations
Agenda:

1. Review and integrate feedback from the midterm project evaluation.
2. Plan for upcoming tasks and improvements based on feedback.

Discussion Points:

> Process Improvements:
* Continuous adherence to weekly meetings, use of Github and minute meetings, and task management with Trello is recommended.
> Results Improvements:
* The tech stack involving React, Node.js, Express, and MongoDB was effective.
* Need for integration of the frontend with the backend to ensure seamless functionality.
* Implementation of unit tests using Jest and the use of CI/CD with GitHub Actions was successful.
* Requirement to increase test coverage.
> Communication Improvements:
* The audio volume in the video was too low and needs adjustment.

To-dos for the Next Phase:

1. Plan and prepare for a live demo for the final review.
2. Enhance automated unit, integration, and UI test suite to improve test coverage.
3. Develop a strategy for presenting a more comprehensive code coverage report.
4. Address audio volume issues for future video recordings.

User Story:

1. As a team member, I want to review the requirements, identify any bugs to ensure the quality of the software and work on new functionality.
2. As a team, we need to identify any remaining issues and assign tasks accordingly.
> Frontend:
* As a frontend developer (Yuchen), I will coordinate with backend team members (Jie) to ensure smooth integration; improve the health value features, and work on new components “Shop“ and “Challenge“.
* As a frontend developer (Zhiliu), I will finalize UI elements for taskArea (habits, dailies, to-dos, rewards) and coordinate with backend team members (Yu) to ensure a smooth integration for the TaskArea Habit component.
* As a frontend developer and QA tester (Yue), I need to coordinate with backend team members to ensure a smooth integration for the TaskButton component and work on the new component “Milestone“.
> Backend:
* As a backend developer (Yu, Jie), I will support the integration between frontend and backend, and address any issues of API during the integration process. I will also supplement the test cases to improve test coverage and ensure the robustness of the backend.


## 24/03/17 Technical Issues Discussion about Integration of the Frontend with the Backend
1. Modify the API responses to address the current data routing issues.
2. Conduct a thorough review of the database configuration and codebase.
3. Implement measures to segregate test data from production data effectively.

## 24/03/25 Iterations
User Story:

1. As a frontend developer (Yuchen), I will work on the Challenge page, adding new features: the start page for a challenge, daily refresh for challenge attempts, adding more bosses and add boss selection, and unlocking bosses based on user-level.
2. As a frontend developer (Yue), I will work on the improvement of the Milestone frontend based on our meeting results, and work on frontend-backend integration for Milestone.
3. As a frontend developer (Zhiliu), I will work on improving the task area frontend, including adding button counts for habit and adding click limits for daily and to-do tasks. Also, I will work on the frontend-backend integration for TaskArea and Shop components.
4. As backend developers (Yu & Jie), we will collaborate to develop the backend functionality and support the integration with the frontend, ensuring seamless communication between the frontend and backend systems.