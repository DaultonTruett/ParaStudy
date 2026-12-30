# ParaStudy

**Master your medications.** ParaStudy is a full-stack web application that helps paramedics and other healthcare providers reference and study emergency medications — with a searchable medication library, personal flashcard decks, and quizzes that track your progress over time.

🔗 **Live app:** [parastudy.us](https://parastudy.us)

<!-- Add screenshots here: landing page, medication list, flashcard deck, quiz -->

## Why I built it

Emergency medications have to be recalled instantly and accurately under pressure — drug, indication, dose, route, contraindications. As a paramedic, I wanted a study tool shaped around how that knowledge is actually used: look a medication up fast when you need a reference, then drill it with flashcards and quizzes until it's automatic. ParaStudy is that tool, built and deployed end to end.

## Features
- **Medication reference** — browse medications with classification, indications, doses and routes, contraindications, side effects, actions, and considerations. Reads are public; no account needed to look something up.
- **Flashcard study deck** — each user builds a personal deck from the medication library and studies it at their own pace.
- **Quizzes with saved results** — test recall and keep a history of quiz performance on your account.
- **Accounts** — registration and login with JWT-based authentication, salted password hashing, and automated password recovery by email.
- **Admin content management** — authenticated CRUD for medications, their indications, and their doses, so the library stays current without touching the database directly.
- **Personalized experience** — your deck, your quiz history, and your account settings follow you between sessions.

## Tech stack

| Layer | Technology |
|---|---|
| Front end | Angular 17, TypeScript, Angular Material, RxJS |
| Back end | Node.js, Express 4 |
| Database | MongoDB with Mongoose |
| Auth | Passport (local strategy), JSON Web Tokens, salted PBKDF2 password hashing, bcrypt-hashed password-reset tokens |
| Email | Nodemailer (password recovery) |
| Deployment | AWS EC2, Nginx, Cloudflare |

## Architecture

```mermaid
flowchart LR
    Browser["Browser<br/>Angular 17 SPA"] -->|HTTPS| CF[Cloudflare]
    CF --> Nginx[Nginx<br/>AWS EC2]
    Nginx --> API["Express API<br/>/api"]
    API --> Mongo[(MongoDB<br/>medications · users · reset tokens)]
    API -->|password reset| Mail[Nodemailer]
```

The repository is split into two applications:
- **`app_admin/`** — the Angular front end (the full user-facing app: medication list, flashcards, quiz, account, and admin screens).
- **`app_api/`** — the Express back end: REST routes under `/api`, controllers for authentication, medications, and user study data, and Mongoose models for medications, users, and password-reset tokens.

Medication reads (`GET /api/medications`) are public. All writes — creating or editing medications, indications, and doses — require a valid JWT. User study data (flashcards, quiz results) is stored per account.

## Running locally

### Prerequisites

- Node.js (a current LTS release compatible with Angular 17)
- A MongoDB instance (local or hosted, e.g. MongoDB Atlas)

### Back end

Create a `.env` file in `app_api/`:

```env
# Authentication (bcrypt salt is used for password-reset tokens)
JWT_SECRET=your_jwt_secret
BCRYPT_SALT=your_bcrypt_salt

# Email (password recovery)
NODEMAILER_AUTH_EMAIL=your_email
NODEMAILER_AUTH_PASS=your_email_password

# Environment: development or production
NODE_ENV=development

# Front-end URLs
CLIENT_URL_DEV=http://localhost:4200
CLIENT_URL=https://your-domain.example

# Database
MONGO_URI_DEV=mongodb://127.0.0.1/parastudy
MONGO_URI=mongodb+srv://your-production-connection-string
```

```bash
cd app_api
npm install
npm start
```

The API starts on port `3000`.

### Front end

```bash
cd app_admin
npm install
npm start
```

Then open [http://localhost:4200](http://localhost:4200). The front end expects the API to be running; check `src/environments/` if you need to point it at a different API URL.

### Tests

```bash
cd app_admin
npm test
```

## Project status

ParaStudy is live and in use at [parastudy.us](https://parastudy.us). It's a personal project built by a working paramedic, so the medication content reflects real study needs — but always verify dosing against your local protocols and medical direction. ParaStudy is a study aid, not a clinical reference.

## Author

Built by [Daulton Truett](https://github.com/DaultonTruett) — software engineer and paramedic in Dayton, Ohio.
