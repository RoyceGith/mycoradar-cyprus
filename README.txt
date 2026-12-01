MycoRadar Cyprus V0.5
This is a full Netlify project, not just a static upload. Install Node.js LTS, open terminal in this extracted project directory, run:
  npx netlify-cli@latest login
  npx netlify-cli@latest link
Choose the existing mycoradar-cyprus project. Check the linked project name before deploying:
  npx netlify-cli@latest status
  npx netlify-cli@latest deploy --prod --dir=public --functions=netlify/functions
Alternatively upload project files to a Git repository and connect that repository to your existing Netlify project (publish directory public, functions netlify/functions, no build command). A drag-and-drop of public alone retains the browser map but does NOT install the API. Do not upload the project root as a static website.
After deployment verify /api/outlook and /outlook on the existing domain. API refreshes on request with CDN and warm-instance caching, not a scheduled background job. Provider quotas and Netlify usage limits apply. Public results use only the 127 built-in locations and provisional labels; local habitat scans, imports and personal GPS/saved points remain private. All five species profiles are available in JSON; readable report focuses on Lactarius. A partial response is explicitly labelled by coverage. Seven-day weather suitability uses rolling rain and temperature, omitting soil moisture, and is not directly comparable to current full scores. Scores are experimental. Official forest polygons and historical fruiting validation are not included. Saved locations and habitat storage keys retained; weather cache version changed to add temperature history. Open-Meteo free API is for noncommercial use; review terms and quotas.
