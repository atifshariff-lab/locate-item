# locate-item
Lost Items Tracker

Never forget where you kept your belongings. Lost Items Tracker is a simple, single-file web app that lets you save items along with their location (and an optional photo of the spot), then find them later by typing or just asking out loud: "Where is my wallet?"

No installation, no backend, no dependencies. Everything runs in your browser.

✨ Features
Add items with a name, a location, and an optional photo of where you kept it
Photo capture or upload, using the camera directly on mobile devices
Automatic image compression: photos are resized (max 900px) and saved as JPEG to keep storage small
Voice search: speak a question like "Where is my keys?" and the app finds the item and reads the answer aloud
Text search: filter your saved items by name or location as you type
Edit an item's location when you move it
Delete items you no longer need to track
Persistent storage: your data stays saved in the browser between visits
Responsive design that works on desktop and mobile
🚀 Getting Started
Clone the repository:
bash
git clone https://github.com/atifshariff-lab/locate-item.git
cd locate-item:
Open index.html in your browser.

That's it. For voice search, see the note on microphone access below.

Optional: run a local server

Browsers are stricter about microphone access on file:// pages, so if voice search doesn't work when opening the file directly, serve it locally:

bash
# Python 3
python -m http.server 8000

Then visit http://localhost:8000.

📖 How to Use
Save an item
Enter the item name (e.g. Wallet) and its location (e.g. Bedroom drawer).
Optionally upload or take a photo of the place.
Click Save Item.
Find an item by voice
Click 🎤 Speak to Find My Item and allow microphone access when prompted.
Say something like "Where is my wallet?"
The app shows the matching item and speaks the location back to you.
Find an item by text

Type in the search box under My Saved Items. Results filter by both name and location.

Edit or delete

Use the Edit button to update an item's location, or Delete to remove it.

🛠️ Tech Stack
HTML, CSS, and vanilla JavaScript (single file)
Web Speech API for speech recognition and text-to-speech
localStorage for data persistence
Canvas API for client-side image compression
🌐 Browser Support
Feature	Support
Core app (add, search, edit, delete)	All modern browsers
Voice search	Google Chrome and other Chromium-based browsers
Spoken responses	Browsers that support speechSynthesis

Voice recognition is set to English (India), en-IN. You can change this in the startVoiceSearch() and speak() functions in index.html.

⚠️ Limitations
Data is stored per browser and device. Clearing your browser data erases your items, and items don't sync across devices.
Storage is limited (typically around 5 MB for localStorage). Photos are compressed, but many photos can still fill it up. The app will warn you when storage is full.
Voice search requires an internet connection in Chrome, since speech recognition is processed by the browser vendor's service.
Editing currently supports changing an item's location only.
🗂️ Project Structure
.
├── index.html   # The entire app (markup, styles, and logic)
└── README.md
🤝 Contributing

Contributions, issues, and feature requests are welcome. Some ideas:

Edit item names and photos
Export / import data as JSON for backups
Categories or tags for items
Dark mode
Support for more languages in voice search
