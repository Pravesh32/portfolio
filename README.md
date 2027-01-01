# Pravesh Bahadur Shahi — 3D Developer Portfolio

An interactive 3D portfolio built with **Three.js**, **GSAP**, **Vite**, **Node.js**, **Express**, and **MySQL**. Explore the portfolio by flying a spaceship between sections, or use **Read as a page** for a straightforward, accessible view.

**Live portfolio:** https://pravesh32.netlify.app/  
**GitHub:** https://github.com/Pravesh32  
**LinkedIn:** https://www.linkedin.com/in/pravesh-bahadur-shahi-4347a0302

## About

I am a **BSc.IT graduate** and **Mobile Application Developer** interested in building practical mobile and software applications. My main development interests include React Native, JavaScript, TypeScript, Node.js, REST APIs, and relational databases.

## Technology

- **3D frontend:** Three.js, GSAP, Vite, JavaScript
- **Backend:** Node.js, Express
- **Database:** MySQL
- **Development:** Git, GitHub, VS Code

## Portfolio features

- Interactive spaceship navigation through About, Education, Skills, Projects, and Contact
- Keyboard controls (WASD / arrow keys) and touch controls
- Optional sound effects
- Reduced-motion preference support
- A text-based reading mode as an alternative to the 3D experience
- Static JSON fallback so the frontend can still display portfolio content when the API is unavailable

## Project structure

```text
.
├── client/                 # Vite + Three.js frontend
│   ├── public/
│   │   └── portfolio.json  # Static portfolio data fallback
│   └── src/
├── server/                 # Express API and MySQL integration
│   ├── data.json           # Source portfolio data
│   └── seed.js             # Database seeding
├── netlify.toml            # Netlify frontend build configuration
└── package.json            # Root development scripts
```

## Run locally

### Requirements

- Node.js (LTS recommended)
- npm
- MySQL Server (or XAMPP with MySQL enabled)

### Setup

1. Clone the repository:

   ```bash
   git clone https://github.com/Pravesh32/portfolio.git
   cd portfolio
   ```

2. Install dependencies:

   ```bash
   npm run setup
   ```

3. Create the server environment file by copying `server/.env.example` to `server/.env`. Set the MySQL host, user, password, and database values to match your local setup.

4. Start MySQL, then seed the database:

   ```bash
   npm run seed
   ```

5. Start the API and frontend:

   ```bash
   npm run dev
   ```

6. Open the Vite URL shown in the terminal (normally http://localhost:5173).

## Portfolio content

Update `server/data.json` and `client/public/portfolio.json` together so the local API data and static frontend fallback remain in sync. After changing the server data, run `npm run seed` again to refresh the MySQL database.

## Deployment notes

The included `netlify.toml` builds and publishes the **client** directory. This deploys the static frontend and its JSON fallback; it does **not** deploy the Express API or provision a MySQL database.

To use the live API in production, deploy the server separately, configure its database securely, and set the Vite build environment variable `VITE_API_URL` to the deployed API base URL. Never commit database passwords or other secrets.

## Build the frontend

From the repository root:

```bash
npm run build --prefix client
```

To preview the production build locally:

```bash
npm run preview --prefix client
```

## Screenshots

Add genuine project screenshots to `client/public/shots/` using these filenames if you want the project cards to display them:

- `explorer.png`
- `portfolio.png`
- `mindease.png`

Only use screenshots of projects that are ready to be shown publicly. The portfolio gracefully hides a screenshot if its file is unavailable.

## Contact

- Email: shahipravesh36@gmail.com
- GitHub: https://github.com/Pravesh32
- LinkedIn: https://www.linkedin.com/in/pravesh-bahadur-shahi-4347a0302
