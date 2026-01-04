# Hotel-Booking-App
Data Driven Hotel Application

# Project Overview
This project involves the development of a database-driven hotel booking and management web application built using Python, Flask, MySQL, and Jinja2 templates.
The application simulates a real-world hotel management system, enabling customer bookings, user authentication, and administrative control over users, rooms, and reservations.
The system is designed to demonstrate end-to-end application logic, including data collection, persistence, validation, and role-based access control, while maintaining a clean and intuitive user interface.

**Step 1: Defining the Task**
The primary task of this project was to design and implement a functional hotel reservation system that supports both customer-facing and administrative workflows.
This task was selected for its:
- Practical elevance to service and hospitality operations 
- Clear mapping between business processes and database entities
- Alignment with real-world CRUD (Create, Read, Update, Delete) operations
- Opportunity to integrate backend logic with front-end visualization and interaction
The system enables:
- Customers to browse rooms and submit booking requests
- Administrators to manage users, rooms, and bookings
- Secure login and role-based access control

**Step 2: Dataset and Data Sources**
Instead of a static dataset, this project uses a relational MySQL database as its primary data source.
Database Structure
The database is defined in config.yml and includes the following core tables:
 users – Stores user credentials and roles (admin, guest)
 rooms – Stores room types and availability information
 bookings – Stores booking records, dates, and status
Initial data population and exploratory testing were supported through a web scraping notebook (scrapping.ipynb), demonstrating data acquisition techniques relevant to real-world systems.

**Step 3: Data Validation and Application Logic**
Data handling and validation occur at multiple layers:
1. Backend Validation
- Centralized logic via a shared baseObject class
- Consistent validation rules for inserts and updates
- Error handling and messaging passed to templates
2. User Input Validation
- Password confirmation and role enforcement
- Date validation for check-in and check-out
- Controlled form inputs via HTML and Flask routing
3. Database Integrity
- Primary key enforcement
- Foreign key relationships between users, rooms, and bookings
- This structure ensures data consistency and robustness across the application.

**Step 4: Application Design and Functionality**
The application follows a modular MVC-style architecture, separating business logic, routing, and presentation.
Core Functionalities: 
User Authentication
- Login and registration system
- Role-based access (admin vs customer)
Booking Workflow
- Customer check-in and availability selection
- Room type filtering
- Booking creation and confirmation
Administrative Dashboard
- User management (create, edit, delete)
- Room management
- Booking management and confirmation
Front-End Interface**
- Jinja2 templating with reusable base layouts
- Bootstrap-styled components for clarity and usability
- Flash messaging for feedback and error handling

**Step 5: Reflection**
One of the most challenging aspects of this project was ensuring consistent validation and state management across multiple entities (users, rooms, bookings) while maintaining a clean user experience.
The project reinforced key concepts in:
- Relational database design
- Server-side application architecture
- Secure authentication workflows
- Bridging backend logic with front-end visualization
Potential Future Enhancements:
- Integration of pricing analytics and occupancy metrics
- Visualization dashboards for booking trends
- Deployment to a cloud environment
- Enhanced role granularity and audit logging
The application reflects a scalable, real-world system design suitable for operational environments.

---

# File Structure
File	Description:
- app.py	Main Flask application and routing logic
- baseObject.py	Shared base class for validation and database operations
- user.py	User entity logic
- Room.py	Room entity logic
- Booking.py	Booking entity logic
- config.yml	Database configuration and table mappings
- templates/	Jinja2 HTML templates
- static/	CSS, images, and front-end assets
- scrapping.ipynb	Data scraping and exploratory data collection
- README.md	Project documentation

---

# Running Locally
To run the application locally:
**Install required dependencies**
pip install flask pyyaml mysql-connector-python

**Run the Flask app**
python app.py

Ensure the MySQL database is accessible using the credentials defined in config.yml.
Technologies Used: 
- Python
- Flask
- MySQL
- Jinja2
- HTML / CSS / Bootstrap
- YAML
- Jupyter Notebook (for data scraping)

---

# IA 637 Project — Hotel le Marseillais Booking & Management System
Author: Shingai Kamoto and Daniella Bekobo
Course: IA 640 – Data Driven Application Development
Institution: Clarkson University

---

# License
This project was developed for academic purposes as part of IA 637 at Clarkson University.
