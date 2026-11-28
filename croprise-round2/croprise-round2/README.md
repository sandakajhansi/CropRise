# CropRise – Farmer Voice Assistant

A small, no-secret-keys web prototype for a voice-first farmer produce listing experience.

## Features
- Telugu (te-IN) and Indian English (en-IN) speech input where supported by the browser.
- Manual entry fallback for crop name, quantity, and village/district.
- Add and view demo produce listings.
- Sample buyer categories, clearly marked as demo profiles.
- Responsive layout for mobile and desktop.

## Run locally
Open `index.html` in a modern browser. For microphone support, use a browser/context that supports the Web Speech API and grants microphone permission. HTTPS or localhost may be required by the browser.

## Run with Docker
```bash
docker build -t croprise .
docker run --rm -p 8080:80 croprise
```
Then open http://localhost:8080

## Important prototype limitations
- Listings are stored only in the current page session and are not sent to a server.
- Buyer profiles are sample data, not real or verified buyers.
- No authentication, payments, live market prices, or backend database are included.
