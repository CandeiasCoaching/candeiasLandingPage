# Stef Landing Page

A modern landing page built with **Next.js 15**, **TypeScript**, and **Tailwind CSS**.

## Features

- ⚡ **Fast Performance** - Optimized with Next.js
- 🎨 **Beautiful Design** - Built with Tailwind CSS
- 📱 **Fully Responsive** - Mobile-first approach
- 🔒 **TypeScript** - Type-safe development

## Getting Started

The header and expanded footer include a localized **Book Intake** link to
[Calendly](https://calendly.com/candeiascoaching/intake?utm_source=website).
The Plans **Book Free Consultation** button opens the same booking link.
Booking opens in a new tab with website attribution; no Calendly widget is loaded
on the homepage. The former First Block PDF section is no longer displayed.

### Prerequisites

- Node.js 18+ 
- npm or yarn

### Installation

1. Install dependencies:

```bash
npm install
```

### Development

Run the development server:

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser to see the result.

### Build

Build for production:

```bash
npm run build
```

### Production

Start the production server:

```bash
npm start
```

## Project Structure

```
src/
├── app/              # Next.js app directory
│   ├── page.tsx      # Home page
│   ├── layout.tsx    # Root layout
│   └── globals.css   # Global styles
├── components/       # React components
└── public/          # Static assets
```

## Technologies

- [Next.js](https://nextjs.org/) - React framework
- [TypeScript](https://www.typescriptlang.org/) - Type safety
- [Tailwind CSS](https://tailwindcss.com/) - Utility-first CSS
- [ESLint](https://eslint.org/) - Code linting

## License

MIT
