# 1.0 Introduction
## Product Description
The IE Bank Corp account management system is a software upgrade aimed at enhancing the efficiency and user-friendliness of the bank's account management services. With an intuitive interface and robust backend support, the upgraded system aims to provide customers with a seamless and secure experience while managing their accounts. The key features include simplified account creation, real-time balance tracking, and personalized currency options, all aimed at delivering a superior banking experience to our customers. The objective is to streamline the account management process and offer a more intuitive and secure platform for our users.
## List of Tasks
- [x] Write SRS document
- [x] Deploy and tested the code in local machine with the proper debugger configurations
- [x] Create Branching and release strategy for each new feature that will be added.
- [x] Configure and deployed GitHub workflow file for a unified repository
- [x] Deploy the application to the cloud in the development environment.
- [x] Add the homepage
- [x] Add the country feature for accounts (front and backend)
- [x] Write unit and functional tests on the build job of the backend repository.  (only for backend API)
- [x] Deploy UAT environment
- [ ] Deployed Azure app insights
# 2.0 Team Members
The project involves the collaboration of the IT team at IE Bank Corp. Manuela Miranda is leading the team as the Project Manager, overseeing the development, design, implementation, and deployment of the upgraded account management system. The IT team is dedicated to ensuring a seamless transition to the enhanced system while maintaining the highest standards of data security and customer satisfaction.
# 3.0 Assumptions, Constraints, Schedule, and Design
## 3.1 Assumptions
The successful implementation of the upgraded account management system is contingent on several key assumptions, including:

* Continued availability of the existing hardware and software infrastructure.
* Anticipated advancements in relevant technology to support future development needs.
* Access to a skilled and capable team to support the development process.
* Availability of specific equipment necessary for software testing and deployment.

## 3.2 Constraints
Several constraints have been identified that may influence the design and development of the software, including:

* Compliance with industry standards, both hardware, and software, that are imperative for the project's success.
* Adherence to the specified project schedule to ensure timely delivery.
* Budget limitations that impact the allocation of resources for various project phases.
* Predetermined software programming languages that must be used to maintain system compatibility.
* Required development tools necessary for the successful implementation of the new system.
* Stringent security requirements to safeguard sensitive customer data.
* Potential risks that might impact the project's progress.
* Compliance with relevant policies and regulations to ensure legal and operational adherence.

## 3.3 Schedule
The project schedule includes:

* September 28th - October 1st: Set up the development environment, including the local development environment and Azure cloud setup.
* October 2nd - October 5th: Modify the existing code to meet the IT requirements, including necessary adjustments to ensure compliance.
* October 6th - October 8th: Create the User Acceptance Testing (UAT) environment in Azure.
* October 9th - October 12th: Conduct functional and unit tests to ensure the system is functioning as expected.
* October 13th - October 15th: Final checks and adjustments before the project deadline.
# 4.0 General System Description
## 4.1 System Context
The web application is an integrated part of IE Bank Corp's account management system. It functions as an independent module that communicates with the existing bank infrastructure to ensure seamless integration. The primary components include a backend system responsible for processing user requests, a frontend interface for users to interact with, and a robust database to store essential account information securely. Each component interfaces through well-defined endpoints and protocols, enabling smooth data transfer and processing.
## 4.2 System Environments and Modes
The proposed system operates in various environments, including development, testing, and production stages. The development environment facilitates continuous coding, integration, and testing of new features. The testing environment enables comprehensive testing of the system's functionalities and security protocols. The production environment serves as the live system accessible to end users for managing their bank accounts securely.
## 4.3 User Characteristics
The end users of the system include both bank customers and administrators. The system's user interface is designed to be intuitive and user-friendly, allowing customers to view their account details, perform transactions, and manage their finances efficiently. Administrators have access to more comprehensive functionalities for monitoring system performance, managing user accounts, and ensuring overall system security.
## 4.4 Operational Scenarios
In a typical operational scenario, a user logs into the web application using secure credentials, where they can view their account details, such as current balance, transaction history, and relevant account information. They can initiate various banking operations, including fund transfers, bill payments, and account updates, ensuring a seamless and secure banking experience. Additionally, in the event of any technical glitches or system failures, the system is equipped with robust error-handling mechanisms to ensure minimal disruption and quick recovery.
## 4.5 Standards, Procedures, and Processes Used in this Project
The project adheres to a well-defined set of coding standards, ensuring the reliability and maintainability of the software. A thorough documentation process is followed, outlining the system's architecture, design decisions, and key functionalities. Regular code reviews and testing procedures guarantee the software's robustness and adherence to industry best practices. Additionally, periodic system audits are conducted to ensure compliance with the latest security standards and regulations.
# 5.0 Functional Requirements
## Home Page Display (FR1)
* **Description:** Upon accessing the root URL of the web application, users should be presented with a home page displaying relevant information about the bank's services and offerings.
* **Engineering Algorithm/Business Rule:** Implement a front-end interface to render the home page with necessary HTML, CSS, and JavaScript components.
* **Input Sources:** N/A
* **Input Validation Range:** N/A
* **Processing Requirements:** Render the home page with the required content and visuals using responsive design principles.
* **Output Requirements:** Display the home page with the appropriate branding, navigation, and key service information.
## Country Field Addition (FR2)
* **Description:** Enable the addition of a new 'country' field within the bank accounts data, allowing users to input the country when creating new accounts.
* **Engineering Algorithm/Business Rule:** Integrate the country field within the database schema and the web form for account creation.
* **Input Sources**: User-provided country information during the account creation process.
* **Input Validation Range:** Verify the accuracy and validity of the user-provided country data.
* **Processing Requirements:** Update the database schema to accommodate the new 'country' field and ensure the smooth flow of data during the account creation process.
* **Output Requirements:** Store the user-provided country information within the database along with other account details.

# 6.0 Interface Requirements
The application system will primarily interface with users through the following components:
## Web Interface
The primary user interface will be a web-based front-end accessible through standard web browsers. It will enable users to interact with the system, create new accounts, view existing accounts, and perform other relevant account management operations.
## Database Interface
The application system will interface with the PostgreSQL database to store and retrieve account data, user information, and other relevant data points.
## API Interface
The application will expose a set of API endpoints that allow external systems to communicate with the application, enabling functionalities such as account creation, retrieval, modification, and deletion.
## External Services Interface
The application might integrate with external services or third-party APIs for additional functionalities such as currency conversion, authentication, or user verification. These interfaces will be crucial for enabling specific features and services within the application.

These interface requirements will ensure seamless communication and interaction between the application system and its users, databases, external services, and other application systems, facilitating a smooth user experience and efficient data management.
# 7.0 Data Management
The system will handle the following data management requirements:
## Primary Data Sources and Repositories
The primary data sources will be the PostgreSQL database, which will store all the account-related information, user details, transaction history, and other relevant data points.
## Data Retention and Archival
The system will ensure appropriate data retention policies, preserving account and transaction history for an extended period. It will enable the archival of older data and ensure that relevant historical data is readily accessible when needed.
## Data Warehousing
The system will utilize data warehousing techniques to streamline data storage, management, and retrieval processes. It will ensure efficient data organization, indexing, and retrieval for quick and reliable access to critical information.

By addressing these data management requirements, the system will effectively handle data storage, retention, archival, and warehousing, ensuring robust data management capabilities and optimal data accessibility for various system operations and user interactions.
# 8.0 Non Functional/Operational Requirements
## 8.1 Security, Availability, Reliability, Recoverability, and Business Continuity

* Security: The application system should enforce robust security controls, including secure authentication mechanisms, role-based access control, data encryption, and secure data transmission.
* Availability: The system should ensure a high availability rate, providing uninterrupted service during normal operation. Planned maintenance windows should be communicated in advance.
* Reliability: The system should be designed to operate reliably, with minimal failure rates and high fault tolerance. It should be capable of processing transactions accurately and consistently.
* Recoverability: The system should have mechanisms in place to facilitate efficient recovery in the event of system failures. It should include data backup protocols and disaster recovery strategies to minimize data loss and expedite system restoration.
* Business Continuity: The system should be equipped to support business continuity in the event of unforeseen disruptions or disasters. It should have contingency plans for data protection, system restoration, and resumption of critical functions.

## 8.2 Maintenance and Support

The system should have clear guidelines for ongoing maintenance and support, including regular software updates, bug fixes, and technical assistance for users.

## 8.3 Performance, Capacity, and Scalability

The system should support a large number of simultaneous users, ensuring that it can handle peak loads without significant performance degradation. It should also accommodate the expected growth in data and transaction volumes over the next 3-5 years.

## 8.4 Technical Reviews, Audits, and Walk-Through

The system should undergo periodic technical reviews and audits to assess its performance, security, and compliance with industry standards. A schedule for review meetings should be established, with predefined pass/fail criteria to evaluate the system's adherence to quality and performance benchmarks.
# 9.0 Software Modeling
## 9.1 Use Case and Sequential Model
| Use Case Name | Register User |
| --- | --- |
| Summary | To create a new account, the user must fill out a form with the required account details, including name, currency, and country. |
| Basic Flow | 1. User initiates the account creation process. 2. System requests and collects user input for name, currency, and country. 3. User submits the form. 4. System initializes the account with a balance of 0. |
| Alternative Flow | Step 3: If the user encounters an issue with the form, the system displays an error message and prompts the user to re-submit. |
| Extension Points | None |
| Preconditions | User has access to the account creation form and required fields are present. |
| Business Rules | - Account currency is limited to € or $. - All accounts must be initialized with a balance of 0. |
## 9.2 Class Model
![class diagram](https://github.com/mmiranda222/ie-bank-infra/assets/102475436/66a18f5d-2342-4f51-8158-577d89da4f65)
# 10.0 SQA Requirements
## 10.1 Quality Plan:
* Change Control: The project's scope changes are approved by the project manager, ensuring that all modifications align with the defined requirements.
* Configuration Management: The software's multiple development builds are systematically tracked to maintain a clear understanding of each version's specifications and functionalities.
* Release Control: The software release undergoes thorough verification and validation processes to ensure that all requirements are met before deployment.
* Testing Description: A comprehensive testing strategy is implemented, including unit testing, integration testing, and end-to-end testing, to validate the functionality and performance of the software.
* Defect Tracking: The development team utilizes a robust defect tracking system to efficiently identify, document, and resolve any software issues or bugs.
## 10.2 Test Plan
Description:
The test plan focuses on validating the functionality and performance of the software application through a series of comprehensive tests.
Testing Approach:
The testing approach will include the following strategies:
1. Unit Testing: Verify the individual components and modules for their correctness and functionality.
2. Integration Testing: Validate the integration of different modules and components to ensure smooth interactions and data flow.
3. System Testing: Evaluate the complete software system to ensure it meets the specified requirements and functions as expected.
Testing Tasks to be Performed:
### Unit Testing:
* Execute unit tests for each software component to verify their individual functionalities.
* Validate the handling of various inputs and the corresponding outputs.
* Ensure that the software components adhere to the defined business rules and requirements.
### Integration Testing:
* Verify the seamless integration of different software modules and components.
* Test the interactions between various system functionalities to ensure smooth data flow.
* Validate the compatibility of different modules to identify any potential integration issues.
### System Testing:
* Conduct end-to-end tests to validate the overall functionality of the software system.
* Test various user scenarios and interactions to ensure a smooth user experience.
* Validate the software's performance under different load conditions and user inputs.
## 10.3 Documentation Plan:
* Planned Documentation: The documentation plan includes the creation of GitHub Wiki that will be included in the infrastructure repository so that all of the project is correctly broken down and explained.
* Documentation Schedule: Milestones for documentation development and testing are integrated into the project schedule, with assigned resources responsible for the timely completion of each documentation item.
## 10.4 Delivery, Installation, and Acceptance:
* Installation: The installation process will be performed by the customer's internal IT services, ensuring a smooth transition to the new software version.
* Usability: Emphasis will be placed on ensuring the software's user-friendliness, with intuitive interfaces and clear instructions provided to facilitate user interactions.
* Acceptance: The system's deployment into the production environment will be based on predefined acceptance criteria, ensuring that the software meets the stakeholders' requirements and expectations.