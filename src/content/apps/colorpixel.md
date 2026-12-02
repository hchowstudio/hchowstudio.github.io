---
# draft    → pages exist for App Review but are hidden (not listed, noindex, not in sitemap)
# upcoming → shown on the homepage as "Coming soon"
# live     → fully listed. `npm run sync-app -- colorpixel` sets this once the app is on the App Store.
status: upcoming
name: "ColorPixel"
shortName: "ColorPixel"
tagline: "Pixel art color by number"
summary: "Relax and color pixel art by number: tap each numbered pixel to fill in the picture, one color at a time."
appStoreId: "6841804563"
category: "Coloring"          # Coloring | Puzzles | Learning | Creativity | Wallpapers | Utilities | Apple Watch
accent: "#DB2777"
# icon and screenshots are filled in by sync-app once live; or add your own:
# icon: /images/apps/colorpixel/icon.png
screenshots: []
platforms: [iPhone, iPad]
price: "Free"
order: 21
featured: false

# Privacy — keys from src/lib/privacy.ts. Check these match what the app ships!
sdks: [admob]
permissions: [photos-add]
kids: false
# privacyNotes: "Anything specific about this app's data."

faq: []
---

ColorPixel is a relaxing pixel art game: color each picture by number until it comes to life.

### How it works

- Pick a picture and a color from the palette
- Tap the pixels with that color's number to fill them in
- Save your finished artwork to your photo library
