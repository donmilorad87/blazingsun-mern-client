# Blazing Sun MERN Client

React front end of the Blazing Sun MERN application: user accounts with email activation and social login, role-based areas (user / moderator / admin), file upload, and real-time game rooms with chat over Socket.IO. It talks to a separate Node/Express REST API and a Socket.IO server.

## Features

- **Authentication**: sign up, sign in, account activation by email link, forgot / reset password, email change verification
- **Social login**: Google and Facebook
- **Role-based routes**: `PrivateRoute`, `ModeratorRoute` and `AdminRoute` guards, with private, moderator and admin pages
- **Session handling**: JWT stored in cookies / localStorage (`js-cookie`, `jsonwebtoken`)
- **File upload** page
- **Real-time rooms**: create a named room for a game (bingo, domine) and chat with other connected users through Socket.IO
- Toast notifications (`react-toastify`) and Bootstrap 5 styling

## Tech stack

- React 16 (Create React App / `react-scripts` 3)
- React Router 5
- Socket.IO client 2
- Axios and the Fetch API
- Bootstrap 5
- `react-google-login`, `react-facebook-login`

## Getting started

Requires Node.js and the Blazing Sun API + Socket.IO server running (the client connects to Socket.IO at `http://localhost:8000`).

1. Create a `.env` file in the project root with:

   ```
   REACT_APP_API_URL=<base URL of the REST API>
   REACT_APP_GOOGLE_CLIENT_ID=<Google OAuth client ID>
   REACT_APP_FACEBOOK_APP_ID=<Facebook app ID>
   ```

2. Install and run:

   ```bash
   npm install
   npm start        # dev server on http://localhost:3000
   npm run build    # production build in build/
   npm test
   ```

## Routes

| Path | Page |
|------|------|
| `/signup`, `/signin` | Registration and login |
| `/auth/activate/` | Account activation |
| `/auth/password/forgot`, `/auth/password/reset/:token` | Password recovery |
| `/edit-email/` | Email change verification |
| `/upload/` | File upload |
| `/users` | Users list |
| `/private` | Logged-in users only |
| `/moderator`, `/admin` | Moderator and admin areas |
| `/games` | Create / join a game room |
| `/games/bingo`, `/games/domine` | Game room chat |

## Project structure

```
src/
├── auth/      # Auth pages, route guards, social login, chat, upload
├── core/      # Layout, admin / moderator / private pages, game components
├── fetch/     # Fetch helper
├── styles/    # Global stylesheet
├── App.js
└── Routes.js  # Router + Socket.IO connection
```

## License

PolyForm Noncommercial 1.0.0. See [LICENSE](LICENSE).
