# Architecture & Database

## System Architecture
The system architecture includes the following components:
- CCTV Cameras: Capture video footage in real-time.
- Server: Receives and processes the video data.
- Jetson Nano: Runs the YOLO model to detect and count people.
- Mobile Application: Displays the crowd level information to users.

<img src="https://github.com/Artecrowd/Overview/assets/127479677/15456d17-f4e1-4d7a-a61c-48ca09bb2ee6" width="50%" height="30%" align="center">

## Database
The database stores historical crowd level data, user information, and other relevant data. The schema includes tables for:
- Crowd Levels: Stores timestamped crowd level data.
- Users: Stores user information and preferences.
- Settings: Stores system configuration settings.
- Firebase Realtime Database, used by publish place's congestion

<img src="https://github.com/Artecrowd/Overview/assets/127479677/9b3495d1-20a4-4e69-ba29-1969baf43de1" width="10%" height="5%" align="center">

<img src="https://github.com/Artecrowd/Overview/assets/127479677/7a169fdb-4757-4e3d-812d-0d08335a1b92" width="10%" height="5%" align="center">