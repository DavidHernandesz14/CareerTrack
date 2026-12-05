
# CareerTrack — Internship Application Management System

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![Testing](https://img.shields.io/badge/Testing-13_Tests_Passed-success?style=flat-square)
![Status](https://img.shields.io/badge/Status-Locally_Implemented-success?style=flat-square)

## Project Overview

CareerTrack is a full-stack internship application management system designed to help students and job seekers organize career opportunities, track application progress, and visualize their application statistics through an interactive web dashboard.

The application integrates a Python-based FastAPI backend, SQLite database, and a responsive browser-based interface developed using HTML, CSS, and JavaScript.

Users can create, retrieve, update, and delete internship applications while monitoring their progress throughout the application process.

CareerTrack was developed as a standalone software engineering project to demonstrate practical experience in full-stack development, client-server architecture, REST API development, database management, and automated software testing.

## Project Objectives

- Develop a functional full-stack web application.
- Implement a REST API using Python and FastAPI.
- Establish persistent application storage using SQLite.
- Implement complete CRUD functionality.
- Develop an interactive application management dashboard.
- Implement search, filtering, and sorting functionality.
- Validate user input and handle invalid API requests.
- Verify backend functionality through automated testing.
- Provide a practical solution for managing internship opportunities.

## Key Features

- Internship application management
- Create, read, update, and delete operations
- Interactive browser-based dashboard
- Application status tracking
- Company and position search
- Application status filtering
- Application sorting
- Application statistics and status distribution charts
- Application date tracking
- Personalized application notes
- Delete confirmation
- Persistent SQLite storage
- Backend input validation
- REST API documentation
- Automated backend testing
- Local server hosting

## System Architecture

CareerTrack follows a modular client-server architecture that separates frontend presentation, backend application logic, input validation, and persistent database storage.

```text
             User Web Browser
                     |
                     v
              Web Dashboard
         HTML / CSS / JavaScript
                     |
                 HTTP / JSON
                     |
                     v
               FastAPI Server
                     |
                     v
          Request Data Validation
                 Pydantic
                     |
                     v
           Database Operations
          Create / Read / Update
                   Delete
                     |
                     v
              SQLite Database
             Persistent Storage
```

### Frontend Architecture

The frontend provides the user interface for managing internship applications.

It is implemented using HTML, CSS, and JavaScript without requiring an additional frontend framework.

Frontend responsibilities include:

- Displaying saved internship applications
- Collecting application information through forms
- Submitting API requests
- Editing existing applications
- Confirming application deletion
- Searching and filtering applications
- Sorting application records
- Updating application statistics
- Rendering status distribution charts
- Displaying application and request errors

The frontend communicates with the backend using JavaScript Fetch API requests and JSON data.

### Backend Architecture

The backend is implemented using Python and FastAPI.

Backend responsibilities include:

- Processing HTTP requests
- Validating incoming application data
- Managing application records
- Executing database operations
- Handling missing application records
- Returning structured JSON responses
- Serving frontend application files
- Providing interactive API documentation

FastAPI also serves the frontend through its StaticFiles functionality, allowing both the frontend and backend to operate through a single local application server.

### Database Architecture

SQLite provides persistent storage for internship application records.

The database is automatically initialized during application startup.

Parameterized SQL queries are used for application insertion, modification, and deletion.

## Application Management

CareerTrack allows users to maintain detailed records of their internship applications.

### Application Information

| Field | Description |
|---|---|
| Application ID | Automatically generated unique identifier |
| Company | Name of the company or organization |
| Position | Internship or job position |
| Status | Current application progress |
| Date Applied | Date the application was submitted |
| Notes | Additional information about the opportunity |

### Application Statuses

| Status | Description |
|---|---|
| Saved | Opportunity identified for future consideration |
| Applied | Application submitted |
| Interview | Application progressed to the interview stage |
| Offer | Employment or internship offer received |
| Rejected | Application was unsuccessful |

Users can update application statuses as they progress through the recruitment process.

## CRUD Operations

CareerTrack implements complete Create, Read, Update, and Delete functionality.

| Operation | Functionality |
|---|---|
| Create | Add a new internship application |
| Read | Retrieve and display saved applications |
| Update | Modify existing application information |
| Delete | Remove an application after confirmation |

All modifications are processed by the FastAPI backend and saved to the SQLite database.

## Search, Filtering, and Sorting

The dashboard includes several tools for organizing application records.

### Search

Users can search existing applications by:

- Company name
- Position title

### Filtering

Applications can be filtered according to their current status.

This allows users to focus on saved opportunities, submitted applications, upcoming interviews, offers, or rejected applications.

### Sorting

Application records can be organized by:

- Company name
- Application date
- Application status

Search, filtering, and sorting are implemented in the JavaScript frontend using the application records retrieved from the backend.

## Application Analytics

CareerTrack provides application statistics and visual status distributions.

The dashboard calculates application counts and displays the distribution of records across the available application statuses.

This functionality allows users to monitor their progress and evaluate their internship search activity.

Status distribution percentages are calculated using:

```text
Status Percentage =
(Applications with Selected Status / Total Applications) x 100
```

The dashboard updates its statistics whenever application records are retrieved or modified.

## REST API

CareerTrack exposes REST API endpoints for application management and server monitoring.

### API Endpoints

| HTTP Method | Endpoint | Description |
|---|---|---|
| GET | / | Application server welcome response |
| GET | /health | Server health check |
| GET | /applications | Retrieve all application records |
| POST | /applications | Create a new application |
| PUT | /applications/{application_id} | Update an existing application |
| DELETE | /applications/{application_id} | Delete an application |
| GET | /frontend/ | Access the application dashboard |
| GET | /docs | Interactive Swagger API documentation |

### HTTP Response Codes

| Status Code | Description |
|---|---|
| 200 OK | Successful request |
| 201 Created | Application successfully created |
| 404 Not Found | Requested application does not exist |
| 422 Unprocessable Entity | Invalid application data |

### Example API Request

POST /applications

```json
{
  "company": "Example Engineering Company",
  "position": "Embedded Systems Intern",
  "status": "Applied",
  "date_applied": "2026-11-23",
  "notes": "Submitted application through company website."
}
```

### Example API Response

```json
{
  "message": "Application created successfully!"
}
```

## Data Validation

CareerTrack uses Pydantic data models and custom field validators to validate incoming API requests.

### Validation Rules

| Field | Validation |
|---|---|
| Company | Required, non-blank, maximum 200 characters |
| Position | Required, non-blank, maximum 200 characters |
| Status | Must match one of five supported statuses |
| Date Applied | Optional valid calendar date in YYYY-MM-DD format |
| Notes | Optional, maximum 2,000 characters |

Company and position values are stripped of unnecessary surrounding whitespace.

Invalid requests are rejected before application data is inserted into the database.

The backend also returns appropriate HTTP errors when users attempt to update or delete nonexistent application records.

## SQLite Database

CareerTrack uses SQLite for lightweight, persistent local database management.

The database is stored in:

```text
careertrack.db
```

### Database Schema

| Column | Data Type | Constraints |
|---|---|---|
| id | INTEGER | Primary key, auto-increment |
| company | TEXT | Required |
| position | TEXT | Required |
| status | TEXT | Default: Saved |
| date_applied | TEXT | Optional |
| notes | TEXT | Optional |

### Database Functionality

- Automatic database initialization
- Persistent application storage
- Unique application identifiers
- Parameterized SQL statements
- Application insertion
- Application retrieval
- Application modification
- Application deletion
- Database transaction commits

The database remains available after the local application server is stopped and restarted.

Generated database files are excluded from version control through the repository's existing .gitignore configuration.

## Automated Testing

CareerTrack includes 13 automated backend tests implemented using pytest and FastAPI's TestClient.

The tests use temporary SQLite databases to prevent modification of existing application records.

### Test Results

| Test | Result |
|---|---|
| Homepage response | Passed |
| Server health check | Passed |
| Empty application database | Passed |
| Create application | Passed |
| Update application | Passed |
| Delete application | Passed |
| Reject incomplete application | Passed |
| Update nonexistent application | Passed |
| Delete nonexistent application | Passed |
| Reject blank company name | Passed |
| Reject invalid application status | Passed |
| Reject invalid calendar date | Passed |
| Reject excessively long company name | Passed |
| **Total** | **13/13 Passed** |

### Test Execution

```bash
python -m pytest -v
```

The automated test suite verifies core REST API operations, database interactions, request validation, and error handling.

## Technologies Used

### Backend Development

- Python
- FastAPI
- Uvicorn
- Pydantic
- REST API architecture
- HTTP and JSON communication

### Frontend Development

- HTML5
- CSS3
- JavaScript
- Fetch API
- DOM manipulation
- Dynamic data visualization
- Interactive form handling

### Database

- SQLite
- Python sqlite3
- SQL queries
- Database transactions
- Persistent data storage

### Testing and Development Tools

- pytest
- HTTPX
- FastAPI TestClient
- Visual Studio Code
- Git
- GitHub

## Repository Structure

```text
CareerTrack/
|
├── backend/
│   ├── main.py
│   └── database.py
│
├── frontend/
│   ├── index.html
│   ├── script.js
│   └── style.css
│
├── tests/
│   └── test_applications.py
│
├── requirements.txt
├── .gitignore
└── README.md
```

### Backend Components

| File | Responsibility |
|---|---|
| main.py | FastAPI server, API endpoints, data validation, and frontend hosting |
| database.py | Database initialization, connections, and CRUD operations |

### Frontend Components

| File | Responsibility |
|---|---|
| index.html | Application dashboard structure and forms |
| style.css | Dashboard styling and visual presentation |
| script.js | API integration, application management, search, filtering, sorting, and statistics |

### Testing Components

| File | Responsibility |
|---|---|
| test_applications.py | Automated API, validation, and database operation tests |

## Getting Started

### Requirements

- Python 3.10 or newer
- pip package manager
- Modern web browser
- Git (optional when downloading the repository as a ZIP)

### 1. Clone the Repository

```bash
git clone https://github.com/DavidHernandesz14/CareerTrack.git
cd CareerTrack
```

Alternatively, download the repository as a ZIP file and extract its contents.

### 2. Create a Virtual Environment

```bash
python -m venv .venv
```

### 3. Activate the Virtual Environment

Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

macOS or Linux:

```bash
source .venv/bin/activate
```

### 4. Install Dependencies

```bash
python -m pip install -r requirements.txt
```

### 5. Initialize the Database

The database is automatically initialized when the FastAPI server starts.

It can also be initialized manually using:

```bash
python -c "from backend.database import create_tables; create_tables()"
```

### 6. Start the Application Server

From the main project directory, execute:

```bash
python -m uvicorn backend.main:app --reload
```

The application server will start at:

```text
http://127.0.0.1:8000
```

### 7. Access the CareerTrack Dashboard

Open the following address in a web browser:

[CareerTrack Local Dashboard](http://127.0.0.1:8000/frontend/)

The dashboard allows users to create and manage internship applications, update application statuses, and review application statistics.

### 8. Access the REST API Documentation

[CareerTrack Interactive API Documentation](http://127.0.0.1:8000/docs)

The Swagger UI documentation allows developers to explore and execute API requests directly through their browser.

### 9. Verify Server Health

[CareerTrack Health Check](http://127.0.0.1:8000/health)

The server returns:

```json
{
  "status": "healthy"
}
```

### 10. Run Automated Tests

```bash
python -m pytest -v
```

### 11. Stop the Application Server

Press Ctrl + C in the terminal running Uvicorn.

Application records remain stored in the local SQLite database.

## Application Hosting

CareerTrack is currently implemented as a locally hosted full-stack web application.

The FastAPI server hosts both the frontend dashboard and the backend REST API, eliminating the need for a separate frontend server.

The local application server must be running to access the dashboard and perform database operations.

The repository contains the source code and setup instructions required to run the application locally.

Public cloud deployment is not currently implemented.

## Engineering Skills Demonstrated

- Full-stack software engineering
- Client-server architecture
- REST API design and implementation
- Python backend development
- JavaScript frontend development
- Database design and management
- CRUD operation implementation
- Persistent data storage
- Input validation
- HTTP error handling
- Dynamic user interface development
- Data visualization
- Search, filtering, and sorting algorithms
- Automated software testing
- Test database isolation
- Local server configuration
- Modular software architecture
- Technical documentation

## Current Limitations

- The application is designed for local, single-user operation.
- User authentication and account management are not implemented.
- Application data is stored in a local SQLite database.
- Application records are entered manually.
- Automated job board integration is not implemented.
- Application deadline notifications are not implemented.
- Resume and document uploads are not supported.
- Public cloud hosting is not currently implemented.

## Future Improvements

- User authentication and authorization
- Multi-user application management
- Application deadline tracking
- Email and interview reminders
- Resume and document management
- CSV import and export
- Advanced application analytics
- Interview scheduling and calendar integration
- Job board API integration
- Additional application status options
- Improved dashboard customization
- Expanded frontend and backend testing
- Cloud database integration
- Optional public cloud deployment

## Author

**David Hernandez**

Computer Engineering Student

California State Polytechnic University, Pomona

[GitHub Profile](https://github.com/DavidHernandezz14) | [LinkedIn](https://www.linkedin.com/in/david-hernandez-238b4025a/)

---

*Demonstrating practical full-stack software engineering through REST API development, database management, automated testing, and interactive web applications.*
