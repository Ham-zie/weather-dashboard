# Weather Dashboard

## 🔖 Project Title & Description

**Project Title:** Weather Dashboard

**Description:**  
The Weather Dashboard is a web-based application designed to provide users with real-time weather information, hourly and 7-day forecasts, radar maps, and personalized location lists. It targets everyday users, travelers, and meteorology enthusiasts who need quick and accurate weather insights.  

**Why it matters:**  
Accurate weather information helps users plan daily activities, travel, and stay safe during severe weather events. A responsive, accessible, and intuitive dashboard makes this information readily available to everyone.

---

## 🛠️ Tech Stack

**Frontend**  
- Language: TypeScript  
- Framework: React (Vite) or Next.js  
- UI: Tailwind CSS + Headless UI  
- Charts/Maps: Recharts for charts, Mapbox GL or Leaflet for interactive maps  
- State Management: React Query + Zustand or Redux Toolkit  

**Backend**  
- Language: Node.js (TypeScript)  
- Framework: Fastify or Express  
- API: REST endpoints, optionally GraphQL  
- Hosting: Vercel (frontend) + serverless functions or Render/Railway for backend  

**Database / Storage**  
- Database: PostgreSQL via Supabase  
- Cache: Redis for weather data caching  
- File storage: Supabase Storage or S3 for user-uploaded assets  

**Weather & Maps APIs**  
- Weather data: OpenWeatherMap, Weatherbit, or Visual Crossing  
- Maps: Mapbox or OpenStreetMap tiles  

**Testing & CI**  
- Unit & Integration: Jest + React Testing Library  
- E2E: Playwright  
- CI/CD: GitHub Actions  

**Dev Tooling**  
- ESLint + Prettier for linting & formatting  
- TypeScript strict mode  
- Dependabot for dependency updates  
- Optional Docker setup for local development  

---

## 🧠 AI Integration Strategy

**Code Generation:**  
- Use AI agents like Cursor or CodeRabbit in the IDE to scaffold React components, pages, API client functions, and route handlers.  
- Generate TypeScript types from API responses or OpenAPI specs.  
- Auto-generate reusable utility functions and state hooks.  

**Testing:**  
- AI will scaffold Jest + React Testing Library unit tests and integration tests.  
- Generate Playwright scripts for critical user flows (searching locations, adding favorites, verifying map interactions).  
- Produce mock data and fixtures from real API responses for testing.  

**Documentation:**  
- Maintain inline docstrings and comments automatically with AI suggestions.  
- Generate and update README sections based on project changes or new features.  
- Auto-generate code examples and usage notes in Markdown or code snippets.  

**Context-aware Techniques:**  
- Feed API specifications, JSON responses, or OpenAPI files into AI prompts to generate strongly typed clients and helper functions.  
- Provide AI with the current file tree, diff patches, or PR changes to generate contextually accurate code, refactors, or documentation.  
- Use AI to suggest commit messages that summarize changes, highlight test coverage, and maintain a conventional commit style.  

---

**Next Steps:**  
1. Create a public repository on GitHub named `weather-dashboard`.  
2. Push this README.md as the first commit.  
3. Scaffold initial folders and files using the provided project structure.  
4. Integrate AI-assisted workflows for development, testing, and documentation.  