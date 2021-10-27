## Principal LED Software

### Team Info
- **Team name:** Khajam
- **Team Members:** Matthew Grist, Khalil Brown, Jamar Washington, ByeongJun Park

### Vision Statement
As stated on the wiki home page, they currently have a digital recording system for employee and process productivity. Part of the system is database and web-based, and part of it is Excel-based for reporting. They want to redesign the system into a complete cycle application, removing the need for Excel. Our goal for this software is to restructure, simplify, and clean up the program. Currently, for a web application that consists of only 5 landing pages, there are 14,000 code files and the directory takes up more than 200 MB of storage. The plan is to restart the web app from scratch using the MERN stack instead of the LAMP stack.

### Feature List
- View all work orders (old and new), modify existing orders, and add new orders.
- Manage the settings for products, stages, and defect reasons. The settings allow adding, modifying, or removing products and possible product defects.
- Report all production data within a certain timeframe (24 hours, month, quarter, etc.).
- Display work order process and employee productivity graphs and charts for every stage of the process (smart mount technology, soldering, injection molding, taping, packaging).
- Display work order competition table for the whole month, showing what and how much was produced for that month.
- Easily print graphs and tables for the desired stages and products, or save as a PDF.


### UML Case Design Diagram
![Use Case Diagram](https://i.gyazo.com/5d349a583e6780b7416224a1da571519.png)


### UI Sketches
View all of the [UI sketches here](https://www.figma.com/file/xEMzBSpwO6ELWBxsbWWmd2/Principal-LED?node-id=0%3A1).

![Display Graphs](https://i.gyazo.com/71645cb4658f69b5f328c14fff367098.png)

![Report Page](https://i.gyazo.com/a30d078fe39b6a0a5c73d36c60a22c7e.png)


### Key Use Cases
- At the end of the workday, team leaders will input their data for the day from their departments into the work orders home page, using the plus button. Data will be adapted into graphs based on the time frame and products selected. Graphs will be pulled by Senior Engineer, printed, and distributed during meetings with team leads and their teams.
- When new products are in stock or new product defects are encountered, the team lead or senior engineer will add these through the settings tab. If a new product defect arises, going to the settings tab, then defects, and clicking the plus button will add a new defect and trashcan to delete a defect. The process for adding and deleting products is exactly the same as defects.
- Adding a new work order, navigate to the work orders home page and click the plus button, fill out the form and press save. To edit an existing work order (e.g. to add defects or completions), simply click on the work order number and input the desired data into the form.
- Customer requested a simple, data-centric system. 

### Sequence Diagram
The sequence of viewing a data report.

![Sequence Diagram](https://i.gyazo.com/27849d871881469b8329390d46c11b0c.png)

### Architecture (MERN Stack)
- MongoDB will be implemented as the database where all company data is stored.
- Express.js to work with node and useful provide features (such as routing) 
- React.js will be used for the frontend to create a responsive and easy UI design
- Node.js will be used as the backend to communicate with the server and database
- Chart.js library will be used to display graphs and charts

### UML Class Diagram
![Class Diagram](https://i.gyazo.com/b7512863d95cc950c98fa1c3600ebd65.png)
