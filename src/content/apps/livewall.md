---
# draft    → pages exist for App Review but are hidden (not listed, noindex, not in sitemap)
# upcoming → shown on the homepage as "Coming soon"
# live     → fully listed. `npm run sync-app -- livewall` sets this once the app is on the App Store.
status: upcoming
name: "LiveWall"
shortName: "LiveWall"
tagline: "Live wallpaper maker"
summary: "Make your own live wallpapers and save them to your photo library, ready to set on your Lock Screen."
appStoreId: "6842210512"
category: "Creativity"          # Coloring | Puzzles | Learning | Creativity | Wallpapers | Utilities | Apple Watch
accent: "#4338CA"
# icon and screenshots are filled in by sync-app once live; or add your own:
# icon: /images/apps/livewall/icon.png
screenshots: []
platforms: [iPhone, iPad]
price: "Free"
order: 22
featured: false

# Privacy — keys from src/lib/privacy.ts. Check these match what the app ships!
sdks: []
permissions: [photos-add]
kids: false
# privacyNotes: "Anything specific about this app's data."

faq: []
---

LiveWall lets you create your own live wallpapers for your iPhone.

### How it works

- Make a live wallpaper in a few taps
- Save it to your photo library
- Set it as your Lock Screen wallpaper
