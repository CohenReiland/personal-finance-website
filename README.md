<div align="center">

# Personal Finance Website

A personal finance tracker for transactions, budgets, subscriptions, and loans, all from one dashboard.

**Group project** | CSCI 313, North Dakota State University | April 2026 to May 2026

**[View Demo](https://cohenreiland.github.io/personal-finance-website)** | **[My Contributions](#my-contributions)** | **[Run Locally](#running-locally)**

<a href="https://cohenreiland.github.io/personal-finance-website">
  <img src="public/images/improved.png" alt="Screenshot of Personal Finance Website" width="800">
</a>

<sub>Click the screenshot to view the demo.</sub>

</div>

## Overview

Personal Finance Website is a dashboard for tracking your money in one place instead of across a spreadsheet and a few different apps. You sign up, log transactions, set a budget per category, and track subscriptions and loans, and the dashboard rolls all of that up into one view with charts. It was built for anyone who wants a lightweight, single-page way to see where their money is going.

| Detail | Info |
|--------|------|
| Team Size | 4 |
| Timeline | April 2026 to May 2026 |
| Methodology | Feature branches with pull request review |
| My Focus | Authentication & Settings |

## My Contributions

I built the authentication system end to end, along with the settings page and the route guards that sit on top of it.

- **Built:** The Firebase auth service (`auth-service.ts`) with sign up, log in, log out, and password reset/update; the login and sign-up components; the settings page for updating profile info and password.
- **Designed:** The `authGuard`/`guestGuard` route guard scheme that decides which pages require a signed-in user and which are locked to signed-out visitors.
- **Improved:** Fixed a routing bug affecting page navigation, and reworked the settings page's update flow so a successful save is obvious instead of silent.

## Key Features I Worked On

- **Authentication:** Firebase-backed sign up, log in, log out, and password reset/update, with route guards that keep the protected pages restricted to signed-in users.
- **Settings:** A page for updating profile info and changing your password, including toggleable password visibility and clear success/error feedback when an update goes through.
- **Navigation:** Added the Loans and Subscriptions links to the navbar and fixed a routing bug that was breaking navigation between pages.

## Tech Stack

| Area | Technologies |
|------|--------------|
| Framework | Angular 21 |
| Language | TypeScript 5.9 |
| Database | Firebase (Authentication + Firestore) |
| Tools | Chart.js, ng2-charts, Bootstrap 5, Prettier |

## Screenshots

<p align="center">
  <img src="public/images/original.png" alt="Original group project version of the dashboard" width="400">
  <img src="public/images/improved.png" alt="Improved solo version of the dashboard" width="400">
</p>

<p align="center"><sub>Left: the version submitted for the course. Right: the version after the security fixes and UI cleanup below.</sub></p>

## Running Locally

### Prerequisites

- Node.js 20 or later, with npm
- A Firebase project with Email/Password authentication and Firestore turned on

### Setup

1. Clone the repo
   ```bash
   git clone https://github.com/CohenReiland/personal-finance-website.git
   cd personal-finance-website
   ```
2. Install dependencies
   ```bash
   npm install
   ```
3. Add your Firebase project's config to `src/app/firebase.config.ts`. If you don't already have those values, Firebase's [web setup docs](https://firebase.google.com/docs/web/setup) show you where to find them in your Firebase console.
4. Start the app
   ```bash
   npm start
   ```
   Then open [http://localhost:4200](http://localhost:4200) in your browser.

## Post-Course Improvements

The course ended once we turned this in, and the project was left in a rough but working state. I went back through it on my own afterward and fixed the parts that mattered most.

The database was the biggest problem. Firestore's rules were still set to `allow read, write: if true`, so anyone who found the project ID could read or wipe the entire database. I rewrote the rules so every user's data is scoped to their own account.

There were a couple of access-control gaps too. The dashboard and subscription pages were reachable without logging in, when every other page required it. I closed those off.

Past the fixes, I did a UI consistency pass across transactions, budgets, loans, subscriptions, and the dashboard, and reworked the dashboard's charts. I also cleaned up the codebase: removed dead code and unused imports, pulled out debug statements, normalized naming conventions, and wired in Prettier for consistent formatting.

The improved version is live at [cohenreiland.github.io/personal-finance-website](https://cohenreiland.github.io/personal-finance-website). The original, unmodified group submission is still up at [cohenreiland.github.io/frameworks-final-project](https://cohenreiland.github.io/frameworks-final-project/) for comparison.

## What I Learned

- **Building an auth flow teammates could plug into:** I built the Firebase auth service, login and sign-up components, and the route guards early on, so everyone else could gate their pages behind sign-in without touching auth logic themselves.
- **Working within a teammate's existing styling:** Integrating another contributor's CSS into the sign-up page, instead of writing it from scratch, was a different kind of problem than building a page from nothing.
- **Coming back to old code with fresh eyes:** Revisiting the project months later, once the deadline pressure was gone, made it obvious how rushed the Firestore rules and access guards had been. It changed how I think about locking down permissions before a project ships, not after.

## License

MIT License. See [LICENSE](LICENSE) for details.
