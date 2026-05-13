# OmeTV Clone

A minimal full-stack real-time video chat app using React, Vite, Tailwind CSS, Express, Socket.io, and WebRTC signaling.

## Run locally

1. Install dependencies:

```bash
npm install
```

2. Start the server and client together:

```bash
npm run dev
```

3. Open the Vite app URL shown in the terminal (default `http://localhost:5173`).

## Features

- Real-time matchmaking queue with Socket.io
- WebRTC offer/answer and ICE candidate signaling
- Live camera + mic capture using `navigator.mediaDevices.getUserMedia`
- Remote video blur until connection is established
- Start / Next / Stop controls
- Dark minimalist UI with picture-in-picture local preview
