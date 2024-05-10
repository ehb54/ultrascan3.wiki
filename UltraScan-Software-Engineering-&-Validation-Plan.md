Version 1.2

## Preamble

The policies described below will be followed by our team to our best ability.

High priority cases may initially circumvent the procedures, but should at worst post-facto be fully compliant.


## Requirements engineering: 

All feature requests are tracked in GitHub issues. Please request access from our team if you wish to submit a feature request. Our process for user-driven feature selection consists of engagement with the user community in collaborative projects, often informing novel algorithm development, development of innovative tools to address problems in biomedical research and through solicited feedback from users. Our participation in relevant conferences further provides opportunities to engage with the user community to obtain their input. 

Software requirements should be clearly defined, verifiable, and measurable, allowing for effective testing to ensure that the software meets the desired functionality and quality standards. All software requirements should be testable and each requirement should have an approved test to verify the validity of a requirement before development begins.

Software requirements should be traceable, which means having the ability to systematically track and manage requirements and their relationship to other project artifacts throughout the software development lifecycle. These project artifacts include requirements, design documents, test cases, and source code. The primary goal of requirement traceability is to ensure that each requirement is properly implemented, tested, and validated, thereby enabling stakeholders to understand how each aspect of the software corresponds to the original requirements and vice versa.

When prioritizing features, we consider user impact, community feedback, technical feasibility, dependencies, time sensitivity, risk, and scientific need, striving to address all sensible requests as resources allow, within a reasonable timeframe. Progress on and prioritization of open feature requests are assessed through weekly reviews by team leaders.


## Peer review:

Peer reviews are essential in software development. Peer reviews ensure that project artifacts adhere to quality standards, and align with project requirements and objectives. Peer reviews help identify defects and inconsistencies early in the development process and present an opportunity to share knowledge across the team.

Project artifacts that should be reviewed include code, design documents, requirements, test plans, test cases, and user documentation.

All peer reviews should be documented and tracked to include participant list, feedback, comments, and approvals. Revised documents undergo additional rounds of review until approval.


## Design phase:

Given a feature request, we begin with clarification to inform the design, often requiring further input from the requestor. From this an implementation (architecture, components, data models, interface specification) is designed and reviewed. In exploratory cases and when expedient, proof-of-concept and rapid prototyping is leveraged as a basis for refinement and discussion. An initial testing strategy document must be produced and reviewed.

Design documents will be maintained within a wiki for searchability and to be able to organize design documents effectively.


## Development practices:

GitHub repositories are used and development work should be done in our own branch(es) or fork.

Developers will use GitHub pull requests. Pull requests will be reviewed before committing to the master branch.

Coding standards are described in [https://wiki.aucsolutions.com/ultrascan3/wiki/ProgramStandards](https://wiki.aucsolutions.com/ultrascan3/wiki/ProgramStandards).

Coding standards have evolved throughout the life of the project and a variety are currently present in the existing code, developers are expected to utilize the current coding standards when developing new code and to fix previously existing code when modified.

Test-Driven Development(TDD) should be adhered to as part of the software development process.  TDD is a methodology that emphasizes the creation of automated testing as the primary driver of development. Tests should be written before the code and the developer should focus on what the software should do to meet the requirements from the user’s perspective. 


## Testing & QA: 

The testing strategy may consist of one or more of the following: unit tests; automated regression test code and expected results; or user acceptance testing instructions with expected behavior for manual testing.

Unit testing is performed by the developer and is usually automated. It focuses on testing individual units or components of the software in isolation, such as functions, methods, or classes. The purpose of unit testing is to validate that each unit of the software performs as intended and meets its functional requirements. Unit tests help identify and fix defects early in the development process, promoting code quality, maintainability, and reusability. Unit tests can be implemented with QtTest [[https://doc.qt.io/qt-6/qttest-index.html](https://doc.qt.io/qt-6/qttest-index.html)];

Regression testing is conducted to verify that recent code changes have not introduced new defects or caused unintended side effects in existing functionality. Regression tests cover a broader scope than unit tests, including integration points between different components or modules of the software. They are often automated to facilitate frequent and efficient execution.

User Acceptance Testing (UAT) is done in the final stages of the software development process after unit and regression testing. It is intended to validate that the software meets the needs of the end users or identify discrepancies between the software feature and the user’s expectations. All feature requests require UAT in order to be closed.

Qt Test Best Practices should be referenced and followed. [https://doc.qt.io/qt-6/qttest-best-practices-qdoc.html](https://doc.qt.io/qt-6/qttest-best-practices-qdoc.html)

When possible, testing should be performed by a peer instead of the person that developed the code. 

All test plans and automated testing will be peer reviewed and approved as part of the development process.

All C++ code pull requests to the master branch are checked via the CodeQL pipeline. Pull requests failing CodeQL will not be merged. A testing strategy must be included with the pull request. Pull requests without a testing strategy will not be merged.

Automated unit testing and regression testing should be incorporated into the build process.


## Documentation practices:

All classes & public class members will be marked up with Doxygen utilizing Qt style.

[https://www.doxygen.nl/manual/docblocks.html#cppblock](https://www.doxygen.nl/manual/docblocks.html#cppblock)

Example marked up code [https://github.com/ehb54/ultrascan3/blob/master/gui/us_rotor_gui.h](https://github.com/ehb54/ultrascan3/blob/master/gui/us_rotor_gui.h) 

[https://github.com/ehb54/ultrascan3/blob/master/programs/us_rotor/us_rotor_main.cpp](https://github.com/ehb54/ultrascan3/blob/master/programs/us_rotor/us_rotor_main.cpp)

All design documents and testing strategies will be attached to the feature request.


## Maintenance & Support:

Issues & bugs will be entered in the GitHub issues [https://github.com/ehb54/ultrascan-tickets/issues](https://github.com/ehb54/ultrascan-tickets/issues) 

Request access if needed. A bug triage systematic process will be employed by the software development team to efficiently manage reported bugs or issues within a project. It typically involves several key steps: Firstly, incoming bugs are assessed for validity, ensuring they are reproducible and genuine. Then, they are prioritized based on factors like severity, impact on users, and urgency. Once prioritized, bugs are assigned to appropriate team members for resolution, considering factors like expertise and workload. Throughout this process, communication among team members is crucial to ensure transparency and accountability. Finally, bugs are tracked until resolution, with regular updates provided to stakeholders.

Bug priority can be documented in Github by adding it to a project. Once a bug has been added to a project the status and priority can be set as part of the triage process. 


## Project management:

A kanban board will be created to track the progress of work items to completion. Columns on a kanban board indicate the current state of a task and is a representation of the workflow from backlog to completion. The board allows team members to visual work progress, identify bottlenecks, and prioritize work.

Statuses:

* **Backlog**: Work items that have been identified and are awaiting action
* **Ready**: Tasks that can be worked on by team members
* **In Progress**: Tasks currently being worked on
* **Test**: Work items that are being tested according to test plans with recorded results by the assignee
* **In Review**: Items that are being reviewed, validated for completeness, and tested by stakeholder before release and/or merging
* **Done**: Work items that are complete
* **Blocked**: Tasks that cannot be resolved due to dependencies, constraints, or unresolved issues.


## Workflow:

### Bug Report Process

| Step | Stakeholder        | Product Owner                | Software Team Lead                                                                                                                         | Software Developer                                              | Issue                                                                                                                          |
|------|--------------------|------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------|
| 1    | Creates Bug Report |                              |                                                                                                                                            |                                                                 | Labels: bug, triage <br> Automation: <br> * “triage” label applied <br> * added to project with no status                      |
| 2    |                    |                              | Triage: <br> * Verify that bug report has necessary information to be assigned <br> * Remove “triage” label <br> * Remove default assignee |                                                                 | Labels: bug <br> Status: Backlog <br> Automation: <br> * When triage label removed, issue added to project with status Backlog |
| 3    |                    | Set priority                 | Set issue to project status “Ready” and add milestone                                                                                      |                                                                 | Labels: bug, milestone <br> Status: Ready                                                                                      |
| 4    |                    |                              |                                                                                                                                            | Update assignee and change issue status to “In Progress”        | Labels: bug, milestone <br> Status: In Progress                                                                                |                                                                                                                                |                                                                                                            |
| 5    |                    |                              |                                                                                                                                            | Change issue status to “Test”                                   | Labels: bug, milestone <br> Status: Test                                                                                       |
| 6    |                    |                              |                                                                                                                                            | * Create Pull Request <br> * Change issue status to “In Review” | Labels: bug, milestone <br> Status: In Review                                                                                  |
| 7    |                    | Review Functionality | Review: <br> * Code <br> * Test Case <br> * Documentation                                                                                  | Make revisions based on feedback from review                    | Labels: bug, milestone <br> Status: In Review                                                                                  |
| 8    |                    | Issue Approved               | Issue Approved                                                                                                                             | Merge Code <br> Change issue status to "Done"                   | Labels: bug, milestone <br> Status: Done                                                                                       |

### Feature Request Process


<table>
  <tr>
   <td>Step
   </td>
   <td>Stakeholder
   </td>
   <td>Product Owner
   </td>
   <td>Software Team Lead
   </td>
   <td>Software Developer
   </td>
   <td>Issue
   </td>
  </tr>
  <tr>
   <td>1
   </td>
   <td>Creates Feature Request
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>Labels: enhancement, triage
<p>
Automation:
<ul>

<li>“triage” label applied

<li>added to project with no status
</li>
</ul>
   </td>
  </tr>
  <tr>
   <td>2
   </td>
   <td>
   </td>
   <td>Triage:
<ul>

<li>Set Priority
</li>
</ul>
   </td>
   <td>Triage:
<ul>

<li>Verify that requirements are defined and testable

<li>Set project status to Backlog

<li>Remove “triage” label

<li>Determine and document project artifacts required, such as test plan, design, UI help documents, etc within issue
</li>
</ul>
   </td>
   <td>
   </td>
   <td>Labels: enhancement
<p>
Status: Backlog
   </td>
  </tr>
  <tr>
   <td>3
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>When ready to be worked then set issue to project status “Ready” and add milestone
   </td>
   <td>
   </td>
   <td>Labels: enhancement, milestone
<p>
Status: Ready
   </td>
  </tr>
  <tr>
   <td>4
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>When work is started then change issue status to “In Progress” and update Assignee
<p>
Create task list of project artifacts required, such as test plan, design, UI help documents, etc
   </td>
   <td>Labels: enhancement, milestone
<p>
Status: In Progress
   </td>
  </tr>
  <tr>
   <td>5
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>Once completed, start review of design and test plan
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>6
   </td>
   <td>
   </td>
   <td>Review as needed
   </td>
   <td>Review, comment and approve design and test plan
   </td>
   <td>Incorporate design and test feedback from review
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>7
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>Implement approved design and complete enhancement
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>8
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>Change issue status  to “Test”
   </td>
   <td>Labels: enhancement, milestone
<p>
Status: Test
   </td>
  </tr>
  <tr>
   <td>9
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>Create Pull Request
<p>
Change issue status  to “In Review”
   </td>
   <td>Labels: enhancement, milestone
<p>
Status: In Review
   </td>
  </tr>
  <tr>
   <td>10
   </td>
   <td>
   </td>
   <td>Review:
<ul>

<li>Functionality
</li>
</ul>
   </td>
   <td>Review:
<ul>

<li>Code

<li>Test Case

<li>Documentation
</li>
</ul>
   </td>
   <td>Make revisions based on feedback from review
   </td>
   <td>Labels: enhancement, milestone
<p>
Status: In Review
   </td>
  </tr>
  <tr>
   <td>11
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>Issue Approved
   </td>
   <td>Merge Code
<p>
Change issue status  to “Done”
   </td>
   <td>Labels: enhancement, milestone
<p>
Status: Done
   </td>
  </tr>
  <tr>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
</table>



### General Request Process


<table>
  <tr>
   <td>Step
   </td>
   <td>Stakeholder
   </td>
   <td>Product Owner
   </td>
   <td>Software Team Lead
   </td>
   <td>Software Developer
   </td>
   <td>Issue
   </td>
  </tr>
  <tr>
   <td>1
   </td>
   <td>Creates General Request
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>Labels: general, triage
<p>
Automation:
<ul>

<li>“triage” label applied

<li>added to project with no status
</li>
</ul>
   </td>
  </tr>
  <tr>
   <td>2
   </td>
   <td>
   </td>
   <td>Triage:
<ul>

<li>Set Priority
</li>
</ul>
   </td>
   <td>Triage:
<ul>

<li>Verify that the general request has necessary information to be assigned

<li>Set project status to Backlog

<li>Remove “triage” label

<li>Add label to identify additional type of request such as infrastructure, question, third party, etc.

<li>If it is determined that it is a bug or enhancement then create bug or enhancement and follow that process
</li>
</ul>
   </td>
   <td>
   </td>
   <td>Labels: general
<p>
Status: Backlog
   </td>
  </tr>
  <tr>
   <td>3
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>Set issue to project status “Ready”
   </td>
   <td>
   </td>
   <td>Labels: general
<p>
Status: Ready
   </td>
  </tr>
  <tr>
   <td>4
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>Set assignee when work begins.
<p>
Change issue status  to “In Progress”
   </td>
   <td>Labels: general
<p>
Status: In Progress
   </td>
  </tr>
  <tr>
   <td>5
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>When assignee is complete, then move to status of “In Review”
   </td>
   <td>Labels: general
<p>
Status: In Review
   </td>
  </tr>
  <tr>
   <td>6
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>Review that request has been fulfilled. If completed then update status to “Done” and close issue.
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
</table>


