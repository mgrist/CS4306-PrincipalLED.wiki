# Introduction
### Purpose of the system

This website is for Principal LED who is a company that manufactures LED lights. They need a web application that keeps track of work orders, employee and stage productivity, and produces company data reports. For each work order, the app will need to keep track of the number of units completed, the defects encountered, the current stage of the process, and the operator's name responsible for completing units or defects. They will then use the data from the work orders to produce daily, weekly, and monthly reports to determine which employees or stages need to produce more and where their shortcomings occur. This will allow them to set production goals and provide them an estimate of how much they lost to defective equipment.

### Design goals<br>
- The user should be able to navigate and use the website without any training. Therefore, the website should be simple, easy to use, and easy to navigate.
- The stage leads should be able to all enter daily completions at the same time without any synchronization issues.
- For each stage and operator, a record of the quantity completed, defects, and defect quantities should be kept that correspond to a specific work order.
- The website should keep track of the operator's efficiencies, determining if they are hitting their daily goals of production or not. 
- The Senior Engineer should be able to easily generate graphs for daily quantity produced, operator efficiency, FPY, and work order statuses. 
- The website shall allow the Senior Engineer to manipulate the production goals and sort the employee efficiency table as desired. 
- The website shall calculate the costs of materials that were wasted from defects and display a table to show the most wasted products.
- A user shall be able to add new products, work orders, operators, completions, and defects as needed. 
- The home page table should be convenient for looking at the current status of each work order, showing the completed and defective units for each stage of the work order. 

### Definitions, acronyms, and abbreviations <br>
<ins>FIFO</ins> - First In First Out<br>
<ins>FPY</ins> - First Pass Yield<br>
<ins>LIM</ins> - Lense and Injection Molding <br>
<ins>RS</ins> - Robotic Soldering<br>
<ins>SMT</ins> - Smart Mount Technology<br>
<ins>UI</ins> - User Interface <br>

### Overview

Principal LED wants a web application that can keep track of employee and stage productivity, and generate reports that are used to track costs and unit production. Allows them to set production goals and helps determine where they need to improve. The web application should not connect to the internet and should have a database to store all order information. 

# Current software architecture
Principal LED currently has a digital recording system for employers and process productivity. Part of the system is database and web-based, and part of it is Excel-based for reporting. The web-based portion of the system is using the LAMP stack and runs on a Linux server. The website and database are hosted on the server and the computers on the shop floor run the local web app. The website does not connect to the internet and runs only through their local network, so defensive security is not an issue.

As it was mentioned earlier, part of the system is web-based and part of it is excel based. The website sends the data to excel to be used for producing useful graphs and charts. However, getting rid of the need for Excel will make generating these reports that are used daily much easier and will not require the knowledge to use Excel. So, the goal is to make the current system into a complete cycle application. We already have most of the website structure laid out, with the backend and database set up. Currently, we are implementing the API requests to input data from the MongoDB database into the tables and graphs.
# Proposed software architecture
### Overview<br>

The goal for the proposed system is to keep a similar look with an improved feel. The application should look relatively the same but should be easier to use at the same time. The work orders page and many of the form fill-out pages could use a facelift and the database on the backend will be restructured. Our new system will also be using the MERN stack instead of the LAMP stack for more access to useful libraries. The new system will allow for generating reports on the spot and will increase the usability of the web application in general. 

All of the data manipulation that was once managed through excel will now be managed through the website. Therefore, this input and manipulation should be easy to do while still being quick and looking simple. We aim to make this application easier to use for increased productivity. The Senior Engineer usually stops working 30 - 45 minutes before the end of the day just to input all the data and print graphs/charts. This website should remove this tedious and time-consuming work for better results in production.

### Subsystem decomposition

![SubSystem](https://user-images.githubusercontent.com/73457813/143157111-4839fec5-dcd0-4fab-8709-3177b9ce26b8.png)

![Class-Diagram](https://user-images.githubusercontent.com/73457813/142808128-4b98615f-d511-4d5c-9909-4a7d57f5dd3f.png)

### Hardware/software mapping

![1](https://user-images.githubusercontent.com/41910139/142804708-fe5e0af0-03bb-404c-be6b-aa5493472c9b.png)


### Persistent data management<br>

![1](https://user-images.githubusercontent.com/41910139/142815631-afd7ff91-048e-482b-8c42-a3a72ae43f9b.png)


### Access control and security<br>

Principal LED specifically requested that there should be no user authentication or access control. Technically, everyone has administrator rights to execute whatever commands they want on the web application. However, the Senior Engineer will be the only person that generates the data reports (refer to iteration 3 use-case diagram).

### Global software control

There will be no synchronization or concurrency issues, as only three computers will be accessing the website on the shop floor. On the back-end, the server handles the API requests asynchronously with a FIFO method. Information is saved, retrieved, or modified in the database after each call.

### Boundary conditions

There is no system error or boundary conditions. The senior Engineer will be in charge of managing all of the functions.

# Subsystem services
![subsytem](https://user-images.githubusercontent.com/73457813/143163747-9b415927-06af-454a-af56-23bee3e2ff81.png)


### Glossary<br>
<ins>**API Request**</ins> - A request allows you to retrieve data from a data source, or to send data. Most common API requests are GET, POST, and DELETE.<br>
<ins>**First Pass Yield**</ins> - the number of units that come out of a process divided by the number of units going into that process over a specific period of time. This correlates with the effectiveness of a process and the elimination of waste from that process.<br>
<ins>**Senior Engineer**</ins> - User who can manage or edit data history from the database.<br>
<ins>**Work Order**</ins> - The number assigned to a specific job or order placed by the customer.<br>
<ins>**Stages**</ins> - A point during the process of production. There are five stages to LED production. Smart mount technology, soldering, lens and injection molding, packaging, taping.<br>
<ins>**MongoDB**</ins> - The non-relational database that is implemented, uses a JSON format for storage.<br>
<ins>**Defect**</ins> - Refers to a damaged or faulty piece of equipment required for production, such as a bent circuit board or cracked lens.<br>
<ins>**Unit**</ins> - Used to represent the amount of LED lights produced.<br>

# Appendix. Project Plan

![timeline](https://user-images.githubusercontent.com/41910139/143152775-e0a3ff3d-aaf7-4b59-b447-8d52f6344f68.png)

### Reference
[Requirements document from PLED](https://drive.google.com/file/d/1HY1znkLrxLgh2QcpgrZo-nw7r-3qzj_v/view?usp=sharing)