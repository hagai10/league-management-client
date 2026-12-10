# League Management Client

React frontend for a football betting web app. Final project at Ashkelon Academic College (2024).

Team project. Most of the frontend was written by Yosi Biton. I wrote some parts of it, mainly the past results table and parts of the live matches, bets and league tables. Mordechai David also wrote some parts. My main work was on the backend, which is in [league-management-server](https://github.com/hagai10/league-management-server).

## What's in the app

- Login and sign up
- Dashboard with the league table, upcoming matches, live matches and past results
- Placing bets on upcoming matches and seeing your bets
- User panel for updating your details
- Adding money to your balance

## Tech

- React 18
- Vite
- React Router
- Axios for the API calls
- Cookies for keeping the user logged in

## Running locally

The backend needs to run first on `http://localhost:8080` (see the server repo).

Needs Node 20.19 or newer.

```
npm install
npm start
```

The app opens on `http://localhost:5173`.
