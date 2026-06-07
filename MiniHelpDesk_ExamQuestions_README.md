# 🎫 MiniHelpDesk — Complete Exam Questions & Answers
## CS4717 Web Technologies | Group 8
**Mehak Rani (2312154) · Kashish Rani (2312153)**
**Instructor: Sir Muhammad Ikram Ul Haq**

---

## Q1: What is MiniHelpDesk? What does it do?

MiniHelpDesk is a full-stack web application for managing support tickets. Users can create tickets, view them on a Kanban board grouped by status which are Open, In Progress, and Closed, and delete them. It uses a React frontend, a Node.js and Express backend, and a MongoDB Atlas cloud database.

---

## Q2: What are the 2 main features of this project?

**Feature 1 — Group by Status**

Tickets are displayed in 3 columns on a Kanban board. This feature is implemented in GroupedBoard.tsx on the frontend and through the grouped-by-status route on the backend. The backend filters tickets by their status and returns 3 separate arrays. The frontend then renders each array as a separate column with a ticket count shown in the header.

**Feature 2 — Toast Notifications**

Popup messages appear automatically on screen whenever the user performs an action. This feature uses the react-toastify library. A green success toast appears when a ticket is created or deleted. A red error toast appears when the user tries to submit the form without filling in the required fields. This is implemented in TicketForm.tsx and TicketListPage.tsx.

---

## Q3: How many routes are there? Name and explain all of them.

There are 4 routes in total. All of them are written inside the file backend/src/routes/tickets.ts.

**Route 1 — GET /tickets**
This route fetches all tickets from the MongoDB database and returns them as a list sorted from newest to oldest. It is used to retrieve the complete ticket data.

**Route 2 — GET /tickets/grouped-by-status**
This route fetches all tickets and then groups them into three categories based on their status field. It returns a structured response with three groups — Open, In Progress, and Closed. This is the route used by the main page to display the Kanban board.

**Route 3 — POST /tickets**
This route creates a new ticket. The frontend sends the ticket details such as subject, description, priority, and status. The backend first checks that all required fields are present. If anything is missing it returns an error. If everything is valid it saves the ticket to MongoDB and returns the saved ticket with a 201 Created status.

**Route 4 — DELETE /tickets/:id**
This route deletes a specific ticket. The ticket's unique ID is passed directly in the URL. The backend finds the ticket in the database using that ID and removes it. If the ticket is not found it returns a 404 Not Found message.

---

## Q4: What conditions and validations are used and in which files?

**In TicketForm.tsx**
A condition checks whether the subject field is empty before submitting. If it is empty, an error message is displayed on screen and the form is not submitted.

**In TicketListPage.tsx**
A condition checks whether both subject and description are filled in. If either is missing, a red error toast appears and the form does not submit.

**In backend/src/routes/tickets.ts — POST route**
The backend checks that subject, description, and priority are all present in the request. If any of them are missing it returns a 400 Bad Request error with the message "Fields required."

**In backend/src/routes/tickets.ts — DELETE route**
After trying to find the ticket by ID, the backend checks whether the ticket actually exists. If it does not exist it returns a 404 Not Found response.

**In GroupedBoard.tsx**
A condition checks whether a column has zero tickets. If it does, it displays the message "No tickets" instead of leaving the column empty.

---

## Q5: Explain the Ticket model. Which file is it in?

The ticket model is defined in the file backend/src/models/Ticket.ts. It uses Mongoose to define the structure of every ticket stored in MongoDB.

**Subject** is a text field and it is required. The ticket cannot be saved without it.

**Description** is also a required text field that explains the issue in detail.

**Priority** is a text field that uses an enum rule. This means only three specific values are accepted — Low, Medium, and High. Any other value will be rejected by the database.

**Status** also uses an enum rule and only accepts Open, In Progress, or Closed. It has a default value of Open which means if no status is provided when creating a ticket it is automatically set to Open.

**CreatedAt** is a date field that is automatically set to the current date and time when the ticket is saved. The user does not need to provide this value manually.

MongoDB also automatically adds a unique ID field called underscore id to every saved ticket. This ID is used when deleting a specific ticket.

---

## Q6: How does the frontend connect to the backend? Which file handles this?

All frontend-to-backend communication is handled through the file src/pages/api.ts. This file contains three functions that use the browser's built-in fetch method to send HTTP requests to the backend server running at localhost port 5000.

The first function getGroupedTickets sends a GET request to fetch all tickets grouped by status.

The second function createTicket sends a POST request with the new ticket's data in JSON format to create a ticket.

The third function deleteTicket sends a DELETE request with the ticket's ID in the URL to remove a specific ticket.

Every function waits for the response and returns the JSON data so the frontend components can use it to update the screen.

---

## Q7: What is CORS and why was it needed in this project?

CORS stands for Cross-Origin Resource Sharing. The frontend of this project runs on port 5173 and the backend runs on port 5000. Browsers have a built-in security rule called the Same-Origin Policy which blocks requests between different ports or domains by default. This was causing the frontend to be completely blocked from communicating with the backend.

The solution was to install and add the cors middleware package in the backend server file server.ts. This package automatically adds a special HTTP header to every backend response that tells the browser it is allowed to accept the request. After adding this one line the frontend and backend could communicate without any issues.

---

## Q8: What does App.tsx do? Why is it important?

App.tsx is the root component of the entire frontend application. It is found in src/App.tsx and it is responsible for several important things.

It holds the global state of the application including the full list of tickets, which ticket is currently being edited if any, and the list of active toast messages.

It fetches all tickets from the backend automatically when the page first loads using the useEffect hook.

It sets up React Router which enables navigation between two pages — the ticket list page at the slash route and the create ticket page at the slash create route.

It passes important functions down to child components as props so they can trigger actions like creating, deleting, and editing tickets from anywhere in the app.

---

## Q9: What is useEffect and where is it used in this project?

useEffect is a React hook that runs a piece of code automatically when something specific happens — such as when a component first appears on screen or when a certain value changes.

In App.tsx, useEffect is used to call fetchTickets automatically when the app first loads. The empty dependency array means it only runs once on startup.

In TicketForm.tsx, useEffect watches the editingTicket prop. Whenever a ticket is passed in for editing, useEffect runs and fills all the form fields with that ticket's existing data. When no ticket is being edited it clears all the fields so the form is fresh for a new ticket.

In TicketListPage.tsx, useEffect fetches the grouped tickets from the backend when that page first loads so the Kanban board is populated immediately.

---

## Q10: What is useState and where is it used?

useState is a React hook that stores data inside a component. When the data changes the component automatically re-renders to show the updated information.

In App.tsx, useState stores the full list of tickets, the ticket currently being edited, and the list of toast messages.

In TicketForm.tsx, useState stores each form field separately — subject, description, priority, status, and the error message. Each field has its own useState so it can be updated independently when the user types.

In TicketListPage.tsx, useState stores the grouped tickets fetched from the backend and the current values of the inline create form fields.

---

## Q11: What is the Ticket TypeScript type and which file is it in?

The TypeScript type for a ticket is defined in src/types/ticket.ts. It defines the exact shape that every ticket object must follow throughout the entire frontend application.

It defines that a ticket must have an id which is a number, a subject which is a string, a description which is a string, a priority which can only be the value Low or Medium or High, a status which can only be Open or In Progress or Closed, and a createdAt which is a string representing the date.

TypeScript uses this definition to catch mistakes at compile time. If a component tries to use a field that does not exist or passes the wrong type, TypeScript immediately shows an error before the code even runs.

---

## Q12: How does MongoDB Atlas connect to the backend?

The MongoDB Atlas connection is handled in backend/src/server.ts. The connection string provided by Atlas is stored securely in the backend/.env file as a variable called MONGO_URI. The dotenv package reads this file and makes the value available inside the code through process.env.

Mongoose then uses this connection string to connect to the cloud database. A very important design decision was made here — the Express server only begins listening for requests after the MongoDB connection is confirmed successful. If the database connection fails for any reason the server never starts and the error is printed in the console so it can be fixed.

---

## Q13: What does Navbar.tsx do and how does the active link work?

Navbar.tsx is found in src/components/Navbar.tsx. It displays two navigation links — Tickets which goes to the home page and New Ticket which goes to the create page.

It uses NavLink from the React Router DOM library instead of a regular anchor tag. NavLink is special because it automatically detects which link matches the current page URL and applies an active CSS class to it. This makes the current page's link visually highlighted without any manual logic needed.

---

## Q14: What does TicketCard.tsx display and what actions does it support?

TicketCard.tsx is found in src/components/TicketCard.tsx. It is responsible for displaying a single ticket as a visual card on the board.

It shows the ticket subject as a heading, a priority badge that is color coded for Low Medium and High, a status badge that is also color coded, the ticket description, the creation date, and two action buttons.

The Edit button triggers a function that stores the selected ticket as the editing ticket in App.tsx state and navigates the user to the create page where the form is pre-filled with the ticket's existing data.

The Delete button calls the onDelete function which sends a DELETE request to the backend and then refreshes the ticket list.

---

## Q15: What problems were faced during development and how were they solved?

**Problem 1 — CORS Error**
The browser blocked the frontend from sending requests to the backend because they ran on different ports. This was solved by adding the cors middleware package in server.ts which adds the necessary HTTP header to allow cross-origin requests.

**Problem 2 — ID Mismatch Between MongoDB and Frontend**
MongoDB uses underscore id as the field name for unique IDs but the frontend TypeScript type used id without the underscore. This caused the delete function to receive an undefined value. It was fixed in App.tsx by mapping underscore id to id when storing tickets in state.

**Problem 3 — TypeScript Error on Dropdown Fields**
Selecting a value from the Priority or Status dropdown produced a TypeScript error because the browser returns the value as a plain string, not as the specific TicketPriority or TicketStatus type. This was fixed in TicketForm.tsx using TypeScript's type casting feature to tell the compiler to treat the value as the correct type.

**Problem 4 — Form Not Clearing After Submission**
After creating a ticket the form fields still showed the old values. This was fixed in TicketForm.tsx by resetting all state variables back to their default empty values immediately after a successful API call.

**Problem 5 — Edit Mode Not Pre-filling the Form**
When the Edit button was clicked the form opened blank instead of showing the existing ticket data. This was fixed in TicketForm.tsx using useEffect to watch the editingTicket prop. Whenever a ticket is passed in for editing the hook automatically fills all form fields with its data.

**Problem 6 — Server Starting Without Database**
If MongoDB failed to connect the server still started and crashed on every database request. This was fixed in server.ts by placing app.listen inside the success callback of mongoose.connect so the server only starts after a confirmed database connection.

---

## Q16: What is the full technology stack used?

**Frontend Technologies**
React 18 is used to build the user interface using reusable components. TypeScript adds strict type checking to catch errors during development. Vite is the build tool that makes the development server fast. React Router DOM handles navigation between pages without reloading. React Toastify shows popup notification messages. CSS Modules provide scoped styling for each component.

**Backend Technologies**
Node.js is the runtime environment that runs JavaScript on the server. Express.js is the web framework that handles routing and middleware. TypeScript is used on the backend as well for type safety. Mongoose is the library that connects to MongoDB and defines data models. The cors package enables cross-origin requests. The dotenv package loads environment variables from the .env file.

**Database**
MongoDB Atlas is a cloud-based NoSQL database. Data is stored in flexible JSON-like documents. It is free to use on the basic tier and accessible from anywhere with an internet connection.

---

*© 2026 MiniHelpDesk — CS4717 Web Technologies — Group 8*
*Mehak Rani (2312154) | Kashish Rani (2312153)*
