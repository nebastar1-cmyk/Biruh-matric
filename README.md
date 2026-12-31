# Biruh ESSLCE - Starter Prototype

This is the first functional prototype for Biruh ESSLCE.

## What works
- Responsive dashboard
- Grade 12 Natural Science subject selection
- Topic navigation
- Sample multiple-choice practice questions
- Answer checking and explanations
- Five-question mini mock exam with timer
- Local progress tracking using browser storage
- Basic offline caching when hosted over HTTPS
- Installable PWA support where the browser supports it

## Important limitations
- The questions are demonstration content, not official ESSLCE past papers.
- No real user accounts or cloud database yet.
- Progress is stored locally on the current browser/device.
- Offline caching requires hosting over HTTPS or localhost.
- No teacher/admin dashboard or AI tutor yet.

## Run it
Upload these files to a static HTTPS host, such as GitHub Pages, or use a local development server.
Open `index.html` in a browser for a basic preview. Service-worker offline features require HTTPS or localhost.

## Next development milestone
1. Verify current official curriculum and EAES examination blueprint.
2. Set up a GitHub repository.
3. Deploy this prototype to a test URL.
4. Test on Android Chrome.
5. Add Supabase authentication and database only after the core screens are validated.

## Project principle
Do not add textbook or past-paper content unless its source and reuse permissions are verified.
