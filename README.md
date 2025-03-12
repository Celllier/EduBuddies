<!-- README.md for LEIC-ES-2023-24 -->

# _EduBuddies_ Development Report

Welcome to the documentation pages of _EduBuddies_!

This Software Development Report, tailored for LEIC-ES-2024-25, provides comprehensive details about _EduBuddies_, from high-level vision to low-level implementation decisions. It’s organised by the following activities. 

* [Business modeling](#Business-Modelling) 
  * [Product Vision](#Product-Vision)
  * [Features and Assumptions](#Features-and-Assumptions)
  * [Elevator Pitch](#Elevator-pitch)
* [Requirements](#Requirements)
  * [User stories](#User-stories)
  * [User Stories Effort and Value](#User-Stories-Effort-and-Value)
  * [Domain model](#Domain-model)
* [Architecture and Design](#Architecture-And-Design)
  * [Logical architecture](#Logical-Architecture)
  * [Physical architecture](#Physical-Architecture)
  * [Vertical prototype](#Vertical-Prototype)
* [Project management](#Project-Management)
  * [Sprint 0](#Sprint-0)
  * [Sprint 1](#Sprint-1)
  * [Sprint 2](#Sprint-2)
  * [Sprint 3](#Sprint-3)
  * [Sprint 4](#Sprint-4)
  * [Final Release](#Final-Release)

Contributions are expected to be made exclusively by the initial team, but we may open them to the community, after the course, in all areas and topics: requirements, technologies, development, experimentation, testing, etc.

Please contact us!

Thank you!

* Bernardo Brandão - up202207939@up.pt
* Francisco Araújo - up201806326@up.pt
* Heitor Brandão - up202300401@up.pt
* Micael Rotaru - up20230369@up.pt
* Sandro Sousa - up202306979@up.pt

---
## Business Modelling

Business modeling in software development involves defining the product's vision, understanding market needs, aligning features with user expectations, and setting the groundwork for strategic planning and execution.

### Product Vision
EduBuddies connects students with the right study groups, fostering a supportive learning community tailored to their needs.

<!-- 
Start by defining a clear and concise vision for your app, to help members of the team, contributors, and users into focusing their often disparate views into a concise, visual, and short textual form. 

The vision should provide a "high concept" of the product for marketers, developers, and managers.

A product vision describes the essential of the product and sets the direction to where a product is headed, and what the product will deliver in the future. 

**We favor a catchy and concise statement, ideally one sentence.**

We suggest you use the product vision template described in the following link:
* [How To Create A Convincing Product Vision To Guide Your Team, by uxstudioteam.com](https://uxstudioteam.com/ux-blog/product-vision/)

To learn more about how to write a good product vision, please see:
* [Vision, by scrumbook.org](http://scrumbook.org/value-stream/vision.html)
* [Product Management: Product Vision, by ProductPlan](https://www.productplan.com/glossary/product-vision/)
* [How to write a vision, by dummies.com](https://www.dummies.com/business/marketing/branding/how-to-write-vision-and-mission-statements-for-your-brand/)
* [20 Inspiring Vision Statement Examples (2019 Updated), by lifehack.org](https://www.lifehack.org/articles/work/20-sample-vision-statement-for-the-new-startup.html)
-->


### Features and Assumptions
<!-- 
Indicate an  initial/tentative list of high-level features - high-level capabilities or desired services of the system that are necessary to deliver benefits to the users.
 - Feature XPTO - a few words to briefly describe the feature
 - Feature ABCD - ...
...

Optionally, indicate an initial/tentative list of assumptions that you are doing about the app and dependencies of the app to other systems.
-->

- Create Group - Users can create a study group based on their preferences.
- Join Group - Users can browse and join available groups.
- Study Matching System – The app suggests groups based on subjects and preferences.
- Group Visualization - A time-table displays the user's active groups.
- Profile Customization - Users can create and edit their profiles to select study preferences.
- Group Notifications - Users receive reminders when a study group session is about to start.

### Elevator Pitch
Students often struggle with both academic challenges and finding study partners. EduBuddies makes studying easier and more social by connecting you with like-minded peers in a welcoming community. With just one click, you can join a study group tailored to your interests, collaborate, and succeed together. EduBuddies makes studying not only easier but also more engaging and social.

<!-- 
Draft a small text to help you quickly introduce and describe your product in a short time (lift travel time ~90 seconds) and a few words (~800 characters), a technique usually known as elevator pitch.

Take a look at the following links to learn some techniques:
* [Crafting an Elevator Pitch](https://www.mindtools.com/pages/article/elevator-pitch.htm)
* [The Best Elevator Pitch Examples, Templates, and Tactics - A Guide to Writing an Unforgettable Elevator Speech, by strategypeak.com](https://strategypeak.com/elevator-pitch-examples/)
* [Top 7 Killer Elevator Pitch Examples, by toggl.com](https://blog.toggl.com/elevator-pitch-examples/)
-->

## Requirements

### User Stories
<!-- 
In this section, you should describe all kinds of requirements for your module: functional and non-functional requirements.

For LEIC-ES-2024-25, the requirements will be gathered and documented as user stories. 

Please add in this section a concise summary of all the user stories.

**User stories as GitHub Project Items**
The user stories themselves should be created and described as items in your GitHub Project with the label "user story". 

A user story is a description of a desired functionality told from the perspective of the user or customer. A starting template for the description of a user story is *As a < user role >, I want < goal > so that < reason >.*

Name the item with either the full user story or a shorter name. In the “comments” field, add relevant notes, mockup images, and acceptance test scenarios, linking to the acceptance test in Gherkin when available, and finally estimate value and effort.

**INVEST in good user stories**. 
You may add more details after, but the shorter and complete, the better. In order to decide if the user story is good, please follow the [INVEST guidelines](https://xp123.com/articles/invest-in-good-stories-and-smart-tasks/).

**User interface mockups**.
After the user story text, you should add a draft of the corresponding user interfaces, a simple mockup or draft, if applicable.

**Acceptance tests**.
For each user story you should write also the acceptance tests (textually in [Gherkin](https://cucumber.io/docs/gherkin/reference/)), i.e., a description of scenarios (situations) that will help to confirm that the system satisfies the requirements addressed by the user story.

**Value and effort**.
At the end, it is good to add a rough indication of the value of the user story to the customers (e.g. [MoSCoW](https://en.wikipedia.org/wiki/MoSCoW_method) method) and the team should add an estimation of the effort to implement it, for example, using points in a kind-of-a Fibonnacci scale (1,2,3,5,8,13,20,40, no idea).

-->
#### Story #1

- As a student, I want to create a new study session so that other students can join and we can collaborate on a topic. 

  #### User interface mock-up

  <div style="width: 100%; overflow-x: auto; white-space: nowrap;">
    <img src="./images/Personal%20Schedule.png" height="800" style="margin-right: 10px;">
    <img src="./images/Create%20study%20session.png" height="800">
  </div>

  #### Acceptance tests

  ```Gherkin
  Scenario: Accessing the Study Session Creation Page
    Given I am on the schedule screen
    When I click the plus button,
    Then I should be directed to a form to create a new session.
  ```

  ```Gherkin
  Scenario: Submitting the Study Session
    Given I have filled in all the required details,
    When I click the "Criar" button,
    Then the session should be successfully created and added to the schedule.
  ```

#### Story #2

- As a student, I want to view all available study sessions so that I can choose the ones that best suit my needs.

  #### User interface mock-up


  #### Acceptance tests

  ```Gherkin

  ```

#### Story #3

- As a student with an account, I want to see a schedule with my joined appointments so that I can keep track of my upcoming study sessions.

  #### User interface mock-up

  <div style="width: 100%; overflow-x: auto; white-space: nowrap;">
    <img src="./images/Personal%20Schedule%20-%20Last%20Week.png" height="800" style="margin-right: 10px;">
    <img src="./images/Personal%20Schedule.png" height="800" style="margin-right: 10px;">
    <img src="./images/Personal%20Schedule%20-%20Next%20Week.png" height="800">
  </div>

  #### Acceptance tests

  ```Gherkin
  Scenario: Accessing the Schedule Page
    Given I am logged into my account,
    When I navigate to the "My Schedule" section,
    Then I should see a list or week view of my upcoming study sessions.
  ```

  ```Gherkin
  Scenario: Acessing the different weeks
    Given I am logged into my account and I am in the current week view,
    When I drag the schecule to left or right,
    Then I should see a week view of last week or next week sessions, respectively.
  ```

#### Story #4

- As a study session creator, I want to specify the curricular unit, location, and time when creating a study session so that participants know the details in advance.

  #### User interface mock-up

  <div style="width: 100%; overflow-x: auto; white-space: nowrap;">
    <img src="./images/Create%20study%20session%20-%20New%20discipline.png" height="800" style="margin-right: 10px;">
    <img src="./images/Create%20study%20session%20-%20Choose%20course.png" height="800" style="margin-right: 10px;">
    <img src="./images/Create%20study%20session%20-%20Choose%20course%20-%20add%20course.png" height="800" style="margin-right: 10px;">
    <img src="./images/Create%20study%20session%20-%20Choose%20Time.png" height="800" style="margin-right: 10px;">
    <img src="./images/Create%20study%20session%20-%20Choose%20day.png" height="800" style="margin-right: 10px;">
    <img src="./images/Create%20study%20session%20-%20Regularity.png" height="800" style="margin-right: 10px;">
    <img src="./images/Create%20study%20session%20-%20Choose%20color.png" height="800">
  </div>

  #### Acceptance tests

  ```Gherkin
  Scenario: Accessing the Study Session Creation Page
    Given I am logged into my account,
    When I navigate to the "Create Study Session" option,
    Then I should be directed to a form where I can input session details.
  ```
  ```Gherkin
  Scenario: Entering the Curricular Unit
    Given I am on the study session creation form,
    When I select a curricular unit from a list or enter it manually,
    Then I should be directed to a form where I can input session details.
  ```
  ```Gherkin
  Scenario: Entering the Location
    Given I am on the study session creation form,
    When I enter a location (e.g., library, classroom, online link),
    Then the location should be saved and displayed in the session details.
  ```
  ```Gherkin
  Scenario: Entering the Time
    Given I am on the study session creation form,
    When I select a date and time for the session,
    Then the selected time should be saved and displayed in the session details.
  ```
  ```Gherkin
  Scenario: Validating Required Fields
    Given I am on the study session creation form,
    When I try to submit the form without specifying a curricular unit, location, or time,
    Then I should see an error message prompting me to complete the missing fields.
  ```

#### Story #5

- As a student, I want to view details of a study session before joining so that I understand its purpose, location, and participants. 

  #### User interface mock-up

  <div style="width: 100%; overflow-x: auto; white-space: nowrap;">
    <img src="./images/Details on study session - example 1.png" height="800" style="margin-right: 10px;">
    <img src="./images/Details on study session - example 2.png" height="800" >
  </div>


  #### Acceptance tests

  ```Gherkin
  Scenario: Viewing Study Session Details
    Given I am on the list of available study sessions,
    When I click on a study session,
    Then I should see the details of the study session including its purpose, location, and participants.
  ```

  ```Gherkin
  Scenario: Viewing Study Session Purpose
    Given I am viewing the details of a study session,
    Then I should see the purpose of the study session.
  ```

  ```Gherkin
  Scenario: Viewing Study Session Location
    Given I am viewing the details of a study session,
    Then I should see the location of the study session.
  ```

  ```Gherkin
  Scenario: Viewing Study Session Participants
    Given I am viewing the details of a study session,
    Then I should see the participants of the study session.
  ```

#### Story #6

- As a student, I want to search for study sessions by curricular unit, time, or location so that I can find relevant study groups to join.

  #### User interface mock-up

  <div style="width: 100%; overflow-x: auto; white-space: nowrap;">
    <img src="./images/Search study sessions.png" height="800" style="margin-right: 10px;">
    <img src="./images/Search results study sessions.png" height="800" >
  </div>


  #### Acceptance tests

  ```Gherkin
  Scenario: Searching by Curricular Unit
    Given I am on the search page,
    When I enter a curricular unit in the search bar,
    Then I should see a list of study sessions related to that curricular unit.
  ```

  ```Gherkin
  Scenario: Searching by Time
    Given I am on the search page,
    When I enter a specific time or time range in the search bar,
    Then I should see a list of study sessions scheduled for that time or within that time range.
  ```

  ```Gherkin
  Scenario: Searching by Location
    Given I am on the search page,
    When I enter a location in the search bar,
    Then I should see a list of study sessions taking place at that location.
  ```

  ```Gherkin
  Scenario: Combining Search Filters
    Given I am on the search page,
    When I enter a curricular unit, time, and location in the search bar,
    Then I should see a list of study sessions that match all the specified criteria.
  ```

#### Story #7

- As a student with an account, I want to filter my schedule by time, location, or curricular unit, so that I can easily find specific study sessions. 

  #### User interface mock-up


  #### Acceptance tests

  ```Gherkin

  ```

#### Story #8

- As a student, I want to create a profile with my curricular units and year so that I can receive relevant study session recommendations.

  #### User interface mock-up


  #### Acceptance tests

  ```Gherkin

  ```

#### Story #9

- As a student with an account, I want to update my profile information so that my study interests and availability remain accurate. 

  #### User interface mock-up


  #### Acceptance tests

  ```Gherkin

  ```

#### Story #10

- As a student, I want to see who has already joined a study session so that I can decide if I want to participate based on the group composition. 

  #### User interface mock-up


  #### Acceptance tests

  ```Gherkin

  ```

#### Story #11

- As a student, I want to leave a study session if I can no longer attend so that I don’t occupy a slot that other person could use. 

  #### User interface mock-up


  #### Acceptance tests

  ```Gherkin

  ```
#### Story #12

- As a study session creator, I want to cancel a session if the minimum number of participants is not met so that I can use my time more effectively. 

  #### User interface mock-up


  #### Acceptance tests

  ```Gherkin

  ```

#### Story #13

- As a study session creator, I want to receive notifications when a student from my created study session has decided to leave , so that i can adjust my schedule based on that. 

  #### User interface mock-up


  #### Acceptance tests

  ```Gherkin

  ```

#### Story #14

- As a study session creator, I want to limit the number of participants in my study session so that the group remains manageable. 

  #### User interface mock-up


  #### Acceptance tests

  ```Gherkin

  ```

#### Story #15

- As a student, I want to receive reminders before my scheduled study sessions so that I don’t forget them. 

  #### User interface mock-up


  #### Acceptance tests

  ```Gherkin

  ```

#### Story #16

- As a student, I want to invite specific classmates to a private study session so that I can collaborate with people I trust. 

  #### User interface mock-up


  #### Acceptance tests

  ```Gherkin

  ```

#### Story #17

- As a student, I want to receive notifications when a new study session is created for a subject I am enrolled in so that I don’t miss relevant opportunities.

  #### User interface mock-up


  #### Acceptance tests

  ```Gherkin

  ```

### User Stories Effort and Value

| Story | Effort | Value |
| :---: | :----: | :----: |
| [**#1**](#Story-1) | 8      | `Must have` |
| [**#2**](#Story-2) | 13      | `Must have` |
| [**#3**](#Story-3) | 8      | `Must have` |
| [**#4**](#Story-4) | 5      | `Must have` |
| [**#5**](#Story-5) | 3      | `Must have` |
| [**#6**](#Story-6) | 8      | `Should have` |
| [**#7**](#Story-7) | 8      | `Should have` |
| [**#8**](#Story-8) | 8      | `Must have` |
| [**#9**](#Story-9) | 5      | `Must have` |
| [**#10**](#Story-10) | 2      | `Could have` |
| [**#11**](#Story-11) | 3      | `Must have` |
| [**#12**](#Story-12) | 2      | `Must have` |
| [**#13**](#Story-13) | 5      | `Should have` |
| [**#14**](#Story-14) | 1      | `Should have` |
| [**#15**](#Story-15) | 5      | `Should have` |
| [**#16**](#Story-16) | 8      | `Could have` |
| [**#17**](#Story-17) | 13      | `Could have` |

#### Figma FLow

- https://www.figma.com/proto/71thlLEwVQuNIaCjHgNcMZ/EduBuddies?node-id=0-1&p=f&t=8FiM7acJm5OUcWi0-0&scaling=scale-down&content-scaling=fixed&starting-point-node-id=1%3A3

### Domain model

<!-- 
To better understand the context of the software system, it is useful to have a simple UML class diagram with all and only the key concepts (names, attributes) and relationships involved of the problem domain addressed by your app. 
Also provide a short textual description of each concept (domain class). 

Example:
 <p align="center" justify="center">
  <img src="https://github.com/FEUP-LEIC-ES-2022-23/templates/blob/main/images/DomainModel.png"/>
</p>
-->


## Architecture and Design
<!--
The architecture of a software system encompasses the set of key decisions about its organization. 

A well written architecture document is brief and reduces the amount of time it takes new programmers to a project to understand the code to feel able to make modifications and enhancements.

To document the architecture requires describing the decomposition of the system in their parts (high-level components) and the key behaviors and collaborations between them. 

In this section you should start by briefly describing the components of the project and their interrelations. You should describe how you solved typical problems you may have encountered, pointing to well-known architectural and design patterns, if applicable.
-->


### Logical architecture
<!--
The purpose of this subsection is to document the high-level logical structure of the code (Logical View), using a UML diagram with logical packages, without the worry of allocating to components, processes or machines.

It can be beneficial to present the system in a horizontal decomposition, defining layers and implementation concepts, such as the user interface, business logic and concepts.

Example of _UML package diagram_ showing a _logical view_ of the Eletronic Ticketing System (to be accompanied by a short description of each package):

![LogicalView](https://user-images.githubusercontent.com/9655877/160585416-b1278ad7-18d7-463c-b8c6-afa4f7ac7639.png)
-->


### Physical architecture
<!--
The goal of this subsection is to document the high-level physical structure of the software system (machines, connections, software components installed, and their dependencies) using UML deployment diagrams (Deployment View) or component diagrams (Implementation View), separate or integrated, showing the physical structure of the system.

It should describe also the technologies considered and justify the selections made. Examples of technologies relevant for ESOF are, for example, frameworks for mobile applications (such as Flutter).

Example of _UML deployment diagram_ showing a _deployment view_ of the Eletronic Ticketing System (please notice that, instead of software components, one should represent their physical/executable manifestations for deployment, called artifacts in UML; the diagram should be accompanied by a short description of each node and artifact):

![DeploymentView](https://user-images.githubusercontent.com/9655877/160592491-20e85af9-0758-4e1e-a704-0db1be3ee65d.png)
-->


### Vertical prototype
<!--
To help on validating all the architectural, design and technological decisions made, we usually implement a vertical prototype, a thin vertical slice of the system integrating as much technologies we can.

In this subsection please describe which feature, or part of it, you have implemented, and how, together with a snapshot of the user interface, if applicable.

At this phase, instead of a complete user story, you can simply implement a small part of a feature that demonstrates thay you can use the technology, for example, show a screen with the app credits (name and authors).
-->

## Project management
<!--
Software project management is the art and science of planning and leading software projects, in which software projects are planned, implemented, monitored and controlled.

In the context of ESOF, we recommend each team to adopt a set of project management practices and tools capable of registering tasks, assigning tasks to team members, adding estimations to tasks, monitor tasks progress, and therefore being able to track their projects.

Common practices of managing agile software development with Scrum are: backlog management, release management, estimation, Sprint planning, Sprint development, acceptance tests, and Sprint retrospectives.

You can find below information and references related with the project management: 

* Backlog management: Product backlog and Sprint backlog in a [Github Projects board](https://github.com/orgs/FEUP-LEIC-ES-2023-24/projects/64);
* Release management: [v0](#), v1, v2, v3, ...;
* Sprint planning and retrospectives: 
  * plans: screenshots of Github Projects board at begin and end of each Sprint;
  * retrospectives: meeting notes in a document in the repository, addressing the following questions:
    * Did well: things we did well and should continue;
    * Do differently: things we should do differently and how;
    * Puzzles: things we don’t know yet if they are right or wrong… 
    * list of a few improvements to implement next Sprint;

-->

### Sprint 0

### Sprint 1

### Sprint 2

### Sprint 3

### Sprint 4

### Final Release

