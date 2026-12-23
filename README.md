# 🎬 Aishu: Season 21

### An interactive birthday surprise website, styled like a streaming series

**Aishu: Season 21** is a single-page birthday website made as a surprise for my best friend's 21st birthday. It opens with a "make a wish" cake scene, then turns into a Netflix-style show page. Every photo is an "episode", there is a wall of birthday notes, and five hidden animated surprises are waiting at the bottom.

It is a **single HTML file**: no build step, no framework, no server. All the photos, videos and music are embedded inside `index.html`, so it works the moment it is hosted anywhere.

---

## ✨ Features

### 1. Make a wish (opening scene)
- A full-screen intro with a 3-2-1 countdown, then a two-tier cake rises and nine candles light up one by one.
- **Tap to take a breath, tap again to blow.** A longer breath blows out more candles. (On a computer, holding `Space` works too.)
- Ends with a flash, "WISH MADE.", fireworks, confetti and **HAPPY BIRTHDAY!**
- Moves on to the main site by itself after a few seconds. `Skip`, `Continue` and `Replay` buttons are always available.

### 2. The main page
| Section | What it is |
|---|---|
| **Hero** | "Aishu: Season 21" title, premiere label, a live **countdown** to the date, and a portrait polaroid |
| **Previously on Aishu** | Eight photo "episodes" with dates, titles and one-line captions |
| **Top Picks For You** | Tilted polaroid photos |
| **The Outtakes** | A gallery of candid photos. Tap any photo to see it full size |
| **Cast Review** | Two flip cards ("Best Sister Material", "Partner in Crime") |
| **Fan Mail** | Colourful sticky notes with birthday messages |
| **Surprises** | Four animated surprises, each on its own full screen |
| **Bonus Episode** | A gift button that opens one last animation |

### 3. Surprises
| # | Name | What it is |
|---|---|---|
| 1 | **The Bloom** | A glowing neon lily animation |
| 2 | **Love, in 20 Languages** | "I love you" in 20 languages, forming a heart |
| 3 | **Drone Show** | A drone-show portrait of Aishu with her name written in drones, plus fireworks and optional sound |
| 4 | **100 Things About You** | Kinetic typography of 100 statements (tap to skip ahead) |
| 🎁 | **Moonlit Sakura** | A moonlit bouquet of cherry blossoms drawn in text characters (the gift button) |

### 4. Music
- Five background tracks. One is chosen at random when the page loads, and the music keeps shuffling when a track ends.
- Music starts on the first tap anywhere (phones do not allow sound before a tap). The **♪** button in the header turns it on and off.

### 5. Made for phones and desktops
- Responsive layouts for both. Episodes swipe sideways on a phone, and the surprise screens switch between wide and tall layouts.
- Every full-screen surprise has a **← Back** button. `Esc` also closes it on a keyboard.
- Each surprise has its own link, for example `#surprise-3`, so you can send someone straight to it.

---

## 🛠️ Built with

- **HTML, CSS and vanilla JavaScript** (Canvas 2D, Web Audio, CSS animations). No libraries.
- **Google Fonts**: Fredoka, Caveat and Inter (the only things loaded from the internet).
- Some animations are rendered from **Python** scripts (NumPy, OpenCV, Pygame) and embedded as video. Others were rewritten in JavaScript so they run live in the browser.

---

## 📂 Project structure

```
.
├── index.html   # the entire website
└── README.md
```

---

## 🚀 Run it

**Locally:** download `index.html` and open it in any modern browser. That's it.

**On GitHub Pages:**
1. Create a new repository and upload `index.html` (keep the name exactly `index.html`).
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select **main** and **/ (root)**, then **Save**.
4. After a minute or two the site is live at `https://YOUR-USERNAME.github.io/REPOSITORY-NAME/`.

> The file is about 12 MB because the media is inside it. That is fine for GitHub (the upload limit in the browser is 25 MB per file) but it can take a few seconds to load on mobile data.

---

## ✏️ Customising it

Open `index.html` in a text editor and search for these:

| To change | Search for |
|---|---|
| The premiere date label | `Dec 26` (it appears in a few places) |
| The countdown date | `new Date(y,11,26)` (month is 0-based, so 11 is December) |
| Episode titles, captions and dates | `S1 E1` |
| The birthday notes | `class="note"` |
| The "Play Surprise" popup message | `id="gf"` |
| The intro lines ("Someone special is celebrating today...") | `Someone special` |
| The final line of the cake scene | `May every little wish` |
| The "100 things" statements | `var ST=` |

Photos, videos and music are stored as long `data:` text strings inside the file, so replacing them means re-encoding the new file and swapping the string. The easiest route is to ask an AI assistant or use any "image to base64" tool.

---

## 🎹 Controls

| Where | How |
|---|---|
| Cake scene | Tap once to breathe in, tap again to blow (or hold `Space`) |
| Any surprise screen | **← Back** button, or `Esc` |
| Drone show | **♪ Sound** switches the fireworks sound on, **↻ Replay** restarts it, tapping the sky jumps to the portrait |
| 100 Things | Tap, `→` or `Space` to go to the next statement |
| Sakura bonus | Tap the video to pause or play |
| Music | **♪** in the header |

---

## 🌐 Browser support

Works in current versions of Chrome, Edge, Firefox and Safari (including iPhone). It was tested on desktop and phone-sized screens in headless Chromium. Sound only starts after the first tap or click, because browsers block it before that.

---

## 🙏 Credits

- Designed and built by **Alan Paulose**.
- The animations were adapted from Python scripts: *make a wish*, *love heart*, *100 things about you*, the *drone show* prompt, the neon *lily*, and *Moonlit Sakura*. The Moonlit Sakura script carries the credit **diamondart.dev**, so thank you to them.
- Fonts by Google Fonts.

---

## 🔒 A note on privacy

This site contains personal photos. If you host it in a **public** repository, anyone who finds it can see them. Use a private repository (GitHub Pages on private repos needs a paid plan) or be comfortable with the photos being public before you share the link.

---

*Made with love, a lot of code, and one very special person in mind.* 💙🦋
