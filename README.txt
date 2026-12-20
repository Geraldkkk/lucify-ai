# Lucify AI Football Predictor v1

## What this version does
- Installable Progressive Web App for Android.
- Manual team, league and expected-goals input.
- Poisson-based estimates for 1X2, Over 2.5 and BTTS.
- Optional manual BetPawa decimal odds comparison.
- Paper stake illustration at 1% of the entered bankroll when model edge is at least 3 percentage points.
- Saves analyses locally on the device and exports history as CSV.
- App shell can open offline after first successful load.

## Important limitations
This starter does NOT automatically fetch fixtures, results, team statistics, injuries, lineups or BetPawa odds. Expected goals and odds must be researched and entered manually. It does not place bets or connect to any betting account. Predictions are estimates, not guarantees.

## Publish it so Android can install it
The app must be hosted at an HTTPS address. One straightforward route is GitHub Pages:
1. Create or sign in to a GitHub account.
2. Create a new public repository named `lucify-ai`.
3. Upload every file and folder from this ZIP (index.html, manifest.json, sw.js, icons/).
4. In the repository open Settings -> Pages.
5. Under Build and deployment, choose Deploy from a branch; select `main` and `/ (root)`, then Save.
6. Wait for GitHub Pages to publish the site. The URL is usually `https://YOUR-USERNAME.github.io/lucify-ai/`.
7. Open that HTTPS URL in Chrome on your Android phone.
8. Tap Chrome's three-dot menu -> Install app (or Add to Home screen) -> Install.

Do not upload private API keys into this public repository. For automatic data in a later version, use a secure backend service to keep API keys private.
