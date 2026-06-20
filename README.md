# DatingApp — Client

Angular frontend for **DatingApp**, a full-stack dating platform with real-time chat, matching, and JWT-secured profiles.

🔗 Backend repo: [DatingApi](https://github.com/Ahmad123975/DatingApi)

## Tech Stack
- Angular 20.2.0
- TypeScript
- Bootstrap 5
- RxJS
- Angular Route Guards (protected routes)
- HTTP Interceptors (auto token attach)

## Features
- User registration/login with JWT auth
- Profile photo upload (Cloudinary via backend)
- Edit bio, interests, age, location
- Real-time chat (SignalR)
- Like/unlike, match list, filters

## Getting Started

### Prerequisites
- Node.js 18+
- Backend API running ([DatingApi](https://github.com/Ahmad123975/DatingApi)) — see that repo for setup

### Setup
```bash
npm install
ng serve
```

App runs at `http://localhost:4200`. Make sure the backend API is running and its base URL matches the one configured in `src/environments/`.

## Project Structure
