# Shifa-Connect

The day of a medical practice in Algeria: appointments, records and prescriptions, in French and Arabic.

<img src=".github/assets/poster.svg" width="100%" alt="Shifa-Connect. The day of a medical practice in Algeria: appointments, records and prescriptions, in French and Arabic. Open the day and pick a patient. Write the consultation in the record. Print the prescription as a PDF.">

## How it works

1. Open the day and pick a patient.
2. Write the consultation in the record.
3. Print the prescription as a PDF.

## What is inside

- Agenda, patients, consultations, prescriptions
- Figures of the day and settings
- Log of who opened or changed what

## Good to know

A portfolio project. Do not store real patient data in it.

## Run it

```bash
npm install
echo DATABASE_URL="file:./dev.db" > .env
npx prisma db push
npm run db:seed
npm run dev        # http://localhost:3000
```

These commands come from the project files. They have not been tested again for this page.

## Built with

Next.js, Prisma, SQLite, Vitest, Playwright.

---

Made by [Selma Haci](https://github.com/selmahacii).
