# ✈️ Travelcito

A travel assistant to organize what you need to pack. Create multiple packing lists by trip type, with predefined categories and item tracking.

## Purpose

Simplify trip preparation with reusable, categorized packing lists — available offline and persisted between sessions.

## Tech Stack

- **React 19** 
- **TypeScript 5.6**
- **Vite 6** 
- **Tailwind CSS v4**
- **React Router DOM v7** 
- **lucide-react** 

## Features

- Trip type selection: Backpacker or Luggage
- Up to 5 lists per type, with a custom name
- Predefined categories (clothing, documents, toiletries, etc.)
- Add and remove items per category
- Mark items as packed with a progress bar
- Auto dark mode (detects system preference)
- Persistence via `localStorage`

## Getting Started

```bash
# Install dependencies
npm install

# Dev server
npm run dev

# Production build
npm run build
```

Requires Node.js 18+.
