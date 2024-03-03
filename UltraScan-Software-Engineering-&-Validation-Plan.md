## UltraScan Software Engineering & Validation Plan (v1.1)

### Preamble

The policies described below will be followed by our team to our best ability.
High priority cases may initially circumvent the procedures, but should at worst post-facto be fully compliant.

### Requirements engineering: 

All feature requests are tracked in [GitHub issues](https://github.com/ehb54/ultrascan-tickets/issues). Please request access from our team if you wish to submit a feature request. Our process for user-driven feature selection consists of engagement with the user community in collaborative projects, often informing novel algorithm development, development of innovative tools to address problems in biomedical research and through solicited feedback from users. Our participation in relevant conferences further provides opportunities to engage with the user community to obtain their input. 

Software requirements should be clearly defined, verifiable, and measurable, allowing for effective testing to ensure that the software meets the desired functionality and quality standards. All software requirements should be testable and each requirement should have an approved test to verify the validity of a requirement before development begins.

Software requirements should be traceable, which means having the ability to systematically track and manage requirements and their relationship to other project artifacts throughout the software development lifecycle. These project artifacts include requirements, design documents, test cases, and source code. The primary goal of requirement traceability is to ensure that each requirement is properly implemented, tested, and validated, thereby enabling stakeholders to understand how each aspect of the software corresponds to the original requirements and vice versa.

When prioritizing features, we consider user impact, community feedback, technical feasibility, dependencies, time sensitivity, risk, and scientific need, striving to address all sensible requests as resources allow, within a reasonable timeframe. Progress on and prioritization of open feature requests are assessed through weekly reviews by team leaders.

### Design phase:

Given a feature request, we begin with clarification to inform the design, often requiring further input from the requestor. From this an implementation (architecture, components, data models, interface specification) is designed and reviewed. In exploratory cases and when expedient, proof-of-concept and rapid prototyping is leveraged as a basis for refinement and discussion. An initial testing strategy document must be produced and reviewed.

### Development practices:

GitHub repositories are used and development work should be done in our own branch(es) or fork.
Developers will use GitHub pull requests. Pull requests will be reviewed before committing to the master branch.
Coding standards are described [here](https://github.com/ehb54/ultrascan3/wiki/UltraScan-III-Coding-Standards).
Coding standards have evolved throughout the life of the project and a variety are currently present in the existing code, developers are expected to utilize the current coding standards when developing new code and to fix previously existing code when modified.

### Testing & QA: 

We require user acceptance testing to close a feature request. 

All C++ code pull requests to the master branch are checked via the CodeQL pipeline. Pull requests failing CodeQL will not be merged. A testing strategy must be included with the pull request. Pull requests without a testing strategy will not be merged.

The testing strategy make consist of one or more of: Unit tests implemented with [QtTest](https://doc.qt.io/qt-6/qttest-index.html); automated regression test code and expected results; or instructions with expected behavior for manual testing.

### Documentation practices:

All classes & public class members will be marked up with [Doxygen](https://www.doxygen.nl/manual/docblocks.html#cppblock) utilizing Qt style.

Example marked up [code](https://github.com/ehb54/ultrascan3/blob/master/gui/us_rotor_gui.h) and [here](https://github.com/ehb54/ultrascan3/blob/master/programs/us_rotor/us_rotor_main.cpp).

All design documents and testing strategies will be attached to the feature request.

### Maintenance & Support:

Issues & bugs will be entered in the GitHub [issues](https://github.com/ehb54/ultrascan-tickets/issues)  
Request access if needed. A bug triage systematic process will be employed by the software development team to efficiently manage reported bugs or issues within a project. It typically involves several key steps: Firstly, incoming bugs are assessed for validity, ensuring they are reproducible and genuine. Then, they are prioritized based on factors like severity, impact on users, and urgency. Once prioritized, bugs are assigned to appropriate team members for resolution, considering factors like expertise and workload. Throughout this process, communication among team members is crucial to ensure transparency and accountability. Finally, bugs are tracked until resolution, with regular updates provided to stakeholders.


