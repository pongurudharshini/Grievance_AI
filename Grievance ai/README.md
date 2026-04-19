# 🏛️ GrievanceAI 2.0 — Civic Intelligence Platform

> An AI-powered civic complaint and resolution platform for Tamil Nadu citizens.
> File complaints, generate official letters, track resolution, and visualise issues on a live 3D city map — all in one single HTML file.

---

## 📋 Table of Contents

- [What Is This Project?](#what-is-this-project)
- [Who Is This For?](#who-is-this-for)
- [Features](#features)
- [Screenshots / Pages](#screenshots--pages)
- [How to Run](#how-to-run)
- [How to Use](#how-to-use)
- [Departments Covered](#departments-covered)
- [Technology Used](#technology-used)
- [File Structure](#file-structure)
- [Known Issues Fixed](#known-issues-fixed)
- [Future Improvements](#future-improvements)
- [License](#license)

---

## 🤔 What Is This Project?

GrievanceAI 2.0 is a **free, offline-capable web application** that helps every citizen — including school students, senior citizens, and people with no technical knowledge — to:

1. **Report** a civic problem (road, water, electricity, garbage, drainage, etc.)
2. **Get an AI-generated official complaint letter** addressed to the correct government officer with the right postal address and email ID
3. **Submit and track** their complaint through all stages
4. **See all complaints** on a live interactive 3D city map
5. **Chat with an AI assistant** in Tamil or English for guidance
6. **Download** complaint letters and reports

No app installation. No sign-up. No internet required after the file is opened (except for Google Fonts). Just one HTML file.

---

## 👥 Who Is This For?

| User | How They Benefit |
|------|-----------------|
| 🧑‍🌾 Common Citizens | Report issues without knowing which department to contact |
| 🧒 School Students | Learn civic rights and how government works |
| 👴 Senior Citizens | Simple voice or text input, no technical skill needed |
| 🏛️ Government Officers | See complaint heatmaps, workload distribution |
| 🧑‍💻 Developers | Clean single-file codebase easy to extend |
| 🏫 Hackathon Teams | Strong real-world impact project for demos |

---

## ✨ Features

### 🧠 AI Intelligence
- Auto-detects issue category from description
- Generates a **complete formal government complaint letter** with correct officer name, title, address, phone, and email
- Voice input with demo mode (Tamil + English)
- Image upload with AI-simulated issue detection (pothole, garbage, etc.)
- AI Chat Assistant answers civic queries in Tamil and English

### 📋 Smart Letter Generation
- Letter follows official Tamil Nadu government format
- Filled automatically with:
  - Citizen's name, address, phone number
  - Correct department name and full address
  - Officer's name and designation
  - Department email ID and phone
  - Escalation authority if ignored
  - RTI escalation warning after 30 days
- Preview the complete letter **before submitting**
- Download as `.txt`, copy to clipboard, or print

### 🗺️ Smart Department Routing
Automatically identifies the correct department for 9 issue types:

| Issue | Department |
|-------|-----------|
| Road / Pothole | PWD Highways, Namakkal |
| Water Supply | TWAD Board, Namakkal |
| Electricity / Power Cut | TANGEDCO, Rasipuram |
| Garbage / Sanitation | Rasipuram Municipality |
| Drainage / Flooding | Municipality — Drainage Wing |
| Street Light | TANGEDCO Street Lights |
| Land Encroachment | District Collector's Office |
| Birth / Death Certificate | Municipality — Vital Statistics |
| Property Tax | Municipality — Tax Division |

### 📊 Live Complaint Tracking
- 4-stage progress timeline: **Submitted → Assigned → In Progress → Resolved**
- Animated status indicators
- Search and filter by type, status, area, or complaint ID
- Click any complaint for full details including officer contact
- Download individual complaint details

### 🏙️ 3D Smart City Visualisation
- Real-time rotating 3D city built with **Three.js**
- Complaint markers on the map (red = urgent, orange = in progress, green = resolved)
- Filter by issue type (roads, water, electricity)
- Mouse drag to rotate, scroll to zoom
- Animated floating markers with glow rings

### 🤖 AI Civic Assistant (Chat)
- Answers questions about departments and officers
- Explains how to file RTI (Right to Information)
- Gives complaint status guidance
- Responds in Tamil and English
- Quick-question buttons for common queries

### ⬇️ Download & Reports
- Export all complaints as CSV
- Export resolved / pending complaints separately
- Monthly report download
- Download individual complaint letters

---

## 📸 Screenshots / Pages

| Page | Description |
|------|-------------|
| 🏠 Home | Stats dashboard, feature overview, animated hero |
| 📝 Report | 3-tab form — Voice / Text / Image input, letter preview |
| 📊 Track | Live complaint list with timeline tracker |
| 🌆 3D City | Three.js rotating city with complaint markers |
| 🤖 AI Chat | Conversational assistant in Tamil + English |
| ⬇️ Download | CSV/PDF export, individual letter download |

---

## 🚀 How to Run

### Option 1 — Just Double-Click (Easiest)

1. Download `grievance_ai.html`
2. Double-click the file
3. It opens in your browser — done!

> Works in Chrome, Edge, Firefox, and Safari.

---

### Option 2 — Python Local Server (Recommended)

Open your terminal or command prompt in the folder where the file is saved, then run:

**Check Python version first:**
```bash
python --version
```

**Python 3 (most computers):**
```bash
python -m http.server 8000
```

**Python 2 (older computers):**
```bash
python -m SimpleHTTPServer 8000
```

Then open your browser and go to:
```
http://localhost:8000/grievance_ai.html
```

To stop the server, press `Ctrl + C`.

---

### Option 3 — Node.js Server

```bash
npx serve .
```

Then open the link shown in the terminal.

---

### Option 4 — VS Code Live Server

1. Install the **Live Server** extension in VS Code
2. Right-click `grievance_ai.html`
3. Click **"Open with Live Server"**

---

## 🧭 How to Use

### Filing a Complaint

1. Click **📝 Report** in the top navigation
2. Choose input method:
   - **Voice** — Click the microphone and speak (or use a Demo button)
   - **Text** — Fill in your name, address, issue type, and description
   - **Image** — Upload a photo of the problem
3. Select the **Issue Category** from the dropdown
4. Click **🤖 Generate AI Letter & Preview**
5. Review the complete letter — check the officer name, address, and email
6. Click **✅ Submit Complaint** to file it
7. Optionally download or print the letter

### Tracking Your Complaint

1. Click **📊 Track** in the navigation
2. Your complaint appears in the list with a status badge
3. The 4-dot timeline shows which stage it is at
4. Click any complaint card to see full details and officer contact
5. Click **⬇️ Download** inside the detail view to save as a text file

### Using the 3D City Map

1. Click **🌆 3D City** in the navigation
2. **Drag** the map to rotate the city
3. **Scroll** to zoom in or out
4. Use the filter buttons to show only road / water / electricity markers
5. Click **Auto Rotate** to let it spin automatically

### Asking the AI Assistant

1. Click **🤖 AI Chat** in the navigation
2. Type your question or click a quick-question button
3. You can ask in Tamil or English:
   - *"Who handles water supply in Rasipuram?"*
   - *"How do I file an RTI?"*
   - *"என் புகாரின் நிலை என்ன?"*

---

## 🏛️ Departments Covered

All department data is pre-loaded for **Rasipuram, Namakkal District, Tamil Nadu**:

| Department | Officer | Phone | Email |
|-----------|---------|-------|-------|
| PWD Highways | Thiru. K. Selvakumar, EE | 04286-220021 | ee.highways.namakkal@tn.gov.in |
| TWAD Board | Thiru. R. Murugesan, DE | 04286-220543 | de.namakkal@twadboard.gov.in |
| TANGEDCO | Thiru. S. Arumugam, ADE | 04282-260045 | ade.rasipuram@tangedco.gov.in |
| Municipality (Health) | Thiru. P. Annamalai, MHO | 04282-261001 | commissioner.rasipuram@tn.gov.in |
| Municipality (Drainage) | Thiru. V. Chandrasekaran, JE | 04282-261002 | je.drainage.rasipuram@tn.gov.in |
| TANGEDCO Street Lights | Thiru. M. Rajendran, JE | 04282-260045 | je.streetlight.rasipuram@tangedco.gov.in |
| District Collector | Thiru. M. Vijayakumar, IAS | 04286-220001 | collector.namakkal@tn.gov.in |
| Municipality (Certificates) | Thiru. T. Ganesan, RI | 04282-261001 | commissioner.rasipuram@tn.gov.in |
| Municipality (Tax) | Thiru. S. Rajkumar, RO | 04282-261003 | tax.rasipuram@tn.gov.in |

---

## 🛠️ Technology Used

| Technology | Purpose |
|-----------|---------|
| **HTML5** | Structure and layout |
| **CSS3** | Animations, dark theme, responsive design |
| **Vanilla JavaScript** | All logic, no framework needed |
| **Three.js (r128)** | 3D city visualisation and background particles |
| **Google Fonts** | Space Grotesk, Rajdhani, JetBrains Mono |
| **Web Speech API** | Voice input (browser built-in) |
| **Blob / URL API** | File download (CSV, TXT) |
| **CSS Animations** | Pulse, ripple, wave, float effects |

**No backend. No database. No API keys. No installation.**

---

## 📁 File Structure

```
grievance-ai/
│
├── grievance_ai.html      ← The entire application (single file)
└── README.md              ← This file
```

Everything — HTML, CSS, JavaScript, data, animations — is inside `grievance_ai.html`. This makes it easy to share, deploy, or email to anyone.

---

## 🐛 Known Issues Fixed

| Bug | Description | Fix Applied |
|-----|-------------|-------------|
| `Unexpected token '|'` | Triple `|||` typo in the `filterComplaints` function | Corrected to `||` |
| `event.target` crash | `switchTab()` called programmatically without a click event | Refactored to accept optional `clickedBtn` argument |
| Tab switching from code | Calling `switchTab()` from `setDemoVoice()` caused a crash | Function now handles `undefined` button gracefully |

---

## 🔮 Future Improvements

These features can be added in the next version:

- [ ] Real voice-to-text using Web Speech API (browser mic)
- [ ] Actual AI image detection using TensorFlow.js
- [ ] Backend with Python/FastAPI + PostgreSQL for real data storage
- [ ] Email sending via SMTP (Python backend)
- [ ] SMS alerts for complaint updates
- [ ] Tamil language full UI (i18n)
- [ ] Offline PWA (Progressive Web App) mode
- [ ] Blockchain complaint log for tamper-proof records
- [ ] Multi-district support beyond Namakkal
- [ ] Government login portal for officer dashboards
- [ ] RTI auto-draft after 30 days of no action

---

## 📜 License

This project is open source and free to use for educational, civic, and non-commercial purposes.

Built with ❤️ for the citizens of Tamil Nadu.

---

## 🙏 Credits

- **Three.js** — 3D graphics library (threejs.org)
- **Google Fonts** — Space Grotesk, Rajdhani, JetBrains Mono
- **Tamil Nadu Government Portals** — Department contact data reference

---

*Made for hackathons, civic tech, and smart city initiatives.*
*Any student, any citizen, any age — can use this.*