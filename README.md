<div align="center">

### ॥ श्री वेंकटेशाय नमः ॥ · శ్రీ వేంకటేశాయ నమః 🙏

![Devotional artwork of Tirumala and Lord Venkateswara](assets/divine-banner.png)

# 🪷 Tirumala Digital Heritage 🪷

**Some places are visited. Others are felt.**

*Above the everyday, among the forested folds of the Seven Hills, a living faith continues — written in stone, carried in song, and renewed by every heart that whispers Govinda.*

**ॐ नमो वेंकटेशाय · ఓం నమో వేంకటేశాయ**

[Prayer at the Threshold](#-a-prayer-at-the-threshold) · [The Pilgrim's Path](#-the-pilgrims-path) · [Authenticity & Sources](#-authenticity-sources--reverence) · [Run Locally](#-run-locally)

---

> **Govinda! Govinda!** 🪔  
> *Before you look at a single line of code, pause for one quiet breath. May this small corner of the web bring you stillness, gratitude, and remembrance of Lord Sri Venkateswara Swamy.*

</div>

---

## 🪔 A Prayer at the Threshold

> **कौसल्या सुप्रजा राम पूर्वा सन्ध्या प्रवर्तते ।**  
> **उत्तिष्ठ नरशार्दूल कर्तव्यं दैवमाह्निकम् ॥**
>
> **కౌసల్యా సుప్రజా రామ పూర్వా సంధ్యా ప్రవర్తతే ।**  
> **ఉత్తిష్ఠ నరశార్దూల కర్తవ్యం దైవమాహ్నికమ్ ॥**
>
> *“Awaken, O Supreme Lord of the Seven Hills, as the gentle dawn breaks across the eastern sky. May our thoughts awaken alongside this light in humility, peace, and devotion.”*

---

## 🙏 An Offering of Devotion

Some journeys begin with a step on stone. Others begin with a silent prayer.

**Tirumala Digital Heritage** is an independent devotional and cultural web experience inspired by **Lord Sri Venkateswara Swamy** and the sacred atmosphere of **Tirumala**. Built with Next.js and React, it weaves together cinematic storytelling, an artistic pilgrimage, an imagined shrine, personal prayer reflection, and educational explorations of temple heritage.

This project can **never** replace stepping onto the Seven Hills or receiving darshan in person. Rather, it is offered as a quiet digital lamp — a space to pause, reflect, and feel close to Tirumala from anywhere in the world.

> *Close your eyes for a breath. Let the hurry of the day soften. Remember His grace with gratitude.*
>
> **“ఏడుకొండలవాడా… వెంకటరమణా… గోవిందా! గోవిందా!”**

---

## ⛰️ The Pilgrim's Path

Each route in the experience is shaped like a step on a sacred journey, moving gently from outer awakening to inner stillness:

| Step | Sacred Experience | Route | What Awaits You |
| :--- | :--- | :--- | :--- |
| **01** | 🪔 **Cinematic Awakening** | `/` | Enter through a diya-lit portal reveal with loading lamps, optional sound, and session-aware replay or skip. |
| **02** | 🏞️ **The Artistic Pilgrimage** | `/journey` | Follow seven core pilgrimage chapters — from dawn at the foothills to dusk at the exterior threshold — plus an optional eighth festival procession chapter, with scroll/keyboard navigation, reduced-motion support, and local resume. |
| **03** | 🙏 **In the Presence · Imagined Shrine** | `/darshan` | Step before opening shrine doors into an imagined sanctum with devotional portraits, warm lamplight, incense, symbolic harathi, Stotram, and Veyi Namala Vada accompaniment. |
| **04** | 🌺 **Personal Virtual Prayer · Sankalpa** | `/sankalpa` | Offer a quiet guided reflection inside the imagined shrine with multilingual text, optional browser voice, editable details, and symbolic flower offerings. |
| **05** | 🕉️ **The Seven Sacred Sevas** | `/sevas`, `/sevas/suprabhatam` | Explore seven devotional traditions, including the five-chapter Suprabhatam awakening and six interactive scenes with original synthesized ambience. |
| **06** | 🛕 **Living Heritage & Architecture** | `/heritage`, `/architecture` | Discover the traditions, cultural legacy, gopurams, and vimanam craftsmanship of Tirumala. |
| **07** | 🎊 **Festivals & Visual Gallery** | `/festivals`, `/gallery` | Celebrate sacred festivals and explore visual tributes to the holy hills and shrine portraits. |
| **08** | 🧭 **Language, Pilgrim Guide & Notes** | `/guide`, `/pilgrim-guide`, `/about` | Read heritage guides, practical information, links to official TTD services, and full project sources & credits. |

---

## 🌄 Guided by Reverence & Care

- **Devotion without intrusion:** Sound is always user-controlled, and every scene respects reduced-motion and reduced-data preferences.
- **Uncluttered privacy:** Pilgrimage resume progress stays locally on your own device — no accounts, no tracking, and no external API keys required.
- **Clear boundaries:** Every shrine, pilgrimage, sankalpa, and seva scene is clearly presented as an artistic and educational reflection, never as a live ceremony or booking service.

---

## 🤍 Authenticity, Sources & Reverence

This is an **independent educational and artistic project**, **not affiliated with, endorsed by, or operated by Tirumala Tirupati Devasthanams (TTD)**.

- **Artistic & symbolic scenes:** The pilgrimage, imagined shrine, sankalpa, and seva experiences use supplied artistic illustrations, CSS/GSAP motion, and original synthesized WAV ambience cues. They are **not** official TTD photography, surveyed 3D reconstructions, verified walking maps, restricted-interior views, real ritual offerings, or booking services.
- **Audio & image credits:** Documentary photo attributions are maintained in [`public/images/credits.json`](public/images/credits.json), and shrine audio provenance and licensing limits are documented in [`public/audio/credits.json`](public/audio/credits.json).
- **Editorial & research notes:** Deeper background, source links, and implementation context live in [`research/RESEARCH.md`](research/RESEARCH.md), [`research/SACRED-SEVA-INTEGRATION.md`](research/SACRED-SEVA-INTEGRATION.md), and [`research/INTRO-AND-SIX-SEVAS.md`](research/INTRO-AND-SIX-SEVAS.md). Translations remain editorial drafts awaiting native-speaker review, and verified chanting/verse timestamps remain marked as pending.
- **README artwork:** The devotional banner displayed above was generated with Microsoft Copilot as artistic tribute, not a documentary photograph.
- **Official pilgrimage services:** For real darshan, sevas, accommodation, or official notices, please consult official TTD services linked in `/pilgrim-guide`.

---

## 💻 Run Locally

<details>
<summary>Expand developer setup, static build, verification checks, and repository layout</summary>

### Requirements

- **Node.js 20.9+** and npm *(in Windows PowerShell, use `npm.cmd` if script execution is restricted)*.
- No environment variables or external API keys are required.

### Local Development

```sh
git clone https://github.com/mansoorpattan2-wq/tirumala-digital-heritage.git
cd tirumala-digital-heritage
npm ci
npm run dev
```

Open **http://localhost:3000** in your browser.

### Production Static Export

```sh
npm run build
npm start
```

The production site is statically exported to `out/` (configured via `next.config.ts` and `vercel.json`).

### Verification Checks

```sh
npm run typecheck
npm test
npm run build
```

With the production preview running (`npm start`), browser checks use an installed Chrome browser:

```sh
node tests/browser-check.mjs
node tests/audio-check.mjs
node tests/seva-check.mjs
node tests/intro-seva-audio-check.mjs
node tests/sankalpa-check.mjs
node tests/shrine-check.mjs
```

### Repository Structure

```text
app/          Next.js App Router pages & devotional routes
assets/       README devotional banner artwork
components/   Interactive shrine, pilgrimage, seva & UI components
lib/          Content, pilgrimage manifests & shared utilities
public/       Images, devotional artwork, audio & font assets
research/     Source notes, research & integration docs
scripts/      Audio preparation, static-export fix & local server
tests/        Unit tests & Chrome browser verification scripts
```

</details>

---

## 🌸 With Gratitude

To the traditions, saints, musicians, sculptors, devotees, and caretakers who have kept Tirumala's living heritage glowing across centuries: **this humble digital offering is placed with respect.**

If this experience brings even one passing soul a moment of calm, wonder, or remembrance of the Lord of the Seven Hills, it has fulfilled its purpose.

<div align="center">

---

### 🪷 ॐ नमो वेंकटेशाय 🪷

**May your path be filled with peace, humility, and grace.**

**గోవిందా! గోవిందా! · Govinda! Govinda!** 🙏

[⬆ Return to the Sanctuary Entrance](#-tirumala-digital-heritage-)

</div>
