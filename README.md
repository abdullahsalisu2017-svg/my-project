# Nigeria Crime Reporting Platform

A full-stack crime reporting and case-tracking MVP for Nigeria, with Kano as the initial pilot state.

## Scope

- Public crime reports with a generated reference number
- Anonymous or identified reporting
- Status tracking
- Staff authentication and role-based access
- Nigerian state and Kano local-government routing
- Evidence metadata and staff audit logs
- Kano and national dashboard views

> This is an application prototype. It does not replace emergency services or officially represent a Nigerian government agency.

## Stack

- Next.js 14+ / React
- TypeScript
- Prisma ORM
- PostgreSQL
- NextAuth-compatible credentials or OAuth extension
- Tailwind CSS

## Core data model

- `User`: agency staff, role, jurisdiction
- `Report`: report number, category, description, location, state, LGA, status
- `ReportUpdate`: status history and responsible staff member
- `Evidence`: uploaded files or external evidence references
- `AuditLog`: security-sensitive actions

## Local development

```bash
cp .env.example .env
npm install
npm run db:generate
npm run db:push
npm run dev
```

Open `http://localhost:3000`.

## Environment variables

```env
DATABASE_URL="postgresql://user:password@localhost:5432/crime_reporting"
AUTH_SECRET="replace-with-a-long-random-secret"
NEXT_PUBLIC_APP_NAME="Nigeria Crime Reporting Platform"
```

## Safety and governance

- Do not publish this publicly before legal, privacy, and security review.
- Urgent danger should be reported through Nigeria's official emergency channels.
- Limit evidence access to authorized staff.
- Encrypt data in transit and at rest.
- Define retention and deletion policies before production use.
- Add NIN/identity collection only after a formal legal and privacy assessment.
- Do not claim nationwide coverage unless participating agencies supply and maintain data.
