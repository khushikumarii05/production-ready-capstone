# Production-Ready Internship Portal

A responsive, accessible full-stack internship portal built with semantic HTML, CSS, vanilla JavaScript, Node.js, Express, and SQLite.

## Capstone deliverables

- Responsive internship discovery experience for mobile, tablet, and desktop
- Search and domain filtering with visible result, empty, loading, and retry states
- Accessible form labels, inline validation messages, keyboard-friendly controls, and status announcements
- Server-side validation and consistent JSON response/error structure
- SQLite persistence using parameterized statements
- Helmet security headers, restrictive Content Security Policy, and rate limiting
- Health-check endpoint, automated API tests, test report, and security checklist
- Deployment instructions and a production-readiness checklist

## Requirements

- Node.js 20 or later
- npm 10 or later

## Run locally

```bash
npm install
npm run check
npm test
npm start
```

Open `http://localhost:3000`.

The SQLite database is created in `data/`. For production, mount persistent storage at that path.

## Environment variables

| Variable | Purpose | Default |
|---|---|---|
| `PORT` | HTTP port | `3000` |
| `NODE_ENV` | Runtime mode | `development` |
| `DB_PATH` | SQLite database path | `data/applications.sqlite` |
| `RATE_LIMIT_WINDOW_MS` | API rate-limit window | package default |
| `RATE_LIMIT_MAX` | General API requests per window | package default |

Never commit `.env`, credentials, production database files, or personal applicant data.

## API overview

| Method | Route | Purpose |
|---|---|---|
| `GET` | `/api/health` | Liveness and database health |
| `GET` | `/api/internships` | List internships |
| `GET` | `/api/internships?domain=Technology` | Filter by domain |
| `GET` | `/api/internships?search=design` | Search listings |
| `GET` | `/api/internships/:id` | Internship details |
| `POST` | `/api/applications` | Validate and save an application |

Example application payload:

```json
{
  "internshipId": 1,
  "fullName": "Aarav Student",
  "email": "aarav@example.com",
  "phone": "+91 9876543210",
  "education": "B.Tech Computer Science",
  "coverNote": "I am interested in learning through practical product work."
}
```

## Deployment

This project needs a Node.js host; GitHub Pages alone cannot run its Express API.

1. Push this repository to GitHub.
2. Create a Node.js web service on a hosting provider that supports persistent disks.
3. Set the build command to `npm install`.
4. Set the start command to `npm start`.
5. Set `NODE_ENV=production`.
6. Attach persistent storage and set `DB_PATH` to a writable path on that disk.
7. Configure HTTPS and a production domain.
8. Open `/api/health` and submit a test application before sharing the live URL.

Do not use ephemeral filesystem storage for applicant records. Configure backups, log retention, and a privacy notice before accepting real applications.

## Quality checks

```bash
npm run check
npm test
```

See:
- `docs/TEST-REPORT.md`
- `docs/SECURITY-CHECKLIST.md`
- `docs/DEPLOYMENT-CHECKLIST.md`

## Repository structure

```text
production-ready-capstone/
├── src/                 # Express app, database, validation, server
├── public/              # Browser UI and styles
├── data/                # Fictional seed data (no real applicant data)
├── tests/               # API integration tests
├── docs/                # Test, security, and deployment evidence
├── .gitignore
├── package.json
└── README.md
```

## License

Educational internship capstone project. Add an explicit license before reuse or redistribution.
