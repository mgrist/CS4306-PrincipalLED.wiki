# Requirements Analysis Document (RAD)

## 1. Introduction
### i. Purpose of the system<br>
This website is for Principal LED who is a company that manufactures LED lights. They need a web application that keeps track of work orders, employee and stage productivity, and produces company data reports. For each work order, the app will need to keep track of the number of units completed, the defects encountered, the current stage of the process, and the operator's name responsible for completing units or defects. They will then use the data from the work orders to produce daily, weekly, and monthly reports to determine which employees or stages need to produce more and where their shortcomings occur. This will allow them to set production goals and provide them an estimate of how much they lost to defective equipment.<br> 

### ii. Scope of the system<br>
The website which gathers work data input from the company's engineers is shown overall results. To analyze this visual data, the user can expect the company's productivity and workers' improvement. The server can be accessed at a specific IP address. It can manage to change if someone made a mistake in previous and it can track of the products' stages with workers so that senior engineer can see overview.

### iii. Objectives and success criteria of the project<br>
* The website will be fully functional and linked correctly to the rebuilt database.
* The project will complete its purpose by increasing the productivity of the entire job site by offering the Senior Engineer accurate, reliable reports on the various metrics of the business. We will also provide an easier method of building the database for long-lasting service and ease of updating any sections of it. 
* This project will also be considered a success if the team leaders can easily input their daily metrics into the system, and be accurately recorded into the database. 

### iv. Definitions, acronyms, and abbreviations<br>
<ins>SMT</ins> - Smart Mount Technology<br>
<ins>RS</ins> - Robotic Soldering<br>
<ins>LIM</ins> - Lense and Injection Molding <br>
<ins>UI</ins> - User Interface <br>


### v. Overview<br>
Principal LED wants a web application that can keep track of employee and stage productivity, and generate reports that are used to track costs and unit production. Allows them to set production goals and helps determine where they need to improve. The web application should not connect to the internet and should have a database to store all order information. 

## 2. Current system<br>
### i. Overview<br>
Principal LED currently has a digital recording system for employers and process productivity. Part of the system is database and web-based, and part of it is Excel-based for reporting. The web-based portion of the system is using the LAMP stack and runs on a Linux server. The website and database are hosted on the server and the computers on the shop floor run the local web app. The website does not connect to the internet and runs only through their local network, so defensive security is not an issue.<br>

As it was mentioned earlier, part of the system is web-based and part of it is excel based. The website sends the data to excel to be used for producing useful graphs and charts. However, getting rid of the need for Excel will make generating these reports that are used daily much easier and will not require the knowledge to use Excel. So, the goal is to make the current system into a complete cycle application.

## 3. Proposed system
### i. Overview<br>
The goal for the proposed system is to keep a similar look with an improved feel. The application should look relatively the same but should be easier to use at the same time. The work orders page and many of the form fill-out pages could use a facelift and the database on the backend will be restructured. Our new system will also be using the MERN stack instead of the LAMP stack for more access to useful libraries. The new system will allow for generating reports on the spot and will increase the usability of the web application in general. We aim to make this application easier to use for increased productivity.

### ii. Functional requirements<br>
* Senior Engineer will be able to pull accurate graphs of the individual sections, products, and work orders for the date range(s) they choose. 
* Senior Engineer will be able to create target goals and predictions of product completions based on aggregated data from the team leads that is entered daily. 
* Team leader(s) will be able to easily add in their metrics at the end of each shift directly into the application, being saved locally to the database.
* Team leader(s) will have access to a list of reports for their sections, showing the workflow and employee metrics. They will also have access to view open work orders and see what products they still need to work on. 

### iii. Non-functional requirements<br>
* **Usability** - Engineers are able to record their previous work and receive reports with graphic indicators so that the website allows them to pursue better productivity
* **Reliability** - Data can be easily saved in the database, and also it can be editable with editing history.
* **Performance** - Since the website takes care of the specific contents that the company needs, it will be intended to be performed immediately unless the user collects long dates.
* **Supportability** - This website will only support and run in the following conditions: accessing the company's private server.
* **Implementation** - Software will be implemented to work on the local network of the business, accessing data from the database stored locally on a Raspberry Pi.
* **Interface** - The interface will remain the same as the current iteration of the project being used by the business, the only changes will be to how the graphs are displayed in the interface rather than exported to an Excel sheet.
* **Legal** - Our program is specifically aimed at the PLED company. All the data we collect will use for the company goods however there will not be included personal information or deviating from the purpose of the company directional.

### iv. System models<br>
#### Scenarios
#### Use case model<br>
![Use Case Diagram](https://i.gyazo.com/5d349a583e6780b7416224a1da571519.png)
#### Object model
![class diagram](https://i.gyazo.com/ec058e0c730083faffe546a686f8b757.png)
#### Dynamic model
#### User interface<br>
![wo-table](https://i.gyazo.com/05334f2af6d6d9fa0cb8540ad5ec60da.png)
![report-page](https://i.gyazo.com/c8363064e4de87f908d56736c65c29a4.png)
![graph-page](https://i.gyazo.com/723862f2cbd049c84fbd94a85a17a3a7.png)

## 4. Glossary
<ins>**Senior Engineer**</ins> - User who can manage or edit data history from the database.<br>
<ins>**Work Order**</ins> - The number assigned to a specific job or order placed by the customer.<br>
<ins>**Stages**</ins> - A point during the process of production. There are five stages to LED production. Smart mount technology, soldering, lens and injection molding, packaging, taping.<br>
<ins>**MongoDB**</ins> - The non-relational database that is implemented, uses a JSON format for storage.<br>
<ins>**Defect**</ins> - Refers to a damaged or faulty piece of equipment required for production, such as a bent circuit board or cracked lens.<br>
<ins>**Unit**</ins> - Used to represent the amount of LED lights produced.<br>