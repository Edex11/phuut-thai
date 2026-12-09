# Phûut: learn to speak Thai

A mobile-first Thai course that runs in the browser and installs on iPhone like an app.

- 16 programs, 48 lessons, 192 words: greetings, numbers, food, travel, daily life, shopping, time, family, health, the Thai alphabet, hotels, colours & clothes, temples & culture, weather, Thai massage and making friends
- Spoken audio for every word, with a slow mode
- Quizzes, listening, matching pairs and sentence building
- Flashcards you swipe, and a review queue for words you keep missing
- Tone chart, consonant classes, word order and emergency numbers
- Streaks, XP, daily goal, mastery per program and achievements
- Works offline after the first visit

## Install on iPhone

1. Open the site in Safari.
2. Tap Share, then **Add to Home Screen**.
3. Open Phûut from its icon. It runs full screen and keeps working without a connection.

For clear Thai audio, download the Thai voice: Settings › Accessibility › Spoken Content › Voices › Thai › Kanya.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The whole app: lessons, data, styles and illustrations |
| `manifest.webmanifest` | Name, icon and full-screen settings for Add to Home Screen |
| `sw.js` | Offline cache. Bump `VERSION` after changing `index.html` |
| `icons/` | App icons, 180, 192 and 512 px |

Progress is stored on the device, in the browser's local storage.

## Hosting

Any static host works. On GitHub: Settings › Pages › Deploy from a branch › `main` / root.
