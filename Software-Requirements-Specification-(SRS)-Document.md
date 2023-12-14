Welcome to the ie-bank-infra wiki!

Software Requirements Specification (SRS) Document
* 1. Introduction
This is a complete roadmap for improving and maintaining the functionality of the bank system owned by IE Bank Corp. can be found in the Software Requirements Specification (SRS) document. Designed to support additional features, it provides a home page display and the option to include a "region" field in the account creation process. The paper also tackles the important problem of technical debt, providing an organized approach for managing it to maximize system performance. This complete strategy not only meets current needs but also establishes a strategic course for future growth, linking growth operations with future objectives.  
* 2. Constraints
The system must comply with all safety regulations and banking rules.
 IE Bank Corp.'s current infrastructure and future innovations should be taken into account.
* 3. General System Description
IE Bank Corp plans to manage accounts, transactions, and user interactions using a web-based application.  It offers security and compliance in addition to features that are user-friendly for both administrators and regular people. 
* 4. System Architecture Design
The system architecture is flexible and made up of both front-end and back-end parts.  Integration points guarantee uninterrupted interaction between system components.
* 5. Release Strategy & Environments Design
The branch-based workflow approach that will be used for effective version control and collaboration is through the means of GitHub Flow.
To ensure consistent behavior, environments such as Production and User Acceptance Testing (UAT) will be built to mirror one another.
* 6. Functional Requirements
6.1 Home Page Display
When a user visits the root URL, the web application will provide their home page.
Navigation choices and important information will be available on the main page.
6.2 Additional Field: Country in Bank Accounts
When creating an account, users should be allowed to add an additional field named "country" to the account's banking data.
* 7. Interface Requirements
The system will have user-friendly interfaces that facilitate straightforward interaction between administrators and clients.
The building of the API interfaces is essential for smooth integration with third-party systems.
* 8. Non-functional Requirements
Performance benchmarks such as response times and system availability must be tested and maintained at efficient levels.
* 9. System Maintenance and Support
In order to ensure the reliability of the system, regular maintenance operations,  such as updates and patches, must be implemented. 
Enough support systems, such as a help button, will be set up for users.

* 10. Software Modeling
10.1 Use Case and Sequential Model
In order to record system interactions and scenarios, use cases must first be identified.
Sequential models have been employed to show the way significant processes work.
10.2 Class Model
All modifications are to be displayed in the class model, which should show a clear picture of the links and features connected to the user account.

* 11. Database Modeling
Tables in the database will be used to hold account information, transaction records, and user data.
For best results, filtering and db standardization must be used.

* 12. Software Quality Assurance (SQA) Requirements
To find and fix technological debt, unit tests and functional tests must be developed.
The development process must include automated testing processes.

* 13. Test Plan
A comprehensive test plan shall be developed, covering unit tests, functional tests, and user acceptance testing using Pytests.
Testing environments must be set up in order to verify the software before it becomes available for public use.



