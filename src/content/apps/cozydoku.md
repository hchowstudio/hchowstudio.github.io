---
# draft    → pages exist for App Review but are hidden (not listed, noindex, not in sitemap)
# upcoming → shown on the homepage as "Coming soon"
# live     → fully listed. `npm run sync-app -- cozydoku` sets this once the app is on the App Store.
status: upcoming
name: "Cozydoku: Queens Logic Puzzle"
shortName: "Cozydoku"
tagline: "Queens logic puzzle"
summary: "A cozy logic puzzle: place one queen in every row, column and color region, with no two queens touching."
appStoreId: "6848143547"
category: "Puzzles"          # Coloring | Puzzles | Learning | Creativity | Wallpapers | Utilities | Apple Watch
accent: "#C2410C"
# icon and screenshots are filled in by sync-app once live; or add your own:
# icon: /images/apps/cozydoku/icon.png
screenshots: []
platforms: [iPhone, iPad]
price: "Free"
order: 24
featured: false

# Privacy — keys from src/lib/privacy.ts. Check these match what the app ships!
sdks: [admob]            # admob | meta-audience | firebase | supabase | revenuecat — [] for none
permissions: []          # camera | photos | photos-add | health | notifications
kids: false              # true adds child-directed (COPPA) wording
# privacyNotes: "Anything specific about this app's data."

faq: []
---
Cozydoku is a relaxing logic puzzle for iPhone and iPad.

### How to play

- Place one queen in every row, column and color region
- No two queens can touch, not even diagonally
- Use logic, not guesswork, to solve each board
