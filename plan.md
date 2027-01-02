### Chatting App — Project Plan

### Overview

React + Vite + Tailwind web application that allows users to communicate through a simple chatting interface. Users can view contacts, send and receive messages, search conversations, and manage chat history using a JSON file + `localStorage` (no backend).

Time budget: 3 hours/week for 15 weeks.

### Pages & Wireframes

* Home / Chat List (`Home Screen.png`): Display contact list, recent conversations, search bar, profile section, and new chat button.

* Chat Screen (`Chat Screen.png`): Display selected contact, message history, message input box, send button, and timestamps.

* Profile / Contact Details (`Profile Screen.png`): Display user profile, contact name, profile picture, online status, and options to view or clear chat history.

### Folder Structure

```text
chatting-app/
│
├── src/
│   ├── data/
│   │   ├── users.json
│   │   └── messages.json
│   │
│   ├── components/
│   │   ├── Navbar.jsx
│   │   ├── ChatList.jsx
│   │   ├── ChatCard.jsx
│   │   ├── MessageBubble.jsx
│   │   ├── MessageInput.jsx
│   │   └── ProfileCard.jsx
│   │
│   ├── pages/
│   │   ├── HomePage.jsx
│   │   ├── ChatPage.jsx
│   │   └── ProfilePage.jsx
│   │
│   ├── utils/
│   │   └── storage.js
│   │
│   ├── App.jsx
│   └── main.jsx
│
└── package.json
```

### Data Model (User)

* `id`

* `name`

* `username`

* `profileImage`

* `status` (online | offline)

* `lastSeen`

### Data Model (Message)

* `id`

* `senderId`

* `receiverId`

* `message`

* `timestamp`

* `status` (sent | delivered | read)

### Build Order

* Setup: Create React + Vite project, configure Tailwind CSS, add JSON sample users and messages, and create `localStorage` helper.

* Home Page: Display contact list, recent conversations, search contacts, and new chat option.

* Chat Screen: Display conversation messages, message input field, send button, and timestamps.

* Profile Page: Display user details, profile picture, online status, and chat management options.

* Polish: Improve UI design, make the application responsive, test all features, and add basic keyboard/ARIA accessibility.

### Risks & Mitigations

* Message data loss: Use `localStorage` to save chat messages even after refreshing the page.

* Empty messages: Prevent users from sending blank messages.

* Duplicate messages: Generate a unique ID for every message.

* Scope creep: Avoid real-time messaging, video calls, voice calls, and authentication. Focus on the three main pages.

* Data backup: Use JSON export/import to back up chat data.

### Expected Outcome

A responsive and user-friendly chatting application where users can view contacts, open conversations, send messages, view message history, search contacts, and manage their profiles.

Technology Stack: React.js, Vite, Tailwind CSS, JavaScript, JSON, and localStorage.