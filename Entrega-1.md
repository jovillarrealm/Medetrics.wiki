# **Entrega 1**

## **1. Introduction**

### **1.1 Purpose**

Help people save people from diseases.

### **1.2 Scope**

Service for the general public, researchers, epidemiologists who must prevent and respond to public health crises. It is called Medetrics and is a Web App that prevents and informs the spread of diseases through graphic data.
Unlike scientific articles, newspapers and word of mouth that provide limited information, our service uses georeferenced information through user self-reports and provides analytics.
![Diagrama de dominio](https://github.com/jovillarrealm/clase-p1-medtrics/assets/88699002/3b1d055f-9956-4fbc-8174-e7d5596108ea)

### **1.3 Product Overview**

#### **1.3.1 Product Perspective**

The product consists of a Web App that provides rich visualizations of epidemiologic data from a database that stores previous information and reports made by users. This recollected data will be visually represented using different methods as they can be diagrams, maps, metrics, *etc.*. These users will need to login to make sure the data they provide is veridic. The goal is to prevent and foresee the spread of a disease and allow quick responses from the healthcare sector.

-**System Interfaces:** the product interfaces will provide analytic and up to date information about the location and spread of a disease, the information might be provide by real diagnosed patients.

-**User Interfaces:** The web client will provide the user with rich visualizations based on the data provided by the system, which will allow easy monitoring of several diseases in an efficient manner.

-**Hardware Interfaces:** The product relies on hardware components such as servers to host the app and databases to store information and user authentication data.

-**Software Interfaces:** The product interacts with public databases and an external API to the map view of the disease.

-**Communications Interfaces:** The system must communicate with the reports made by users and retrieve them from a database.

-**Memory:** The system will make use of a NoSQL database for complex queries required for analytics. As well as a database for storing user authentication data.

-**Operations:** The system must perform analytics based on data retrieved from user reports and external databases for visualization.

-**Site Adaptation Requirements:** Interoperability with external databases will require further accommodations for parsing and processing their information. Disease-specific behavior may require feedback from medical professionals in order to ensure relevance of the information and analytics performed. The system should adapt to these circumstances with minimal changes to the architecture.

#### **1.3.2 Product Functions**

-**User authentication:** the user will be able to authenticate in order to be able to make reports.

-**User reports:** the user will be able to fill a form in which they report diagnoses made by healthcare professionals.

-**Access to disease information:** the user will be able to view information on the diseases that are active in the city of medellin at any time they require it without the need to register in advance.

-**Visualization of statistics:** users will be able to see graphics designed with descriptive analytics of the diseases registered on the Web App.

##### **Constraints**

#### **1.3.3 User characteristics**

Users fall into 2 main categories, healthcare workers and people from the general public with symptoms or interest in the topic and knowledge of statistics.

#### **1.3.4 Limitations**

- The size of datasets may not be big enough to have useful analytics derived from them.

- User reliability as a liability.

- Data policy for user data, including sensitive information.

- Partnerships with healthcare providers may also be viable, for databanks and data acquisition assignments.

#### **1.3.5 Definitions**

**TODO: Must be in alphabetical order**

- API: Application Programming Interface. APIs allow applications to share data and functionality, without having to understand the internal code of third parties.

- NoSQL: a database that uses a query language different from the Structured Query Language.

- OLAP: On-Line Analytical Processing is a technology used for complex queries without affecting performance.

- DB: Database.

## **2. References**

**TODO: get some**

## **3. Specific requirements**

### **3.1 External Interfaces**

The system must interact as a web app, so it must support a view optimized for desktop and may support optimized for mobile.
The system may interact with external databases, so it must learn to connect, parse, and store data from

### **3.2 Functions**

1. A user must be able to be registered in the system. The user may specify if they are a patient or healthcare worker.👌

2. A user, during the registration process, must authenticate themselves through ID verification if they are a patient, and also through requesting credentials to healthcare workers.👌

3. A registered healthcare user should be able to inform a disease not registered in the system.

4. A registered user must be able to fill and submit a form that reports diagnoses that they receive from healthcare professionals.👌

5. Verification of diagnostics generated by registered users through validation through answering where, and by whom they received their diagnosis.👌

6. If the disease persists, a registered user should be able to update the status of a report.

7. The system must have an intuitive interface to facilitate the use of users.

8. The system should show a registered user their active reports.

9. The system should automatically delete reports if they have not been updated after a predetermined time.👌

10. The system must delete reports if they follow patterns of spam or malicious activity.

11. The client app must communicate to the database to retrieve report information and analytics.👌

12. The client app must show visualizations and analytics related to report data to all users.👌

13. Every reported disease must have a graphic representation of his spread.

14. The client web app must show georeferenced information of contagion of diseases with the use of a map to all users.👌

15. The system must have filters so that users can search for specific diseases or access the desired information quickly.👌

16. The client web analytics created with the data provided by registered users about the state of the disease.👌

17. The system must have the ability to identify through analytics when there is a new report of a disease, a new report of a disease far from where it usually is, or if there is a considerable increase of reports in a small area because this behavior is deemed undesirable for a disease.👌

18. If the system can identify undesirable behavior of a disease, the system must include insights on new visualizations for all users.

19. If the system can identify undesirable behavior of a disease, the system must notify healthcare worker users.👌

20. The system may leverage public databases for obtaining information while keeping into account that some information may be redundant.

21. The system may allow users with custom analytics that allow powerful epidemiology research on real word data.

### **3.3 Usability requirements**

### **3.4 Performance requirements**

### **3.5 Logical database requirements**

Types of information:

- User → (Name, last name, birthdate, email, password, ID, role, role information)

- Report → (Disease name, categories, description, diagnosed by, coordinates, address, code, rating).

Frequency of use:

- User → it will be used each time the user authenticates, and each time they make a report.

- Report→ It's going to be used each time a new query is created by user, deleted by the user or automatically, or used in an analytics query.
Accessing capabilities:

- User  → Its available to the registered user to edit and delete anytime and for the administrator to see and delete any time.

- Report→  Its available for the creator user to edit, available to see for all users, the system may delete automatically.
Data entities and relationships:

- A single user may make several reports, a report can only belong to a single user???????????.
Integrity Constraints:
*TODO*
- ‘email’ needs to be with a domain
- ‘Price’ Can’t be negative values
- ‘Categories’ Must be predefined
- ‘Password’ Has to be unique and combination of letters and numbers
Data retention requirements

### **3.6 Design constraints**

## **4. Video**

## **5. Project management**

Ver [aquí.](https://github.com/jovillarrealm/clase-p1-medtrics/wiki/Reuniones)
