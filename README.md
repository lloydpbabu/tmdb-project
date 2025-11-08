# TMDB Movie Database Browser

A modern, responsive movie database browser built with Next.js, TypeScript, and Tailwind CSS. Browse popular movies, search the entire TMDB database, and explore detailed information about your favorite films.

![Next.js](https://img.shields.io/badge/Next.js-12-black)
![TypeScript](https://img.shields.io/badge/TypeScript-5-blue)
![Tailwind CSS](https://img.shields.io/badge/Tailwind-3-38bdf8)

## Features

### 🎬 Core Functionality

- **Popular Movies Display** - Browse trending and popular movies from The Movie Database (TMDB)
- **Real-time Search** - Search through millions of movies with debounced input (300ms delay) for optimal performance
- **Detailed Movie Pages** - Individual pages for each movie with comprehensive information including:
  - Movie title, overview, and rating
  - Release year and runtime
  - Budget and revenue information
  - High-quality poster and backdrop images
- **Cast & Crew Information** - View actors with their character names and directors for each movie
- **Image Download** - Download movie posters and backdrop images directly

### 🚀 Performance Features

- **Infinite Scroll Pagination** - Automatically loads more movies as you scroll down the page
- **Static Site Generation (SSG)** - Movie detail pages are pre-rendered for optimal performance
- **Incremental Static Regeneration (ISR)** - Pages are revalidated every 24 hours to keep content fresh
- **Optimized Images** - Next.js Image component with blur placeholders for smooth loading
- **Debounced Search** - Prevents excessive API calls while typing

### 🎨 User Interface

- **Responsive Design** - Mobile-first design that works seamlessly on all devices
- **Dark Theme** - Modern dark color scheme with cyan and amber accents
- **Sticky Navigation** - Header remains visible while scrolling
- **Hero Banner** - Eye-catching featured movie display on homepage
- **Grid Layout** - Auto-fill responsive grid for movie cards
- **Loading States** - Animated spinner for better user feedback
- **Breadcrumb Navigation** - Easy navigation back to homepage

### 🛠️ Technical Highlights

- **TypeScript** - Fully typed codebase for better development experience
- **React Query** - Efficient data fetching with automatic cache management
- **Next.js API Routes** - Custom API proxy for TMDB integration
- **Tailwind CSS** - Utility-first CSS framework with custom configuration
- **Vercel Analytics** - Integrated analytics for monitoring performance
- **Environment Variables** - Secure API key management

## Tech Stack

- **Framework**: Next.js 12
- **Language**: TypeScript
- **Styling**: Tailwind CSS 3
- **Data Fetching**: React Query (@tanstack/react-query)
- **API**: The Movie Database (TMDB) API v3
- **Analytics**: Vercel Analytics
- **Font**: Raleway (Google Fonts)

## Getting Started

### Prerequisites

- Node.js 14.x or higher
- npm or yarn
- TMDB API Key ([Get one here](https://www.themoviedb.org/settings/api))

### Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd tmdb-project
```

2. Install dependencies:
```bash
npm install
# or
yarn install
```

3. Create a `.env.local` file in the root directory and add your TMDB API key:
```
API_KEY=your_tmdb_api_key_here
```

4. Run the development server:
```bash
npm run dev
# or
yarn dev
```

5. Open [http://localhost:3000](http://localhost:3000) with your browser to see the application.

## Project Structure

```
tmdb-project/
├── api/                    # API fetch functions and React Query hooks
│   └── types.ts           # TypeScript type definitions
├── components/            # Reusable UI components
│   ├── Breadcrumb/       # Navigation breadcrumb
│   ├── Card/             # Movie/actor cards
│   ├── Grid/             # Responsive grid layout
│   ├── Header/           # Navigation header
│   ├── Hero/             # Featured movie banner
│   ├── MovieInfo/        # Movie details component
│   ├── Pill/             # Data badge component
│   ├── SearchInput/      # Debounced search input
│   ├── Spinner/          # Loading indicator
│   └── Thumb/            # Image component wrapper
├── pages/                # Next.js pages and routing
│   ├── api/              # API routes
│   │   └── movies.ts     # TMDB API proxy
│   ├── [id].tsx          # Dynamic movie detail pages
│   ├── _app.tsx          # App wrapper
│   ├── _document.tsx     # HTML document structure
│   └── index.tsx         # Homepage
├── public/               # Static assets
│   └── tmdb-logo.svg     # TMDB branding
├── styles/               # Global CSS
├── config.ts            # TMDB API configuration
├── helpers.ts           # Utility functions
└── tailwind.config.js   # Tailwind configuration
```

## Key Components

### Homepage (`pages/index.tsx`)
- Displays popular movies in an infinite scrolling grid
- Integrates search functionality
- Hero banner with featured movie

### Movie Details (`pages/[id].tsx`)
- Shows comprehensive movie information
- Displays cast and crew
- Download options for images
- Uses SSG with ISR for optimal performance

### API Route (`pages/api/movies.ts`)
- Proxies requests to TMDB API
- Handles both search and popular movie queries
- Supports pagination

## API Integration

The application uses The Movie Database (TMDB) API v3 with the following endpoints:

- `GET /movie/popular` - Fetch popular movies
- `GET /search/movie` - Search for movies
- `GET /movie/{id}` - Get movie details
- `GET /movie/{id}/credits` - Get cast and crew information

Image URLs are constructed using TMDB's CDN with optimized sizes:
- Backdrop images: w1280
- Poster images: w780

## Utility Functions

### `calcTime(time: number)` - `helpers.ts`
Converts runtime in minutes to formatted string (e.g., "2h 30m")

### `convertMoney(money: number)` - `helpers.ts`
Formats numbers as USD currency (e.g., "$100,000,000")

## Customization

### Tailwind Configuration
Custom utilities and theme extensions can be modified in `tailwind.config.js`:
- Custom grid templates
- Color schemes
- Font families
- Spacing utilities

### TMDB Configuration
API endpoints and image sizes are configured in `config.ts`.

## Build and Deploy

### Build for Production
```bash
npm run build
# or
yarn build
```

### Start Production Server
```bash
npm start
# or
yarn start
```

### Deploy on Vercel

The easiest way to deploy this Next.js app is to use the [Vercel Platform](https://vercel.com/new?utm_medium=default-template&filter=next.js&utm_source=create-next-app&utm_campaign=create-next-app-readme).

1. Push your code to GitHub
2. Import the repository in Vercel
3. Add your `API_KEY` environment variable in Vercel project settings
4. Deploy!

Check out the [Next.js deployment documentation](https://nextjs.org/docs/deployment) for more details.

## Learn More

To learn more about the technologies used in this project:

- [Next.js Documentation](https://nextjs.org/docs) - Learn about Next.js features and API
- [TypeScript Documentation](https://www.typescriptlang.org/docs/) - Learn TypeScript
- [Tailwind CSS Documentation](https://tailwindcss.com/docs) - Learn Tailwind CSS
- [React Query Documentation](https://tanstack.com/query/latest) - Learn React Query
- [TMDB API Documentation](https://developers.themoviedb.org/3) - Learn about the TMDB API

## License

This project uses The Movie Database (TMDB) API but is not endorsed or certified by TMDB.

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.
