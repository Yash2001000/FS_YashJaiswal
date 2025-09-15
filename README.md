# FS_YashJaiswal
Student Commute Optimizer
> A full-stack carpool & route-sharing platform that helps students travelling along similar routes connect, chat, and share rides — while keeping their identities private.

# Problem Statement:-
   Many students commute individually to schools/colleges even when their routes overlap.  
    This leads to:
     - High transportation costs  
     - Traffic congestion around campuses  
     - Increased carbon emissions  
There is no dedicated, privacy-first app to match students for ride-sharing.

# Solution:-
   **Student Commute Optimizer** matches students on similar routes and lets them chat securely under unique usernames.
   Key capabilities:
   - Enter source & destination on a map  
   - See students travelling in the same direction  
   - Click an icon → open a private chat  
   - Keep personal identity hidden (only a username is shown)

 # Goal:-
 -Deliver useful matches (high relevance) with low latency.
 -Preserve student privacy (no public PII, opt-in reveal).
 -Keep the UI simple for quick adoption.

# Frontend (student-facing interface):-

  > To develop the front end of this the technology which can be used
   1. React.js is the core framework because it’s fast to develop, component-based, and backed by a huge ecosystem of libraries and tutorials
   2. For mapping, Leaflet.js is a lightweight, open-source option that integrates easily with React and doesn’t require costly API keys.
   3. To handle styling quickly and keep the UI clean, Tailwind CSS is used; its utility-first classes let you prototype without writing long custom CSS files.
   4. For the chat feature, the Socket.IO client is chosen because it gives a simple real-time connection to the Node.js backend over WebSockets, which is perfect for one-to-one or group messaging.
   5. For application state  such as the logged in user, current route, and live chat messages React Context or Redux Toolkit can be used.

  > Flow
   [Login Page] → [Home/Route Page] → [Map + Student Pins] → [Chat Window]

  > Chat Integration
    Use Socket.IO client in React.
    When user clicks a student pin:
    Code: socket.emit("join_room", roomId);

  > Psuedo Code
  // App.jsx
initialize App:
    setup UserContext to hold:
        - username
        - token
        - activeRoute
        - matches[]
        - activeChatRoom

    render:
        Header
        RouteForm
        StudentMap
        if chatOpen:
            ChatWindow

//----------------------------------------------------

// RouteForm.jsx
component RouteForm:
    state: homeAddress, destination
    onSubmit():
        call POST /api/trips with home & destination
        receive { route, token }
        save token & route in UserContext
        call fetchMatches()

    function fetchMatches():
        call GET /api/matches with token
        update matches[] in context

//----------------------------------------------------

// StudentMap.jsx
component StudentMap:
    props: route, matches[]
    initialize Leaflet map
    draw polyline for user route
    for each match in matches:
        place a marker at match.location
        onClick(marker):
            open ChatWindow with match.id

//----------------------------------------------------

// ChatWindow.jsx
component ChatWindow:
    props: roomId
    connect to WebSocket via Socket.IO using token
    join room(roomId)

    on "message" event:
        append message to messages list

    onSend():
        emit "send_message" with text & roomId

//----------------------------------------------------

// Context/UserContext.js
store global state:
    username, token, route, matches[], activeChat
provide functions:
    setUser(), setRoute(), setMatches(), setChatRoom()


# Backend
 The backend is organised into three clear layers so everything stays neat and easy to maintain.
The API Layer is built with Node.js and Express — it listens to requests from the frontend, talks to the other parts of the system, and sends JSON responses back.
The Business Logic Layer is where the main “thinking” happens: services here decide which students have similar routes and handle real-time chat messages between them.
Finally, the Data Layer is the database powered by PostgreSQL with the PostGIS extension, which stores users, trips (with their geographic locations), and chat history, and runs spatial queries to quickly find overlapping or nearby routes.
  
   
 > Goal of the Backend
  It handles:
   1.User authentication (anonymous usernames)
   2.Storing routes & user info securely
   3.Finding nearby students (route-matching)
   4.Managing chats in real time
   5.Serving data to the frontend via REST APIs and WebSockets

# Psuedo Code for Core APIs

// POST /api/trips
function createTrip(req, res) {
  const { start, end } = req.body;
  const userId = req.user.id;
  const routeGeom = calculateRoute(start, end);

  db.query(`
    INSERT INTO trips (user_id, start_geom, end_geom, route_geom)
    VALUES ($1, ST_GeomFromText($2), ST_GeomFromText($3), ST_GeomFromText($4))
  `, [userId, start, end, routeGeom]);

  res.json({ message: "Trip stored" });
}

// GET /api/matches
function getMatches(req, res) {
  const userId = req.user.id;
  const userTrip = db.query(`SELECT route_geom FROM trips WHERE user_id=$1`, [userId]);
  
  const matches = db.query(`
    SELECT u.username, t.route_geom
    FROM trips t
    JOIN users u ON t.user_id = u.id
    WHERE t.user_id <> $1
      AND ST_DWithin(t.route_geom, $2, 200)
  `, [userId, userTrip]);

  res.json({ matches });
}


> Diagram

┌─────────────────────────────────────────┐
│             API Layer                   │
│  (Node.js + Express Routes)             │
│                                         │
│  • /auth/signup   • /trips              │
│  • /matches       • /chat               │
└─────────────────────────────────────────┘
                   │
                   │ calls / sends data
                   ▼
┌─────────────────────────────────────────┐
│          Business Logic Layer           │
│  (Matching Service & Chat Service)      │
│                                         │
│  • Route-matching algorithm             │
│  • Chat room management (Socket.IO)     │
│  • Validation & privacy checks          │
└─────────────────────────────────────────┘
                   │
                   │ queries / stores
                   ▼
┌─────────────────────────────────────────┐
│             Data Layer                  │
│     (PostgreSQL + PostGIS)              │
│                                         │
│  • Users table (anonymous usernames)    │
│  • Trips table (with geometry fields)   │
│  • Messages table (chat history)        │
│  • Spatial queries for overlaps         │
└─────────────────────────────────────────┘


Frontend Diagram:
<img width="969" height="1020" alt="- visual selection" src="https://github.com/user-attachments/assets/58a72207-c7a8-40cd-bb48-315038f53f8c" />

Backend Diagram
<img width="876" height="738" alt="- visual selection(1)" src="https://github.com/user-attachments/assets/1965f6a7-3c46-4ef8-a8fd-e76b1ace9945" />









 
