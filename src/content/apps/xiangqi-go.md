---
# draft    → pages exist for App Review but are hidden (not listed, noindex, not in sitemap)
# upcoming → shown on the homepage as "Coming soon"
# live     → fully listed. `npm run sync-app -- xiangqi-go` sets this once the app is on the App Store.
status: upcoming
name: "Xiangqi Go"
shortName: "Xiangqi Go"
tagline: "Chinese chess, online and offline"
summary: "Play Xiangqi, the classic game of Chinese chess, on your own or online against other players. No account needed."
appStoreId: "6847349920"
category: "Puzzles"          # Coloring | Puzzles | Learning | Creativity | Wallpapers | Utilities | Apple Watch
accent: "#B91C1C"
# icon and screenshots are filled in by sync-app once live; or add your own:
# icon: /images/apps/xiangqi-go/icon.png
screenshots: []
platforms: [iPhone, iPad]
price: "Free"
order: 23
featured: false

# Privacy — keys from src/lib/privacy.ts. Check these match what the app ships!
sdks: [admob, supabase]            # admob | meta-audience | firebase | supabase | revenuecat — [] for none
permissions: []          # camera | photos | photos-add | health | notifications
kids: false              # true adds child-directed (COPPA) wording
privacyNotes: "Online play is anonymous: there is no account or sign-up, and no personal data is stored. Game moves are sent to the game server only to sync the match while you play."

faq: []
---
Xiangqi Go brings Chinese chess to your iPhone and iPad.

### How it works

- Play on your own, or online against other players
- Online play is anonymous: no account or sign-up
- Your personal data is never stored
