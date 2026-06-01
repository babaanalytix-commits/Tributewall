# ✦ TributeWall

A beautiful live tribute wall for events — weddings, birthdays, memorials, corporate events.

Guests submit a photo + message via iPad, iPhone, or QR code. Messages appear live on a projector display as they arrive.

---

## Two Pages

| Page | URL | Purpose |
|------|-----|---------|
| **Guest Input** | `/guest/index.html` | Guests take/upload photo + write tribute |
| **Display Wall** | `/display/index.html` | Live projector wall — updates in real time |

---

## Quick Start

### 1. Create a Firebase Project

1. Go to [console.firebase.google.com](https://console.firebase.google.com)
2. Create a new project (e.g. `tributewall`)
3. Enable **Realtime Database** → Start in test mode
4. Enable **Storage** → Start in test mode
5. Go to Project Settings → Your apps → Add web app
6. Copy your Firebase config object

### 2. Add Firebase Config

In **both** `guest/index.html` and `display/index.html`, replace:

```js
const firebaseConfig = {
  apiKey: "YOUR_API_KEY",
  authDomain: "YOUR_PROJECT.firebaseapp.com",
  databaseURL: "https://YOUR_PROJECT-default-rtdb.firebaseio.com",
  projectId: "YOUR_PROJECT_ID",
  storageBucket: "YOUR_PROJECT.appspot.com",
  messagingSenderId: "YOUR_SENDER_ID",
  appId: "YOUR_APP_ID"
};
```

### 3. Deploy to GitHub Pages

```bash
git init
git add .
git commit -m "Initial TributeWall"
git remote add origin https://github.com/YOUR_USERNAME/tributewall.git
git push -u origin main
```

Then go to GitHub → Settings → Pages → Deploy from branch `main`.

Your URLs will be:
- Guest: `https://YOUR_USERNAME.github.io/tributewall/guest/?event=sarah-thomas&name=Sarah%20%26%20Thomas&type=Wedding%20Celebration`
- Display: `https://YOUR_USERNAME.github.io/tributewall/display/?event=sarah-thomas&name=Sarah%20%26%20Thomas&type=Wedding%20Celebration`

---

## Creating a New Event

Every event is controlled by URL parameters. No code changes needed.

| Parameter | Description | Example |
|-----------|-------------|---------|
| `event` | Unique event ID (no spaces) | `sarah-thomas-2025` |
| `name` | Names to display | `Sarah & Thomas` |
| `type` | Event type label | `Wedding Celebration` |
| `sub` | Guest page subtitle | `Leave them a message` |

### Example URLs

**Wedding:**
```
/guest/?event=sarah-thomas&name=Sarah%20%26%20Thomas&type=Wedding%20Celebration
/display/?event=sarah-thomas&name=Sarah%20%26%20Thomas&type=Wedding%20Celebration
```

**Birthday:**
```
/guest/?event=james-50th&name=James%20Turns%2050&type=Birthday%20Celebration&sub=Leave%20James%20a%20message
/display/?event=james-50th&name=James%20Turns%2050&type=Birthday%20Celebration
```

**Corporate:**
```
/guest/?event=awards-2025&name=Annual%20Awards&type=Team%20Celebration&sub=Shout%20out%20your%20colleagues
/display/?event=awards-2025&name=Annual%20Awards&type=Team%20Celebration
```

---

## Generating a QR Code

Use [qr-code-generator.com](https://www.qr-code-generator.com) or any QR tool.
Point it at the guest URL for the event. Print it and place it on tables.

---

## Event Day Checklist

- [ ] Firebase project set up with Realtime DB + Storage enabled
- [ ] Both HTML files updated with Firebase config
- [ ] Deployed to GitHub Pages
- [ ] Guest URL tested on iPhone — photo + message submits correctly
- [ ] Display URL tested on projector — message appears within seconds
- [ ] QR code printed and placed on tables
- [ ] iPad/iPhone charged and locked to guest URL (use Guided Access on iOS)

---

## Roadmap (Phase 2)

- [ ] Voice message recording
- [ ] AI-personalised jingle using guest's first name
- [ ] Video tributes
- [ ] Custom branding per event (logo, colours)
- [ ] Post-event download / PDF keepsake
- [ ] Admin dashboard for event management
- [ ] Password-protected display wall

---

## Pricing Suggestion (for your friend)

| Tier | Price | What's included |
|------|-------|-----------------|
| Per event | €149 | Setup, QR code, display wall, 1 event |
| Monthly retainer | €49/mo | Unlimited events, support |
| White label | €299 setup + €99/mo | His own brand, custom domain |

---

Built with Firebase Realtime Database + Storage. No backend server required.
