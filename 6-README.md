# EXVERSE
Static site (GitHub Pages). Payments run in TEST mode, no real money.
- Shared backend: Firebase Firestore + Anonymous Auth (free Spark plan). Paste the web config into firebase-config.js and publish firestore.rules.
- Live payments: need a gateway account owned by an adult plus a small server (create-order, verify). Set PAY_CONFIG.mode to live in index.html afterwards.
