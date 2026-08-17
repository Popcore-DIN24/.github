#  Cinema Ticket Platform

A full-stack cinema ticket booking platform developed as a collaborative student software project.

The platform provides a **mobile-first experience for cinema customers** to discover movies, explore showtimes, select seats, and purchase tickets, together with a separate **administration dashboard** for managing cinema operations.

The project was built by **Minou Vahedinezhad** and **Ifeoluwa Ogungbemi** with the goal of gaining practical experience across the complete software development lifecycle — from UI/UX design and frontend development to backend APIs, databases, testing, and team collaboration.

---

##  Project Overview

The Cinema Ticket Platform consists of three main parts:

###  Customer Application

A responsive, mobile-first application designed for cinema customers.

Users can:

* Browse available movies
* View movie information and showtimes
* Select seats
* See seat availability
* Reserve seats during the booking process
* Purchase cinema tickets
* Navigate through a mobile-focused booking experience

###  Backend

The backend provides the application logic and APIs required by the customer and administration applications.

It is responsible for areas such as:

* Movie and cinema data
* Theater and hall management
* Showtimes
* Seat availability
* Reservations and bookings
* Ticket information
* User and application data
* Communication between the frontend and database

###  Admin Dashboard

A separate desktop-oriented application allows cinema administrators and employees to manage the platform.

The dashboard includes functionality for managing:

* Movies
* Theaters
* Cinema halls
* Tickets and bookings
* Administrative data
* Cinema operations

---

##  UI/UX Design

The user experience and visual design were an important part of this project.

The customer application was designed with a **mobile-first approach**, focusing on creating a clear and intuitive booking flow from discovering a movie to selecting a seat and completing a reservation.

The design process included:

* Planning the overall user experience
* Designing the application interface
* Creating the booking flow
* Designing reusable UI patterns
* Planning responsive layouts
* Translating design ideas into functional React components
* Iterating on the interface during development

The majority of the **UI/UX design and frontend implementation was led by Minou Vahedinezhad**.

---

##  Tech Stack

### Frontend

* React
* TypeScript
* Vite
* HTML
* CSS
* Responsive / Mobile-first Design

### Backend

* Node.js
* Express.js
* JavaScript
* REST APIs

### Database

* PostgreSQL

### Testing & Development

* Cypress
* Git
* GitHub
* GitHub Issues
* GitHub Actions
* Agile team collaboration

---

##  Project Architecture

```text
Cinema Ticket Platform
│
├── Customer Application
│   └── React + TypeScript
│
├── Admin Dashboard
│   └── React + TypeScript
│
├── Backend API
│   └── Node.js + Express
│
└── Database
    └── PostgreSQL
```

The frontend applications communicate with the backend through APIs, while the backend handles application logic and communication with the PostgreSQL database.

---

##  Team & Contributions

This project was developed collaboratively by two students.

###  Minou Vahedinezhad

**Primary focus: UI/UX Design & Frontend Development**

Main contributions included:

* Led the UI/UX design of the application
* Designed the customer-facing user experience and booking flow
* Translated UI concepts into responsive React interfaces
* Developed reusable frontend components
* Implemented frontend functionality using React and TypeScript
* Worked on responsive and mobile-first layouts
* Integrated frontend functionality with backend APIs
* Contributed to backend development where needed
* Participated in testing, debugging, and feature development
* Collaborated through Git, GitHub Issues, and shared development workflows

###  Ifeoluwa Ogungbemi

**Primary focus: Backend Development**

Main contributions included:

* Led much of the backend development
* Worked on server-side application logic
* Developed and maintained API functionality
* Worked with application data and database integration
* Supported frontend/backend integration
* Contributed to frontend development where needed
* Participated in testing, debugging, and feature development

###  Full-Stack Learning Approach

Although we had different primary responsibilities, the project was intentionally collaborative.

Rather than keeping a strict separation between "frontend developer" and "backend developer", we occasionally **switched responsibilities and worked outside our primary areas**.

This allowed both developers to gain practical experience across the stack, understand how the different layers of a web application communicate, and improve our ability to collaborate on full-stack software.

---

##  Key Challenges & Learning Outcomes

This project provided practical experience beyond implementing individual features.

Some of the main areas we explored included:

**Frontend Architecture**
Building a larger React application required us to think about reusable components, application structure, state, responsive interfaces, and maintainability.

**UI/UX → Code**
The project provided experience taking an interface from design and user-flow planning to an actual working application.

**Frontend & Backend Integration**
We worked with APIs and learned how frontend applications communicate with server-side services and persistent data.

**Collaborative Development**
Working as a team required coordinating features, managing Git workflows, resolving integration issues, and dividing development responsibilities.

**Full-Stack Development**
By occasionally switching responsibilities, both developers gained experience beyond their primary specialization.

---

##  Repositories

The project is divided into multiple repositories:

### Customer Frontend

`movie-app-frontend`

React + TypeScript application used by cinema customers.

### Backend

`movie-app-backend`

Node.js backend providing APIs and application logic.

### Admin Frontend

`Admin_app_frontend`

React + TypeScript dashboard for cinema administrators and employees.

---

##  Running the Project Locally

### Prerequisites

Make sure you have installed:

* Node.js
* npm
* PostgreSQL
* Git

### 1. Clone the repositories

```bash
git clone https://github.com/Popcore-DIN24/movie-app-frontend.git
git clone https://github.com/Popcore-DIN24/movie-app-backend.git
git clone https://github.com/Popcore-DIN24/Admin_app_frontend.git
```

### 2. Install frontend dependencies

```bash
cd movie-app-frontend
npm install
```

### 3. Install backend dependencies

```bash
cd ../movie-app-backend
npm install
```

### 4. Install admin application dependencies

```bash
cd ../Admin_app_frontend
npm install
```

### 5. Configure environment variables

Create the required `.env` files and configure the database and application environment variables.

> Environment variable values and credentials should never be committed to the repository.

### 6. Start the applications

Run each application according to the scripts defined in its `package.json`.

For example:

```bash
npm run dev
```

---

##  Academic Project

This application was developed as a **student software development project**.

The goal was not only to build a working cinema platform, but also to gain hands-on experience with:

* Full-stack web development
* UI/UX design
* React and TypeScript
* Backend API development
* PostgreSQL
* Testing and debugging
* Git and GitHub workflows
* Team collaboration
* Working across frontend and backend responsibilities

The project represents our learning process and practical experience building a multi-part web application as a team.

---

##  Developers

**Minou Vahedinezhad**
UI/UX Design · Frontend Development · Full-Stack Development

GitHub: [Minoovn](https://github.com/Minoovn)

**Ifeoluwa Ogungbemi**
Backend Development · Full-Stack Development

---

##  Project Status

This repository represents a completed academic project and remains available as part of our software development portfolios.

Future improvements could include further accessibility enhancements, expanded automated testing, improved deployment infrastructure, and additional booking and administration features.
