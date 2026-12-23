---
# draft    → pages exist for App Review but are hidden (not listed, noindex, not in sitemap)
# upcoming → shown on the homepage as "Coming soon"
# live     → fully listed. `npm run sync-app -- comfy-place` sets this once the app is on the App Store.
status: upcoming
name: "Comfy Place"
shortName: "Comfy Place"
tagline: "Cozy sticker decorating"
summary: "A cozy sticker decorating app: place stickers and make each scene your own."
appStoreId: "6851406517"
category: "Creativity"          # Coloring | Puzzles | Learning | Creativity | Wallpapers | Utilities | Apple Watch
accent: "#BE185D"
# icon and screenshots are filled in by sync-app once live; or add your own:
# icon: /images/apps/comfy-place/icon.png
screenshots: []
platforms: [iPhone, iPad]
price: "Free"
order: 25
featured: false

# Privacy — keys from src/lib/privacy.ts. Check these match what the app ships!
sdks: [admob]            # admob | meta-audience | firebase | supabase | revenuecat — [] for none
permissions: []          # camera | photos | photos-add | health | notifications
kids: false              # true adds child-directed (COPPA) wording
privacyNotes: "Purchases are handled by Apple, and we never see your payment details."

faq: []
---
Comfy Place is a cozy sticker decorating app for iPhone and iPad.

Choose stickers, place them where you like, and decorate each scene your way.
