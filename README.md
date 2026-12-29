# Clockdin – Student Event Discovery & Management Platform

<p align="center">
  <img src="client/public/logo.svg" alt="Clockdin Logo" width="100" />
</p>

<p align="center">
  <strong>Discover Opportunities. Manage Your Time. Stay Ahead.</strong>
</p>

<p align="center">
  A full-stack web application designed to help students discover hackathons, internships, workshops, competitions, and seminars while managing their personal schedules and important deadlines.
</p>

<p align="center">
  <a href="https://clockdin-website.vercel.app/">Live Demo</a> •
  <a href="https://github.com/hansika-eng/Clockdin_website">GitHub Repository</a>
</p>

---

## 📌 Overview

Students often struggle to keep track of hackathons, internships, workshops, and other academic opportunities because information is scattered across multiple platforms.

**Clockdin** addresses this problem by bringing student opportunities and personal event management together in one centralized platform.

Users can explore opportunities, filter events based on their preferences, bookmark interesting events, subscribe to event notifications, and manage their personal schedules.

## ✨ Features

### 1. User Authentication
- User registration and login.
- Email and password authentication.
- Google authentication.
- JWT-based authentication.
- Secure password hashing using bcrypt.
- College email registration support.

### 2. Event Discovery
- Browse hackathons, internships, workshops, competitions, and seminars.
- Search events by title, organization, and skills.
- Featured and upcoming event sections.
- Event cards containing descriptions, locations, deadlines, duration, difficulty, mode, and relevant tags.
- External application links.
- Share interesting opportunities.
- Subscribe to event notifications.

### 3. Advanced Event Filtering
- Filter by event category.
- Filter by date range.
- Quick date filters: Next 7 Days, Next 30 Days, This Weekend, and Anytime.
- Filter by mode: Online, Offline, and Hybrid.
- Filter by skill level: Beginner, Intermediate, and Advanced.
- Search using popular tags.
- Sort events by timing.
- Bookmarked-only and archived-only filters.
- Save filters and clear selections.
- Pagination for browsing events.

### 4. My Events – Personal Event Management
- Add personal events and important dates.
- Manage assignment deadlines, meetings, and personal schedules.
- Add event descriptions, dates, times, and locations.
- Select event categories.
- Configure reminder preferences.
- Search and filter personal events.
- Delete individual events or clear all events.

Personal events are stored in MongoDB, allowing users to access their saved schedules.

### 5. Bookmarks
- Bookmark interesting opportunities.
- View all bookmarked events in one place.
- Track total bookmarks, upcoming events, close deadlines, and completed events.
- Search and filter saved opportunities.
- Filter by category, difficulty, mode, and college.
- Organize events into immediate, urgent, upcoming, completed, and archived views.

### 6. Notifications
- Subscribe to events using the Notify Me option.
- View subscribed events on a dedicated notifications page.
- Manage subscriptions.
- Unsubscribe from events when no longer interested.

### 7. User Profile
- View and manage personal information.
- Profile picture and biography.
- College and education details.
- Graduation year.
- Location and contact information.
- GitHub, LinkedIn, website, and social links.
- Skills and interests.
- Profile statistics and settings sections.

### 8. AI Chatbot
- Dedicated Clockdin AI Chatbot interface.
- Chat window for submitting questions.

*Note: Full chatbot functionality is currently under development.*

### 9. Additional Pages
- Landing Page
- Help Center
- Contact Us
- Privacy Policy
- Terms of Service
- Responsive navigation and footer.

---

## 🛠️ Tech Stack

| Category | Technology |
|---|---|
| Frontend | React.js |
| Programming Language | JavaScript |
| Styling | CSS, Bootstrap |
| Backend | Node.js |
| Backend Framework | Express.js |
| Database | MongoDB Atlas |
| Authentication | JWT, Google OAuth |
| Password Security | bcrypt |
| API Communication | Axios |
| Frontend Routing | React Router |
| Version Control | Git & GitHub |
| Frontend Deployment | Vercel |
| Backend Deployment | Render |

---

## 🏗️ Project Architecture

Clockdin follows a client-server architecture.

```text
Clockdin
│
├── client/
│   ├── public/
│   └── src/
│       ├── components/
│       │   ├── Landing.js
│       │   ├── Login.js
│       │   ├── Register.js
│       │   ├── Events.js
│       │   ├── MyEvents.js
│       │   ├── Bookmarks.js
│       │   ├── Notifications.js
│       │   ├── Profile.js
│       │   ├── Chatbot.js
│       │   ├── Navbar.js
│       │   └── Footer.js
│       │
│       ├── utils/
│       ├── App.js
│       └── index.js
│
├── server/
│   ├── models/
│   ├── routes/
│   │   ├── users.js
│   │   └── ...
│   ├── middleware/
│   ├── config/
│   └── server.js
│
└── README.md
```

*This is a simplified representation of the project structure.*

## ⚙️ Installation and Setup

Follow these steps to run Clockdin locally.

### Prerequisites

Make sure you have installed:

- Node.js
- npm
- MongoDB Atlas account or a local MongoDB instance
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/hansika-eng/Clockdin_website.git

cd Clockdin_website
```

### 2. Configure the Backend

Navigate to the server directory:

```bash
cd server
npm install
```

Create a `.env` file inside the server directory.

Add the required configuration:

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
```

Configure any additional variables required by your Google OAuth and email integrations.

### 3. Start the Backend

```bash
npm start
```

### 4. Configure the Frontend

Open another terminal:

```bash
cd client
npm install
```

Configure the backend API URL in the frontend environment according to the API utility configuration.

### 5. Start the Frontend

```bash
npm start
```

The application should now be accessible at:

```text
http://localhost:3000
```

*Note: The exact start commands and environment variable names should be checked against the project's package.json files and existing configuration.*

---

## ☁️ Deployment

Clockdin is deployed using:

- **Frontend:** Vercel
- **Backend:** Render
- **Database:** MongoDB Atlas

Live Application:

https://clockdin-website.vercel.app/

---

## 🚧 Future Improvements

The following improvements are planned:

- Implement reliable automated reminders and email notifications.
- Complete AI chatbot integration.
- Improve event data freshness and expired-event handling.
- Implement password recovery.
- Strengthen authentication and security.
- Improve application performance and testing.

---

## 🎯 Project Goals

Clockdin aims to simplify how students discover opportunities and organize their academic and professional activities.

By combining event discovery, personal scheduling, bookmarking, and notification subscriptions, the platform provides a centralized solution for student opportunity management.

---

## 👩‍💻 Author

**Hansika Indukuri**

B.Tech – Artificial Intelligence and Data Science

- GitHub: https://github.com/hansika-eng
- LinkedIn: https://www.linkedin.com/in/hansika-indukuri/

---

<p align="center">
  <strong>Clockdin – Never Miss an Opportunity!</strong>
</p>
