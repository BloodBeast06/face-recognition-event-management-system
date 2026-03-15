# Face Recognition Event Management System

## Project Overview

The Face Recognition Event Management System is a web-based application that allows event organizers to manage events and automatically mark attendance using face recognition technology.

The system allows users to create events, register attendees, and track attendance in real time using a webcam. The application detects faces and matches them with registered attendees to mark their attendance automatically.

This project is developed using Python, Flask, MongoDB, OpenCV, and Face Recognition libraries.

---

## Features

• User Registration and Login  
• Event Creation and Management  
• Attendee Registration with Face Image  
• Face Recognition Based Attendance  
• Real-Time Webcam Face Detection  
• Attendance Tracking (Present / Absent)  
• Event Analytics Dashboard  

---

## Technologies Used

Backend  
Python  
Flask  

Database  
MongoDB  

Computer Vision  
OpenCV  
Face Recognition  
DeepFace  
MTCNN  

Frontend  
HTML  
CSS  

---

## Project Structure

face-recognition-event-management-system

backend.py → Main Flask application  
requirements.txt → Project dependencies  
README.md → Project documentation  

static/ → CSS and static files  
templates/ → HTML pages for the web interface  
uploads/ → Uploaded face images of attendees  

---

## How the System Works

### 1 User Registration and Login

Users must first register and log in to the system.  
User credentials are stored in the MongoDB database.

---

### 2 Event Creation

After logging in, users can create events by entering:

• Event Name  
• Event Time  
• Total Number of People  

The event details are stored in the database.

---

### 3 Attendee Registration

For each event, attendees can be registered by providing:

• Name  
• Gender  
• Phone Number  
• Face Image  

The system uploads the image and extracts the facial encoding using the face_recognition library.

---

### 4 Face Encoding

The face_recognition library converts each face image into a unique numerical representation called a face encoding.

This encoding is stored in the database and later used for comparison.

---

### 5 Face Recognition Attendance

During the event:

1. The webcam captures live video.
2. Faces are detected in each frame.
3. The system extracts the face encoding.
4. The encoding is compared with stored attendee encodings.

If a match is found:

Attendance is marked as Present.

If no match is found:

The face is labeled as Unknown.

---

### 6 Live Video Processing

The system uses OpenCV to capture video frames and stream them to the browser.

Faces are detected and labeled in real time.

---

### 7 Attendance Dashboard

Users can view attendance reports such as:

• Total attendees  
• Present attendees  
• Absent attendees  
• Gender distribution  

This helps in analyzing event participation.

---

## Database Collections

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

---

## How to Run the Project

Step 1: Install dependencies

pip install -r requirements.txt

Step 2: Start MongoDB

Make sure MongoDB is running on your system.

Step 3: Run the Flask application

python backend.py

Step 4: Open the browser

http://127.0.0.1:5000

---

## Future Improvements

• Email notifications for events  
• Mobile responsive interface  
• Cloud database integration  
• Improved face recognition accuracy  

---

## Author

Megh Mehta
