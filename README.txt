Ferot — Installable App Package (Step 1 done)
============================================

WHAT IS INSIDE
- index.html            Full Ferot website + mobile app version, with install support added
- manifest.webmanifest  App name, icon, colours and shortcuts (Book Pickup, Rate Card)
- sw.js                 Service worker: offline support after first load
- icons/                App icons (192, 512, maskable, Apple touch icon)

HOW INSTALL WORKS
- Android / PC Chrome or Edge: after the site is online on HTTPS (Step 2, GitHub Pages),
  visitors see an "Install Ferot" banner and can install it like a real app.
- iPhone Safari: visitors see instructions — Share > Add to Home Screen.
- After installing, Ferot opens full-screen with its own icon, and works offline
  for viewing rates and the calculator.

IMPORTANT
- Install does NOT work by opening index.html as a local file (file://).
  It needs Step 2: putting this folder online on free HTTPS hosting.
- Rates are still sample/pilot until the Rangpur price survey.
- Bookings still save on the user's device only until Step 3 (Firebase).
