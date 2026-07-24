# Test Project

A full-stack web application built with **Node.js**, **TypeScript**, and **Next.js** (App Router).

## Tech Stack

| Layer | Technology |
|-------|------------|
| Runtime | Node.js (LTS) |
| Language | TypeScript |
| Framework | [Next.js](https://nextjs.org/) |
| UI | React |
| Linting | ESLint |

## Prerequisites

- [Node.js](https://nodejs.org/) v20 or later
- npm (included with Node.js)

## Getting Started

### 1. Clone the repository

```bash
git clone <repository-url>
cd "Test Project"
```

### 2. Install dependencies

```bash
npm install
```

### 3. Set up environment variables

Create a `.env.local` file in the project root:

```bash
cp .env.example .env.local   # if .env.example exists
```

Add your local variables. Client-side variables must use the `NEXT_PUBLIC_` prefix.

### 4. Run the development server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

## Available Scripts

| Command | Description |
|---------|-------------|
| `npm run dev` | Start the development server |
| `npm run build` | Create a production build |
| `npm run start` | Run the production server |
| `npm run lint` | Run ESLint |
| `npx tsc --noEmit` | Type-check without emitting files |

> **Note:** Script availability depends on the Next.js setup in `package.json`. If the project has not been scaffolded yet, run:
>
> ```bash
> npx create-next-app@latest . --typescript --eslint --app --no-src-dir
> ```

## Project Structure

```
Test Project/
├── app/              # Next.js App Router — pages, layouts, API routes
├── components/       # Reusable React components
├── lib/              # Utilities and shared logic
├── types/            # Shared TypeScript types
├── public/           # Static assets
├── cursor.md         # Cursor IDE project guide
└── README.md         # This file
```

## Environment Variables

| Variable | Description | Required |
|----------|-------------|----------|
| *(add as needed)* | | |

Never commit `.env`, `.env.local`, or files containing secrets.

## Contributing

1. Create a feature branch (`git checkout -b feature/my-feature`)
2. Commit your changes with a clear message
3. Push to the branch and open a pull request

### Commit message format

```
feat: add user profile page
fix: resolve login validation error
docs: update README
```

## Documentation

For Cursor IDE setup, AI rules, and development conventions, see [cursor.md](./cursor.md).

## License

ISC
