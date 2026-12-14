# LED Scroller

A Next.js web dashboard and REST API for remotely updating and serving messages to an LED scrolling display.

Live demo: [led-scroller-three.vercel.app](https://led-scroller-three.vercel.app)

## Features

- **Remote Message Control** — Web UI to update the active scrolling message (up to 100 characters) with instant feedback.
- **Plain-Text Device Endpoint** — `GET /api/text` serves the stored message as `text/plain` for microcontrollers/LED matrices using `Authorization: Bearer <MESSAGE_TOKEN>`.
- **Session-Protected Dashboard** — Cookie-based authentication via `/login` protecting the control interface.
- **Persistent Storage** — Stores and upserts the active message in MongoDB using Mongoose.

## Tech Stack

- **Framework**: Next.js 15 (App Router) & React 19
- **Language**: TypeScript
- **Styling & UI**: Tailwind CSS, Radix UI, Lucide React, Sonner
- **Database**: MongoDB with Mongoose

## Getting Started

### Prerequisites

- Node.js 18+
- MongoDB connection string (`MONGODB_URI`)

### Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/Magneto008/led-scroller-nextjs.git
   cd led-scroller-nextjs
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Configure environment variables in `.env.local`:
   ```env
   MONGODB_URI=mongodb+srv://...
   MESSAGE_TOKEN=your-secret-token
   ```

4. Start the development server:
   ```bash
   npm run dev
   ```

Open [http://localhost:3000](http://localhost:3000) in your browser.

## API Reference

| Endpoint | Method | Auth | Description |
| --- | --- | --- | --- |
| `/api/login` | `POST` | Credentials | Sets an `HttpOnly` session cookie |
| `/api/text` | `GET` | Cookie or `Bearer <MESSAGE_TOKEN>` | Returns the current message as `text/plain` |
| `/api/text` | `POST` | — | Updates the stored message (truncated to 100 chars) |

## Scripts

```bash
npm run dev     # Start development server
npm run build   # Build for production
npm run start   # Start production server
npm run lint    # Run ESLint
```
