# Real-Time Chat Application 💬

A feature-rich real-time chat application with audio/video calling capabilities, built with React, TypeScript, Socket.IO, and Firebase.

## ✨ Features

### 🎯 Core Features
- **Real-time Messaging** - Instant message delivery using Socket.IO
- **Message Reactions** - Add emoji reactions to messages
- **User Presence** - See when users join or leave the chat
- **Firebase Authentication** - Secure user authentication
- **Message Persistence** - Chat history stored in Firebase Firestore
- **Audio/Video Calls** - Integrated Jitsi Meet for high-quality calls

### 🎨 UI/UX
- Modern, responsive design with Tailwind CSS
- Clean interface with Heroicons
- Message timestamps
- System notifications for user events
- Smooth animations and transitions

## 🚀 Tech Stack

### Frontend
- **Framework**: React 18 with TypeScript
- **Build Tool**: Vite
- **Styling**: Tailwind CSS
- **Real-time**: Socket.IO Client
- **Authentication**: Firebase Auth
- **Database**: Firebase Firestore
- **Video Calls**: Jitsi React SDK
- **Routing**: React Router DOM
- **Icons**: Heroicons

### Backend
- **Runtime**: Node.js (v14+)
- **Framework**: Express.js
- **Real-time**: Socket.IO
- **WebRTC**: MediaSoup (for advanced media streaming)
- **CORS**: Configured for production and development

## 📋 Prerequisites

Before you begin, ensure you have:
- Node.js (v14 or higher)
- npm or yarn
- A Firebase account
- Git

## 🛠️ Installation & Setup

### 1. Clone the Repository
```bash
git clone https://github.com/charubharani10/chat-app.git
cd chat-app
```

### 2. Install Dependencies

**Server:**
```bash
cd server
npm install
```

**Client:**
```bash
cd ../client
npm install
```

### 3. Firebase Configuration

1. Go to [Firebase Console](https://console.firebase.google.com/)
2. Create a new project
3. Enable **Authentication** (Email/Password or other providers)
4. Enable **Firestore Database**
5. Get your Firebase configuration from Project Settings

### 4. Environment Variables

**Client** - Create `.env` in the `client/` directory:
```env
VITE_SERVER_URL=http://localhost:3000
VITE_FIREBASE_API_KEY=your_api_key
VITE_FIREBASE_AUTH_DOMAIN=your_auth_domain
VITE_FIREBASE_PROJECT_ID=your_project_id
VITE_FIREBASE_STORAGE_BUCKET=your_storage_bucket
VITE_FIREBASE_MESSAGING_SENDER_ID=your_sender_id
VITE_FIREBASE_APP_ID=your_app_id
```

**Server** - Create `.env` in the `server/` directory:
```env
PORT=3000
NODE_ENV=development
CLIENT_URL=http://localhost:5173
```

### 5. Start Development Servers

**Terminal 1 - Start Backend:**
```bash
cd server
npm run dev
```

**Terminal 2 - Start Frontend:**
```bash
cd client
npm run dev
```

The application will be available at:
- **Frontend**: http://localhost:5173
- **Backend**: http://localhost:3000

## 📁 Project Structure

```
chat-app/
├── client/                      # React frontend
│   ├── src/
│   │   ├── components/         # React components
│   │   │   ├── Auth.tsx       # Authentication component
│   │   │   ├── Chat.tsx       # Main chat interface
│   │   │   ├── AudioCall.tsx  # Audio call component
│   │   │   ├── JitsiMeet.tsx  # Video call integration
│   │   │   └── ReactionPicker.tsx
│   │   ├── contexts/          # React contexts
│   │   │   ├── AuthContext.tsx
│   │   │   └── SocketContext.tsx
│   │   ├── config/            # Firebase config
│   │   ├── types/             # TypeScript types
│   │   ├── App.tsx            # Main app component
│   │   └── main.tsx           # Entry point
│   ├── public/                # Static assets
│   ├── package.json
│   └── vite.config.ts         # Vite configuration
│
├── server/                     # Node.js backend
│   ├── server.js              # Express + Socket.IO server
│   ├── setup-users.js         # User setup script
│   └── package.json
│
├── models/                     # Data models
├── render.yaml                # Render deployment config
└── README.md
```

## 🎮 Usage

### Authentication
1. Open the application in your browser
2. Sign up with email/password or use existing credentials
3. You'll be redirected to the chat interface

### Messaging
- Type your message in the input field
- Press Enter or click Send
- Messages appear in real-time for all connected users

### Reactions
- Hover over any message
- Click the reaction icon
- Select an emoji to react

### Audio/Video Calls
- Click the call button next to a user's name
- Choose audio or video call
- The recipient will receive a notification
- Accept to start the call

## 🌐 Deployment

This project is configured for deployment on [Render](https://render.com/) using the included `render.yaml` file.

### Deploy to Render

1. **Push your code to GitHub**

2. **Connect to Render**:
   - Go to [Render Dashboard](https://dashboard.render.com/)
   - Click "New" → "Blueprint"
   - Connect your GitHub repository
   - Render will automatically detect `render.yaml`

3. **Set Environment Variables**:
   - Add all Firebase credentials in the Render dashboard
   - Update `VITE_SERVER_URL` with your backend URL
   - Update `CLIENT_URL` with your frontend URL

4. **Deploy**:
   - Render will automatically build and deploy both services
   - Frontend: Static site
   - Backend: Web service

### Manual Deployment

**Build for Production:**
```bash
# Client
cd client
npm run build

# Server (no build needed)
cd server
npm start
```

## 🔧 Configuration

### Socket.IO Events

**Client → Server:**
- `set-username` - Set user's display name
- `send-message` - Send a chat message
- `add-reaction` - Add reaction to message
- `remove-reaction` - Remove reaction from message
- `call-user` - Initiate a call
- `end-call` - End an active call

**Server → Client:**
- `user-joined` - User joined notification
- `user-left` - User left notification
- `message` - Broadcast message to all users
- `message-reaction` - Broadcast reaction update
- `incoming-call` - Notify incoming call
- `call-ended` - Call ended notification

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📝 Future Enhancements

See [app-idea.md](app-idea.md) for planned features:
- 🔕 Mute notifications
- 📁 File sharing
- ✅ Read receipts
- ⏱️ Auto-delete messages after read

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- Built with ❤️ using React, TypeScript, and Socket.IO
- Video calling powered by Jitsi Meet
- Authentication and database by Firebase
- Icons by Heroicons

---

**Made with 💬 for seamless real-time communication** 
