---
# draft    → pages exist for App Review but are hidden (not listed, noindex, not in sitemap)
# upcoming → shown on the homepage as "Coming soon"
# live     → fully listed. `npm run sync-app -- fuse-beads` sets this once the app is on the App Store.
status: upcoming
name: "Fuse Beads: Iron & Pixel Art"
shortName: "Fuse Beads"
tagline: "Iron bead pixel art"
summary: "Make pixel art with fuse beads: place the beads, then iron them to finish your design."
appStoreId: "6854013313"
category: "Creativity"          # Coloring | Puzzles | Learning | Creativity | Wallpapers | Utilities | Apple Watch
accent: "#0F766E"
# icon and screenshots are filled in by sync-app once live; or add your own:
# icon: /images/apps/fuse-beads/icon.png
screenshots: []
platforms: [iPhone, iPad]
price: "Free"
order: 26
featured: false

# Privacy — keys from src/lib/privacy.ts. Check these match what the app ships!
sdks: [admob, supabase-pictures]            # admob | meta-audience | firebase | supabase | revenuecat — [] for none
permissions: [camera-pattern, photos-pattern, photos-add-design, notifications]          # camera | photos | photos-add | health | notifications
kids: false              # true adds child-directed (COPPA) wording
privacyNotes: "Purchases are handled by Apple, and we never see your payment details."

faq: []
---
Fuse Beads brings the craft of iron beads to your iPhone and iPad.

Place colorful beads to build a pixel art design, then iron them together to finish it.
