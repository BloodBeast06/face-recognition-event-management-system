# Face Recognition Event Management System

## Project Overview

The Face Recognition Event Management System is a web-based application that allows event organizers to manage events and automatically mark attendance using face recognition technology.

The system allows users to create events, register attendees, and track attendance in real time using a webcam. The application detects faces and matches them with registered attendees to mark their attendance automatically.

This project is developed using Python, Flask, MongoDB, OpenCV, and Face Recognition libraries.

------------------------------------------------------------------------

Features

-   User Registration and Login
-   Event Creation and Management
-   Attendee Registration with Face Image
-   Face Recognition Based Attendance
-   Live Webcam Detection
-   Attendance Tracking (Present / Absent)
-   Data Analytics Dashboard

------------------------------------------------------------------------

Technologies Used

Backend

-   Python
-   Flask

Database

-   MongoDB

Computer Vision

-   OpenCV
-   Face Recognition
-   DeepFace
-   MTCNN

Frontend

-   HTML
-   CSS
-   JavaScript

------------------------------------------------------------------------

Project Structure

    face-recognition-event-management-system
    │
    ├── backend.py
    ├── requirements.txt
    ├── README.md
    │
    ├── static
    │   └── css
    │
    ├── templates
    │   └── HTML files
    │
    └── uploads

------------------------------------------------------------------------

How the System Works

1. User Authentication

Users must first register and log in to access the system. User
credentials are stored in MongoDB.

------------------------------------------------------------------------

2. Event Creation

Logged-in users can create events by providing:

-   Event Name
-   Event Time
-   Total People

The event details are stored in the events collection in MongoDB.

------------------------------------------------------------------------

3. Attendee Registration

For each event, attendees can be registered by entering:

-   Name
-   Gender
-   Phone number
-   Face image

The system: 1. Uploads the image 2. Detects the face 3. Extracts facial
encoding 4. Stores encoding in the database

------------------------------------------------------------------------

4. Face Encoding

The face_recognition library converts a face image into a
128-dimensional vector encoding. This encoding uniquely represents a
person’s face.

------------------------------------------------------------------------

5. Face Recognition Attendance

During the event:

1.  Webcam starts capturing live video
2.  Faces are detected in each frame
3.  Face encoding is extracted
4.  Encoding is compared with registered attendees

If a match is found:

    Attendance = Present

Otherwise:

    Unknown Face

------------------------------------------------------------------------

6. Live Video Stream

The system uses OpenCV to capture webcam frames and stream them to the
browser using Flask. Faces are detected and labeled in real time.

------------------------------------------------------------------------

7. Attendance Dashboard

Users can view:

-   Total attendees
-   Present attendees
-   Absent attendees
-   Gender distribution

This data is used for analytics and reporting.

------------------------------------------------------------------------

Database Collections

Users

    username
    password

Events

    event_name
    event_time
    total_people
    creator

Attendees

    name
    gender
    phone
    event
    image
    encoding
    status

------------------------------------------------------------------------

How to Run the Project

Step 1: Install Dependencies

    pip install -r requirements.txt

Step 2: Start MongoDB

Make sure MongoDB is running on your system.

Step 3: Run the Application

    python backend.py

Step 4: Open the Browser

    http://127.0.0.1:5000

------------------------------------------------------------------------

Future Improvements

-   Email notifications
-   Mobile support
-   Event QR code check-in
-   Cloud database integration
-   Face recognition accuracy improvements

------------------------------------------------------------------------

Author

Megh Mehta

------------------------------------------------------------------------

License

This project is for educational purposes.

