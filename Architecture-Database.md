# Architecture & Database

## System Architecture
The system architecture includes the following components:
- CCTV Cameras: Capture video footage in real-time.
- Server: Receives and processes the video data.
- Jetson Nano: Runs the YOLO model to detect and count people.
- Mobile Application: Displays the crowd level information to users.

## Database
The database stores historical crowd level data, user information, and other relevant data. The schema includes tables for:
- Crowd Levels: Stores timestamped crowd level data.
- Users: Stores user information and preferences.
- Settings: Stores system configuration settings.