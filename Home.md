# Project Title: Support Ticket System

## Project Description

The **Support Ticket System** is a web-based application designed to streamline the process of managing and resolving support requests or issues submitted by users. It provides a robust platform for users, agents, and administrators to collaborate effectively in resolving support tickets.

## Functionalities/Features
### Authentication & Authorization

- Users can register on the system using their email addresses. Only whitelisted email domains are allowed.
- Secure authentication ensures that only registered users can access system features.
- Using authorization middleware, the users will be able to do the actions they are allowed to.

### Ticket Submission

- Regular users can create and submit support tickets.
- Tickets include essential details such as title, description, category, severity.

### Ticket Assignment

- Admin users can view and assign tickets to available agents.
- Admins have the flexibility to change ticket assignments when necessary.

### Agent Interface

- Agents have a tab that displays the tickets assigned to them.
- Agents can access detailed ticket information, including title, description, user details and severity.

### Ticket Status Updates

- Every user with access to the ticket can update the status (e.g., open, in-progress, resolved, closed).
- Status updates trigger notifications to relevant parties, keeping everyone informed.

### Ticket History and Comments

- All users, including regular users, agents, and admins, can view the history of ticket updates.
- Involved parties can add comments to tickets, providing additional information or updates.

### Notification System

- Users, agents, and admins receive notifications in-app when there are updates to their assigned or submitted tickets.
- Notifications ensure that everyone stays informed about ticket progress.

### Search and Filtering

- Anyone can search for tickets based on keywords, categories, status and/or severity.
- Filtering options simplify the process of finding specific tickets, improving efficiency.


## Technologies Used

The **Support Ticket System** is built using the following technologies:

- **Backend**:
  - [Laravel 10](https://laravel.com/docs/10.x/documentation) (PHP Framework) for server-side logic.
  - [SQLite](https://www.sqlite.org/index.html) for the database to store user accounts, ticket information, notifications and comments.
  - Authentication and authorization are implemented using the [Laravel Breeze starter kit](https://github.com/laravel/breeze).
  - Notifications system - made using the [built-in notification ecosystem](https://laravel.com/docs/10.x/notifications) in Laravel

- **Frontend**:
  - [Laravel Blade](https://laravel.com/docs/10.x/blade)  user interface.
  - [Livewire](https://livewire.laravel.com/) - full-stack framework for Laravel that allows you to build dynamic UI components without leaving PHP.
  - [Tailwind](https://tailwindcss.com/) CSS for styling, creating a modern and responsive design.

- **Packaging**:
  - [Docker](https://www.docker.com/) for containerization to ensure consistent development and production environments.

- **Version Control**:
  - Git and GitHub for version control and collaboration among developers.

## Usage:

- `git clone https://github.com/hristijankocev/support-ticket-system`
- `cd ./support-ticket-system/src`
- `cp .env.example .env`
- `docker compose up -d`
- `docker exec SupportTicketSystem_php php artisan migrate:fresh --seed`
  - this command will create the tables and seed the database with predefined users, tickets and categories
    - admin user:
      - email: hko@admin.com
      - password: password
    - agent user:
      - email: johndoe@agent.com
      - password: password
    - as for a regular user, you can use any of the seeded ones (all of them have password as the password) or register a new one
- go to `localhost:8080` and explore ☺

The **Support Ticket System** project aims to enhance customer support operations, improve ticket resolution times, and provide a seamless experience for users, agents, and administrators involved in support activities.
