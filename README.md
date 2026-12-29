# Smart Attendance

A React and TypeScript campus portal prototype combining attendance workflows with student, faculty, and administration views. The source includes QR code generation and scanning components, assessment and assignment screens, reports, and an optional Gemini-backed quiz generation endpoint.

## Stack

- React 19, TypeScript, Vite
- Express and `tsx` for the local server
- `qrcode` for QR code features
- Google GenAI SDK for the optional AI quiz endpoint

## Requirements

- Node.js 20 or newer
- npm
- A Gemini API key only if you use the AI quiz generation feature

## Run locally

```bash
npm install
npm run dev
```

The development command starts the server defined in `server.ts`. Set `GEMINI_API_KEY` in a local `.env` file to enable the Gemini integration; never commit the key. Build the client and server with `npm run build`, then run the bundled server using `npm start`. Run the TypeScript check with `npm run lint`.

## Project layout

- `src/components/` — role-oriented dashboards, reports, QR and assessment UI
- `src/context/` — application state and authentication context
- `src/server/` — server-side data and Gemini integration
- `server.ts` — Express entry point

This repository is a project prototype. Review the implementation and configure production-grade persistence, authentication, and deployment settings before using it with real student records.
