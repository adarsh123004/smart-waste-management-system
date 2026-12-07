# Smart Waste Management System

## Project Overview
The Smart Waste Management System is a web-based application developed to simplify waste collection request management. It allows users to submit waste collection requests and helps administrators monitor and manage those requests through a dashboard.

## Problem Statement
Traditional waste collection systems can face difficulties in tracking collection requests and monitoring their status. This project provides a simple digital platform to organise waste collection requests.

## Objectives
- Provide an easy way to submit waste collection requests.
- Categorise waste into Wet Waste, Dry Waste and E-Waste.
- Help administrators monitor requests.
- Track collection status.
- Improve organisation of waste collection information.

## Technologies Used
- **Python** – Main programming language
- **Flask** – Web framework
- **HTML** – Web page structure
- **CSS** – Website styling
- **SQLite** – Database

## Main Features
- Waste collection request form.
- Three waste categories.
- Request submission confirmation.
- Admin dashboard.
- Total, Pending, In Progress and Collected request counters.
- Search and filter functionality.
- Request status management.

## System Workflow
1. User opens the website.
2. User enters their details and waste information.
3. The request is stored in the SQLite database.
4. Administrator views the request in the dashboard.
5. Administrator updates its collection status.

## Project Screenshots
Screenshots of the working application are available in the `screenshots` folder.

## How to Run the Project

1. Install Python.
2. Download or clone this repository.
3. Open the project folder in Command Prompt.
4. Install the required package:

   `python -m pip install -r requirements.txt`

5. Start the application:

   `python app.py`

6. Open your browser and visit:

   `http://127.0.0.1:5000`

## Project Scope and Limitations
This is an academic prototype. It does not connect to a live municipal waste collection service and does not arrange actual pickups. It demonstrates request submission and administrative tracking locally.

## Future Scope
- User and administrator authentication.
- GPS-based waste collection tracking.
- Notifications about collection status.
- Integration with municipal waste management services.
- Mobile application support.

## Team Members
- Adarsh Padmanabhan – 1CR25EC007
- Ashwini DP – 1CR25EC029
- Akash Honnasheety – 1CR25EC013

## Institution
**CMR Institute of Technology, Bengaluru**  
Department of Electronics and Communication Engineering

**Project Guide:** Dr. Alamuru Susmitha
