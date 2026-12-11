# Estateflow
Full-stack real estate sales and property management system
# EstateFlow

A full-stack real estate management dashboard built to simplify how property developers manage customer visits, apartment bookings, payments and property availability.

**Status:** Currently in development

## Why I'm Building This

During my time in India, I noticed that some real estate offices still use notebooks to keep track of people visiting sample apartments, property bookings and customer payments.

This made me wonder how much easier things could be if all this information was available in one place. Instead of going through handwritten records, a sales team could simply open a dashboard and see which apartments are available, who visited the property, how many apartments have been sold and how much each customer still needs to pay.

That's where the idea for EstateFlow came from.

I'm building this project to solve a practical problem while improving my skills in Java, JavaScript and full-stack software development.

## Planned Features

### Dashboard

- View the total number of apartments in a project.
- See how many apartments are sold, reserved or available.
- Track recent customer visits and bookings.
- View total payments received and outstanding balances.
- Visualize sales performance through charts.

### Customer Visits

- Register customers visiting sample apartments.
- Store customer contact details.
- Keep track of visit dates and times.
- Record apartment preferences and budgets.
- Manage customer follow-ups.

### Property Management

- Manage multiple ongoing construction projects.
- Organize apartments by building and floor.
- View apartment prices, sizes and configurations.
- Track apartment availability.
- Prevent duplicate bookings.

### Apartment Bookings

- Reserve apartments for interested customers.
- Confirm or cancel bookings.
- Automatically update apartment availability.
- Maintain customer booking history.

### Payment Tracking

- Record down payments and installments.
- Automatically calculate remaining balances.
- View individual customer payment history.
- Keep track of upcoming payment deadlines.

### User Management

- Secure login system.
- Different access levels for administrators, receptionists, sales teams, accountants and project managers.

## Tech Stack

The planned technology stack for this project is:

| Technology      | Purpose                            |
| --------------- | ---------------------------------- |
| Java            | Backend and business logic         |
| Spring Boot     | Backend framework                  |
| JavaScript      | Frontend development               |
| React           | User interface                     |
| PostgreSQL      | Database                           |
| REST API        | Frontend and backend communication |
| Spring Security | Authentication and authorization   |
| Chart.js        | Dashboard charts                   |
| JUnit & Mockito | Testing                            |
| Docker          | Containerization                   |
| Git & GitHub    | Version control                    |
| GitHub Actions  | Continuous integration             |

## How It Will Work

The application will consist of three main parts:

- **Frontend:** An interactive dashboard where users can manage properties, customers, bookings and payments.
- **Backend:** A Java Spring Boot application that handles business logic, calculations, validation and API requests.
- **Database:** A PostgreSQL database that stores property information, customer records, bookings and payment history.

## Project Structure

The planned repository structure is:

```
estateflow/
├── backend/
├── frontend/
├── database/
├── docs/
├── .gitignore
└── README.md
```

## Disclaimer

EstateFlow is a personal software engineering portfolio project inspired by real-world real estate operations.

All customer, property and payment data used in the application will be fictional. The application will simulate payment tracking rather than process actual financial transactions.

## Copyright

Copyright © 2026. All rights reserved.

This project is publicly available for educational and portfolio viewing purposes. Reuse, modification or distribution of the source code requires prior permission from the author, except as permitted by GitHub's Terms of Service or applicable law.
