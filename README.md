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
The user stories can be found in detail on the Issues tab and on the Scrum board on Projects tab.

#### Figma Flow

- https://www.figma.com/proto/71thlLEwVQuNIaCjHgNcMZ/EduBuddies?node-id=0-1&p=f&t=8FiM7acJm5OUcWi0-0&scaling=scale-down&content-scaling=fixed&starting-point-node-id=1%3A3

### Domain model
EduBuddies allows Users to sign up and personalize their profiles by selecting a name, email, university year, and preferred Curricular Units.
With our app, Users can create and join multiple Appointments, specifying the date, time, and location for each session, for a given Curricular Unit.
To ensure participants never miss an event, EduBuddies sends Notifications as reminders when an Appointment is approaching.
<p align="center">
  <img src="docs/docs_images/edubuddies_domain_model.png" alt="EduBuddies Domain Model">
</p>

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
The User interacts with the application via the *User Interface*. 
The *Business Logic* manages the User's data and integrates external services like Sigarra to fetch curricular unit information.
The *Database* layer handles data storing and fetching, interacting with Firebase.

<p align="center">
  <img src="docs/docs_images/eduBuddiesPackage.drawio.png" alt="EduBuddies Package Diagram">
</p>

### Physical architecture

As shown in the diagram, the User Interface connects to the FlutterFlow application, which interacts with Firebase for database storage and authentication. FlutterFlow also utilizes several systems, including Study Session Management, Notification System, and Search and Filter, to provide directed functionality.

<p align="center">
  <img src="docs/docs_images/edubuddies_component_diagram.png" alt="EduBuddies Component Diagram">
</p>



### Vertical prototype

For our first release, the app is **partially functional**. The connection between **Firebase** and our app has been established, and the core logic for creating and displaying **Appointments/Events** in the **Personal Schedule** is in place.  

However, several key features are still under development:  
-  Authentication system  
-  Joining Appointments/Events  
-  Searching for Appointments/Events  
-  Profile customization  
-  Notification system 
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

- **Backlog management:** [Project Board](https://github.com/orgs/LEIC-ES-2024-25/projects/55/views/1)
- **Release management:**
  - [sprint_0](https://github.com/LEIC-ES-2024-25/2LEIC15T4/releases/tag/sprint_0)
  - [sprint_1](https://github.com/LEIC-ES-2024-25/2LEIC15T4/releases/tag/sprint_1)
  - [sprint_2](https://github.com/LEIC-ES-2024-25/2LEIC15T4/releases/tag/sprint_2)

#### Definitions:
This is how our team defined if a user storie is ready or done.
- **Ready:**
  - The user story is in the Product Backlog.
  - The user story has UI mockups.
  - The user story has acceptance tests.
  - The user story has effort, value and type.

- **Done:**
  - The acceptance tests pass.
  - The implemented feature works correclty on a mobile phone.
  - No known critical bugs.

<br>


### Sprint 0

#### Goal
Define a solid project idea and build a strong foundation using FlutterFlow.

#### Retrospective

- **Did well**  
  - Great team collaboration in defining the app vision;
  - Well-divided workload;
  - Clear and organized product backlog;
  - Developed a strong base for app development;
  
- **Do differently**:
  - ...
  
- **Puzzles**:
  - Learning and adapting to working with FlutterFlow;
<br>

<p align="center">
  <img src="docs/docs_images/sprint0_end.png" alt="Screenshot of sprint 0 end">
 <p align="center">End of Sprint 0</p>
</p>

### Sprint 1

#### Goal
General app value incrementation.

#### Restrospective
- **Did well**:
  - Delivered lots of features with high value to the app;
  - Smooth and efficient FlutterFlow workflow;
  

- **Do differently**:
  - Overstipulation of team capacity, which lead to unfinished user stories;
  - Be more mindfull of deadlines;
  - Improving communication between team members;

- **Puzzles**:
  - Figuring out how to cancel scheduled notifications, through Firebase Cloud Messaging;
  
<br>

<p align="center">
  <img src="docs/docs_images/sprint1_beg.png" alt="Screenshot of sprint 1 beginning">
 <p align="center">Beginning of Sprint 1</p>
</p>

<p align="center">
  <img src="docs/docs_images/sprint1_end.png" alt="Screenshot of sprint 1 end">
 <p align="center">End of Sprint 1</p>
</p>

#### Happiness Meter

<p align="center">
  <img src="docs/docs_images/sprint1_hm.png" alt="Screenshot of sprint 1 Happiness meter">
 <p align="center">Happiness meter of Sprint 1</p>
</p>


### Sprint 2

#### Goal
Development of extra features.

#### Restrospective
- **Did well**:
  - Improved team communication (more team meetings were done);
  - Delivered high-value features;
  - Everyone honored their commitments;
    
- **Do differently**:
  - Better planning for uncertainties and potencial setbacks;
  - Avoid overpromissing on deliverables;

- **How to improve**:
  - In the next sprint, we will focus on a realistic planning. We will be more modest in estimating our delivery ability and will account for potential conflicts and unexpected issues.

<br>

<p align="center">
  <img src="docs/docs_images/sprint2_beg.png" alt="Screenshot of sprint 2 beginning">
 <p align="center">Beginning of Sprint 2</p>
</p>

<p align="center">
  <img src="docs/docs_images/sprint2_end.png" alt="Screenshot of sprint 2 end">
 <p align="center">End of Sprint 2</p>
</p>


#### Happiness Meter

<p align="center">
  <img src="docs/docs_images/sprint2_hm.png" alt="Screenshot of sprint 2 Happiness meter">
 <p align="center">Happiness meter of Sprint 2</p>
</p>

### Sprint 3

### Final Release

