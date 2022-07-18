Welcome to the Complete-Meditation wiki!

The Complete Mediation team is going to design and implement an application for CERN as one of the world’s largest centers in scientific research. The application is based on the client-server model in which the requests are sent to remote servers and the servers’ responses displayed to the clients; The request is the username and password which are converted into a web address. The response is the verification result which is returned by the server. To design and develop such software system needs some considerations:
 Design Decisions:     	
The system will use HTTPS for sensitive data.
The system will use Python programming languages for frontend and  backend.
The system will use MySQL as its database management system
The system will use Singleton Design Pattern to make sure that an instance of a class will be instantiated just once.
The system will benefit from secure coding strategies including authentication, authorization, data encryption and event monitoring.
The system will be tested for performance and security
The system will be developed by a Python web framework called Flask and a templating language called Jinja.
The system will be a microservice application.
The system allows the users to upload/download files.
The system has the capability of scaling up/out by adding resources such as RAM or CPU.
The system will use encryption to prevent unauthorized data access. Advanced Encryption Standard (AES) will be selected as a trusted encryption algorithm which is resistant to any attacks 

Using Flask which implements Model View Controller (MVC) architecture can be a good choice for a software system based on client-server interaction.
 
To choose a microservice over monolith application allows the team to divide the app into multiple and separate services. This improves cohesion and testability of the software. Meanwhile, each service has its own local database/data store instead of a central database. 
              
   System Requirements:
     	- The system deployment needs the latest technology
     	- The system needs a data access layer.
     - The system needs to be scalable and available.
                
References
·   	Pillai, A. B. (2017). Software architecture with Python. 1st ed. Packt Publishing. 




Secure repository
SQL database
Python OOB methods
Terminal interaction
 
As a minimum include
-   	Authentication – verification of user (person)
-   	Authorisation – verification of access control (person)
-   	Data encryption – encrypt/store data table (data table)
-   	and event monitoring – how?
 
Extra
-   	SQL injection -  Prevent it (data table)
 
Explicit application of OWASP = higher grade

 
Checklist for the assignment:
·  	Bulleted list of system requirements and assumptions, design decisions and approaches you will use based on background information and additional academic research (ensure you include any references you have used);
·  	Bulleted list of security risks/ vulnerabilities you have identified, including reference to frameworks used (e.g. STRIDE, OWASP) with potential mitigations and references;
·  	UML design of solution using multiple diagrams (e.g. class, sequence, activity) with references;
·  	Bulleted list of tools (including development and test tools), libraries and models you will use;
 
Remember to use a spell checker and proofread your work before submission.
You should get your design outline reviewed and approved by your tutor BEFORE you submit the final version in this Unit. You are invited to arrange a meeting between your team and the tutor to get feedback.
 
 
 
 
 
 
 
 
 
Example database below, will depend on what data we store.
 
GDPR compliance
-   	Decide what data is stored,
-   	Sensitive data, Art 9
-   	Controller/processor?
 
Hardware required?
-   	Not sure
-   	Remote software?
-   	Any ideas?
 
Libraries/tools
Data encyption libararies

Event monitoring librararies

Authenticvation libraries

Authorisation libraries
-   	SQL
-   	Python
-   	Math
-   	 
 
Security risks/vulnerabilities
-   	SQL injection
-   	Broken access control
-   	Insecure design
-      

UML
-   	Decide functions, decide data,
 
 



 
 
 
Application requirements: 
The agreed criteria for successful development are:
1. 	The application should support access via a web browser and/or a command line application that will allow an authenticated user to perform the suite of CRUD capabilities.
2. 	The solution should ensure that all privacy and security regulations are met, including those specified by the General Data Protection Regulation (GDPR) (ICO, n.d.)
3. 	Mechanisms should be deployed to minimise the attack surface of the solution. At a minimum, the application should include authentication, authorisation, data encryption, and event monitoring. 
4. 	The organisation would like to see a distributed/microservice version of the application because they have concerns about scalability, and they may wish to extend use to partner organisations on a worldwide basis
5. 	At least two events occurring within and/or around the application should run while the application is live, using a concurrent threading approach. These should be specific and relevant to your chosen domain.  
 
Your full brief is to:
6. 	Create a comprehensive design proposal report, describing how you will meet the requirements, and the design and implementation of the solution.
 
You should create a working prototype of your microservice design via a command line (CL) application.
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
Design brief
Part 1: The Design Proposal Document
Your team is expected to prepare and deliver a design proposal report of your intended development work for the organisation.
8. 	Your report should detail the system requirements and assumptions (such as local or remote access, magnitude of storage required, CPU capacity, the roles of users who are accessing the system, concurrent data streams which will run while the application is live), design decisions (such as encryption algorithm(s), approach to data storage, use of a database, design pattern(s) used) and approaches that you have adopted to create your secure system solution (such as authorisation or authentication). Build up a rationale where appropriate supported by literature (Knowledge and Understanding weighted at 25%)
 
9. 	It should list security challenges you have identified/ expect to encounter (such as those in the STRIDE model and/or those forming the OWASP principles). Highlight (briefly) what paradigm(s), pattern(s), theories and practices you intend to utilise on this project to address security, technical, and business challenges. Justify your approaches supported by literature. (Application and Understanding weighted at 25%)
 
10.   You should produce a minimum of two different graphical UML design which illustrate different views of the system. The modules used might include a sequence diagram, class diagram, and/or an activity diagram. AND
 
11.   You should also state any tools and libraries that you will use in your solution. (Criticality weighted at 25%)
Presentation and Structure of your work (weighted at 25%) includes spelling, style, evidence of proofreading, correct use (and format) of citations and references.
 
 
 
 
 
 
 
 
 
 
To do
 
Create SQL table
what data is stored
how tables interact 
 
 
Functions
login
log out
download data
delete data
view data
 
 
 
 


Data encryption


Authentication


Authorisation


Event monitoring


SQL injection

 

