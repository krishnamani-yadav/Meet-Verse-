# MeetVerse

A full-stack real-time video conferencing and virtual meeting web application built with **React**, **Node.js**, **Express**, **MongoDB**, **Socket.io**, and **WebRTC**.

## Features
- **Instant Meeting Rooms:** Create or join real-time video and audio meetings with unique room codes.
- **Peer-to-Peer Streaming:** Low-latency audio/video communication powered by WebRTC and Socket.io.
- **Live In-Meeting Chat:** Real-time messaging during active video calls.
- **Screen Sharing & Media Controls:** Toggle microphone, camera, and screen sharing seamlessly.
- **User Authentication & History:** Secure user registration/login and meeting history stored in MongoDB.

## Tech Stack
- **Frontend:** React, CSS, Bootstrap
- **Backend:** Node.js, Express.js, Socket.io
- **Database:** MongoDB Atlas (Mongoose)
- **Real-Time Communication:** WebRTC

## Local Setup

### 1. Clone the repository
```bash
git clone https://github.com/krishnamani-yadav/Meet-Verse-.git
cd Meet-Verse-
```

### 2. Backend Setup
```bash
cd backend
npm install
```
Create a .env file inside ackend/:
```env
PORT=8000
MONGO_URI=your_mongodb_atlas_connection_string
```
Start the backend server:
```bash
npm run dev
```

### 3. Frontend Setup
```bash
cd ../frontend
npm install
npm start
```

## Author
**Krishnamani Yadav** — https://github.com/krishnamani-yadav
