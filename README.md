# South Indian Pantry & Grocery Tracker

A mobile-first, installable Progressive Web App (PWA) for managing a reusable South Indian household grocery template with an in-store **Shopping Mode**.

## Features
- **Reset to Available**: Set all 9 categories back to Available with one tap (`↺ Reset`).
- **Pantry Selector**: Tap needed items (or `+ Select All` per category) and adjust quantities (`250 g`, `500 g`, `1 kg`, `5 kg`).
- **In-Store Shopping Mode**: Check off items as **Purchased**, keep the screen awake while shopping, and tap **Finish Shopping** to restock bought items back to Available.
- **Offline Support**: Uses a Service Worker (`sw.js`) and `localStorage` so it works inside supermarkets with no signal.
